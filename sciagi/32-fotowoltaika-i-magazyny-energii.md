# Ściąga: 32 Fotowoltaika i magazyny energii

> Najważniejsze wzory modułu [32 Fotowoltaika i magazyny energii](../modules/32-fotowoltaika-i-magazyny-energii/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Zasoby słoneczne ([32.01](../modules/32-fotowoltaika-i-magazyny-energii/01-zasoby-energii-slonecznej.md))

- Deklinacja $\delta \approx 23\text{,}45°\sin\left(\frac{360°(284 + n)}{365}\right)$; wysokość Słońca w południe $90° - \varphi + \delta$
- Uzysk roczny $E = P_{STC}\cdot H_{POA}\cdot PR$ ($PR$ ≈ 0,75–0,85); w Polsce ok. 950–1100 kWh/kWp

## Ogniwo ([32.02](../modules/32-fotowoltaika-i-magazyny-energii/02-ogniwo-fotowoltaiczne.md))

- Model jednodiodowy $I = I_{ph} - I_0\left(e^{\frac{U + IR_s}{nU_T}} - 1\right) - \frac{U + IR_s}{R_{sh}}$
- $U_{oc} \approx nU_T\ln(I_{ph}/I_0)$; współczynnik wypełnienia $FF = \frac{P_{max}}{U_{oc}I_{sc}}$
- Sprawność $\eta = \frac{P_{max}}{GA}$; temperatura ogniwa $T_c \approx T_a + \frac{NOCT - 20}{800}G$; moc krzemu ok. −0,35%/K

## Moduły i zacienienie ([32.03](../modules/32-fotowoltaika-i-magazyny-energii/03-moduly-lancuchy-i-zacienienie.md))

- Łańcuch: napięcia się sumują — $U_{oc}$ przy najniższej temperaturze < napięcie maksymalne falownika
- Diody bocznikujące — zacienienie tworzy wiele maksimów charakterystyki P(U)

## MPPT i przetwornice ([32.04](../modules/32-fotowoltaika-i-magazyny-energii/04-mppt-i-przetwornice-pv.md))

- P&O: krok napięcia w kierunku wzrostu mocy; inkrementalna konduktancja: $\frac{dI}{dU} = -\frac{I}{U}$ w MPP
- Sprawność śledzenia $\eta_{MPPT} = \int P\,dt/\int P_{MPP}\,dt$

## Falowniki sieciowe ([32.05](../modules/32-fotowoltaika-i-magazyny-energii/05-falowniki-sieciowe-i-wymagania-sieci.md))

- Napięcie DC falownika jednofazowego > $\sqrt2U_{sieci}$ (ok. 325 V + zapas)
- Wymagania: zakresy napięcia i częstotliwości, $P(f)$, $Q(U)$, wykrywanie pracy wyspowej (NC RfG, EN 50549)
- Tętnienia mocy 100 Hz w falowniku jednofazowym: kondensator $C = \frac{P}{2\pi f U_{DC}\Delta U}$

## Akumulatory ([32.06](../modules/32-fotowoltaika-i-magazyny-energii/06-akumulatory-litowo-jonowe.md)) ([32.07](../modules/32-fotowoltaika-i-magazyny-energii/07-systemy-zarzadzania-baterii-bms.md))

- Energia $E = Q\cdot U_{nom}$; C-rate $= I/Q$
- Model Thevenina: $U = OCV(SOC) - IR_0 - U_{RC}$
- Licznik kulombów $SOC = SOC_0 - \frac{1}{Q}\int I\,dt$; korekta z OCV w spoczynku
- Balansowanie pasywne: $P = U_{cell}^2/R_{bal}$

## Magazyn w instalacji ([32.08](../modules/32-fotowoltaika-i-magazyny-energii/08-magazyn-energii-w-instalacji.md))

- Autokonsumpcja $= \frac{E_{zużyta\ na\ miejscu}}{E_{produkcja}}$; samowystarczalność $= \frac{E_{zużyta\ na\ miejscu}}{E_{zużycie}}$
- Koszt cyklu $\frac{\text{cena}}{N_{cykli}\cdot E\cdot DoD\cdot\eta}$
