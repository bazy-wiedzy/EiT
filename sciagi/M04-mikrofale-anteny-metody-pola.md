# Ściąga: M04 Technika mikrofalowa i metody pola

> Najważniejsze wzory modułu [M04](../masters/M04-mikrofale-anteny-metody-pola/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Sieci mikrofalowe ([M04.01](../masters/M04-mikrofale-anteny-metody-pola/01-sieci-mikrofalowe.md))

- ABCD linii: $\begin{bmatrix}\cos\beta l & jZ_0\sin\beta l \\ jY_0\sin\beta l & \cos\beta l\end{bmatrix}$; połączenie kaskadowe — iloczyn
- Przejście S → ABCD i odwrotnie; de-embedding: $T_{DUT} = T_A^{-1}T_{zm}T_B^{-1}$

## Rezonatory i filtry ([M04.02](../masters/M04-mikrofale-anteny-metody-pola/02-elementy-rozlozone-i-rezonatory.md)) ([M04.03](../masters/M04-mikrofale-anteny-metody-pola/03-filtry-mikrofalowe.md))

- Rezonator półfalowy $l = \lambda_g/2$; $\frac{1}{Q_L} = \frac{1}{Q_0} + \frac{1}{Q_e}$
- Filtr z prototypu: elementy $g_k$ (Butterworth $g_k = 2\sin\frac{(2k - 1)\pi}{2n}$); współczynniki sprzężenia $k_{i,i+1} = \frac{FBW}{\sqrt{g_ig_{i+1}}}$
- Straty filtra pasmowego ok. $4\text{,}343\sum g_k/(FBW\,Q_0)$ dB

## Dzielniki i sprzęgacze ([M04.04](../masters/M04-mikrofale-anteny-metody-pola/04-dzielniki-i-sprzegacze.md))

- Wilkinson: odcinki $\lambda/4$ o $\sqrt2Z_0$, rezystor $2Z_0$
- Sprzęgacz gałęziowy 90°: gałęzie $Z_0$ i $Z_0/\sqrt2$; sprzężenie $C = 20\log_{10}(1/\lvert S_{31}\rvert)$, kierunkowość $D = 20\log_{10}(\lvert S_{31}\rvert/\lvert S_{41}\rvert)$

## Wzmacniacz mikrofalowy ([M04.05](../masters/M04-mikrofale-anteny-metody-pola/05-wzmacniacz-mikrofalowy.md))

- Wzmocnienie przetwornikowe $G_T = \frac{(1 - \lvert\Gamma_S\rvert^2)\lvert S_{21}\rvert^2(1 - \lvert\Gamma_L\rvert^2)}{\lvert 1 - S_{11}\Gamma_S\rvert^2\lvert 1 - \Gamma_{wy}\Gamma_L\rvert^2}$
- Kryterium $\mu > 1$ (stabilność bezwarunkowa); koła szumowe i koła stałego wzmocnienia

## Anteny łatkowe i szyki ([M04.06](../masters/M04-mikrofale-anteny-metody-pola/06-anteny-latkowe-i-synteza-szykow.md))

- Łatka: $L \approx \frac{c}{2f\sqrt{\varepsilon_{eff}}} - 2\Delta L$
- Czynnik szyku $AF = \sum w_ne^{jnkd\sin\theta}$; Dolph–Czebyszew — równe listki boczne

## FDTD ([M04.07](../masters/M04-mikrofale-anteny-metody-pola/07-metoda-fdtd.md))

- Siatka Yee; warunek Couranta (3D) $\Delta t \le \frac{1}{c\sqrt{1/\Delta x^2 + 1/\Delta y^2 + 1/\Delta z^2}}$
- Rozdzielczość ≥ 10–20 komórek na długość fali; PML jako warunek brzegowy

## Metoda momentów i MES ([M04.08](../masters/M04-mikrofale-anteny-metody-pola/08-metoda-momentow-i-fem.md))

- MoM: $Z\mathbf{I} = \mathbf{V}$ (macierz pełna, $O(N^3)$); MES: macierz rzadka, elementy skończone
