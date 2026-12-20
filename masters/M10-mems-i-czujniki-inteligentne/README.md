# M10 — MEMS i czujniki inteligentne

> ścieżka magisterska (II stopień)

## Cel modułu

Rozumieć, projektować i stosować mikrosystemy elektromechaniczne i zbudowane na nich czujniki inteligentne: skalowanie i mechanika mikrostruktur, przetwarzanie pojemnościowe, elektrostatyczne i piezorezystancyjne, akcelerometry (model, odczyt, szum browna), żyroskopy wibracyjne (Coriolis, dopasowanie modów, kwadratura), czujniki ciśnienia i mikrofony MEMS, układy odczytu i kalibracja czujników 3-osiowych, charakteryzacja szumu wariancją Allana, fuzja danych IMU (filtry komplementarny, Madgwicka, Kalmana; kalibracja magnetometru) oraz czujniki z wbudowanym przetwarzaniem i uczenie maszynowe na krawędzi (TinyML) z budżetem energii. Wszystkie modele i algorytmy są implementowane w numpy/scipy.

## Wymagania wstępne

- [02 Fizyka i materiały](../../modules/02-fizyka-i-materialy/) i [23 Technologia mikroelektroniczna](../../modules/23-technologia-mikroelektroniczna/).
- [04 Układy analogowe](../../modules/04-uklady-analogowe/) i [21 Procesy losowe i szum](../../modules/21-procesy-losowe-szum/).
- [09 Mikrokontrolery i systemy wbudowane](../../modules/09-mikrokontrolery-embedded/).
- [M01 Detekcja, estymacja i filtracja](../M01-estymacja-detekcja-filtracja/) — najmniejsze kwadraty, filtr Kalmana.
- Pomocniczo: [M06 Uczenie maszynowe](../M06-sterowanie-zaawansowane-i-uczenie-maszynowe/) (temat 08), [24 Elektroakustyka](../../modules/24-elektroakustyka/) (temat 04).

## Tematy

| # | Temat | Czas |
|---|---|---|
| 01 | [Podstawy MEMS: skalowanie, struktury i przetwarzanie elektromechaniczne](01-podstawy-mems.md) | 8 h |
| 02 | [Akcelerometr pojemnościowy](02-akcelerometr-pojemnosciowy.md) | 8 h |
| 03 | [Żyroskop MEMS (wibracyjny)](03-zyroskop-mems.md) | 9 h |
| 04 | [Czujniki ciśnienia i mikrofony MEMS](04-czujniki-cisnienia-i-mikrofony.md) | 7 h |
| 05 | [Odczyt i kalibracja czujników](05-odczyt-i-kalibracja-czujnikow.md) | 8 h |
| 06 | [Wariancja Allana i charakteryzacja szumu czujników inercjalnych](06-wariancja-allana.md) | 6 h |
| 07 | [Fuzja danych z czujników inercjalnych (IMU/AHRS)](07-fuzja-danych-imu.md) | 10 h |
| 08 | [Czujniki inteligentne i uczenie maszynowe na krawędzi (TinyML)](08-czujniki-inteligentne-i-tinyml.md) | 8 h |

## Test wejściowy (diagnoza)

Około 50 minut.

1. Podaj równanie ruchu układu masa–sprężyna–tłumik i wzór na częstotliwość rezonansową.
2. Jak zależy pojemność kondensatora płaskiego od odległości okładek?
3. Co to jest gęstość widmowa szumu i jak przeliczyć ją na wartość RMS w paśmie $B$?
4. Rozwiąż metodą najmniejszych kwadratów nadokreślony układ $Ax = b$.
5. Podaj równania predykcji i aktualizacji filtru Kalmana.
6. Czym różni się magistrala I²C od SPI?

<details>
<summary>Odpowiedzi</summary>

1. $m\ddot x + b\dot x + kx = F$; $\omega_0 = \sqrt{k/m}$, $f_0 = \omega_0/(2\pi)$
2. $C = \varepsilon_0\varepsilon_rA/d$ — odwrotnie proporcjonalnie do odległości
3. Moc szumu na jednostkę pasma (np. V/√Hz jako pierwiastek); dla szumu białego RMS $= e_n\sqrt{B}$
4. $\hat x = (A^TA)^{-1}A^Tb$ (numerycznie QR, `numpy.linalg.lstsq`)
5. Predykcja: $\hat x^- = F\hat x$, $P^- = FPF^T + Q$; aktualizacja: $K = P^-H^T(HP^-H^T + R)^{-1}$, $\hat x = \hat x^- + K(z - H\hat x^-)$, $P = (I - KH)P^-$
6. I²C — dwa przewody (SDA, SCL), adresowanie, wolniejsza, otwarty dren; SPI — cztery przewody (MOSI, MISO, SCK, CS), szybsza, pełny dupleks, wybór układu osobną linią

