# 26.04 — Przerwania, bufory i sterowniki w RTOS

## Po co to jest

Dane z przetwornika A/C, UART-u, karty sieciowej czy czujnika przychodzą przerwaniami i przez DMA, a przetwarza je zadanie. Granica między przerwaniem a zadaniem decyduje o tym, czy system nie gubi danych, czy opóźnienia są przewidywalne i czy jedno długie przerwanie nie psuje całej analizy szeregowania ([01](01-systemy-czasu-rzeczywistego.md)). To codzienność pisania sterowników w systemach wbudowanych.

## Teoria w pigułce

### Zasada: przerwanie krótkie, reszta w zadaniu

1. Przerwanie (ISR): odczyt rejestru lub przekazanie bufora DMA, wpis do kolejki/bufora, powiadomienie zadania (`xTaskNotifyFromISR`, `xQueueSendFromISR`, `xSemaphoreGiveFromISR`), ewentualnie `portYIELD_FROM_ISR` — jeśli obudzone zadanie ma wyższy priorytet niż przerwane, przełączenie nastąpi zaraz po wyjściu z ISR.
2. Zadanie obsługi (deferred interrupt handler) o odpowiednio wysokim priorytecie wykonuje przetwarzanie.

W przerwaniach wolno używać tylko funkcji `...FromISR`; nie wolno czekać (blokować się).

### Bufory

