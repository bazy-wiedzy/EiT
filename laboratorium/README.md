# Laboratorium domowe

Ćwiczenia praktyczne do wykonania w domu, z tanim sprzętem — uzupełnienie modułów o to, czego nie da się nauczyć z samych obliczeń: pracy z przyrządami, błędów metody, szumu, zakłóceń i uruchamiania układów. Każde ćwiczenie ma cel, listę wyposażenia, przebieg, obliczone wcześniej wyniki oczekiwane (skrypt w Pythonie), pytania kontrolne z odpowiedziami i odnośniki do tematów, w których jest teoria.

## Wyposażenie

**Podstawowe** (wystarcza do L01–L06 i L12–L13):

- multimetr cyfrowy (najlepiej dwa), zasilacz laboratoryjny 0–30 V z ograniczeniem prądu,
- płytka stykowa, przewody, zestaw rezystorów i kondensatorów (szeregi E12/E24, kondensatory ceramiczne C0G i X7R, elektrolityczne), diody, tranzystory BC547/2N3904, MOSFET z poziomem logicznym, wzmacniacze operacyjne MCP6002 i TL072,
- płytka z mikrokontrolerem (STM32, RP2040 lub ESP32) z A/C 12-bitowym, PWM i UART,
- lutownica z regulacją temperatury.

**Rozszerzone**:

- oscyloskop (stacjonarny, przenośny lub USB) z sondami 1:1/10:1 — L02, L04, L05, L06, L09, L13,
- generator funkcyjny (lub drugi mikrokontroler, karta dźwiękowa) — L02, L04, L05, L07,
- odbiornik RTL-SDR z antenami — L10,
- moduł FPGA z otwartymi narzędziami — L11,
- moduł przetwornicy buck, rezystory mocy — L08, L09.

## Zasady bezpieczeństwa

- Wszystkie ćwiczenia używają bezpiecznego niskiego napięcia (do 24 V DC). **Nie pracuj z napięciem sieciowym** bez odpowiednich kwalifikacji i przyrządów (zasilacz izolowany, sondy różnicowe, kategorie pomiarowe) — patrz moduł [15](../modules/15-energoelektronika-zasilanie/).
- Elementy mocy i rezystory obciążenia nagrzewają się — kładź je na niepalnym podłożu, dobieraj moc z zapasem.
- Akumulatory litowe: tylko z układem ochronnym, nie zwieraj, nie przekłuwaj, ładuj ładowarką przeznaczoną do danej chemii.
- Masa oscyloskopu jest połączona z uziemieniem — nie podłączaj jej do punktów o potencjale innym niż masa układu zasilanego z sieci przez ten sam przewód ochronny.
- Lutuj w przewiewnym miejscu, myj ręce po pracy z lutowiem.

## Ćwiczenia

| # | Ćwiczenie | Moduły | Wyposażenie dodatkowe |
|---|---|---|---|
| L01 | [Pomiary podstawowe i niepewność](L01-pomiary-podstawowe-i-niepewnosc.md) | 01, 08 | — |
| L02 | [Stany nieustalone RC i oscyloskop](L02-stany-nieustalone-rc-i-oscyloskop.md) | 01, 08 | oscyloskop, generator |
| L03 | [Charakterystyka diody i tranzystor jako klucz](L03-charakterystyka-diody-i-tranzystor-jako-klucz.md) | 03, 09 | — |
| L04 | [Wzmacniacz tranzystorowy w układzie wspólnego emitera](L04-wzmacniacz-tranzystorowy.md) | 03, 04 | oscyloskop, generator |
| L05 | [Wzmacniacz operacyjny i filtr aktywny](L05-wzmacniacz-operacyjny-i-filtr-aktywny.md) | 04 | oscyloskop, generator |
| L06 | [PWM jako przetwornik C/A i szum przetwornika A/C](L06-pwm-jako-przetwornik-ca-i-szum-ac.md) | 09, 25 | oscyloskop |
| L07 | [Próbkowanie, aliasing i analiza widmowa kartą dźwiękową](L07-probkowanie-i-analiza-widmowa.md) | 06, 07 | karta dźwiękowa |
| L08 | [Regulacja temperatury regulatorem PID](L08-regulacja-temperatury-pid.md) | 09, 10 | rezystor mocy, MOSFET |
| L09 | [Przetwornica obniżająca: sprawność i tętnienia](L09-przetwornica-buck-sprawnosc-i-tetnienia.md) | 15 | moduł buck, oscyloskop |
| L10 | [Odbiornik RTL-SDR: radio FM i ADS-B](L10-rtl-sdr-odbior-fm-i-ads-b.md) | 11, 13, M05 | RTL-SDR |
| L11 | [FPGA: licznik, przycisk i nadajnik UART](L11-fpga-licznik-i-nadajnik-uart.md) | 05, 17 | moduł FPGA |
| L12 | [Termistor: kalibracja i linearyzacja](L12-termistor-kalibracja-i-linearyzacja.md) | 08, M10 | termometr wzorcowy |
| L13 | [LED, fotodioda i wzmacniacz transimpedancyjny](L13-led-fotodioda-i-wzmacniacz-transimpedancyjny.md) | 22 | oscyloskop |

## Jak pracować

Najpierw przeczytaj teorię z podlinkowanych tematów i uruchom skrypt z wynikami oczekiwanymi — wtedy wiesz, co powinieneś zobaczyć, i od razu zauważysz, że coś jest nie tak. Notuj wszystkie pomiary z jednostkami i niepewnościami (zeszyt laboratoryjny lub plik w repozytorium), zapisuj przebiegi z oscyloskopu w CSV i opracowuj je w Pythonie. Rozbieżność między pomiarem a obliczeniem to nie porażka, tylko najciekawsza część ćwiczenia: szukaj jej przyczyny (błąd metody, tolerancje, model zbyt prosty, uszkodzony element).
