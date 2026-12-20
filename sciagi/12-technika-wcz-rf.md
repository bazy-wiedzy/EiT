# Ściąga: 12 Technika w.cz. (RF)

> Najważniejsze wzory modułu [12 Technika w.cz. (RF)](../modules/12-technika-wcz-rf/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Elementy bierne ([12.01](../modules/12-technika-wcz-rf/01-elementy-bierne-wcz.md))

- Rezonans własny kondensatora $f_{SRF} = \frac{1}{2\pi\sqrt{L_{ESL}C}}$; powyżej działa jak cewka
- Dobroć cewki $Q = \omega L/R_s$

## Parametry S ([12.02](../modules/12-technika-wcz-rf/02-parametry-s.md))

- $b_1 = S_{11}a_1 + S_{12}a_2$, $b_2 = S_{21}a_1 + S_{22}a_2$
- Wzmocnienie $\lvert S_{21}\rvert^2$; dopasowanie wejścia $\lvert S_{11}\rvert$; izolacja $\lvert S_{12}\rvert$
- Element bezstratny: $S^\dagger S = I$; odwracalny: $S_{12} = S_{21}$

## Dopasowanie LC ([12.03](../modules/12-technika-wcz-rf/03-dopasowanie-lc.md))

- Obwód L między $R_1 > R_2$: $Q = \sqrt{R_1/R_2 - 1}$, $X_s = QR_2$, $X_p = R_1/Q$
- Pasmo dopasowania ok. $f_0/Q$ — sekcje wielostopniowe poszerzają pasmo

## Szumy ([12.04](../modules/12-technika-wcz-rf/04-szumy.md))

- $F = \frac{SNR_{we}}{SNR_{wy}}$, $NF = 10\log_{10}F$; $T_e = (F - 1)\cdot 290$ K
- Wzór Friisa $F = F_1 + \frac{F_2 - 1}{G_1} + \frac{F_3 - 1}{G_1G_2} + \dots$
- Tłumik w temperaturze 290 K: $F = L$
- Czułość odbiornika $P_{min} = -174 + NF + 10\log_{10}B + SNR_{min}$ [dBm]

## Nieliniowość ([12.05](../modules/12-technika-wcz-rf/05-nieliniowosc.md))

- Punkt kompresji 1 dB; IIP3 ≈ $P_{1dB}$ + ok. 10 dB
- Produkty intermodulacji 3. rzędu: $2f_1 - f_2$, $2f_2 - f_1$; $IIP3 = P_{we} + \frac{\Delta}{2}$ ($\Delta$ — odstęp tonów od IM3 w dB)
- Kaskada: $\frac{1}{IIP3} = \frac{1}{IIP3_1} + \frac{G_1}{IIP3_2} + \dots$ (w jednostkach liniowych)
- Zakres dynamiki bez zniekształceń $SFDR = \frac23(IIP3 - N_{podł})$

## Wzmacniacze ([12.06](../modules/12-technika-wcz-rf/06-wzmacniacze-wcz.md))

- Stabilność bezwarunkowa: $K > 1$ i $\lvert\Delta\rvert < 1$, $\Delta = S_{11}S_{22} - S_{12}S_{21}$
- Sprawność drenu $\eta = P_{wy}/P_{DC}$; PAE $= (P_{wy} - P_{we})/P_{DC}$; klasa B maks. 78,5%
- Optymalna rezystancja obciążenia PA $R_{opt} = \frac{(U_{DD} - U_{knee})^2}{2P_{wy}}$

## Mieszacze i oscylatory ([12.07](../modules/12-technika-wcz-rf/07-mieszacze-i-oscylatory.md))

- Częstotliwość pośrednia $f_{IF} = \lvert f_{RF} - f_{LO}\rvert$; częstotliwość lustrzana $f_{RF} \pm 2f_{IF}$
- Szum fazowy (model Leesona) $L(\Delta f) \approx 10\log_{10}\left[\frac{2FkT}{P_s}\left(1 + \left(\frac{f_0}{2Q\Delta f}\right)^2\right)\right]$
- Jitter z szumu fazowego $\sigma_t = \frac{\sqrt{2\int 10^{L(f)/10}df}}{2\pi f_0}$
- Syntezer PLL: $f_{wy} = N f_{ref}/R$; szum odniesienia rośnie o $20\log_{10}N$

## Filtry i architektury ([12.08](../modules/12-technika-wcz-rf/08-filtry-i-architektury.md))

- Superheterodyna, odbiornik bezpośredniej przemiany (zero-IF: składowa stała, niezrównoważenie IQ), niskie IF
- Tłumienie lustra przy niezrównoważeniu IQ: $IRR \approx \frac{4}{\epsilon^2 + \theta^2}$ ($\epsilon$ — błąd amplitudy, $\theta$ — fazy w rad)