**Ocena:** 1–2 — tematy 01–02; 3 — tematy 02, 06; 4–5 — tematy 05, 07; 6 — temat 08.
</details>

## Projekt modułowy: moduł orientacji z IMU

- [ ] **Sprzęt (tematy 02–04, 08):** płytka z IMU (akcelerometr + żyroskop, najlepiej z magnetometrem i barometrem) podłączona do mikrokontrolera przez SPI/I²C z przerwaniami i FIFO.
- [ ] **Charakteryzacja (tematy 05–06):** kalibracja akcelerometru (dopasowanie elipsoidy), biasu żyroskopu i magnetometru (hard/soft iron); 1–2 godziny danych w spoczynku i wykres odchylenia Allana; porównanie z kartą katalogową.
- [ ] **Fuzja (temat 07):** filtr komplementarny i Madgwicka (lub EKF) na mikrokontrolerze, wizualizacja orientacji na komputerze; test dokładności na stole obrotowym lub z kątomierzem.
- [ ] **Inteligencja (temat 08):** rozpoznawanie 3–4 gestów lub aktywności z cech okien, model int8 na mikrokontrolerze; pomiar poboru prądu w trybie z FIFO i bez.
- [ ] **Raport:** parametry szumu, błędy kalibracji, dokładność orientacji, dokładność klasyfikacji (podział według osób), czas pracy na baterii.

## Sprawdzian końcowy modułu

- [ ] Liczę częstotliwości rezonansowe i sztywności mikrostruktur, pojemności i siły elektrostatyczne, napięcie pull-in.
- [ ] Modeluję akcelerometr, liczę czułość, zmiany pojemności i szum browna; dobieram pasmo i dobroć.
- [ ] Wyjaśniam działanie żyroskopu wibracyjnego, wpływ dopasowania modów i kwadratury.
- [ ] Liczę naprężenia membrany i wyjście mostka piezorezystancyjnego, kalibruję z kompensacją temperatury; interpretuję parametry mikrofonu MEMS.
- [ ] Kalibruję akcelerometr i magnetometr 3-osiowy, rozumiem układy odczytu pojemnościowego.
- [ ] Liczę i interpretuję wariancję Allana, odczytuję ARW i niestabilność biasu.
- [ ] Implementuję filtry komplementarny i Kalmana do orientacji, znam Madgwicka i Mahony'ego.
- [ ] Projektuję czujnik inteligentny z FIFO i przetwarzaniem lokalnym, kwantyzuję model, liczę budżet energii.

## Główne źródła modułu

| Źródło | Najlepsze do |
|---|---|
| [MIT 6.777J Design and Fabrication of Microelectromechanical Devices (2007)](https://ocw.mit.edu/courses/6-777j-design-and-fabrication-of-microelectromechanical-devices-spring-2007/) | Technologia, mechanika, przetwarzanie, szum i sprzężenie zwrotne w MEMS |
| [MathWorks — Inertial Sensor Noise Analysis Using Allan Variance](https://www.mathworks.com/help/nav/ug/inertial-sensor-noise-analysis-using-allan-variance.html) | Wariancja Allana w praktyce |
| [S. Madgwick — Open source IMU and AHRS algorithms](https://x-io.co.uk/open-source-imu-and-ahrs-algorithms/) i [biblioteka AHRS](https://ahrs.readthedocs.io/en/latest/filters/madgwick.html) | Filtry orientacji |
| [TDK InvenSense AN-1112 — Microphone Specifications Explained](https://invensense.tdk.com/?p=6991) | Parametry mikrofonów MEMS |
| [TensorFlow Lite for Microcontrollers](https://github.com/tensorflow/tflite-micro) i [CMSIS-NN](https://github.com/ARM-software/CMSIS-NN) | Uczenie maszynowe na mikrokontrolerach |
| S. D. Senturia — *Microsystem Design* (płatna) | Klasyczny podręcznik projektowania MEMS |
| V. Kempe — *Inertial MEMS: Principles and Practice* (płatna) | Akcelerometry i żyroskopy MEMS |
