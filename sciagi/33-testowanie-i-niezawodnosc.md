# Ściąga: 33 Testowanie i niezawodność

> Najważniejsze wzory modułu [33 Testowanie i niezawodność](../modules/33-testowanie-i-niezawodnosc/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Podstawy niezawodności ([33.01](../modules/33-testowanie-i-niezawodnosc/01-podstawy-niezawodnosci.md))

- $R(t) = e^{-\lambda t}$, $MTBF = 1/\lambda$; 1 FIT = 1 uszkodzenie na $10^9$ h
- Weibull $R(t) = e^{-(t/\eta)^\beta}$: $\beta < 1$ — wczesne, $\beta = 1$ — losowe, $\beta > 1$ — zużycie
- Po czasie MTBF przeżywa tylko 36,8% egzemplarzy

## Prognozowanie ([33.02](../modules/33-testowanie-i-niezawodnosc/02-prognozowanie-intensywnosci-uszkodzen.md))

- Arrhenius $AF = e^{\frac{E_a}{k}\left(\frac{1}{T_u} - \frac{1}{T_s}\right)}$, $k = 8\text{,}617\cdot 10^{-5}$ eV/K
- Kondensatory elektrolityczne: trwałość ×2 na każde 10 K mniej
- Derating — praca poniżej znamionowych napięć, mocy i temperatur

## Systemy i redundancja ([33.03](../modules/33-testowanie-i-niezawodnosc/03-niezawodnosc-systemow-i-redundancja.md))

- Szeregowo $R = \prod R_i$, $\lambda = \sum\lambda_i$; równolegle $R = 1 - \prod(1 - R_i)$
- 2 z 3: $R = 3R^2 - 2R^3$; dostępność $A = \frac{MTBF}{MTBF + MTTR}$

## Badania przyspieszone ([33.04](../modules/33-testowanie-i-niezawodnosc/04-badania-przyspieszone-i-analiza-weibulla.md))

- Napięcie: $AF = e^{\gamma(U_s - U_u)}$ lub potęgowo; wilgotność (Peck) $AF = \left(\frac{RH_s}{RH_u}\right)^n e^{\frac{E_a}{k}\left(\frac{1}{T_u} - \frac{1}{T_s}\right)}$
- Test bez uszkodzeń: $\lambda_{max} = \frac{\chi^2_{1-\alpha;2}}{2T} = \frac{-\ln\alpha}{T}$ (np. 60% ufności: $0\text{,}92/T$)

## Testowanie produkcyjne ([33.05](../modules/33-testowanie-i-niezawodnosc/05-testowanie-produkcyjne.md)) ([33.06](../modules/33-testowanie-i-niezawodnosc/06-projektowanie-pod-testowalnosc.md))

- Uzysk $Y = e^{-DPU}$; uzysk zbiorczy — iloczyn uzysków etapów
- Pokrycie testu i poziom defektów (Williams–Brown) $DL = 1 - Y^{1 - T}$
- Boundary scan (IEEE 1149.1): TAP z liniami TDI, TDO, TCK, TMS

## FMEA i drzewa uszkodzeń ([33.07](../modules/33-testowanie-i-niezawodnosc/07-fmea-i-drzewa-uszkodzen.md))

- RPN $= S\cdot O\cdot D$ (lub tabela priorytetów działań AP)
- Bramka OR: $P = 1 - \prod(1 - P_i)$; AND: $P = \prod P_i$

## Kwalifikacja i SPC ([33.08](../modules/33-testowanie-i-niezawodnosc/08-kwalifikacja-spc-i-wygrzewanie.md))

- Wskaźniki zdolności $C_p = \frac{USL - LSL}{6\sigma}$, $C_{pk} = \min\left(\frac{USL - \mu}{3\sigma}, \frac{\mu - LSL}{3\sigma}\right)$
- Karta kontrolna: granice $\mu \pm 3\sigma/\sqrt{n}$
