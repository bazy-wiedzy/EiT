# Ściąga: 31 Elektronika samochodowa

> Najważniejsze wzory i reguły modułu [31 Elektronika samochodowa](../modules/31-elektronika-samochodowa/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Architektura ([31.01](../modules/31-elektronika-samochodowa/01-architektura-elektroniki-pojazdu.md))

- Instalacje 12 V (zakres pracy ok. 9–16 V, rozruch zimny do ok. 6 V) i 48 V; prąd przy 48 V cztery razy mniejszy dla tej samej mocy
- Architektury: rozproszona → domenowa → strefowa z komputerem centralnym

## Zasilanie i ochrona ([31.02](../modules/31-elektronika-samochodowa/02-zasilanie-i-ochrona.md))

- Zrzut obciążenia (ISO 16750-2), impulsy ISO 7637-2; dioda TVS: energia $E \approx U_{clamp}I_{pp}t/2$ (impuls trójkątny)
- Ochrona przed odwrotną polaryzacją: MOSFET z kontrolerem (idealna dioda) zamiast diody — straty $I^2R_{DS,on}$ zamiast $U_FI$

## CAN FD i CAN XL ([31.03](../modules/31-elektronika-samochodowa/03-can-fd-i-can-xl.md))

- CAN FD: do 64 B danych, szybsza faza danych (2–8 Mb/s); CAN XL: do 2048 B, do ok. 20 Mb/s
- Obciążenie magistrali $= \frac{\sum(\text{bity ramek}/T_{okres})}{\text{przepływność}}$ — projektowo poniżej ok. 50–70%

## LIN, SENT ([31.04](../modules/31-elektronika-samochodowa/04-lin-sent-flexray.md))

- LIN: do 20 kb/s, master-slave, suma kontrolna; SENT: jednokierunkowy, odstępy czasowe z tików 3 µs (typowo)

## Automotive Ethernet ([31.05](../modules/31-elektronika-samochodowa/05-automotive-ethernet.md))

- 100BASE-T1/1000BASE-T1 po jednej parze, 10BASE-T1S — magistrala wielopunktowa
- TSN: priorytety, harmonogram (802.1Qbv), synchronizacja gPTP

## AUTOSAR i diagnostyka ([31.06](../modules/31-elektronika-samochodowa/06-autosar-i-diagnostyka-uds.md))

- UDS (ISO 14229) przez ISO-TP (ramki do 4095 B na CAN) lub DoIP; kody DTC; OBD — diagnostyka emisyjna

## Bezpieczeństwo funkcjonalne ([31.07](../modules/31-elektronika-samochodowa/07-bezpieczenstwo-funkcjonalne-iso26262.md))

- ASIL z oceny ciężkości (S), ekspozycji (E) i sterowalności (C)
- Metryki sprzętowe ASIL D: SPFM ≥ 99%, LFM ≥ 90%, PMHF < 10 FIT
- $SPFM = 1 - \frac{\sum\lambda_{SPF} + \lambda_{RF}}{\sum\lambda}$

## ADAS i cyberbezpieczeństwo ([31.08](../modules/31-elektronika-samochodowa/08-adas-i-cyberbezpieczenstwo.md))

- Radar 77 GHz: rozdzielczość odległości $c/(2B)$; fuzja kamera + radar + lidar
- ISO/SAE 21434, UN R155/R156; SecOC — uwierzytelnianie komunikatów z licznikiem świeżości
