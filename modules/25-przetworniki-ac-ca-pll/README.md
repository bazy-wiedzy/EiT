# 25 — Przetworniki A/C i C/A oraz synteza częstotliwości

## Cel modułu

Rozumieć, mierzyć i dobierać przetworniki danych oraz źródła sygnałów zegarowych: interpretować parametry statyczne i dynamiczne (SINAD, ENOB, SFDR, DNL, INL), znać architektury przetworników C/A i A/C (drabinki, flash, potokowe, SAR, sigma-delta) wraz z ich typowymi błędami, zaprojektować otoczenie przetwornika (sterowanie wejścia, filtr, odniesienie, zegar) oraz pętlę PLL i syntezator częstotliwości (DDS, fractional-N). Moduł spina układy analogowe, technikę cyfrową, DSP i technikę w.cz. — przetwornik i zegar są granicą między tymi światami.

## Wymagania wstępne

- [04 Układy analogowe](../04-uklady-analogowe/) — wzmacniacze operacyjne, komparatory, filtry aktywne.
- [05 Technika cyfrowa](../05-technika-cyfrowa/) i [06 Sygnały i systemy](../06-sygnaly-i-systemy/) — kody, próbkowanie, transformata Z.
- [07 Cyfrowe przetwarzanie sygnałów](../07-cps-dsp/) — FFT, okna, filtry, decymacja.
- [10.03 Stabilność](../10-automatyka/03-stabilnosc.md) (dla PLL) i [21 Procesy losowe i szum](../21-procesy-losowe-szum/).

## Tematy

| # | Temat | Czas (od zera / odświeżenie) |
|---|---|---|
| 01 | [Parametry przetworników: kwantyzacja, SINAD, ENOB, DNL i INL](01-parametry-przetwornikow.md) | 6 h / 2 h |
| 02 | [Przetworniki C/A](02-przetworniki-ca.md) | 5 h / 2 h |
| 03 | [Przetworniki równoległe (flash), potokowe i z przeplotem czasowym](03-przetworniki-flash-i-potokowe.md) | 6 h / 2 h |
| 04 | [Przetwornik z sukcesywną aproksymacją (SAR)](04-przetwornik-sar.md) | 6 h / 2 h |
| 05 | [Przetworniki sigma-delta](05-przetworniki-sigma-delta.md) | 7 h / 3 h |
| 06 | [Układ wokół przetwornika: sterowanie wejścia, filtr, odniesienie, zegar](06-uklad-wokol-przetwornika.md) | 6 h / 2 h |
| 07 | [Pętla synchronizacji fazowej (PLL)](07-petla-pll.md) | 8 h / 3 h |
| 08 | [Synteza częstotliwości: DDS i syntezatory ułamkowe](08-synteza-czestotliwosci.md) | 6 h / 2 h |

## Test wejściowy (diagnoza)

Około 40 minut.

1. Ile wynosi 1 LSB przetwornika 10-bitowego o zakresie 0–5 V?
2. Co się stanie z sygnałem 70 kHz próbkowanym z częstotliwością 100 kS/s bez filtru?
3. Jaki jest wzór na SNR idealnego przetwornika $N$-bitowego dla sinusa w pełnym zakresie?
4. Jak działa komparator i czym jest jego napięcie niezrównoważenia?
5. Ile wynosi transmitancja integratora w dziedzinie $z$?
6. Co to jest zapas fazy pętli sprzężenia zwrotnego?

<details>
<summary>Odpowiedzi</summary>

1. $5/1024 = 4\text{,}88$ mV
2. Pojawi się jako 30 kHz (alias: $100 - 70$)
3. $6\text{,}02N + 1\text{,}76$ dB
4. Porównuje dwa napięcia i daje na wyjściu stan logiczny zależny od znaku różnicy; napięcie niezrównoważenia to różnica wejść, przy której następuje przełączenie
5. $H(z) = \dfrac{1}{1 - z^{-1}}$ (lub $\dfrac{z^{-1}}{1 - z^{-1}}$ z opóźnieniem)
6. Odległość fazy transmitancji pętli od −180° przy częstotliwości, dla której moduł pętli jest równy 1

