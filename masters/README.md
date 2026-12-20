# Ścieżka magisterska (II stopień)

Rozszerzenie roadmapy o tematy, które na studiach EiT pojawiają się na drugim stopniu i w specjalnościach. Moduły zakładają przerobienie odpowiednich modułów inżynierskich (wymagania wstępne są podane w każdym module) i mają wyraźnie bardziej matematyczny charakter: wyprowadzenia, granice teoretyczne, algorytmy implementowane od zera w Pythonie i porównywane z teorią.

Układ każdego tematu jest taki sam jak w modułach inżynierskich: *Po co to jest*, *Teoria w pigułce*, *Przykład rozwiązany*, *Typowe pułapki*, *Ćwiczenie komputerowe* (kod sprawdzany automatycznie), *Zadania* z odpowiedziami i *Źródła*.

## Moduły

| # | Moduł | Odpowiednik na studiach | Czas |
|---|---|---|---|
| M01 | [Detekcja, estymacja i filtracja optymalna](M01-estymacja-detekcja-filtracja/) | Statystyczne przetwarzanie sygnałów, Teoria estymacji, Filtracja adaptacyjna | ok. 80 h |
| M02 | [MIMO, kształtowanie wiązki i nowoczesne kodowanie](M02-mimo-i-kodowanie/) | Systemy wieloantenowe, Kodowanie kanałowe, Systemy 5G | ok. 70 h |
| M03 | [Projektowanie układów scalonych](M03-projektowanie-ukladow-scalonych/) | Projektowanie analogowych i cyfrowych układów scalonych, VLSI | ok. 80 h |
| M04 | [Technika mikrofalowa, szyki antenowe i numeryczne metody pola](M04-mikrofale-anteny-metody-pola/) | Technika mikrofalowa, Anteny i propagacja, Metody numeryczne elektromagnetyzmu | ok. 75 h |
| M05 | [Radio programowalne (SDR) w praktyce](M05-sdr-w-praktyce/) | Radiokomunikacja, Systemy radiowe definiowane programowo | ok. 75 h |
| M06 | [Sterowanie zaawansowane i uczenie maszynowe](M06-sterowanie-zaawansowane-i-uczenie-maszynowe/) | Sterowanie optymalne i odporne, Identyfikacja, Uczenie maszynowe | ok. 75 h |
| M07 | [Radiolokacja i radionawigacja](M07-radiolokacja-i-radionawigacja/) | Technika radarowa, Radionawigacja, Systemy nawigacji satelitarnej | ok. 75 h |
| M08 | [Sieci nowej generacji: 5G i 6G](M08-sieci-5g-i-6g/) | Systemy komórkowe 5G, Sieci programowalne, Sieci przyszłości | ok. 70 h |
| M09 | [Aparatura biomedyczna](M09-aparatura-biomedyczna/) | Aparatura medyczna, Elektronika medyczna, Przetwarzanie sygnałów biomedycznych | ok. 65 h |
| M10 | [MEMS i czujniki inteligentne](M10-mems-i-czujniki-inteligentne/) | Mikrosystemy, Czujniki i przetworniki, Systemy nawigacji inercjalnej | ok. 65 h |
| M11 | [Akceleratory AI w sprzęcie](M11-akceleratory-ai-w-sprzecie/) | Architektury systemów obliczeniowych, Sprzęt dla sztucznej inteligencji, Systemy wbudowane | ok. 61 h |
| M12 | [Fotonika krzemowa](M12-fotonika-krzemowa/) | Fotonika zintegrowana, Optoelektronika, Systemy światłowodowe | ok. 56 h |
| M13 | [Elektronika kosmiczna](M13-elektronika-kosmiczna/) | Systemy satelitarne, Elektronika kosmiczna, Niezawodność systemów | ok. 58 h |
| M14 | [Technika kwantowa](M14-technika-kwantowa/) | Informatyka kwantowa, Technika kwantowa, Kryptografia | ok. 58 h |

## Kolejność i zależności

```mermaid
graph TD
    B21[21 Procesy losowe] --> M01[M01 Detekcja i estymacja]
    B10[10 Automatyka] --> M01
    B13[13 Telekomunikacja] --> M02[M02 MIMO i kodowanie]
    M01 --> M02
    B04[04 Układy analogowe] --> M03[M03 Układy scalone]
    B23[23 Technologia mikroelektroniczna] --> M03
    B17[17 FPGA i HDL] --> M03
    B11[11 Pole EM i anteny] --> M04[M04 Mikrofale i metody pola]
    B12[12 Technika w.cz.] --> M04
    B20[20 Metody numeryczne] --> M04
    M02 -.-> M04
    B13 --> M05[M05 SDR w praktyce]
    B12 --> M05
    M01 --> M05
    B10 --> M06[M06 Sterowanie i uczenie maszynowe]
    B20 --> M06
    M01 --> M06
    B07[07 CPS / DSP] --> M07[M07 Radiolokacja i radionawigacja]
    M01 --> M07
    B11 --> M07
    M02 -.-> M07
    B14[14 Sieci] --> M08[M08 Sieci 5G i 6G]
    B13 --> M08
    M02 --> M08
    M07 -.-> M08
    B04 --> M09[M09 Aparatura biomedyczna]
    B07 --> M09
    M01 --> M09
    B23 --> M10[M10 MEMS i czujniki]
    B04 --> M10
    M01 --> M10
    B05[05 Technika cyfrowa] --> M11[M11 Akceleratory AI]
    B17 --> M11
    M03 --> M11
    M06 --> M11
    B22[22 Optoelektronika] --> M12[M12 Fotonika krzemowa]
    B11 --> M12
    B23 --> M12
    M11 -.-> M12
    B15[15 Energoelektronika] --> M13[M13 Elektronika kosmiczna]
    B13 --> M13
    B33[33 Testowanie i niezawodność] --> M13
    M10 -.-> M13
    B12 --> M14[M14 Technika kwantowa]
    B21[21 Procesy losowe i szum] --> M14
    M04 -.-> M14
    M12 -.-> M14
```

