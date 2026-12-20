# M07 — Radiolokacja i radionawigacja

> ścieżka magisterska (II stopień)

## Cel modułu

Projektować i analizować systemy radarowe i radionawigacyjne od budżetu energetycznego po przetwarzanie sygnałów: liczyć zasięg z równania radarowego i wymagany SNR dla zadanych prawdopodobieństw wykrycia i fałszywego alarmu, stosować kompresję impulsu i rozumieć funkcję nieoznaczoności, oddzielać cele od clutteru filtrami MTI i przetwarzaniem impulsowo-dopplerowskim, budować łańcuch radaru FMCW (mapa odległość–Doppler), stosować detektory CFAR i śledzenie filtrem Kalmana, wyznaczać kąt przybycia w szykach i radarach MIMO (Bartlett, MUSIC) — oraz rozumieć sygnały GNSS, akwizycję kodów rozpraszających, wyznaczanie pozycji z pseudoodległości, geometrię DOP, metody różnicowe i inne systemy radionawigacji. Wszystkie algorytmy są implementowane od zera w numpy/scipy.

## Wymagania wstępne

- [07 CPS / DSP](../../modules/07-cps-dsp/) — FFT, okna, splot szybki.
- [11 Pole EM, linie, anteny](../../modules/11-pole-em-linie-anteny/) i [12 Technika w.cz.](../../modules/12-technika-wcz-rf/) — anteny, budżet łącza, szum.
- [M01 Detekcja, estymacja i filtracja](../M01-estymacja-detekcja-filtracja/) — teoria detekcji, najmniejsze kwadraty, filtr Kalmana.
- Pomocniczo: [M02.04 Szyki i kształtowanie wiązki](../M02-mimo-i-kodowanie/04-szyki-i-ksztaltowanie-wiazki.md), [M05 SDR](../M05-sdr-w-praktyce/).

## Tematy

| # | Temat | Czas |
|---|---|---|
| 01 | [Równanie radarowe i wykrywanie celów w szumie](01-rownanie-radarowe.md) | 8 h |
| 02 | [Kompresja impulsu i funkcja nieoznaczoności](02-kompresja-impulsu.md) | 9 h |
| 03 | [Efekt Dopplera, MTI i przetwarzanie impulsowo-dopplerowskie](03-doppler-i-przetwarzanie-impulsowo-dopplerowskie.md) | 9 h |
| 04 | [Radar FMCW: odległość, prędkość i mapa odległość–Doppler](04-radar-fmcw.md) | 10 h |
| 05 | [Detekcja CFAR i śledzenie celów](05-detekcja-cfar-i-sledzenie.md) | 9 h |
| 06 | [Kąt przybycia, radar MIMO i szyki wirtualne](06-kat-przybycia-i-radar-mimo.md) | 9 h |
| 07 | [Sygnały GNSS, kody rozpraszające i akwizycja](07-sygnaly-gnss-i-akwizycja.md) | 10 h |
| 08 | [Pozycjonowanie GNSS i radionawigacja](08-pozycjonowanie-gnss-i-radionawigacja.md) | 10 h |

## Test wejściowy (diagnoza)

Około 60 minut.

1. Ile wynosi moc szumu termicznego w paśmie 1 MHz przy współczynniku szumu 3 dB (w dBm)?
2. Jaki zysk ma antena o powierzchni skutecznej 1 m² przy 10 GHz?
3. Co to jest filtr dopasowany i jaki SNR daje na wyjściu?
4. Sygnał zespolony próbkowany z częstotliwością 1 kHz ma składową 1,2 kHz. Gdzie pojawi się w widmie?
5. Podaj równania predykcji i aktualizacji filtru Kalmana.
6. Jak rozwiązać nadokreślony układ równań liniowych $Hx = y$ metodą najmniejszych kwadratów?

<details>
<summary>Odpowiedzi</summary>

1. $-174 + 60 + 3 = -111$ dBm
2. $G = 4\pi A_e/\lambda^2 = 4\pi/0\text{,}03^2 \approx 1\text{,}4\cdot 10^4$, czyli ok. 41,4 dBi
3. Filtr o odpowiedzi $h(t) = s^*(-t)$, maksymalizujący SNR przy szumie białym; $\mathrm{SNR} = 2E/N_0$
4. Przy 0,2 kHz (aliasing: $1\text{,}2 - 1 = 0\text{,}2$ kHz)
5. Predykcja: $\hat x^- = F\hat x$, $P^- = FPF^T + Q$; aktualizacja: $K = P^-H^T(HP^-H^T + R)^{-1}$, $\hat x = \hat x^- + K(z - H\hat x^-)$, $P = (I - KH)P^-$
6. $\hat x = (H^TH)^{-1}H^Ty$ (numerycznie: QR lub `numpy.linalg.lstsq`)

