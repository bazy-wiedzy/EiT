# 33 — Testowanie i niezawodność

## Cel modułu

Projektować elektronikę, która działa nie tylko na biurku, ale przez lata u klienta, i umieć to wykazać: opisywać niezawodność rozkładami (wykładniczym, Weibulla), prognozować intensywność uszkodzeń i jej zależność od temperatury, liczyć niezawodność i dostępność układów z redundancją, planować badania przyspieszone i analizować ich wyniki, projektować strategię testów produkcyjnych i testowalność (boundary scan, BIST, pokrycie usterek), prowadzić analizy FMEA i drzew uszkodzeń oraz kwalifikować wyroby i kontrolować proces (SPC, wygrzewanie). To odpowiednik przedmiotów „Niezawodność urządzeń elektronicznych”, „Diagnostyka i testowanie układów” oraz „Jakość w elektronice”.

## Wymagania wstępne

- [00 Matematyka](../00-matematyka/) — rachunek prawdopodobieństwa, rozkłady, statystyka.
- [05 Technika cyfrowa](../05-technika-cyfrowa/) — bramki, układy kombinacyjne i sekwencyjne.
- [16 PCB, EMC i konstrukcja](../16-pcb-emc-konstrukcja/) — montaż, uruchamianie, testy.
- [23 Technologia mikroelektroniczna](../23-technologia-mikroelektroniczna/) — mechanizmy uszkodzeń układów scalonych (przydatne w tematach 02 i 04).

## Tematy

| # | Temat | Czas (od zera / odświeżenie) |
|---|---|---|
| 01 | [Podstawy niezawodności: intensywność uszkodzeń, MTBF, Weibull](01-podstawy-niezawodnosci.md) | 5 h / 2 h |
| 02 | [Prognozowanie intensywności uszkodzeń: temperatura, obciążenie, derating](02-prognozowanie-intensywnosci-uszkodzen.md) | 5 h / 2 h |
| 03 | [Niezawodność systemów: redundancja, dostępność, łańcuchy Markowa](03-niezawodnosc-systemow-i-redundancja.md) | 6 h / 2 h |
| 04 | [Badania przyspieszone i analiza Weibulla](04-badania-przyspieszone-i-analiza-weibulla.md) | 6 h / 2 h |
| 05 | [Testowanie produkcyjne: AOI, ICT, test funkcjonalny, uzysk](05-testowanie-produkcyjne.md) | 5 h / 2 h |
| 06 | [Projektowanie pod testowalność: usterki, boundary scan, BIST](06-projektowanie-pod-testowalnosc.md) | 6 h / 2 h |
| 07 | [FMEA i drzewa uszkodzeń](07-fmea-i-drzewa-uszkodzen.md) | 5 h / 2 h |
| 08 | [Kwalifikacja, statystyczna kontrola procesu i wygrzewanie](08-kwalifikacja-spc-i-wygrzewanie.md) | 5 h / 2 h |

## Test wejściowy (diagnoza)

Około 40 minut.

1. Zmienna losowa ma rozkład wykładniczy z parametrem $\lambda$. Ile wynosi $P(X > t)$ i wartość oczekiwana?
2. Dwa niezależne zdarzenia mają prawdopodobieństwa 0,1 i 0,2. Ile wynosi prawdopodobieństwo, że zajdzie co najmniej jedno?
3. Co to jest przedział ufności i co oznacza „ufność 90%”?
4. Narysuj tablicę prawdy bramki NAND i podaj, jakie wejście ujawni, że jej wyjście jest „przyklejone” do 1.
5. Jak zależy szybkość reakcji chemicznej od temperatury (prawo Arrheniusa)?
6. Co to jest odchylenie standardowe i jaki odsetek rozkładu normalnego mieści się w $\pm 3\sigma$?

<details>
<summary>Odpowiedzi</summary>

1. $P(X > t) = e^{-\lambda t}$; $E[X] = 1/\lambda$
2. $1 - 0\text{,}9\cdot 0\text{,}8 = 0\text{,}28$
3. Przedział obliczony z próby, który w 90% powtórzeń eksperymentu zawierałby prawdziwą wartość parametru
4. NAND daje 0 tylko dla obu wejść równych 1; wejście 11 ujawni wyjście przyklejone do 1 (oczekiwane 0)
5. $k \propto e^{-E_a/(k_BT)}$ — rośnie wykładniczo z temperaturą; przy typowych energiach aktywacji podwyższenie o 10 K przyspiesza procesy mniej więcej dwukrotnie
6. Miara rozrzutu wokół średniej; ok. 99,73%

