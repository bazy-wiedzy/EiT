# 26.02 — FreeRTOS: zadania, planista i czas

## Po co to jest

FreeRTOS jest najpopularniejszym jądrem czasu rzeczywistego dla mikrokontrolerów — obsługuje dziesiątki architektur, jest dołączany do środowisk producentów (STM32Cube, ESP-IDF, MCUXpresso) i ma licencję MIT. Zrozumienie, jak działa jego planista, takt systemowy i stosy zadań, pozwala napisać oprogramowanie, w którym kilka niezależnych czynności (pomiar, regulacja, komunikacja, wyświetlacz) nie przeszkadza sobie nawzajem — i uniknąć klasycznych błędów: dryfu okresu, przepełnienia stosu, zagłodzenia zadań.

## Teoria w pigułce

### Zadania i stany

- Zadanie to funkcja z nieskończoną pętlą, z własnym **stosem** i **priorytetem** (0 = najniższy).
- Stany: **gotowe** (czeka na procesor), **wykonywane**, **zablokowane** (czeka na czas, kolejkę, semafor), **zawieszone**.
- **Planista z wywłaszczaniem:** zawsze wykonuje się gotowe zadanie o najwyższym priorytecie; zadania o równym priorytecie dzielą czas co takt (time slicing).
- **Zadanie bezczynności** (idle) o priorytecie 0 działa, gdy nic innego nie jest gotowe — tu usypia się procesor (tryb bez taktu, tickless idle).
- Zasada: zadanie o wysokim priorytecie **musi się blokować** (czekać na zdarzenie lub czas) — inaczej zagłodzi wszystkie niższe.

### Takt systemowy

Przerwanie timera (zwykle SysTick) co $1/f_{tick}$ (typowo 1 kHz) odlicza czasy oczekiwania. Rozdzielczość opóźnień to 1 takt; `vTaskDelay(1)` wywołane w losowej chwili śpi od 0 do 1 taktu.

- `vTaskDelay(n)` — uśpienie na $n$ taktów **od teraz**: okres pętli = czas pracy + $n$ taktów → dryf.
- `vTaskDelayUntil(&t, n)` (lub `xTaskDelayUntil`) — budzenie co $n$ taktów względem poprzedniego budzenia → stały okres (dopóki praca mieści się w okresie).

### Pamięć

- Każde zadanie ma własny stos (w słowach!), rozmiar dobiera się z zapasem i sprawdza: `uxTaskGetStackHighWaterMark`, haki przepełnienia stosu (`configCHECK_FOR_STACK_OVERFLOW`).
- Obiekty jądra (zadania, kolejki, semafory) alokowane dynamicznie (`heap_1`–`heap_5`) lub statycznie (`xTaskCreateStatic`) — w systemach krytycznych statycznie, bez fragmentacji.

### Typowa struktura

```c
void vZadanieRegulacji(void *arg) {
    TickType_t t = xTaskGetTickCount();
    for (;;) {
        float y = czytaj_czujnik();
        ustaw_pwm(pid_krok(&pid, zadana, y));
        vTaskDelayUntil(&t, pdMS_TO_TICKS(10));   /* stały okres 10 ms */
    }
}
/* w main(): xTaskCreate(vZadanieRegulacji, "reg", 256, NULL, 3, NULL); vTaskStartScheduler(); */
```

## Przykład rozwiązany

Zadanie ma pracować co 10 ms; jego praca (z wywłaszczeniami przez zadania wyższe) trwa 0,3–2,5 ms; takt 1 ms. Symulacja 1000 okresów:

| Funkcja | Średni okres | Rozrzut | Czas 1000 okresów |
|---|---|---|---|
| `vTaskDelay(10)` | 10,930 ms | 9,97–12,03 ms | 10,92 s (dryf +929 ms) |
| `vTaskDelayUntil(&t, 10)` | 10,000 ms | 9,97–10,03 ms | 9,99 s (dryf 0) |

Z `vTaskDelay` pętla regulacji ma okres zależny od obciążenia — współczynniki regulatora dyskretnego ([10.07](../10-automatyka/07-regulacja-cyfrowa.md)) przestają pasować, a znaczniki czasu pomiarów dryfują.

## Typowe pułapki

- **`vTaskDelay` w pętli okresowej** — dryf okresu, jak w przykładzie.
- **Za mały stos** — przepełnienie nadpisuje sąsiednią pamięć; objawy losowe i z dala od przyczyny. `printf` i operacje zmiennoprzecinkowe potrzebują dużo stosu.
- **Zadanie o wysokim priorytecie z aktywnym czekaniem** (`while (!flaga);`) — zagłodzenie niższych zadań i zadania bezczynności (watchdog, oszczędzanie energii przestają działać).
- **Wywoływanie zwykłych funkcji API z przerwań** — w przerwaniach tylko funkcje z końcówką `FromISR` ([04](04-przerwania-i-bufory.md)).
- **Priorytety przerwań niezgodne z `configMAX_SYSCALL_INTERRUPT_PRIORITY`** na Cortex-M — trudne do znalezienia awarie.