**Ocena:** 1–2 — temat 01; 3 — 02; 4 — 03–04; 5 — 05 i 08; 6 — 08.
</details>

## Projekt modułowy: radar FMCW lub odbiornik GNSS

Wariant A — radar:

- [ ] **Sprzęt:** moduł radaru mmWave z interfejsem do surowych danych ADC (np. płytka ewaluacyjna 60/77 GHz) albo własny radar FMCW 2,4/5,8 GHz z modułów (VCO, mikser, wzmacniacz, karta dźwiękowa jako przetwornik A/C — wg kursu MIT RES.LL-003).
- [ ] **Przetwarzanie (tematy 02–04):** mapa odległość–Doppler z danych surowych, kalibracja odległości na reflektorze narożnym.
- [ ] **Detekcja i śledzenie (temat 05):** CFAR 2D, śledzenie chodzącej osoby lub samochodu filtrem Kalmana.
- [ ] **Kąt (temat 06):** przy kilku antenach — kalibracja faz i mapa odległość–kąt.

Wariant B — GNSS:

- [ ] **Nagranie (temat 07):** RTL-SDR z aktywną anteną GPS, zapis kilku sekund próbek I/Q.
- [ ] **Akwizycja i śledzenie (temat 07):** wykrycie widocznych satelitów, pętle DLL/PLL, dekodowanie bitów.
- [ ] **Pozycja (temat 08):** pseudoodległości i rozwiązanie pozycji (efemerydy z komunikatu lub z pliku RINEX), porównanie z odbiornikiem komercyjnym; DOP i błąd.

## Sprawdzian końcowy modułu

- [ ] Liczę SNR z równania radarowego, wymagany SNR dla $P_d$, $P_{fa}$ i zysk całkowania.
- [ ] Projektuję chirp i filtr dopasowany, dobieram okno, interpretuję funkcję nieoznaczoności.
- [ ] Dobieram PRF, rozumiem niejednoznaczności i prędkości ślepe, stosuję MTI i FFT dopplerowskie.
- [ ] Dobieram parametry radaru FMCW do wymagań zasięgu, rozdzielczości i prędkości.
- [ ] Stosuję CA/OS-CFAR, liczę stratę CFAR, buduję tracker z bramkowaniem i inicjacją.
- [ ] Wyznaczam kąt przybycia (Bartlett, MUSIC), projektuję szyk wirtualny MIMO.
- [ ] Generuję kody C/A, liczę zysk korelacji, implementuję akwizycję FFT.
- [ ] Rozwiązuję pozycję z pseudoodległości, liczę DOP, znam budżet błędów i metody DGNSS/RTK.

## Główne źródła modułu

| Źródło | Najlepsze do |
|---|---|
| [MIT RES.LL-001 Introduction to Radar Systems (MIT Lincoln Laboratory)](https://ocw.mit.edu/courses/res-ll-001-introduction-to-radar-systems-spring-2007/) | Kompletny wykład o radarach: równanie radarowe, detekcja, kompresja, Doppler, śledzenie |
| [MIT RES.LL-003 Build a Small Radar System](https://ocw.mit.edu/courses/res-ll-003-build-a-small-radar-system-capable-of-sensing-range-doppler-and-synthetic-aperture-radar-imaging-january-iap-2011/) | Budowa własnego radaru FMCW z pomiarem odległości, Dopplera i SAR |
| [TI — The fundamentals of millimeter wave radar sensors (PDF)](https://www.ti.com/lit/pdf/spyy005) | Radar FMCW: odległość, prędkość, kąt |
| [ESA — GNSS Data Processing, Vol. I i II (PDF)](https://gssc.esa.int/navipedia/GNSS_Book/ESA_GNSS-Book_TM-23_Vol_I.pdf) | Podręcznik GNSS z ćwiczeniami (darmowy) |
| [ESA Navipedia](https://gssc.esa.int/navipedia/index.php/Main_Page) | Encyklopedia GNSS |
| [GPS.gov — Interface Control Documents](https://www.gps.gov/technical/icwg/) | Specyfikacje sygnałów GPS |
| [GNSS-SDR](https://gnss-sdr.org) | Otwarty programowy odbiornik GNSS |
| M. A. Richards — *Fundamentals of Radar Signal Processing* (płatna) | Przetwarzanie sygnałów radarowych |
| M. I. Skolnik — *Introduction to Radar Systems* (płatna) | Klasyczny podręcznik radiolokacji |
| P. D. Groves — *Principles of GNSS, Inertial, and Multisensor Integrated Navigation Systems* (płatna) | Nawigacja satelitarna i inercjalna |