**Ocena:** 1 — temat 01; 2 — 03 i 07; 3 — 04; 4 — 06; 5 — 02 i 04; 6 — 08.
</details>

## Projekt modułowy: ocena niezawodności i strategia testów własnego urządzenia

- [ ] **Analiza (tematy 01–03, 07):** dla urządzenia z wcześniejszego projektu (np. z modułu 18) prognoza intensywności uszkodzeń z temperaturami elementów zmierzonymi kamerą termowizyjną, FMEA najważniejszych bloków, drzewo uszkodzeń dla najgroźniejszego zdarzenia.
- [ ] **Badanie (tematy 04, 08):** cykle temperatury lub praca w podwyższonej temperaturze kilku egzemplarzy (komora klimatyczna lub piekarnik z regulatorem), rejestracja uszkodzeń lub dryfu parametrów, analiza Weibulla i współczynnik przyspieszenia.
- [ ] **Testowalność (tematy 05–06):** punkty testowe na płytce, test boundary scan połączeń (np. OpenOCD z układem z JTAG), automatyczny test funkcjonalny (skrypt Python z przyrządami przez SCPI), raport pokrycia defektów.
- [ ] **Proces (temat 08):** pomiar kluczowego parametru na serii egzemplarzy, wskaźniki Cp/Cpk, karta kontrolna.
- [ ] **Raport:** MTBF z założeniami, lista działań z FMEA, plan testów produkcyjnych z szacunkiem wadliwości u klienta.

## Sprawdzian końcowy modułu

- [ ] Posługuję się funkcją niezawodności, intensywnością uszkodzeń, MTBF/MTTF i rozkładem Weibulla; interpretuję krzywą wannową.
- [ ] Prognozuję intensywność uszkodzeń płytki z uwzględnieniem temperatury i obciążenia, stosuję derating.
- [ ] Liczę niezawodność układów szeregowych, równoległych, k-z-n i z rezerwą, dostępność z naprawą (Markow), uwzględniam przyczyny wspólne.
- [ ] Planuję badania przyspieszone (Arrhenius, Peck, Coffin–Manson), liczę liczność prób i górne granice intensywności uszkodzeń, estymuję parametry Weibulla z danych uciętych.
- [ ] Dobieram strategię testów produkcyjnych, liczę uzysk, DPMO i wadliwość po teście.
- [ ] Projektuję płytkę i układ pod testowalność: punkty testowe, JTAG, BIST; liczę pokrycie usterek.
- [ ] Prowadzę FMEA i analizę drzewa uszkodzeń z minimalnymi zbiorami przekrojów.
- [ ] Znam testy kwalifikacyjne (JEDEC, AEC-Q100, IEC 60068), liczę Cp/Cpk, prowadzę karty kontrolne, oceniam sens wygrzewania.

## Główne źródła modułu

| Źródło | Najlepsze do |
|---|---|
| [NIST/SEMATECH e-Handbook — rozdz. 8: Assessing Product Reliability](https://itl.nist.gov/div898/handbook/apr/apr.htm) | Rozkłady, modele przyspieszenia, planowanie i analiza badań |
| [NIST/SEMATECH e-Handbook — spis treści](https://itl.nist.gov/div898/handbook/navi.htm) | Statystyka inżynierska, w tym kontrola procesu (rozdz. 6) |
| [MIL-HDBK-217F — Reliability Prediction of Electronic Equipment (PDF)](https://www.navsea.navy.mil/Portals/103/Documents/NSWC_Crane/SD-18/Test%20Methods/MILHDBK217.pdf) | Klasyczne modele prognozowania (z ograniczeniami) |
| [NASA — Fault Tree Handbook with Aerospace Applications (PDF)](https://extapps.ksc.nasa.gov/reliability/Documents/Fault_Tree_Handbook_with_Aerospace_Applications_August_2002.pdf) | Drzewa uszkodzeń od podstaw |
| [TI SCTA028 — wprowadzenie do IEEE 1149.1 (PDF)](https://ti.com/lit/an/scta028/scta028.pdf) | Boundary scan i testowalność |
| [Automotive Electronics Council — dokumenty AEC-Q](http://www.aecouncil.com/) | Kwalifikacja elementów (Q100, Q101, Q200) |
| P. O'Connor, A. Kleyner — *Practical Reliability Engineering* (płatna) | Kompletny podręcznik inżynierii niezawodności |
| M. Bushnell, V. Agrawal — *Essentials of Electronic Testing* (płatna) | Testowanie układów cyfrowych, analogowych i pamięci |
