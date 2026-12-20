# 31 — Elektronika samochodowa

## Cel modułu

Rozumieć i projektować elektronikę pojazdów: architekturę sterowników (od domenowej do strefowej i pojazdu definiowanego programowo), zasilanie 12/48 V z ochroną przed impulsami zakłóceniowymi i odwrotną polaryzacją, magistrale CAN FD, CAN XL, LIN, SENT i Automotive Ethernet, oprogramowanie AUTOSAR z diagnostyką UDS, bezpieczeństwo funkcjonalne według ISO 26262 oraz systemy wspomagania kierowcy i cyberbezpieczeństwo pojazdu (UN R155/R156, ISO/SAE 21434). To odpowiednik przedmiotów „Elektronika samochodowa”, „Systemy wbudowane w pojazdach” i „Bezpieczeństwo funkcjonalne”.

## Wymagania wstępne

- [09 Mikrokontrolery](../09-mikrokontrolery-embedded/) — peryferia, CAN, przerwania.
- [15 Energoelektronika i zasilanie](../15-energoelektronika-zasilanie/) — przetwornice, zabezpieczenia.
- [16 PCB, EMC i konstrukcja](../16-pcb-emc-konstrukcja/) — EMC, ESD, filtracja.
- [26 RTOS i embedded Linux](../26-rtos-i-embedded-linux/) — szeregowanie, aktualizacje.
- [28 Bezpieczeństwo i kryptografia](../28-bezpieczenstwo-i-kryptografia/) — MAC, PKI, bezpieczny rozruch.
- [30.03 CAN i CANopen](../30-sieci-przemyslowe-i-iot/03-can-i-canopen.md) — podstawy CAN.

## Tematy

| # | Temat | Czas (od zera / odświeżenie) |
|---|---|---|
| 01 | [Architektura elektroniki pojazdu: sterowniki, domeny, strefy, 12 i 48 V](01-architektura-elektroniki-pojazdu.md) | 4 h / 1 h |
| 02 | [Zasilanie i ochrona: impulsy zakłóceniowe, zrzut obciążenia, odwrotna polaryzacja](02-zasilanie-i-ochrona.md) | 6 h / 2 h |
| 03 | [CAN FD i CAN XL](03-can-fd-i-can-xl.md) | 5 h / 2 h |
| 04 | [LIN, SENT i inne magistrale czujnikowe](04-lin-sent-flexray.md) | 5 h / 2 h |
| 05 | [Automotive Ethernet: 100/1000BASE-T1, 10BASE-T1S, SOME/IP, TSN](05-automotive-ethernet.md) | 6 h / 2 h |
| 06 | [AUTOSAR i diagnostyka: UDS, ISO-TP, DoIP, OBD](06-autosar-i-diagnostyka-uds.md) | 6 h / 2 h |
| 07 | [Bezpieczeństwo funkcjonalne ISO 26262](07-bezpieczenstwo-funkcjonalne-iso26262.md) | 6 h / 2 h |
| 08 | [ADAS i cyberbezpieczeństwo pojazdu](08-adas-i-cyberbezpieczenstwo.md) | 6 h / 2 h |

## Test wejściowy (diagnoza)

Około 40 minut.

1. Odbiornik 2 kW zasilany z 12 V — jaki płynie prąd? A z 48 V?
2. Jak działa dioda TVS i czym różni się od diody Zenera w zastosowaniu ochronnym?
3. Na czym polega arbitraż w CAN i dlaczego mniejszy identyfikator ma pierwszeństwo?
4. Co to jest bit stuffing i jaki ma wpływ na długość ramki?
5. Czym różni się uszkodzenie losowe sprzętu od błędu systematycznego (np. w oprogramowaniu)?
6. Co zapewnia kod MAC, a czego nie zapewnia samo szyfrowanie?

<details>
<summary>Odpowiedzi</summary>

1. 167 A przy 12 V, 42 A przy 48 V
2. TVS to dioda lawinowa zaprojektowana do pochłaniania dużej mocy impulsowej przez krótki czas (szybka reakcja, duża powierzchnia złącza); Zener służy do stabilizacji przy małych mocach ciągłych
3. Węzły nadają identyfikator jednocześnie; bit dominujący (0) nadpisuje recesywny (1), więc węzeł z jedynką tam, gdzie inny ma zero, przegrywa — wygrywa najmniejsza wartość binarna
4. Po 5 jednakowych bitach nadajnik wstawia bit przeciwny, by zapewnić zbocza do synchronizacji; ramka wydłuża się zależnie od danych (do ok. 20%)
5. Uszkodzenia losowe (np. przebicie tranzystora) mają statystyczną intensywność i można je wykrywać diagnostyką i redundancją; błędy systematyczne są deterministyczne (w projekcie) i ogranicza się je procesem — wymaganiami, przeglądami, testami
6. MAC zapewnia integralność i autentyczność (kto i co wysłał); szyfrowanie zapewnia poufność, ale bez MAC atakujący może zmieniać szyfrogram

**Ocena:** 1 — temat 01; 2 — 02; 3–4 — 03 (i [30.03](../30-sieci-przemyslowe-i-iot/03-can-i-canopen.md)); 5 — 07; 6 — 08.
</details>