**Ocena:** 1–3 — temat 01; 4 — tematy 03–04; 5 — 05; 6 — 07.
</details>

## Projekt modułowy: tor akwizycji z własnym zegarem

- [ ] **Pomiar przetwornika (temat 01):** zmierz ENOB, SFDR i histogram kodów przetwornika A/C mikrokontrolera lub modułu z przetwornikiem 16-bitowym (generator + filtr pasmowy, próbki przez UART/USB, analiza w Pythonie).
- [ ] **Otoczenie (temat 06):** zaprojektuj sterownik wejścia, filtr antyaliasingowy i odniesienie; porównaj ENOB przed i po poprawkach.
- [ ] **Przetwornik C/A (tematy 02, 08):** generator DDS w mikrokontrolerze lub FPGA z przetwornikiem C/A (lub PWM + filtr); zmierz SFDR wyjścia i porównaj z obliczeniami.
- [ ] **Zegar (temat 07):** zaprojektuj filtr pętli scalonego syntezatora PLL (np. z rodziny ADF4xxx lub LMX) na zadane pasmo; zmierz lub zasymuluj czas przestrajania i szum fazowy; oblicz wpływ jittera na SNR przetwornika.
- [ ] **Raport:** budżet błędów toru (kwantyzacja, szum analogowy, jitter, zniekształcenia) porównany z pomiarem.

## Sprawdzian końcowy modułu

- [ ] Mierzę SINAD, ENOB, SFDR i THD z FFT, wykonuję test histogramowy DNL/INL.
- [ ] Porównuję architektury przetworników C/A, rozumiem rolę segmentacji i spadku sinc.
- [ ] Wyjaśniam działanie przetworników flash, potokowych (z nadmiarowością) i z przeplotem czasowym.
- [ ] Opisuję przetwornik SAR, szacuję wpływ niedopasowania kondensatorów i szumu $kT/C$.
- [ ] Liczę SQNR modulatora sigma-delta, rozumiem kształtowanie szumu i decymację.
- [ ] Projektuję sterowanie wejścia, filtr antyaliasingowy, odniesienie; liczę SNR ograniczony jitterem.
- [ ] Projektuję filtr pętli PLL na pasmo i zapas fazy, szacuję szum fazowy i czas przestrajania.
- [ ] Dobieram DDS lub syntezator ułamkowy, przewiduję prążki pasożytnicze.

## Główne źródła modułu

| Źródło | Najlepsze do |
|---|---|
| [Analog Devices — The Data Conversion Handbook (W. Kester, darmowe rozdziały PDF)](https://www.analog.com/en/resources/technical-books/data-conversion-handbook.html) | Główny podręcznik modułu: podstawy, architektury, testowanie, współpraca z przetwornikami, zegary |
| [D. Banerjee — PLL Performance, Simulation, and Design (Texas Instruments, darmowy PDF)](https://www.ti.com/lit/ml/snaa106c/snaa106c.pdf) | PLL: filtry pętli, szum fazowy, czas przestrajania, syntezatory ułamkowe |
| [Analog Devices MT-229 — wyprowadzenie SNR = 6,02N + 1,76 dB](https://www.analog.com/MT-229) | Kwantyzacja i zysk przetwarzania |
| [B. Murmann — ADC Performance Survey (GitHub)](https://github.com/bmurmann/ADC-survey) | Dane tysięcy publikowanych przetworników, wskaźniki FOM, porównanie architektur |
| B. Razavi — *Principles of Data Conversion System Design* (płatna) | Architektury przetworników od strony projektanta układów |
| R. Schreier, G. C. Temes — *Understanding Delta-Sigma Data Converters* (płatna) | Przetworniki sigma-delta |
