# M08 — Sieci nowej generacji: 5G i 6G

> ścieżka magisterska (II stopień)

## Cel modułu

Rozumieć i projektować sieci komórkowe nowej generacji od interfejsu radiowego po rdzeń i transport: architekturę 5G (NG-RAN z podziałem CU/DU/RU, rdzeń 5GC oparty na usługach, QoS, MEC) i budżet opóźnienia end-to-end, warstwę fizyczną NR (numerologia, ramka, przepływność wg TS 38.306), zarządzanie zasobami radiowymi (szeregowanie, adaptacja łącza, HARQ, wiązki), sieci sterowane programowo, wirtualizację funkcji, plastry sieci i Open RAN, sieci transportowe DWDM i fronthaul, sieci deterministyczne TSN z 5G jako mostem TSN — oraz technologie i architekturę 6G: ramy IMT-2030, nowe pasma (ok. 7 GHz, sub-THz), inteligentne powierzchnie odbijające, zintegrowaną sensorykę i łączność, AI w interfejsie radiowym, sieci niezaziemne i harmonogram standaryzacji w 3GPP. Wszystkie rachunki i symulacje są wykonywane w numpy.

## Wymagania wstępne

- [13 Telekomunikacja](../../modules/13-telekomunikacja/) — OFDM, modulacje, budżet łącza.
- [14 Sieci telekomunikacyjne](../../modules/14-sieci-telekomunikacyjne/) — TCP/IP, routing, Ethernet.
- [M02 MIMO, kształtowanie wiązki i nowoczesne kodowanie](../M02-mimo-i-kodowanie/) — MIMO, LDPC, kody polarne.
- Pomocniczo: [22 Optoelektronika i fotonika](../../modules/22-optoelektronika-fotonika/) (temat 05), [M07 Radiolokacja](../M07-radiolokacja-i-radionawigacja/) (temat 07).

## Tematy

| # | Temat | Czas |
|---|---|---|
| 01 | [Architektura systemu 5G: RAN, rdzeń 5GC i budżet opóźnienia](01-architektura-5g.md) | 9 h |
| 02 | [Warstwa fizyczna 5G NR: numerologia, ramka i przepływność](02-warstwa-fizyczna-nr.md) | 10 h |
| 03 | [Zarządzanie zasobami radiowymi: szeregowanie, adaptacja łącza, wiązki](03-zarzadzanie-zasobami-radiowymi.md) | 9 h |
| 04 | [SDN, NFV, plastry sieci (slicing), MEC i Open RAN](04-sdn-nfv-i-network-slicing.md) | 9 h |
| 05 | [Sieci transportowe: DWDM, OTN i fronthaul](05-sieci-transportowe-dwdm-i-fronthaul.md) | 8 h |
| 06 | [TSN i sieci deterministyczne](06-tsn-i-sieci-deterministyczne.md) | 8 h |
| 07 | [Technologie radiowe 6G: nowe pasma, RIS, zintegrowana sensoryka](07-technologie-radiowe-6g.md) | 10 h |
| 08 | [6G: architektura, sieci niezaziemne i harmonogram standaryzacji](08-architektura-i-zastosowania-6g.md) | 8 h |

## Test wejściowy (diagnoza)

Około 60 minut.

1. Na czym polega OFDM i do czego służy prefiks cykliczny?
2. Podaj wzór Shannona na pojemność kanału i oblicz ją dla 20 MHz przy SNR 20 dB.
3. Jak działa algorytm Dijkstry?
4. Czym różni się przełącznik Ethernet od rutera IP?
5. Ile bitów na symbol niesie 256QAM?
6. Co to jest tłumienie w wolnej przestrzeni i jak zależy od odległości?

<details>
<summary>Odpowiedzi</summary>

1. Dane przesyłane równolegle na wielu ortogonalnych podnośnych (IFFT w nadajniku, FFT w odbiorniku); prefiks cykliczny (kopia końca symbolu na początku) pochłania rozrzut opóźnień kanału, eliminując interferencję międzysymbolową i zamieniając splot liniowy w kołowy (korekcja jednym współczynnikiem na podnośną)
2. $C = B\log_2(1 + \mathrm{SNR}) = 20\cdot 10^6\cdot\log_2 101 \approx 133$ Mb/s
3. Wyznacza najkrótsze ścieżki z jednego węzła przy nieujemnych wagach: kolejno zatwierdza węzeł o najmniejszym znanym koszcie i aktualizuje koszty sąsiadów (kolejka priorytetowa)
4. Przełącznik przekazuje ramki w warstwie 2 na podstawie adresów MAC w obrębie sieci lokalnej; ruter przekazuje pakiety w warstwie 3 między sieciami na podstawie adresów IP i tablicy routingu
5. 8 bitów
6. $\mathrm{FSPL} = (4\pi d/\lambda)^2$ — rośnie z kwadratem odległości (20 dB na dekadę)