- **Bufor cykliczny** (ring buffer) — jeden producent (ISR) i jeden konsument (zadanie) mogą działać bez blokad, jeśli indeksy są zapisywane atomowo i każdy indeks modyfikuje tylko jedna strona.
- **Wymiarowanie:** bufor musi pomieścić dane napływające przez najdłuższy czas, w którym konsument nie działa: $N \geq f_{dane}\cdot(T_{konsument} + B_{max})$ + zapas, gdzie $B_{max}$ — najdłuższe zablokowanie konsumenta przez zadania wyższego priorytetu (z analizy RTA).
- **DMA z podwójnym buforem** (ping-pong): przerwanie w połowie i na końcu bufora; zadanie przetwarza połowę, której DMA właśnie nie zapisuje. Obciążenie procesora spada z jednego przerwania na próbkę do dwóch na bufor.
- W systemach z pamięcią podręczną (Cortex-M7, procesory aplikacyjne) bufory DMA wymagają zarządzania spójnością (unieważnianie/opróżnianie cache lub obszary niecache'owane).

### Opóźnienie przerwań

Najgorsze opóźnienie obsługi = wejście do ISR (na Cortex-M 12 cykli) + najdłuższa sekcja z wyłączonymi przerwaniami (także w jądrze RTOS i bibliotekach) + czas przerwań o wyższym priorytecie. Na Cortex-M priorytety przerwań wyższe niż `configMAX_SYSCALL_INTERRUPT_PRIORITY` nie są nigdy maskowane przez FreeRTOS — mają minimalne opóźnienie, ale nie mogą wywoływać API jądra.

### Warstwy sterownika

Rejestry sprzętu (HAL/LL lub CMSIS) → sterownik z buforami i przerwaniami → interfejs dla aplikacji (funkcje blokujące z limitem czasu, np. `uart_read(buf, n, timeout)`). Sterownik „właściciel” urządzenia jako osobne zadanie z kolejką żądań ułatwia współdzielenie magistrali.

## Przykład rozwiązany

Przerwanie przetwornika co 100 µs (10 kHz) wkłada próbkę do bufora; zadanie budzi się co 1 ms i opróżnia bufor, ale czasem blokuje je zadanie wyższego priorytetu. Symulacja 20 s:

| Najdłuższa blokada | maks. zajętość bufora | oszacowanie $(1\ \text{ms} + B)/0\text{,}1\ \text{ms} + 1$ |
|---|---|---|
| 0 ms | 11 | 11 |
| 1 ms | 11 | 21 |
| 3 ms | 30 | 41 |
| 8 ms | 80 | 91 |

Oszacowanie jest bezpieczne (najgorszy przypadek nie wystąpił w tym przebiegu, ale może). Bufor 32 próbek przy blokadach do 8 ms gubi 6462 próbki. Budżet opóźnienia przerwania przy 64 MHz: 12 + 400 (najdłuższa sekcja krytyczna) + 600 cykli (ISR UART o wyższym priorytecie) = 1012 cykli = 15,8 µs — mieści się w okresie 100 µs.

## Typowe pułapki

- **Przetwarzanie w ISR** (filtracja, `printf`, zapis do flash) — opóźnienia innych przerwań i zadań, niemożliwa analiza czasowa.
- **Wywołanie zwykłej funkcji API w ISR** zamiast `FromISR` — uszkodzenie struktur jądra.
- **Bufor wymiarowany „na średnią”** zamiast na najgorszy przypadek — gubienie danych przy rzadkich obciążeniach.
- **Brak `volatile` / bariery pamięci** dla zmiennych współdzielonych z ISR — kompilator trzyma wartość w rejestrze.
- **Bufor DMA w pamięci cache bez obsługi spójności** — procesor czyta stare dane.

## Ćwiczenie komputerowe

Przerwanie co 100 µs zasila bufor, zadanie z losowymi blokadami go opróżnia; budżet opóźnienia przerwania:

```python
import numpy as np

rng = np.random.default_rng(4)

# Przerwanie przetwornika A/C co 100 us wkłada próbkę do bufora cyklicznego (kolejki),
# zadanie przetwarzające budzi się co 1 ms i opróżnia bufor, ale czasem blokuje je zadanie o wyższym priorytecie.
def symuluj(T_sym_ms=20_000, blokada_max_ms=3.0, p_blokady=0.02, pojemnosc=None):
    dt = 100e-6
    n_isr = int(T_sym_ms * 1e-3 / dt)
    zajetosc, maks, utracone = 0, 0, 0
    nastepne_budzenie, blokada_do = 1e-3, 0.0
    for k in range(n_isr):
        t = k * dt
        # przerwanie: próbka do bufora
        if pojemnosc is not None and zajetosc >= pojemnosc:
            utracone += 1
        else:
            zajetosc += 1
        maks = max(maks, zajetosc)
        # zadanie przetwarzające: budzi się co 1 ms, chyba że trwa blokada
        if t >= nastepne_budzenie and t >= blokada_do:
            zajetosc = 0                           # opróżnia cały bufor
            nastepne_budzenie += 1e-3
            if rng.random() < p_blokady:           # od teraz zadanie o wyższym priorytecie zajmuje procesor
                blokada_do = t + rng.uniform(0, blokada_max_ms) * 1e-3
    return maks, utracone

for blok in (0.0, 1.0, 3.0, 8.0):
    maks, _ = symuluj(blokada_max_ms=blok)
    teoria = int(np.ceil((1.0 + blok) / 0.1)) + 1      # (okres + blokada) / okres próbkowania
    print(f"maks. blokada zadania {blok:3.0f} ms: maks. zajętość bufora {maks:3d} próbek (oszacowanie {teoria})")

maks, utr = symuluj(blokada_max_ms=8.0, pojemnosc=32)
print(f"bufor 32 próbek przy blokadach do 8 ms: utracono {utr} próbek — bufor trzeba wymiarować na najgorszy przypadek")

# Budżet opóźnienia przerwań: najdłuższa sekcja z wyłączonymi przerwaniami + najdłuższe ISR o wyższym priorytecie
f_cpu = 64e6
cykle = {"wejście do ISR (Cortex-M)": 12, "najdłuższa sekcja krytyczna z wyłączonymi przerwaniami": 400,
         "ISR o wyższym priorytecie (UART)": 600}
suma = sum(cykle.values())
print(f"najgorsze opóźnienie obsługi przerwania A/C: {suma} cykli = {suma / f_cpu * 1e6:.1f} us"
      f" (budżet przy próbkowaniu 10 kHz: 100 us)")
```

Rozszerzenia: zaimplementuj w C bufor cykliczny jeden-producent/jeden-konsument i przetestuj go na płytce z przerwaniem timera; porównaj obciążenie procesora (pomiar w zadaniu bezczynności) przy przerwaniu na każdą próbkę i przy DMA z podwójnym buforem.

## Zadania

1. Próbki przychodzą z częstotliwością 10 kHz, zadanie obsługi działa co 1 ms i może być zablokowane do 3 ms. Jaki bufor jest potrzebny?
2. Dlaczego przetwarzanie danych przenosi się z przerwania do zadania?
3. Ile wynosi najgorsze opóźnienie przerwania w mikrosekundach, jeśli suma cykli to 1012 przy zegarze 64 MHz?
4. Jak działa DMA z podwójnym buforem i co zyskujemy?
5. Do czego służy `portYIELD_FROM_ISR`?

<details>
<summary>Odpowiedzi</summary>

1. $(1 + 3)/0\text{,}1 + 1 = 41$ próbek, w praktyce z zapasem (np. 64)
2. Przerwanie blokuje wszystkie zadania i przerwania o niższym priorytecie; długie przetwarzanie w nim wydłuża opóźnienia całego systemu i uniemożliwia analizę szeregowania. W zadaniu przetwarzanie podlega priorytetom i może być wywłaszczane
3. $1012/64\cdot 10^6 \approx 15\text{,}8$ µs
4. DMA zapisuje bufor podzielony na dwie połowy i generuje przerwanie po zapełnieniu każdej; zadanie przetwarza połowę, której DMA w tej chwili nie zapisuje. Zysk: przerwanie co pół bufora zamiast co próbkę i czas na przetwarzanie równy czasowi zapełniania połowy
5. Jeśli funkcja `...FromISR` obudziła zadanie o priorytecie wyższym niż przerwane, `portYIELD_FROM_ISR` wymusza przełączenie kontekstu zaraz po wyjściu z przerwania — obudzone zadanie rusza od razu, a nie przy następnym takcie
</details>

## Źródła

- [FreeRTOS Kernel Book (GitHub)](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book) — zarządzanie przerwaniami, odroczona obsługa, funkcje FromISR
- [09.02 GPIO i przerwania](../09-mikrokontrolery-embedded/02-gpio-i-przerwania.md) i [09.04 ADC, DAC i DMA](../09-mikrokontrolery-embedded/04-adc-dac-dma.md)
- [25.04 Przetwornik SAR](../25-przetworniki-ac-ca-pll/04-przetwornik-sar.md) — źródło danych w przykładzie
