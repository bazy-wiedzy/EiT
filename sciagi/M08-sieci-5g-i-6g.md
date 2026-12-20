# Ściąga: M08 Sieci 5G i 6G

> Najważniejsze wzory modułu [M08](../masters/M08-sieci-5g-i-6g/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Architektura i opóźnienie ([M08.01](../masters/M08-sieci-5g-i-6g/01-architektura-5g.md))

- Budżet opóźnienia: radio (szczelina, przetwarzanie, HARQ) + transport + rdzeń + aplikacja; światłowód ok. 5 µs/km
- Funkcje rdzenia 5GC: AMF, SMF, UPF (płaszczyzna użytkownika blisko brzegu dla małych opóźnień)

## Warstwa fizyczna NR ([M08.02](../masters/M08-sieci-5g-i-6g/02-warstwa-fizyczna-nr.md))

- Numerologia $\Delta f = 15\cdot 2^\mu$ kHz; szczelina 14 symboli, czas $1/2^\mu$ ms
- Blok zasobów — 12 podnośnych; pasmo zajęte $N_{RB}\cdot 12\cdot\Delta f$
- Przepływność szczytowa (TS 38.306) $\approx v_{warstw}\cdot Q_m\cdot f\cdot R_{max}\cdot\frac{N_{RB}\cdot 12}{T_s^\mu}\cdot(1 - OH)$, $R_{max} = 948/1024$

## Zarządzanie zasobami ([M08.03](../masters/M08-sieci-5g-i-6g/03-zarzadzanie-zasobami-radiowymi.md))

- Szeregowanie proporcjonalnie sprawiedliwe: wybór $\arg\max\frac{r_i(t)}{\bar R_i(t)}$
- Adaptacja łącza: CQI → MCS przy docelowym BLER 10%

## SDN, NFV, slicing, Open RAN ([M08.04](../masters/M08-sieci-5g-i-6g/04-sdn-nfv-i-network-slicing.md))

- Podział funkcji RAN: CU/DU/RU (np. opcja 7.2 dla fronthaulu); plastry sieci z gwarancjami QoS

## Transport ([M08.05](../masters/M08-sieci-5g-i-6g/05-sieci-transportowe-dwdm-i-fronthaul.md)) ([M08.06](../masters/M08-sieci-5g-i-6g/06-tsn-i-sieci-deterministyczne.md))

- DWDM: siatka 50/100 GHz (lub elastyczna 12,5 GHz); OSNR wymagane zależnie od modulacji
- Fronthaul eCPRI: przepływność ∝ pasmo × liczba anten × bity próbki
- TSN: harmonogram 802.1Qbv, gwarantowane opóźnienie; synchronizacja 802.1AS

## 6G ([M08.07](../masters/M08-sieci-5g-i-6g/07-technologie-radiowe-6g.md)) ([M08.08](../masters/M08-sieci-5g-i-6g/08-architektura-i-zastosowania-6g.md))

- Pasma sub-THz (np. 100–300 GHz): duże straty — FSPL rośnie z $20\log_{10}f$, pochłanianie molekularne
- RIS: zysk ∝ $N^2$ elementów (w polu dalekim); zintegrowana sensoryka i łączność (ISAC)
- Sieci niezaziemne: opóźnienie GEO ok. 240 ms w jedną stronę (przez satelitę), LEO kilka–kilkanaście ms
