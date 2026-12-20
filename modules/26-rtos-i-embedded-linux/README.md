# 26 — Systemy operacyjne czasu rzeczywistego i Linux wbudowany

## Cel modułu

Pisać oprogramowanie wbudowane, w którym wiele czynności działa równolegle i każda zdąży na czas: analizować szeregowalność zadań (RMS, RTA, EDF), budować aplikacje na FreeRTOS z poprawną synchronizacją, obsługą przerwań i buforów, a gdy potrzebny jest pełny system operacyjny — uruchomić Linuksa na własnej płytce, opisać jej sprzęt w drzewie urządzeń, korzystać z podsystemów jądra (IIO, GPIO, I²C, SPI), osiągnąć determinizm czasowy z PREEMPT_RT i zaprojektować bezpieczne aktualizacje oraz odporność na awarie w terenie. Moduł kontynuuje [09 Mikrokontrolery](../09-mikrokontrolery-embedded/) i [19 Programowanie](../19-programowanie/).

## Wymagania wstępne

- [09 Mikrokontrolery i systemy wbudowane](../09-mikrokontrolery-embedded/) — przerwania, timery, DMA, interfejsy.
- [19 Programowanie](../19-programowanie/) — C (wskaźniki, pamięć, operacje bitowe), praca w powłoce, git.
- [10.07 Regulacja cyfrowa](../10-automatyka/07-regulacja-cyfrowa.md) — znaczenie okresu próbkowania.

## Tematy

| # | Temat | Czas (od zera / odświeżenie) |
|---|---|---|
| 01 | [Systemy czasu rzeczywistego i szeregowanie zadań](01-systemy-czasu-rzeczywistego.md) | 6 h / 2 h |
| 02 | [FreeRTOS: zadania, planista i czas](02-freertos-zadania-i-planista.md) | 7 h / 2 h |
| 03 | [Synchronizacja i komunikacja między zadaniami](03-synchronizacja-i-komunikacja.md) | 6 h / 2 h |
| 04 | [Przerwania, bufory i sterowniki w RTOS](04-przerwania-i-bufory.md) | 6 h / 2 h |
| 05 | [Linux wbudowany: architektura, uruchamianie i drzewo urządzeń](05-linux-wbudowany-architektura.md) | 8 h / 3 h |
| 06 | [Sterowniki i interfejsy sprzętu w Linuksie](06-sterowniki-i-interfejsy-linuksa.md) | 7 h / 2 h |
| 07 | [Czas rzeczywisty w Linuksie: PREEMPT_RT i pomiar opóźnień](07-czas-rzeczywisty-w-linuksie.md) | 5 h / 2 h |
| 08 | [Aktualizacje, niezawodność i utrzymanie urządzeń w terenie](08-aktualizacje-i-niezawodnosc.md) | 5 h / 2 h |

## Test wejściowy (diagnoza)

Około 40 minut.

1. Co się dzieje w mikrokontrolerze, gdy przychodzi przerwanie w trakcie wykonywania pętli głównej?
2. Dlaczego zmienną modyfikowaną w przerwaniu i czytaną w pętli oznacza się `volatile`?
3. Zadanie trwa 3 ms i ma być wykonywane co 10 ms. Jakie wykorzystanie procesora daje?
4. Czym różni się proces od wątku?
5. Co robi bootloader?
6. Jak sprawdzić w Linuksie komunikaty jądra po podłączeniu urządzenia?

<details>
<summary>Odpowiedzi</summary>

1. Procesor kończy bieżącą instrukcję, zapisuje kontekst (na Cortex-M część rejestrów automatycznie na stos), skacze do procedury obsługi, a po jej zakończeniu wraca do przerwanego miejsca
2. Kompilator może trzymać wartość zmiennej w rejestrze i nie odczytywać jej ponownie z pamięci; `volatile` wymusza każdorazowy odczyt (nie zapewnia jednak atomowości)
3. 30%
4. Proces ma własną przestrzeń adresową i zasoby; wątki jednego procesu współdzielą pamięć i zasoby, mają osobne stosy i stan procesora
5. Inicjalizuje sprzęt potrzebny do startu, ładuje i uruchamia właściwe oprogramowanie (jądro, aplikację), często obsługuje też aktualizacje i tryb serwisowy
6. `dmesg` (lub `journalctl -k`)

