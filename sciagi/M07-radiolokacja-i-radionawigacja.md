# Ściąga: M07 Radiolokacja i radionawigacja

> Najważniejsze wzory modułu [M07](../masters/M07-radiolokacja-i-radionawigacja/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Równanie radarowe ([M07.01](../masters/M07-radiolokacja-i-radionawigacja/01-rownanie-radarowe.md))

- $P_r = \frac{P_tG^2\lambda^2\sigma}{(4\pi)^3R^4L}$; $SNR = \frac{P_tG^2\lambda^2\sigma\tau}{(4\pi)^3R^4kT_sL}$ (impuls o czasie $\tau$)
- Zasięg ∝ $(P_t)^{1/4}$; całkowanie $N$ impulsów koherentne: zysk $N$

## Kompresja impulsu ([M07.02](../masters/M07-radiolokacja-i-radionawigacja/02-kompresja-impulsu.md))

- Rozdzielczość odległości $\Delta R = \frac{c}{2B}$; zysk kompresji $B\tau$
- Chirp LFM: sprzężenie odległość–Doppler w funkcji nieoznaczoności

## Doppler i MTI ([M07.03](../masters/M07-radiolokacja-i-radionawigacja/03-doppler-i-przetwarzanie-impulsowo-dopplerowskie.md))

- $f_D = \frac{2v_r}{\lambda}$; prędkość niejednoznaczna $v_{max} = \frac{\lambda PRF}{4}$; zasięg jednoznaczny $R_{max} = \frac{c}{2PRF}$
- Rozdzielczość prędkości $\Delta v = \frac{\lambda}{2T_{CPI}}$

## FMCW ([M07.04](../masters/M07-radiolokacja-i-radionawigacja/04-radar-fmcw.md))

- Częstotliwość dudnień $f_b = \frac{2RS}{c}$, $S = B/T_c$; $R_{max} = \frac{f_{s}c}{4S}$ (próbkowanie zespolone: $\frac{f_sc}{2S}$)
- Prędkość z fazy między chirpami $v = \frac{\lambda\Delta\varphi}{4\pi T_c}$

## CFAR i śledzenie ([M07.05](../masters/M07-radiolokacja-i-radionawigacja/05-detekcja-cfar-i-sledzenie.md))

- CA-CFAR: próg $T = \alpha\hat P_n$, $\alpha = N(P_{FA}^{-1/N} - 1)$
- Filtr alfa-beta / Kalman dla stałej prędkości; bramkowanie i asocjacja

## Kąt przybycia i radar MIMO ([M07.06](../masters/M07-radiolokacja-i-radionawigacja/06-kat-przybycia-i-radar-mimo.md))

- $\theta = \arcsin\frac{\lambda\Delta\varphi}{2\pi d}$; szyk wirtualny $N_tN_r$ elementów
- Rozdzielczość kątowa ok. $\frac{2}{N}$ rad dla $d = \lambda/2$ (przy osi szyku)

## GNSS ([M07.07](../masters/M07-radiolokacja-i-radionawigacja/07-sygnaly-gnss-i-akwizycja.md)) ([M07.08](../masters/M07-radiolokacja-i-radionawigacja/08-pozycjonowanie-gnss-i-radionawigacja.md))

- GPS L1 C/A: 1575,42 MHz, kod 1,023 Mchip/s, okres 1 ms; Doppler do ok. ±5 kHz
- Pseudoodległość $\rho = \lVert\mathbf{r}_s - \mathbf{r}\rVert + c\,\delta t + \varepsilon$; 4 niewiadome → ≥ 4 satelity
- Błąd pozycji ≈ $DOP\cdot\sigma_{UERE}$; $C/N_0$ typowo 35–50 dB·Hz
