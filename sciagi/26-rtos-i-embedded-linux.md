# Ściąga: 26 RTOS i Linux wbudowany

> Najważniejsze wzory i reguły modułu [26 RTOS i Linux wbudowany](../modules/26-rtos-i-embedded-linux/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Szeregowanie ([26.01](../modules/26-rtos-i-embedded-linux/01-systemy-czasu-rzeczywistego.md))

- Wykorzystanie $U = \sum C_i/T_i$
- Rate Monotonic: wystarczający warunek Liu–Layland $U \le n(2^{1/n} - 1)$ (→ 69,3%)
- EDF: szeregowalne, gdy $U \le 1$
- Analiza czasu odpowiedzi $R_i = C_i + \sum_{j\in hp(i)}\left\lceil\frac{R_i}{T_j}\right\rceil C_j$

## FreeRTOS i synchronizacja ([26.02](../modules/26-rtos-i-embedded-linux/02-freertos-zadania-i-planista.md)) ([26.03](../modules/26-rtos-i-embedded-linux/03-synchronizacja-i-komunikacja.md))

- Tick (np. 1 ms); `vTaskDelayUntil` dla stałego okresu
- Inwersja priorytetów — mutex z dziedziczeniem priorytetu; blokada (deadlock) — stała kolejność zajmowania zasobów
- Kolejki do przekazywania danych, semafory do sygnalizacji, powiadomienia zadań — najszybsze

## Przerwania i bufory ([26.04](../modules/26-rtos-i-embedded-linux/04-przerwania-i-bufory.md))

- ISR krótkie, przetwarzanie odroczone do zadania (`...FromISR`)
- Rozmiar bufora ≥ szybkość danych × maksymalne opóźnienie obsługi

## Linux wbudowany ([26.05](../modules/26-rtos-i-embedded-linux/05-linux-wbudowany-architektura.md)) ([26.06](../modules/26-rtos-i-embedded-linux/06-sterowniki-i-interfejsy-linuksa.md))

- Rozruch: ROM → bootloader (U-Boot) → jądro + drzewo urządzeń → init
- Interfejsy: `/dev`, `/sys/class/gpio` (przestarzałe) / `libgpiod`, `spidev`, `i2c-dev`, IIO

## Czas rzeczywisty i utrzymanie ([26.07](../modules/26-rtos-i-embedded-linux/07-czas-rzeczywisty-w-linuksie.md)) ([26.08](../modules/26-rtos-i-embedded-linux/08-aktualizacje-i-niezawodnosc.md))

- PREEMPT_RT, `SCHED_FIFO`, `mlockall`, izolacja rdzeni; pomiar `cyclictest`
- Aktualizacje A/B z możliwością powrotu, watchdog, podpisane obrazy