M01, M03 i M04 są niezależne i można je przerabiać równolegle; M02 korzysta z M01 (estymacja MMSE, detekcja), M05 — z M01 (wykrywanie preambuły) i modułu 13, M06 — z M01 (najmniejsze kwadraty, filtr Kalmana). M04 korzysta z [M02.04](M02-mimo-i-kodowanie/04-szyki-i-ksztaltowanie-wiazki.md) tylko w temacie o szykach (linia przerywana). M07 opiera się na M01 (detekcja, najmniejsze kwadraty, Kalman), a z M02 bierze szyki (temat o kącie przybycia); M08 korzysta z M02 (MIMO, kodowanie), a w temacie o zintegrowanej sensoryce 6G — z radaru FMCW z M07. M09 i M10 korzystają z M01 (detekcja i filtry adaptacyjne w aparaturze medycznej, najmniejsze kwadraty i filtr Kalmana w kalibracji i fuzji czujników). M11 korzysta z M03 (energia przełączania, pamięci, PPA) i M06 (sieci neuronowe od strony algorytmów); M12 bierze z M11 tylko temat o łączach w klastrach AI i obliczeniach analogowych (linia przerywana). M13 korzysta pomocniczo z M10 (czujniki orientacji, fuzja IMU), a M14 — z M04 (rezonatory i symulacje EM) i M12 (fotonika kwantowa).

## Wspólne narzędzia

- Python z `numpy`, `scipy`, `matplotlib` — wszystkie ćwiczenia komputerowe.
- M02: opcjonalnie [NVIDIA Sionna](https://github.com/NVlabs/sionna) do symulacji łączy 5G.
- M03: kontener [IIC-OSIC-TOOLS](https://github.com/iic-jku/IIC-OSIC-TOOLS) z otwartymi narzędziami i PDK (xschem, ngspice, Magic, KLayout, Netgen, LibreLane, OpenROAD).
- M04: symulator FDTD [openEMS](https://openems.de), [scikit-rf](https://scikit-rf.readthedocs.io); do pomiarów — tani analizator wektorowy (np. NanoVNA).
- M05: [GNU Radio](https://wiki.gnuradio.org/index.php?title=GRC), biblioteki `pyadi-iio` (ADALM-Pluto) i `pyrtlsdr` (RTL-SDR); sprzęt: RTL-SDR (odbiór) lub ADALM-Pluto (nadawanie w pętli kablowej).
- M07: opcjonalnie RTL-SDR z aktywną anteną GPS (nagranie sygnałów GNSS), płytka radaru mmWave z dostępem do surowych danych lub radar FMCW 2,4 GHz z modułów; otwarty odbiornik [GNSS-SDR](https://gnss-sdr.org).
- M08: otwarty rdzeń 5G [Open5GS](https://open5gs.org) i stacja [srsRAN Project](https://docs.srsran.com/projects/project) (tryb symulowany ZeroMQ lub z USRP).
- M09: zapisy sygnałów fizjologicznych z [PhysioNet](https://physionet.org/) (pakiet `wfdb`); do projektu — układ AFE do EKG i moduł optyczny PPG zasilane bateryjnie.
- M10: płytka z IMU (akcelerometr, żyroskop, magnetometr) i mikrokontrolerem; biblioteka [AHRS](https://ahrs.readthedocs.io) do porównań filtrów orientacji.
- M11: PyTorch (opcjonalnie, do kwantyzacji i eksportu modeli), [TensorFlow Lite for Microcontrollers](https://github.com/tensorflow/tflite-micro) i [CMSIS-NN](https://github.com/ARM-software/CMSIS-NN); do symulacji obliczeń analogowych — [aihwkit](https://github.com/IBM/aihwkit).
- M12: [KLayout](https://www.klayout.de) z [SiEPIC-Tools](https://github.com/SiEPIC/SiEPIC-Tools) i [SiEPIC EBeam PDK](https://github.com/siepic/SiEPIC_EBeam_PDK), biblioteka [gdsfactory](https://github.com/gdsfactory/gdsfactory).
- M13: [SPENVIS](https://spenvis.oma.be/) (środowisko radiacyjne), dokumenty [CCSDS](https://public.ccsds.org/Pubs/132x0b3.pdf), biblioteka `skyfield` do orbit.
- M14: numpy/scipy (własne symulatory); opcjonalnie Qiskit lub Cirq oraz scqubits.
- M06: [python-control](https://python-control.readthedocs.io); opcjonalnie PyTorch do rozszerzeń z sieciami neuronowymi, [CMSIS-NN](https://github.com/ARM-software/CMSIS-NN) do wnioskowania int8 na Cortex-M.
