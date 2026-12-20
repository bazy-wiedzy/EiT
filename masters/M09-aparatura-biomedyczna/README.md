# M09 — Aparatura biomedyczna

> ścieżka magisterska (II stopień)

## Cel modułu

Projektować i analizować elektroniczną aparaturę medyczną od elektrody po algorytm i wymagania prawne: rozumieć pochodzenie biopotencjałów i właściwości elektrod, projektować wzmacniacz biopotencjałów odporny na zakłócenia sieciowe (CMRR, niedopasowanie impedancji, napęd prawej nogi), przetwarzać EKG (wykrywanie QRS, zmienność rytmu serca, ocena jakości sygnału), analizować EEG i EMG (widmo, potencjały wywołane, obwiednia), mierzyć nasycenie krwi tlenem i tętno metodą optyczną, ciśnienie krwi metodą oscylometryczną i przepływ metodą dopplerowską, rozumieć fizykę i kształtowanie wiązki w ultrasonografii — oraz spełniać wymagania bezpieczeństwa elektrycznego (IEC 60601-1, części B/BF/CF, prądy upływu) i regulacji wyrobów medycznych (MDR, ISO 14971, IEC 62304). Wszystkie algorytmy są implementowane w numpy/scipy na sygnałach syntetycznych, z odnośnikami do otwartych baz danych klinicznych.

## Wymagania wstępne

- [04 Układy analogowe](../../modules/04-uklady-analogowe/) — wzmacniacze operacyjne i instrumentalne, filtry.
- [07 CPS / DSP](../../modules/07-cps-dsp/) — filtry cyfrowe, FFT, metoda Welcha.
- [08 Miernictwo](../../modules/08-miernictwo/) i [25 Przetworniki A/C i C/A](../../modules/25-przetworniki-ac-ca-pll/).
- [M01 Detekcja, estymacja i filtracja](../M01-estymacja-detekcja-filtracja/) — teoria detekcji, filtry adaptacyjne.
- Pomocniczo: [22 Optoelektronika](../../modules/22-optoelektronika-fotonika/) (temat 05), [M02.04 Szyki](../M02-mimo-i-kodowanie/04-szyki-i-ksztaltowanie-wiazki.md) (temat 07).

## Tematy

| # | Temat | Czas |
|---|---|---|
| 01 | [Biopotencjały i elektrody](01-biopotencjaly-i-elektrody.md) | 7 h |
| 02 | [Wzmacniacz biopotencjałów i zakłócenia sieciowe](02-wzmacniacz-biopotencjalow.md) | 10 h |
| 03 | [Przetwarzanie EKG: wykrywanie QRS i zmienność rytmu serca](03-przetwarzanie-ekg.md) | 10 h |
| 04 | [EEG i EMG: analiza widmowa, potencjały wywołane, obwiednia](04-eeg-i-emg.md) | 8 h |
| 05 | [Pulsoksymetria i fotopletyzmografia](05-pulsoksymetria-i-fotopletyzmografia.md) | 8 h |
| 06 | [Pomiar ciśnienia krwi i przepływu](06-pomiar-cisnienia-krwi.md) | 7 h |
| 07 | [Ultrasonografia: fizyka, przetworniki i kształtowanie wiązki](07-ultrasonografia.md) | 9 h |
| 08 | [Bezpieczeństwo elektryczne, normy i regulacje wyrobów medycznych](08-bezpieczenstwo-elektryczne-i-normy.md) | 8 h |

## Test wejściowy (diagnoza)

Około 50 minut.

1. Ile wynosi wzmocnienie różnicowe wzmacniacza instrumentalnego na trzech wzmacniaczach operacyjnych z rezystorem $R_G$ i co to jest CMRR?
2. Zaprojektuj filtr RC górnoprzepustowy o częstotliwości granicznej 0,5 Hz z kondensatorem 1 µF.
3. Jaka jest minimalna częstotliwość próbkowania sygnału o paśmie do 150 Hz i dlaczego w praktyce wybiera się więcej?
4. Na czym polega metoda Welcha estymacji widma?
5. Jak zmienia się SNR przy uśrednianiu $N$ niezależnych realizacji sygnału z szumem?
6. Czym jest prawo Beera–Lamberta?

<details>
<summary>Odpowiedzi</summary>

1. $G = 1 + 2R/R_G$ (stopień wejściowy, przy różnicowym stopniu wyjściowym o wzmocnieniu 1); CMRR — stosunek wzmocnienia różnicowego do wzmocnienia sygnału wspólnego (w dB)
2. $R = 1/(2\pi f C) = 1/(2\pi\cdot 0\text{,}5\cdot 10^{-6}) \approx 318$ kΩ
3. 300 Hz (twierdzenie o próbkowaniu); w praktyce 2,5–5 razy więcej, bo filtr antyaliasingowy nie jest idealny
4. Sygnał dzieli się na nakładające się segmenty, każdy mnoży przez okno, liczy periodogram i uśrednia — mniejsza wariancja estymaty kosztem rozdzielczości
5. Wzrasta $N$-krotnie (o $10\lg N$ dB) przy nieskorelowanym szumie i powtarzalnym sygnale
6. Natężenie światła maleje wykładniczo z drogą w absorbującym ośrodku: $I = I_0e^{-\varepsilon cd}$