## Projekt modułowy: sterownik nadwozia z diagnostyką

- [ ] **Sprzęt (tematy 01–02):** płytka z mikrokontrolerem samochodowym (lub dowolnym z kontrolerem CAN FD), nadajnikiem-odbiornikiem CAN FD i LIN, zasilaniem 12 V z ochroną przed odwrotną polaryzacją (idealna dioda) i TVS; test impulsami z zasilacza laboratoryjnego (spadek do 6 V, przepięcie 24 V).
- [ ] **Komunikacja (tematy 03–04):** sterowanie dwoma węzłami LIN (np. silnik szyby, przełącznik) z harmonogramem; publikacja stanu w ramkach CAN FD; odczyt czujnika SENT (lub emulacja z drugiego MCU).
- [ ] **Diagnostyka (temat 06):** serwer UDS przez ISO-TP: sesje (0x10), odczyt identyfikatorów (0x22, VIN, wersja), kody usterek (0x19, 0x14), dostęp zabezpieczony (0x27) i programowanie (0x34/0x36/0x37) z bootloaderem.
- [ ] **Bezpieczeństwo (tematy 07–08):** analiza zagrożeń HARA dla funkcji podnoszenia szyby (ochrona przed przytrzaśnięciem), dobór ASIL, mechanizmy wykrywania uszkodzeń; uwierzytelnianie ramek sterujących (SecOC z licznikiem świeżości).
- [ ] **Raport:** obciążenie magistral, czasy odpowiedzi, wyniki testów zasilania, macierz zagrożeń.

## Sprawdzian końcowy modułu

- [ ] Opisuję architekturę elektroniki pojazdu, porównuję podejście domenowe i strefowe, liczę zalety 48 V.
- [ ] Dobieram ochronę wejścia zasilania: TVS, idealna dioda, ogranicznik przepięć, podtrzymanie przy rozruchu.
- [ ] Liczę czasy ramek CAN FD i CAN XL, dobieram szybkości faz i rozumiem kompensację opóźnienia nadajnika.
- [ ] Buduję ramki LIN z PID i sumą kontrolną, układam harmonogram, dekoduję SENT.
- [ ] Wyjaśniam warstwy fizyczne Automotive Ethernet, PLCA, SOME/IP i rolę TSN w pojeździe.
- [ ] Znam warstwy AUTOSAR Classic i Adaptive, implementuję segmentację ISO-TP i podstawowe usługi UDS.
- [ ] Przeprowadzam HARA i dobór ASIL, liczę SPFM, LFM i PMHF z prostej FMEDA.
- [ ] Opisuję łańcuch ADAS (czujniki, fuzja, decyzja, wykonanie), liczę drogi hamowania z opóźnieniem, znam wymagania UN R155/R156 i mechanizmy SecOC.

## Główne źródła modułu

| Źródło | Najlepsze do |
|---|---|
| [CAN in Automation — CAN FD](https://www.can-cia.org/can-knowledge/can-fd-the-basic-idea) i [CAN XL](https://www.can-cia.org/can-knowledge/can-xl) | Protokoły CAN nowej generacji od organizacji standaryzującej |
| [LIN Specification Package 2.2A (PDF)](https://community.nxp.com/pwmxy87654/attachments/pwmxy87654/16-bit/18786/3/LIN_Specification_Package_2.2A.pdf) | Pełna specyfikacja LIN (dziś ISO 17987) |
| [Analog Devices — 10BASE-T1S w architekturach strefowych](https://www.analog.com/en/resources/analog-dialogue/articles/how-10base-t1s-ethernet-simplifies-zonal-architectures.html) | Automotive Ethernet do „krawędzi” pojazdu |
| [AUTOSAR — standardy](https://autosar.org/standards) | Classic Platform, Adaptive Platform, Foundation (w tym SecOC, SOME/IP) |
| [CSS Electronics — UDS Explained](https://www.csselectronics.com/pages/uds-protocol-tutorial-unified-diagnostic-services) | Przystępne wprowadzenie do UDS i ISO-TP |
| [TI SNOAAA1 — Protection against unsuppressed load dump (PDF)](https://ti.com/lit/pdf/snoaaa1) | Zrzut obciążenia wg ISO 16750-2 i ochrona idealną diodą |
| [arXiv 1804.04349 — ISO 26262 in control design for automated vehicles](https://arxiv.org/pdf/1804.04349) | Proces ISO 26262: HARA, ASIL, wymagania bezpieczeństwa |
| [UN Regulation No. 155 (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2025/5/oj/eng) | Wymagania cyberbezpieczeństwa pojazdów |
| [Euro NCAP — protokół Crash Avoidance Frontal Collisions (PDF, 2026)](https://cdn.euroncap.com/cars/assets/Euro_NCAP_Protocol_Crash_Avoidance_Frontal_Collisions_v1_2_220d87e28a.pdf) | Jak testuje się systemy AEB |
| Robert Bosch GmbH — *Automotive Handbook* (płatna) | Encyklopedia techniki samochodowej |
| N. Navet, F. Simonot-Lion (red.) — *Automotive Embedded Systems Handbook* (płatna) | Sieci, oprogramowanie i bezpieczeństwo w pojeździe |