**Ocena:** 1, 5 — temat 02; 2, 6 — tematy 03 i 07; 3–4 — tematy 04–06.
</details>

## Projekt modułowy: prywatna sieć 5G w laboratorium

- [ ] **Sieć (tematy 01–02):** otwarty rdzeń Open5GS i stacja srsRAN w trybie symulowanym (ZeroMQ, bez sprzętu radiowego) lub z SDR (np. USRP B210) i telefonem z kartą SIM do testów; rejestracja UE, sesja PDU, pomiar przepływności i opóźnienia.
- [ ] **Konfiguracja (tematy 02–03):** porównanie numerologii 15 i 30 kHz, wzorców TDD, wpływu MCS na przepływność; analiza logów warstwy MAC.
- [ ] **Brzeg i plastry (temat 04):** drugi UPF przy stacji (MEC) dla wybranej aplikacji, porównanie opóźnienia; dwa plastry z różnymi priorytetami.
- [ ] **Deterministyczność (temat 06):** pomiar rozkładu opóźnień ruchu okresowego (np. 1 kHz) przez sieć 5G i ocena przydatności dla sterowania.
- [ ] **6G (tematy 07–08):** symulacyjne rozszerzenie — ISAC z sygnału OFDM stacji lub analiza łącza NTN dla wybranego satelity.

## Sprawdzian końcowy modułu

- [ ] Opisuję funkcje NG-RAN i 5GC, liczę budżet opóźnienia, wiem, kiedy potrzebny jest MEC.
- [ ] Liczę parametry numerologii, liczbę zasobów i przepływność szczytową NR; dobieram CP do kanału.
- [ ] Porównuję algorytmy szeregowania (przepływność, krawędź, Jain), opisuję adaptację łącza i HARQ.
- [ ] Projektuję ścieżki z ograniczeniami w SDN, rezerwacje dla plastrów i kontrolę przyjęć; znam Open RAN i RIC.
- [ ] Liczę pojemność DWDM, OSNR łańcucha wzmacniaczy, przepływność fronthaulu dla różnych podziałów.
- [ ] Analizuję opóźnienie w sieci TSN (priorytety, wywłaszczanie, TAS), liczę przesunięcie zegara gPTP.
- [ ] Wyjaśniam scenariusze IMT-2030, fizykę pasm sub-THz, RIS i ISAC.
- [ ] Liczę geometrię, opóźnienie i Doppler łączy NTN; znam harmonogram standaryzacji 6G.

## Główne źródła modułu

| Źródło | Najlepsze do |
|---|---|
| [L. Peterson, O. Sunay — 5G Mobile Networks: A Systems Approach (darmowa)](https://5g.systemsapproach.org) | Architektura 5G od strony systemowej: RAN, rdzeń, dezagregacja, chmura |
| [srsRAN Project — dokumentacja](https://docs.srsran.com/projects/project) | Otwarta stacja 5G (CU/DU), prywatna sieć z Open5GS, testbedy O-RAN |
| [ITU-R M.2160 — IMT-2030 Framework](https://www.itu.int/rec/R-REC-M.2160-0-202311-I/en) i [WP 5D — IMT-2030](https://www.itu.int/en/ITU-R/study-groups/rsg5/rwp5d/imt-2030/pages/default.aspx) | Ramy, scenariusze i wymagania 6G |
| [3GPP — Rel-20 Planning and Progress](https://www.3gpp.org/news-events/3gpp-news/sa-rel20) | Stan prac 5G-Advanced i 6G w 3GPP |
| [6G as It Is Actually Being Built (arXiv, 2026)](https://arxiv.org/abs/2610.05694) | Przegląd wczesnych decyzji standaryzacyjnych 6G |
| [IEEE 802.1 TSN Task Group](https://1.ieee802.org/tsn/) | Standardy Time-Sensitive Networking |
| [ITU-T G.694.1 — siatka DWDM](https://handle.itu.int/11.1002/1000/14498) | Siatki częstotliwości DWDM |
| [D. Kreutz i in. — Software-Defined Networking: A Comprehensive Survey](https://arxiv.org/abs/1406.0440) | SDN od podstaw |
| E. Dahlman, S. Parkvall, J. Sköld — *5G NR: The Next Generation Wireless Access Technology* (płatna) | Szczegóły NR |
| 3GPP TS 23.501, TS 38.300, TS 38.211, TS 38.306 (bezpłatne specyfikacje) | Źródło rozstrzygnięć technicznych |