**Ocena:** 1–2 — tematy 01–02; 3–5 — tematy 03–04; 6 — temat 05.
</details>

## Projekt modułowy: jednokanałowy monitor EKG i PPG

- [ ] **Tor analogowy (tematy 01–02):** układ scalony AFE do EKG (np. z RLD i wykrywaniem odłączenia elektrod) lub wzmacniacz instrumentalny + filtry, zasilanie bateryjne; pomiar szumu wejściowego i tłumienia 50 Hz z niedopasowanymi rezystorami w szereg z elektrodami.
- [ ] **Bezpieczeństwo (temat 08):** wyłącznie zasilanie bateryjne i transmisja bezprzewodowa (bez połączenia z komputerem zasilanym z sieci podczas pomiaru na sobie); rezystory ograniczające na wejściach; analiza ryzyka w tabeli.
- [ ] **Przetwarzanie (temat 03):** detektor QRS w czasie rzeczywistym na mikrokontrolerze, tętno, HRV; ocena detektora na zapisach z PhysioNet.
- [ ] **PPG (temat 05):** moduł optyczny (czerwień + IR), tętno, szacunkowy stosunek $R$; porównanie z komercyjnym pulsoksymetrem (bez interpretacji medycznej).
- [ ] **Raport:** schemat, pomiary szumu i CMRR, wyniki detektora (czułość, PPV), ograniczenia urządzenia.

> Urządzenie z projektu jest narzędziem edukacyjnym, a nie wyrobem medycznym — nie służy do diagnozy.

## Sprawdzian końcowy modułu

- [ ] Opisuję pochodzenie i parametry biopotencjałów, modeluję elektrodę, dobieram impedancję wejściową i zakres dynamiki.
- [ ] Liczę zakłócenia sieciowe (CMRR, niedopasowanie impedancji, RLD) i dobieram filtrację bez zniekształcania sygnału.
- [ ] Implementuję detektor QRS, oceniam go (czułość, PPV), liczę HRV z oceną jakości sygnału.
- [ ] Analizuję EEG w pasmach, uśredniam potencjały wywołane, wyznaczam obwiednię i widmo EMG.
- [ ] Wyjaśniam zasadę pulsoksymetrii, liczę stosunek $R$ i znam źródła błędów.
- [ ] Opisuję metody pomiaru ciśnienia (oscylometria) i przepływu (Doppler), znam kryteria walidacji.
- [ ] Liczę odbicia, tłumienie i rozdzielczość w USG, implementuję delay-and-sum z apodyzacją.
- [ ] Znam klasy części aplikacyjnych i limity prądów upływu, projektuję izolację; znam MDR, ISO 14971, IEC 62304.

## Główne źródła modułu

| Źródło | Najlepsze do |
|---|---|
| [MIT HST.582J Biomedical Signal and Image Processing (2007)](https://ocw.mit.edu/courses/hst-582j-biomedical-signal-and-image-processing-spring-2007/) | Przetwarzanie sygnałów i obrazów biomedycznych z laboratoriami |
| [PhysioNet](https://physionet.org/) i [MIT-BIH Arrhythmia Database](https://physionet.org/content/mitdb/1.0.0/) | Otwarte zapisy sygnałów fizjologicznych z adnotacjami |
| [TI SBAA188 — Right-Leg Drive](https://www.ti.com/lit/pdf/sbaa188) i [SBAA160 — sygnał EKG](https://www.ti.com/lit/pdf/sbaa160) | Tor pomiarowy EKG i tłumienie zakłóceń |
| [TI SLAA655 — SpO2 z AFE4403](https://www.ti.com/lit/pdf/slaa655) i [ADI — How to Design a Better Pulse Oximeter](https://www.analog.com/en/resources/technical-articles/2021/06/02/18/46/how-to-design-a-better-pulse-oximeter.html) | Pulsoksymetria w praktyce |
| [Fluke Biomedical — testowanie bezpieczeństwa elektrycznego](https://www-live.flukebiomedical.com/sites/default/files/6002127_0000_eng_a_w.pdf) | IEC 60601-1, prądy upływu |
| [Rozporządzenie (UE) 2017/745 (MDR)](https://eur-lex.europa.eu/eli/reg/2017/745/oj) | Wymagania prawne dla wyrobów medycznych w UE |
| J. G. Webster (red.) — *Medical Instrumentation: Application and Design* (płatna) | Klasyczny podręcznik aparatury medycznej |
| T. L. Szabo — *Diagnostic Ultrasound Imaging: Inside Out* (płatna) | Ultrasonografia |
