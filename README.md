# EiT Roadmap — Elektronika i Telekomunikacja od podstaw do dyplomu

**Wersja do czytania w przeglądarce (wzory, wyszukiwarka, menu modułów): [bazy-wiedzy.github.io/eit](https://bazy-wiedzy.github.io/eit/)**

[← Wszystkie bazy wiedzy](https://bazy-wiedzy.github.io/)

Otwarta, samodzielna ścieżka nauki obejmująca **pełny program kierunku Elektronika i Telekomunikacja** (poziom inżynierski, z rozszerzeniami magisterskimi). Repozytorium jest pomyślane jako darmowa alternatywa dla studiów lub jako materiał do odświeżenia wiedzy po latach.

- **Notatki, przykłady i zadania** są napisane po polsku (treść własna repozytorium).
- **Źródła zewnętrzne** (kursy, książki, wykłady wideo, narzędzia) są **wyłącznie anglojęzyczne i darmowe**. Książki płatne są wymienione z tytułem, bez treści.
- Linki były sprawdzane przy dodawaniu (kanały YouTube podane są jako linki do wyszukiwania). Jeśli któryś przestanie działać, zgłoś to w Issues.

---

## Jak korzystać z repozytorium

1. Przeczytaj [ROADMAP.md](ROADMAP.md) — kolejność modułów, zależności między nimi i szacowany czas.
2. Zainstaluj narzędzia z [TOOLS.md](TOOLS.md) (wszystkie darmowe).
3. Przejrzyj [RESOURCES.md](RESOURCES.md) — główne darmowe podręczniki i kursy, do których odwołują się moduły.
   Angielskie odpowiedniki terminów znajdziesz w [SLOWNICZEK.md](SLOWNICZEK.md), a zadania łączące wiele modułów — w [ZADANIA-PRZEKROJOWE.md](ZADANIA-PRZEKROJOWE.md). Najważniejsze wzory każdego modułu zebrano w [ściągach wzorów](sciagi/). Ćwiczenia praktyczne z tanim sprzętem są w [laboratorium domowym](laboratorium/).
4. Przerabiaj moduły po kolei. Każdy temat ma ten sam układ:

| Sekcja | Co zawiera |
|---|---|
| **Po co to jest** | Gdzie temat wraca w dalszych przedmiotach i w praktyce |
| **Teoria w pigułce** | Najważniejsze pojęcia, bez lania wody |
| **Wzory i założenia** | Wzory razem z warunkami, w których obowiązują |
| **Przykład rozwiązany** | Pełne rozwiązanie krok po kroku |
| **Typowe pułapki** | Błędy, które najczęściej kosztują punkty na kolokwium |
| **Symulacja** | Ćwiczenie w LTspice / Pythonie / symulatorze logiki |
| **Zadania** | Zadania z odpowiedziami ukrytymi pod `<details>` |
| **Źródła** | Konkretne rozdziały i wykłady do pogłębienia |

---

## Mapa modułów

| # | Moduł | Odpowiednik na studiach |
|---|---|---|
| 00 | [Matematyka dla elektronika](modules/00-matematyka/) | Analiza, algebra, równania różniczkowe |
| 01 | [Teoria obwodów](modules/01-teoria-obwodow/) | Podstawy elektrotechniki, Teoria obwodów I–II |
| 02 | [Fizyka i materiałoznawstwo](modules/02-fizyka-i-materialy/) | Fizyka, Materiały elektroniczne |
| 03 | [Przyrządy półprzewodnikowe](modules/03-przyrzady-polprzewodnikowe/) | Elementy elektroniczne |
| 04 | [Układy analogowe](modules/04-uklady-analogowe/) | Układy elektroniczne, Elektronika analogowa |
| 05 | [Technika cyfrowa](modules/05-technika-cyfrowa/) | Technika cyfrowa, Układy cyfrowe |
| 06 | [Sygnały i systemy](modules/06-sygnaly-i-systemy/) | Teoria sygnałów, Teoria systemów |
| 07 | [Cyfrowe przetwarzanie sygnałów](modules/07-cps-dsp/) | CPS / DSP |
| 08 | [Miernictwo](modules/08-miernictwo/) | Metrologia, Miernictwo elektroniczne |
| 09 | [Mikrokontrolery i systemy wbudowane](modules/09-mikrokontrolery-embedded/) | Technika mikroprocesorowa |
| 10 | [Podstawy automatyki](modules/10-automatyka/) | Podstawy automatyki i sterowania |
| 11 | [Pole EM, linie, anteny](modules/11-pole-em-linie-anteny/) | Pole elektromagnetyczne, Anteny i propagacja |
| 12 | [Technika w.cz. (RF)](modules/12-technika-wcz-rf/) | Technika mikrofalowa, Układy w.cz. |
| 13 | [Telekomunikacja](modules/13-telekomunikacja/) | Podstawy telekomunikacji, Teoria informacji |
| 14 | [Sieci telekomunikacyjne](modules/14-sieci-telekomunikacyjne/) | Sieci i systemy telekomunikacyjne |
| 15 | [Energoelektronika i zasilanie](modules/15-energoelektronika-zasilanie/) | Układy zasilające, Energoelektronika |
| 16 | [PCB, EMC i konstrukcja](modules/16-pcb-emc-konstrukcja/) | Konstrukcja urządzeń, Kompatybilność EM |
| 17 | [FPGA i HDL](modules/17-fpga-hdl/) | Układy programowalne |
| 18 | [Projekt końcowy](modules/18-projekt-dyplomowy/) | Projekt inżynierski |
| 19 | [Programowanie dla elektronika](modules/19-programowanie/) | Podstawy programowania, Języki programowania (C, Python) |
| 20 | [Metody numeryczne](modules/20-metody-numeryczne/) | Metody numeryczne, Komputerowe wspomaganie projektowania |
| 21 | [Procesy losowe i szum](modules/21-procesy-losowe-szum/) | Sygnały losowe, Szumy w układach elektronicznych |
| 22 | [Optoelektronika i fotonika](modules/22-optoelektronika-fotonika/) | Optoelektronika, Technika światłowodowa |
| 23 | [Technologia mikroelektroniczna](modules/23-technologia-mikroelektroniczna/) | Technologia elektronowa, Technologia układów scalonych |
| 24 | [Elektroakustyka](modules/24-elektroakustyka/) | Elektroakustyka, Technika audio |
| 25 | [Przetworniki A/C i C/A oraz synteza częstotliwości](modules/25-przetworniki-ac-ca-pll/) | Układy mieszane, Przetworniki danych, Syntezatory częstotliwości |
| 26 | [Systemy operacyjne czasu rzeczywistego i Linux wbudowany](modules/26-rtos-i-embedded-linux/) | Systemy wbudowane, Systemy operacyjne czasu rzeczywistego |
| 27 | [Przetwarzanie obrazu, wideo i kompresja](modules/27-obraz-wideo-kompresja/) | Cyfrowe przetwarzanie obrazów, Systemy multimedialne, Telewizja cyfrowa |
| 28 | [Bezpieczeństwo i kryptografia](modules/28-bezpieczenstwo-i-kryptografia/) | Kryptografia, Bezpieczeństwo systemów teleinformatycznych |
| 29 | [Napędy elektryczne i sterowanie silnikami](modules/29-napedy-elektryczne/) | Napęd elektryczny, Maszyny elektryczne, Sterowanie napędów |
| 30 | [Sieci przemysłowe i Internet rzeczy](modules/30-sieci-przemyslowe-i-iot/) | Sieci przemysłowe, Systemy rozproszone w automatyce, Internet rzeczy |
| 31 | [Elektronika samochodowa](modules/31-elektronika-samochodowa/) | Elektronika samochodowa, Systemy wbudowane w pojazdach, Bezpieczeństwo funkcjonalne |
| 32 | [Fotowoltaika i magazyny energii](modules/32-fotowoltaika-i-magazyny-energii/) | Odnawialne źródła energii, Systemy fotowoltaiczne, Magazynowanie energii |
| 33 | [Testowanie i niezawodność](modules/33-testowanie-i-niezawodnosc/) | Niezawodność urządzeń elektronicznych, Diagnostyka i testowanie, Jakość |

Moduły 19–33 obejmują przedmioty spoza głównego toku studiów; numeracja nie oznacza kolejności nauki — **programowanie (19) warto zacząć razem z matematyką**, a miejsce pozostałych pokazuje [ROADMAP.md](ROADMAP.md).

### Ścieżka magisterska (II stopień)

Osobny katalog [masters/](masters/) zawiera moduły na poziomie studiów drugiego stopnia:

| # | Moduł |
|---|---|
| M01 | [Detekcja, estymacja i filtracja optymalna](masters/M01-estymacja-detekcja-filtracja/) (Kalman, LMS/RLS, Wiener, CRLB) |
| M02 | [MIMO, kształtowanie wiązki i nowoczesne kodowanie](masters/M02-mimo-i-kodowanie/) (Massive MIMO, LDPC, kody polarne) |
| M03 | [Projektowanie układów scalonych](masters/M03-projektowanie-ukladow-scalonych/) (gm/ID, wzmacniacz CMOS, RTL → GDS, otwarte PDK) |
| M04 | [Technika mikrofalowa, szyki antenowe i numeryczne metody pola](masters/M04-mikrofale-anteny-metody-pola/) (filtry, wzmacniacz, szyki, FDTD, MoM) |
| M05 | [Radio programowalne (SDR) w praktyce](masters/M05-sdr-w-praktyce/) (I/Q, GNU Radio, synchronizacja, odbiornik QPSK i OFDM, ADS-B) |
| M06 | [Sterowanie zaawansowane i uczenie maszynowe](masters/M06-sterowanie-zaawansowane-i-uczenie-maszynowe/) (LQR/LQG, MPC, H∞, nieliniowe, identyfikacja, sieci neuronowe, RL, int8) |
| M07 | [Radiolokacja i radionawigacja](masters/M07-radiolokacja-i-radionawigacja/) (równanie radarowe, kompresja impulsu, FMCW, CFAR, MIMO, GNSS) |
| M08 | [Sieci nowej generacji: 5G i 6G](masters/M08-sieci-5g-i-6g/) (NR, 5GC, slicing, Open RAN, DWDM, TSN, IMT-2030, RIS, ISAC, NTN) |
| M09 | [Aparatura biomedyczna](masters/M09-aparatura-biomedyczna/) (biopotencjały, wzmacniacz EKG, QRS i HRV, EEG/EMG, SpO2, ciśnienie, USG, IEC 60601) |
| M10 | [MEMS i czujniki inteligentne](masters/M10-mems-i-czujniki-inteligentne/) (akcelerometr, żyroskop, ciśnienie, mikrofon, kalibracja, Allan, fuzja IMU, TinyML) |
| M11 | [Akceleratory AI w sprzęcie](masters/M11-akceleratory-ai-w-sprzecie/) (roofline, kwantyzacja, tablice systoliczne, przepływ danych, GPU, FPGA i TinyML, obliczenia w pamięci, LLM) |
| M12 | [Fotonika krzemowa](masters/M12-fotonika-krzemowa/) (falowody SOI, sprzęgacze, pierścienie, modulatory, Ge-PD, budżet łącza, CPO, siatki MZI) |
| M13 | [Elektronika kosmiczna](masters/M13-elektronika-kosmiczna/) (orbity, promieniowanie, TMR i EDAC, zasilanie, termika, łączność CCSDS, OBC i FDIR, ADCS) |
| M14 | [Technika kwantowa](masters/M14-technika-kwantowa/) (kubit, transmon, dekoherencja, DRAG, kriogenika, odczyt z JPA, korekcja błędów, QKD i PQC) |

---

## Zasady pracy, które naprawdę działają

- **Najpierw policz, potem symuluj.** Symulator weryfikuje rozumowanie, a nie je zastępuje.
- **Rozwiązuj zadania bez notatek.** Obejrzenie wykładu to nie to samo, co umiejętność.
- **Prowadź dziennik błędów.** Zapisuj, czy błąd wynikał z matematyki, fizyki, złego modelu czy pomiaru.
- **Wracaj do starych tematów.** Co tydzień rozwiąż co najmniej jedno zadanie z wcześniejszych modułów.
- **Moduł jest zaliczony**, gdy rozwiązujesz nowe zadania, potrafisz wyjaśnić użyte zależności i sprawdzić wynik inną metodą.

---

## Licencja

Treść własna repozytorium (notatki, przykłady, zadania): **CC BY-SA 4.0**.
Materiały zewnętrzne pozostają własnością ich autorów i są tu tylko linkowane.