## Ćwiczenie komputerowe

Dryf okresu przy `vTaskDelay` i `vTaskDelayUntil` oraz rozdzielczość taktu:

```python
import numpy as np

rng = np.random.default_rng(2)
TICK = 1000                      # okres taktu systemu w us (configTICK_RATE_HZ = 1000)

def symuluj(tryb, okres_ms=10, n=1000):
    """Zadanie okresowe: praca 0,3-2,5 ms (z wywłaszczeniami), potem uśpienie do następnego okresu."""
    t = 0                         # czas w us
    poprzedni_wake = 0            # dla vTaskDelayUntil: znacznik w taktach
    starty = []
    for _ in range(n):
        starty.append(t)
        praca = int(rng.uniform(300, 2500))          # wykonanie + wywłaszczenia przez zadania wyższe
        t += praca
        if tryb == "vTaskDelay":
            # uśpienie liczone od TERAZ: budzi się po okres_ms taktach od bieżącego taktu
            tick_teraz = t // TICK
            t = (tick_teraz + okres_ms) * TICK
        else:
            # vTaskDelayUntil: budzi się okres_ms taktów po POPRZEDNIM czasie budzenia
            poprzedni_wake += okres_ms
            t = max(t, poprzedni_wake * TICK)
        t += int(rng.uniform(5, 40))                 # opóźnienie przełączenia kontekstu
    starty = np.array(starty)
    okresy = np.diff(starty) / 1000
    return okresy, starty[-1] / 1000

for tryb in ("vTaskDelay", "vTaskDelayUntil"):
    okresy, koniec = symuluj(tryb)
    print(f"{tryb:16s}: średni okres {okresy.mean():6.3f} ms (zadany 10), rozrzut {okresy.min():.2f}–{okresy.max():.2f} ms,"
          f" po 1000 okresach {koniec / 1000:.2f} s zamiast 9,99 s (dryf {koniec - 9990:+.0f} ms)")

# Rozdzielczość taktu: vTaskDelay(1) wywołane w losowej chwili śpi od 0 do 1 taktu
faza = rng.uniform(0, TICK, 100_000)
sen = TICK - faza                                    # do najbliższego przerwania taktu
print(f"vTaskDelay(1) wywołane w losowej chwili: sen od {sen.min():.0f} do {sen.max():.0f} us,"
      f" średnio {sen.mean():.0f} us — dla opóźnień >= 1 taktu używaj vTaskDelay(n + 1)")
```

Rozszerzenia na sprzęcie: uruchom FreeRTOS na płytce z Cortex-M (np. STM32 Nucleo w STM32CubeIDE lub ESP32 w ESP-IDF), wystaw stan zadań na piny GPIO i zmierz analizatorem logicznym okres i jitter obu wariantów opóźnienia; sprawdź zapas stosu funkcją `uxTaskGetStackHighWaterMark`.

## Zadania

1. Takt 1 kHz, zadanie wykonuje pracę 2 ms, a potem `vTaskDelay(10)`. Jaki jest jego okres?
2. Zadanie utworzono ze stosem 512 słów na Cortex-M. Ile to bajtów?
3. Dlaczego zadanie o najwyższym priorytecie musi się blokować?
4. Jakie są konsekwencje zwiększenia częstotliwości taktu z 1 kHz do 10 kHz?
5. Potrzebujesz opóźnienia co najmniej 1 ms przy takcie 1 kHz. Dlaczego `vTaskDelay(1)` może nie wystarczyć?

<details>
<summary>Odpowiedzi</summary>

1. Ok. 12 ms (2 ms pracy + 10 taktów; zaokrąglenie do taktu dodaje do 1 ms)
2. $512\cdot 4 = 2048$ B (rozmiar stosu w FreeRTOS podaje się w słowach `StackType_t`, na Cortex-M 32-bitowych)
3. Planista zawsze wybiera gotowe zadanie o najwyższym priorytecie; jeśli ono nigdy nie czeka, zadania o niższych priorytetach (i zadanie bezczynności) nigdy nie dostaną procesora
4. Lepsza rozdzielczość opóźnień i dokładniejszy podział czasu, ale 10 razy więcej przerwań taktu — narzut procesora, większy pobór energii, krótsze okresy uśpienia
5. Wywołanie w losowej chwili między taktami kończy się przy najbliższym takcie — opóźnienie od 0 do 1 ms; dla gwarancji ≥ 1 ms trzeba `vTaskDelay(2)` lub sprzętowego timera
</details>

## Źródła

- [FreeRTOS Kernel Book (GitHub)](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book) — zarządzanie zadaniami, planista, takt, zarządzanie pamięcią
- [09.07 Oprogramowanie embedded](../09-mikrokontrolery-embedded/07-oprogramowanie-embedded.md)
- [10.07 Regulacja cyfrowa](../10-automatyka/07-regulacja-cyfrowa.md) — znaczenie stałego okresu próbkowania
