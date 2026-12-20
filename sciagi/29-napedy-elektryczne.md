# Ściąga: 29 Napędy elektryczne

> Najważniejsze wzory modułu [29 Napędy elektryczne](../modules/29-napedy-elektryczne/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Podstawy napędu ([29.01](../modules/29-napedy-elektryczne/01-podstawy-napedu-elektrycznego.md))

- $J\frac{d\omega}{dt} = T_m - T_L$; moc $P = T\omega$; $n[\text{obr/min}] = \frac{60\omega}{2\pi}$
- Przekładnia $i$: bezwładność obciążenia widziana przez silnik $J_L/i^2$; dopasowanie $i_{opt} = \sqrt{J_L/J_m}$

## Silnik prądu stałego ([29.02](../modules/29-napedy-elektryczne/02-silnik-pradu-stalego.md))

- $U = RI + L\frac{dI}{dt} + k_e\omega$, $T = k_tI$, $k_t = k_e$ (jednostki SI)
- Prędkość biegu jałowego $\omega_0 = U/k_e$, moment rozruchowy $k_tU/R$
- Stała elektromechaniczna $\tau_m = \frac{JR}{k_ek_t}$

## Krokowy ([29.03](../modules/29-napedy-elektryczne/03-silnik-krokowy.md))

- Krok $360°/(\text{liczba kroków})$; mikrokrokowanie — prądy sinusoidalne w fazach
- Moment maleje z prędkością (indukcyjność ogranicza narastanie prądu, $\tau = L/R$)

## BLDC i PMSM ([29.04](../modules/29-napedy-elektryczne/04-silnik-bldc.md)) ([29.06](../modules/29-napedy-elektryczne/06-pmsm-i-sterowanie-wektorowe.md))

- Prędkość elektryczna $\omega_e = p\,\omega_m$ ($p$ — liczba par biegunów)
- Transformacja Clarke: $i_\alpha = i_a$, $i_\beta = \frac{i_a + 2i_b}{\sqrt3}$; Parka: $i_d = i_\alpha\cos\theta + i_\beta\sin\theta$, $i_q = -i_\alpha\sin\theta + i_\beta\cos\theta$
- Moment PMSM $T = \frac32p\left[\psi_mi_q + (L_d - L_q)i_di_q\right]$
- Regulatory prądu PI: pasmo z $K_p = \omega_cL$, $K_i = \omega_cR$

## Indukcyjny ([29.05](../modules/29-napedy-elektryczne/05-silnik-indukcyjny.md))

- Prędkość synchroniczna $n_s = \frac{60f}{p}$; poślizg $s = \frac{n_s - n}{n_s}$
- Sterowanie U/f = const (strumień stały)

## Czujniki i falownik ([29.07](../modules/29-napedy-elektryczne/07-czujniki-polozenia-i-predkosci.md)) ([29.08](../modules/29-napedy-elektryczne/08-falownik-i-praktyka-napedu.md))

- Enkoder $N$ impulsów/obrót, dekodowanie ×4: rozdzielczość $360°/(4N)$; prędkość metodą M (zliczanie) lub T (pomiar okresu)
- Czas martwy powoduje błąd napięcia $\Delta U \approx U_{DC}t_df_{sw}$
- Hamowanie: rezystor hamujący lub zwrot energii; zabezpieczenie nadprądowe < kilka µs