**Ocena:** 1–3 — tematy 01–04; 4–6 — tematy 05–07.
</details>

## Projekt modułowy: rejestrator z regulacją na RTOS i bramką linuksową

- [ ] **RTOS (tematy 01–04):** na mikrokontrolerze z FreeRTOS: zadanie regulacji 1 kHz (`vTaskDelayUntil`), akwizycja przez DMA z podwójnym buforem, komunikacja UART w osobnym zadaniu, muteks na wspólnej magistrali I²C; analiza RTA zmierzonych czasów wykonania; pomiar jittera analizatorem logicznym.
- [ ] **Linux (tematy 05–06):** obraz Buildroot dla Raspberry Pi lub płytki z Cortex-A; nakładka drzewa urządzeń z czujnikiem obsługiwanym przez IIO; aplikacja odbierająca dane z mikrokontrolera i z czujnika.
- [ ] **Czas rzeczywisty (temat 07):** pomiar `cyclictest` z obciążeniem na jądrze standardowym i z PREEMPT_RT; histogramy i wnioski.
- [ ] **Utrzymanie (temat 08):** watchdog z monitorowaniem zadań na mikrokontrolerze; aktualizacja A/B (np. MCUboot lub własny bootloader) z testem przerwania zasilania.

## Sprawdzian końcowy modułu

- [ ] Liczę wykorzystanie procesora, stosuję test Liu–Laylanda i analizę czasu odpowiedzi, porównuję RMS z EDF.
- [ ] Tworzę zadania FreeRTOS z właściwymi priorytetami, stosami i okresami (`vTaskDelayUntil`).
- [ ] Dobieram kolejki, semafory i muteksy; rozumiem odwrócenie priorytetów i zapobiegam zakleszczeniom.
- [ ] Projektuję obsługę przerwań z odroczonym przetwarzaniem i wymiaruję bufory na najgorszy przypadek.
- [ ] Opisuję łańcuch startu Linuksa, buduję obraz (Buildroot/Yocto), piszę i sprawdzam drzewo urządzeń.
- [ ] Korzystam z podsystemów jądra (IIO, GPIO, I²C, SPI, hwmon), dekoduję bufory IIO, wiem, kiedy pisać sterownik jądra.
- [ ] Konfiguruję i mierzę Linuksa czasu rzeczywistego (PREEMPT_RT, SCHED_FIFO, mlockall, cyclictest).
- [ ] Projektuję bezpieczne aktualizacje A/B, watchdog i zapis do flash odporny na zanik zasilania.

## Główne źródła modułu

| Źródło | Najlepsze do |
|---|---|
| [FreeRTOS Kernel Book (GitHub)](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book) | Oficjalny, darmowy podręcznik FreeRTOS: zadania, kolejki, semafory, przerwania, pamięć |
| [Bootlin — Embedded Linux system development (darmowe slajdy i laboratoria)](https://bootlin.com/training/embedded-linux/) | Linux wbudowany od podstaw: toolchain, bootloader, jądro, drzewo urządzeń, systemy budowania |
| [Linux kernel documentation](https://docs.kernel.org/) | Podsystemy jądra (IIO, GPIO, I²C, SPI), szeregowanie, PREEMPT_RT |
| [Devicetree Specification](https://www.devicetree.org/specifications) | Format drzewa urządzeń |
| [The Buildroot user manual](https://buildroot.org/downloads/manual/manual.html) | Budowa obrazów systemu |
| [Linux Foundation — Real-Time Linux: cyclictest](https://wiki.linuxfoundation.org/realtime/documentation/howto/tools/cyclictest/start) | Pomiar opóźnień Linuksa czasu rzeczywistego |
| G. Buttazzo — *Hard Real-Time Computing Systems* (płatna) | Teoria szeregowania czasu rzeczywistego |
| C. Simmonds — *Mastering Embedded Linux Programming* (płatna) | Praktyka Linuksa wbudowanego |
