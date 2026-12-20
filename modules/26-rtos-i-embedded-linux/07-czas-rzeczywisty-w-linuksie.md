# 26.07 — Czas rzeczywisty w Linuksie: PREEMPT_RT i pomiar opóźnień

## Po co to jest

Robot przemysłowy, sterownik PLC, napęd z magistralą EtherCAT czy system audio na żywo potrzebują pętli wykonywanych co milisekundę lub szybciej z gwarantowanym terminem — i zarazem wszystkiego, co daje Linux. Od wersji 6.12 (2024) obsługa **PREEMPT_RT** jest w głównej linii jądra, więc Linux czasu rzeczywistego to dziś kwestia konfiguracji. Trzeba jednak wiedzieć, jak napisać aplikację czasu rzeczywistego, jak skonfigurować system i — przede wszystkim — jak rzetelnie zmierzyć najgorsze opóźnienie.

## Teoria w pigułce

### Dlaczego zwykły Linux nie jest czasu rzeczywistego

Długie sekcje jądra z wyłączonym wywłaszczaniem lub przerwaniami, obsługa przerwań w kontekście, który nie podlega priorytetom, blokady wirujące (spinlock), błędy stron pamięci, zarządzanie energią procesora — każde z nich może opóźnić wątek o setki µs lub ms, choć mediana opóźnienia jest mała.

### PREEMPT_RT

- Prawie całe jądro staje się wywłaszczalne; spinlocki zamieniają się w muteksy z dziedziczeniem priorytetu ([03](03-synchronizacja-i-komunikacja.md)).
- Przerwania obsługiwane są w wątkach jądra z priorytetami (threaded IRQ) — można je ustawić poniżej lub powyżej zadań aplikacji.
- Włączany opcją `CONFIG_PREEMPT_RT` (od 6.12 dla x86, ARM64 i RISC-V).

### Aplikacja czasu rzeczywistego

- Polityka szeregowania **`SCHED_FIFO`** lub `SCHED_RR` z priorytetem 1–99 (`chrt`, `pthread_setschedparam`), ewentualnie **`SCHED_DEADLINE`** (parametry runtime/deadline/period — szeregowanie EDF z kontrolą przyjęcia).
- **`mlockall(MCL_CURRENT | MCL_FUTURE)`** i wstępne „dotknięcie” stosu i buforów — bez błędów stron w pętli.
- Pętla okresowa z `clock_nanosleep(CLOCK_MONOTONIC, TIMER_ABSTIME, ...)` — budzenie w czasie bezwzględnym (odpowiednik `vTaskDelayUntil`, [02](02-freertos-zadania-i-planista.md)).
- Bez alokacji pamięci, wywołań blokujących i operacji na plikach w pętli; komunikacja z resztą systemu przez bufory bez blokad.
- Konfiguracja systemu: izolacja rdzenia (`isolcpus`, `nohz_full`), przypisanie przerwań do innych rdzeni, wyłączenie głębokich stanów uśpienia procesora i zmiany częstotliwości.

### Pomiar: cyclictest

`cyclictest` (pakiet rt-tests) uruchamia wątki budzone co zadany okres i mierzy różnicę między zaplanowanym a rzeczywistym obudzeniem. Wynik ma sens tylko **pod obciążeniem** (stress-ng, hackbench, ruch sieciowy, zapis na dysk, grafika) i przy **długim teście** (godziny) — maksimum rośnie z liczbą pomiarów, bo najgorsze zdarzenia są rzadkie.

## Przykład rozwiązany

Model opóźnień budzenia (ilustracyjny, nie pomiar konkretnej płytki): rdzeń rozkładu + rzadkie długie zdarzenia; 2 mln budzeń pętli 1 kHz:

| Jądro | mediana | 99% | 99,99% | maksimum | przekroczenia 1 ms |
|---|---|---|---|---|---|
| standardowe | 11,0 µs | 26,0 µs | 81,2 µs | 10 551,7 µs | 17 |
| PREEMPT_RT, izolowany rdzeń | 6,5 µs | 14,0 µs | 23,5 µs | 38,9 µs | 0 |

Mediany różnią się niewiele — różnica jest w ogonie rozkładu. Dla jądra standardowego maksimum zależy od długości testu: 1000 pomiarów — 32,5 µs (wygląda świetnie!), 10 000 — 1149,7 µs, 100 000 — 1613,0 µs, 2 mln — 7181,8 µs. Kilkusekundowy test może dać złudzenie systemu czasu rzeczywistego.

## Typowe pułapki

- **Krótki test bez obciążenia** — zaniżone maksimum, jak w przykładzie.
- **Priorytet 99 dla aplikacji** — wyżej niż wątki przerwań i migracji jądra; może zagłodzić krytyczne wątki systemu. Typowo 50–90.
- **Brak `mlockall`** — pierwszy dostęp do strony pamięci w pętli to błąd strony i setki µs opóźnienia.
- **`printf`, logowanie, alokacja w pętli czasu rzeczywistego** — nieprzewidywalne blokady.
- **Zarządzanie energią procesora włączone** — wybudzanie z głębokiego uśpienia trwa dziesiątki–setki µs.

