# Ściąga: 14 Sieci telekomunikacyjne

> Najważniejsze wzory modułu [14 Sieci telekomunikacyjne](../modules/14-sieci-telekomunikacyjne/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Architektura i opóźnienia ([14.01](../modules/14-sieci-telekomunikacyjne/01-architektura-i-modele.md))

- Opóźnienie całkowite: transmisji $L/R$ + propagacji $d/v$ + kolejkowania + przetwarzania
- W światłowodzie ok. 5 µs/km; iloczyn pasma i opóźnienia $R\cdot RTT$ — ilość danych „w drodze”

## Warstwa fizyczna i światłowody ([14.02](../modules/14-sieci-telekomunikacyjne/02-warstwa-fizyczna-i-swiatlowody.md))

- Tłumienie jednomodowego włókna ok. 0,2 dB/km (1550 nm), 0,35 dB/km (1310 nm)
- Dyspersja chromatyczna $\Delta\tau = DL\Delta\lambda$ ($D$ ≈ 17 ps/(nm·km) przy 1550 nm)
- Budżet: $P_{nad} - \text{straty} - \text{zapas} \ge$ czułość

## Ethernet i IP ([14.03](../modules/14-sieci-telekomunikacyjne/03-ethernet-i-przelaczanie.md)) ([14.04](../modules/14-sieci-telekomunikacyjne/04-ip-adresacja-i-routing.md))

- Ramka Ethernet 64–1518 B (+ VLAN 4 B); narzut: preambuła 8 B + odstęp 12 B
- Podsieć /$n$: $2^{32 - n} - 2$ adresów hostów
- IPv6 — adres 128-bitowy, typowa podsieć /64

## Transport i QoS ([14.05](../modules/14-sieci-telekomunikacyjne/05-transport-i-qos.md))

- TCP: przepustowość ≤ okno/RTT; przy stratach (Mathis) $\approx \frac{MSS}{RTT}\frac{1\text{,}22}{\sqrt{p}}$
- Jitter, opóźnienie i straty — parametry jakości (VoIP: opóźnienie w jedną stronę < 150 ms)

## Teoria ruchu ([14.08](../modules/14-sieci-telekomunikacyjne/08-teoria-ruchu-i-bezpieczenstwo.md))

- Natężenie ruchu $A = \lambda h$ [Erl]
- Wzór Erlanga B: $B(A, N) = \frac{A^N/N!}{\sum_{k=0}^N A^k/k!}$
- Kolejka M/M/1: obciążenie $\rho = \lambda/\mu$, średni czas w systemie $T = \frac{1}{\mu - \lambda}$, średnia liczba $\frac{\rho}{1 - \rho}$

## Sieci dostępowe i komórkowe ([14.06](../modules/14-sieci-telekomunikacyjne/06-sieci-dostepowe-i-szkieletowe.md)) ([14.07](../modules/14-sieci-telekomunikacyjne/07-sieci-komorkowe-i-iot.md))

- GPON: 2,5/1,25 Gb/s dzielone przez splitter 1:32/1:64 (strata 1:32 ok. 17 dB)
- Pojemność komórki rośnie z liczbą komórek (ponowne użycie częstotliwości) i sprawnością widmową
