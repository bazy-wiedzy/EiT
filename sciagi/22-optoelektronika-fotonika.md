# Ściąga: 22 Optoelektronika i fotonika

> Najważniejsze wzory modułu [22 Optoelektronika i fotonika](../modules/22-optoelektronika-fotonika/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Światło ([22.01](../modules/22-optoelektronika-fotonika/01-swiatlo-i-fotometria.md))

- Energia fotonu $E = hc/\lambda$; $E[\text{eV}] \approx 1240/\lambda[\text{nm}]$
- Strumień świetlny $\Phi_v = 683\,\text{lm/W}\int V(\lambda)\Phi_e(\lambda)d\lambda$
- Natężenie oświetlenia od źródła punktowego $E = \frac{I\cos\theta}{r^2}$

## LED i lasery ([22.02](../modules/22-optoelektronika-fotonika/02-diody-led.md)) ([22.03](../modules/22-optoelektronika-fotonika/03-lasery-polprzewodnikowe.md))

- LED: rezystor $R = (U - U_F)/I_F$; sprawność kwantowa zewnętrzna $\eta = \frac{P/(h\nu)}{I/q}$
- Laser: moc powyżej progu $P = \eta_d\frac{h\nu}{q}(I - I_{th})$
- Odstęp modów rezonatora Fabry'ego–Pérota $\Delta\lambda = \frac{\lambda^2}{2nL}$
- Temperatura progowa: $I_{th}(T) = I_0e^{T/T_0}$

## Fotodetektory ([22.04](../modules/22-optoelektronika-fotonika/04-fotodetektory.md))

- Czułość $R = \frac{\eta q\lambda}{hc} \approx \eta\frac{\lambda[\mu\text{m}]}{1\text{,}24}$ A/W
- Szum śrutowy $i_n = \sqrt{2q(I_{ph} + I_d)B}$; NEP — moc dająca SNR = 1 w 1 Hz
- Pasmo: przelot $f_t \approx 0\text{,}45v/W$, RC $f = 1/(2\pi RC)$

## Wzmacniacz transimpedancyjny ([22.05](../modules/22-optoelektronika-fotonika/05-wzmacniacz-transimpedancyjny.md))

- $U_{wy} = -I_{ph}R_f$; pasmo $f_{3dB} \approx \sqrt{\frac{GBW}{2\pi R_fC_{we}}}$
- Kondensator kompensujący $C_f \approx \sqrt{\frac{C_{we}}{2\pi R_fGBW}}$
- Szum wejściowy: $\frac{4kT}{R_f}$ + $i_n^2$ + $(e_n 2\pi fC_{we})^2$

## Światłowody ([22.06](../modules/22-optoelektronika-fotonika/06-swiatlowody-i-lacze-optyczne.md))

- Apertura numeryczna $NA = \sqrt{n_1^2 - n_2^2}$; jednomodowość $V = \frac{2\pi a}{\lambda}NA < 2\text{,}405$
- Budżet łącza: $P_{nad} - \alpha L - \text{złącza} - \text{zapas} \ge P_{czuł}$

## Transoptory i czujniki ([22.07](../modules/22-optoelektronika-fotonika/07-transoptory-i-izolacja.md)) ([22.08](../modules/22-optoelektronika-fotonika/08-czujniki-optyczne-i-obrazowe.md))

- CTR $= I_C/I_F$ (maleje z czasem i temperaturą)
- Czujnik obrazu: studnia potencjału (full well), szum odczytu, zakres dynamiki $20\log_{10}(N_{full}/\sigma_{odczyt})$; szum śrutowy fotonów $\sqrt{N}$