## Ćwiczenie komputerowe

Statystyka opóźnień (model): percentyle, maksimum i jego zależność od długości testu:

```python
import numpy as np

rng = np.random.default_rng(7)

# Model opóźnień budzenia wątku (jak wynik cyclictest): rdzeń rozkładu + rzadkie, długie zdarzenia
def opoznienia(n, jadro):
    if jadro == "standardowe (PREEMPT_DYNAMIC)":
        baza = 6 + rng.gamma(2.0, 3.0, n)                     # us
        ogon = rng.random(n) < 2e-4                            # sekcje nieprzerywalne, długie przerwania
        baza[ogon] += rng.pareto(1.5, ogon.sum()) * 150
    else:                                                      # PREEMPT_RT, izolowany rdzeń, mlockall
        baza = 4 + rng.gamma(2.0, 1.5, n)
        ogon = rng.random(n) < 2e-4
        baza[ogon] += rng.uniform(5, 25, ogon.sum())
    return baza

T_cykl = 1000                                                  # pętla sterowania 1 kHz, termin 1000 us
for jadro in ("standardowe (PREEMPT_DYNAMIC)", "PREEMPT_RT"):
    x = opoznienia(2_000_000, jadro)
    p = np.percentile(x, [50, 99, 99.99])
    print(f"{jadro:30s}: mediana {p[0]:5.1f} us, 99% {p[1]:5.1f} us, 99,99% {p[2]:6.1f} us,"
          f" maks. {x.max():7.1f} us, przekroczenia terminu 1 ms: {np.sum(x > T_cykl)}")

# Maksimum zależy od długości testu: krótki test zaniża najgorszy przypadek
x = opoznienia(2_000_000, "standardowe (PREEMPT_DYNAMIC)")
for n in (1_000, 10_000, 100_000, 2_000_000):
    print(f"test {n:9d} pomiarów ({n / 1000 / 60:6.1f} min przy 1 kHz): maks. {x[:n].max():7.1f} us")
```

Rozszerzenia na sprzęcie: na Raspberry Pi (lub PC) zmierz `cyclictest --mlockall --priority=80 --interval=1000` przez godzinę z obciążeniem `stress-ng` na jądrze standardowym i z `CONFIG_PREEMPT_RT`; narysuj histogramy (opcja `--histogram`) i porównaj maksima. Napisz własną pętlę 1 kHz w C z `clock_nanosleep` i `SCHED_FIFO`.

## Zadania

1. Czym różni się wątek `SCHED_FIFO` o priorytecie 80 od zwykłego wątku (`SCHED_OTHER`)?
2. Po co aplikacja czasu rzeczywistego wywołuje `mlockall` przed wejściem w pętlę?
3. Jak długo i w jakich warunkach powinien trwać test opóźnień przed wdrożeniem systemu?
4. Do czego służą parametry jądra `isolcpus` i `nohz_full`?
5. Na jądrze standardowym 17 przekroczeń terminu przypadło na 2 mln cykli pętli 1 kHz. Ile to przekroczeń na dobę?

<details>
<summary>Odpowiedzi</summary>

1. Wątek `SCHED_FIFO` zawsze wywłaszcza wątki o niższych priorytetach czasu rzeczywistego i wszystkie zwykłe wątki; działa, dopóki sam się nie zablokuje (bez podziału czasu); zwykłe wątki dzielą procesor według sprawiedliwego planisty i nie mają gwarancji czasu
2. Blokuje całą pamięć procesu w RAM — bez stronicowania i bez błędów stron w trakcie pętli, które dodają nieprzewidywalne opóźnienia
3. Godziny (najlepiej doba lub dłużej), pod obciążeniem odpowiadającym najgorszym warunkom pracy (procesor, pamięć, sieć, pamięć masowa, przerwania), w docelowej konfiguracji sprzętu i jądra
4. `isolcpus` wyłącza rdzeń z ogólnego szeregowania (trafiają tam tylko wątki przypisane jawnie), `nohz_full` wyłącza na nim przerwanie taktu, gdy działa jeden wątek — mniej zakłóceń dla wątku czasu rzeczywistego
5. 2 mln cykli przy 1 kHz to 2000 s; na dobę $17\cdot 86\,400/2000 \approx 734$ przekroczeń — nie do przyjęcia dla systemu twardego czasu rzeczywistego
</details>

## Źródła

- [Linux Foundation — Real-Time Linux: cyclictest](https://wiki.linuxfoundation.org/realtime/documentation/howto/tools/cyclictest/start) — pomiar opóźnień, projekt testu
- [Bootlin — Embedded Linux system development (darmowe slajdy i laboratoria)](https://bootlin.com/training/embedded-linux/)
- [Linux kernel documentation](https://docs.kernel.org/) — szeregowanie (SCHED_FIFO, SCHED_DEADLINE), PREEMPT_RT
- [01 Systemy czasu rzeczywistego i szeregowanie](01-systemy-czasu-rzeczywistego.md)
