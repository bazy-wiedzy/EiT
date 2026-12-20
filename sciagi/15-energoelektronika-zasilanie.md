# Ściąga: 15 Energoelektronika i zasilanie

> Najważniejsze wzory modułu [15 Energoelektronika i zasilanie](../modules/15-energoelektronika-zasilanie/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Zasilacze liniowe ([15.01](../modules/15-energoelektronika-zasilanie/01-zasilacze-liniowe-i-ldo.md))

- Straty $P = (U_{we} - U_{wy})I + U_{we}I_q$; sprawność $\approx U_{wy}/U_{we}$
- PSRR — tłumienie tętnień zasilania

## Buck ([15.02](../modules/15-energoelektronika-zasilanie/02-przetwornica-buck.md))

- CCM: $U_{wy} = DU_{we}$
- Tętnienia prądu $\Delta I_L = \frac{(U_{we} - U_{wy})D}{Lf_{sw}}$
- Tętnienia napięcia (kondensator idealny) $\Delta U = \frac{\Delta I_L}{8f_{sw}C}$; z ESR: $+\Delta I_L\cdot ESR$
- Prąd skuteczny kondensatora wejściowego $I_{Cin} \approx I_{wy}\sqrt{D(1 - D)}$

## Boost, buck-boost, pompy ([15.03](../modules/15-energoelektronika-zasilanie/03-boost-buck-boost-pompy.md))

- Boost: $U_{wy} = \frac{U_{we}}{1 - D}$, $\Delta I_L = \frac{U_{we}D}{Lf_{sw}}$, $\Delta U = \frac{I_{wy}D}{f_{sw}C}$
- Buck-boost (odwracający): $U_{wy} = -\frac{D}{1 - D}U_{we}$
- Granica DCM: $I_{wy} < \Delta I_L/2$ (buck)

## Straty i dobór elementów ([15.04](../modules/15-energoelektronika-zasilanie/04-elementy-straty-sprawnosc.md))

- Przewodzenie $I_{RMS}^2R_{DS,on}$; przełączanie $\frac12U I(t_r + t_f)f_{sw}$; $\frac12C_{oss}U^2f_{sw}$
- Dioda: $U_FI_{śr}$; cewka: $I_{RMS}^2R_{DC}$ + straty rdzenia
- Energia cewki $\frac12LI_{pk}^2$ — nie może nasycić rdzenia

## Przetwornice izolowane ([15.05](../modules/15-energoelektronika-zasilanie/05-przetwornice-izolowane.md))

- Flyback (CCM): $U_{wy} = U_{we}\frac{D}{1 - D}\frac{N_s}{N_p}$; napięcie na kluczu $U_{we} + \frac{N_p}{N_s}U_{wy}$ + przepięcie od rozproszenia
- Forward: $U_{wy} = DU_{we}\frac{N_s}{N_p}$, wymaga rozmagnesowania rdzenia ($D < 0\text{,}5$ przy uzwojeniu 1:1)

## Sterowanie i kompensacja ([15.06](../modules/15-energoelektronika-zasilanie/06-sterowanie-i-kompensacja.md))

- Buck w trybie napięciowym: podwójny biegun LC $f_0 = \frac{1}{2\pi\sqrt{LC}}$, zero ESR $f_{ESR} = \frac{1}{2\pi ESR\,C}$
- Boost: zero w prawej półpłaszczyźnie $f_{RHP} = \frac{(1 - D)^2R}{2\pi L}$ — pasmo pętli poniżej ok. $f_{RHP}/5$
- Pasmo pętli typowo $f_{sw}/10$–$f_{sw}/5$; zapas fazy ≥ 45°
- Tryb prądowy: kompensacja nachylenia przy $D > 0\text{,}5$

## Termika i układ płytki ([15.07](../modules/15-energoelektronika-zasilanie/07-termika-plytka-emi.md))

- $T_j = T_a + P R_{th,ja}$; pętle o dużym $di/dt$ jak najmniejsze
- Indukcyjność pętli ok. 1 nH/mm — przepięcie $L\,di/dt$

## Baterie i falowniki ([15.08](../modules/15-energoelektronika-zasilanie/08-baterie-i-falowniki.md))

- Czas pracy $t = C\cdot U\cdot\eta/P$; Li-ion: ładowanie CC/CV do 4,2 V (typowo)
- Falownik PWM: amplituda podstawowej $U_1 = m\frac{U_{DC}}{2}$ (sinusoidalna PWM, $m \le 1$)
