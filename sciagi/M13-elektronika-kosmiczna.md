# Ściąga: M13 Elektronika kosmiczna

> Najważniejsze wzory modułu [M13](../masters/M13-elektronika-kosmiczna/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Orbity ([M13.01](../masters/M13-elektronika-kosmiczna/01-orbity-i-srodowisko-kosmiczne.md))

- $T = 2\pi\sqrt{r^3/\mu}$, $v = \sqrt{\mu/r}$, $\mu = 3\text{,}986\cdot 10^{14}$ m³/s²
- Zaćmienie (β = 0): ułamek $\arcsin(R_Z/r)/\pi$
- Precesja węzła $\dot\Omega = -\frac32J_2\sqrt\mu R_Z^2r^{-7/2}\cos i$; heliosynchroniczna: $\dot\Omega$ = 360°/rok
- Zasięg stacji: $\lambda = \arccos\frac{R_Z\cos\varepsilon}{r} - \varepsilon$, $d = \sqrt{r^2 - R_Z^2\cos^2\varepsilon} - R_Z\sin\varepsilon$

## Promieniowanie ([M13.02](../masters/M13-elektronika-kosmiczna/02-promieniowanie-i-jego-skutki.md))

- Ładunek zdeponowany ok. 10 fC/µm na 1 MeV·cm²/mg
- Weibull $\sigma(L) = \sigma_{sat}\left[1 - e^{-((L - L_0)/W)^s}\right]$
- Liczba zdarzeń w teście $N = \sigma\Phi N_{bit}$; margines radiacyjny RDM ≥ 2

## Odporność ([M13.03](../masters/M13-elektronika-kosmiczna/03-projektowanie-odporne-na-promieniowanie.md))

- TMR bez naprawy $3R^2 - 2R^3$ (lepszy tylko dla $R > 0\text{,}5$)
- Błędy nienaprawialne SECDED na dobę $\approx W\frac{(\lambda_wT)^2}{2}\frac{1\,\text{doba}}{T}$

## Zasilanie ([M13.04](../masters/M13-elektronika-kosmiczna/04-zasilanie-satelity.md))

- $P_{sa} = \frac{P_eT_e/X_e + P_dT_d/X_d}{T_d}$
- Bryła obracająca się losowo: średni rzut = 1/4 powierzchni; bateria $C = \frac{P_eT_e}{\eta\,DoD}$

## Termika ([M13.05](../masters/M13-elektronika-kosmiczna/05-kontrola-termiczna.md))

- $\alpha SA_s + \alpha SaFA_a + \varepsilon q_{IR}FA_{IR} + Q = \varepsilon\sigma AT^4 + mc\dot T$
- Płyta oświetlona jednostronnie, promieniująca obiema stronami: $T = \left(\frac{\alpha S}{2\varepsilon\sigma}\right)^{1/4}$

## Łączność ([M13.06](../masters/M13-elektronika-kosmiczna/06-lacznosc-satelitarna.md))

- $C/N_0 = P + G_t - L_{fs} - L + G/T + 228\text{,}6$ dB; $E_b/N_0 = C/N_0 - 10\log_{10}R_b$
- Doppler $f_D = -v_rf/c$ (LEO ok. ±10 kHz przy 437 MHz)
- Ilość danych = przepływność × czas kontaktu × sprawność

## OBC i ADCS ([M13.07](../masters/M13-elektronika-kosmiczna/07-komputer-pokladowy-i-oprogramowanie.md)) ([M13.08](../masters/M13-elektronika-kosmiczna/08-wyznaczanie-i-sterowanie-orientacja.md))

- Dostępność $A = \frac{1}{1 + \lambda t_{rec}}$; CRC-16-CCITT (0x1021, start 0xFFFF)
- Cewka magnetyczna $\boldsymbol\tau = \mathbf{m}\times\mathbf{B}$; B-dot $\mathbf{m} = -k\dot{\mathbf{B}}$
- Gradient grawitacji $\tau = \frac{3\mu}{2r^3}\lvert I_z - I_y\rvert\sin 2\theta$; ciśnienie promieniowania $4\text{,}56\,\mu\text{N/m}^2$
