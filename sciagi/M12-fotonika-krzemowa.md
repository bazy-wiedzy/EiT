# Ściąga: M12 Fotonika krzemowa

> Najważniejsze wzory modułu [M12](../masters/M12-fotonika-krzemowa/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Falowody ([M12.01](../masters/M12-fotonika-krzemowa/01-falowody-krzemowe.md))

- $V = \frac{\pi d}{\lambda}\sqrt{n_1^2 - n_2^2}$; falowód płaski jednomodowy dla $V < \pi/2$
- $n_g = n_{eff} - \lambda\frac{dn_{eff}}{d\lambda}$; opóźnienie $\tau = n_gL/c$

## Sprzęganie ([M12.02](../masters/M12-fotonika-krzemowa/02-sprzeganie-swiatla.md))

- Okres siatki $\Lambda = \frac{\lambda}{n_{eff} - n_{otocz}\sin\theta}$
- Dopasowanie wiązek gaussowskich $\eta = \left(\frac{2w_1w_2}{w_1^2 + w_2^2}\right)^2e^{-\frac{2x_0^2}{w_1^2 + w_2^2}}$

## Elementy pasywne ([M12.03](../masters/M12-fotonika-krzemowa/03-elementy-pasywne.md))

- Sprzęgacz kierunkowy: moc sprzężona $\sin^2\kappa L$
- MZI/pierścień: $FSR = \frac{\lambda^2}{n_gL}$; $Q = \lambda/\text{FWHM}$, finesse $F = FSR/\text{FWHM}$
- Sprzężenie krytyczne $r = a$; przesunięcie termiczne pierścienia ok. 60–80 pm/K

## Modulatory ([M12.04](../masters/M12-fotonika-krzemowa/04-modulatory.md))

- Soref–Bennett (1550 nm): $\Delta n = -8\text{,}8\cdot 10^{-22}\Delta N - 8\text{,}5\cdot 10^{-18}\Delta P^{0\text{,}8}$
- $V_\pi L$ modulatorów zubożeniowych 1,5–3 V·cm; energia $\approx CV^2/4$ na bit
- Czas życia fotonów $\tau = \frac{Q\lambda}{2\pi c}$

## Fotodetektory i odbiorniki ([M12.05](../masters/M12-fotonika-krzemowa/05-fotodetektory-i-odbiorniki.md))

- $R = \eta\frac{\lambda[\mu\text{m}]}{1\text{,}24}$ A/W; $BER = \frac12\text{erfc}(Q/\sqrt2)$, $Q = \frac{R\cdot OMA}{2\sigma}$
- PAM4: kara ok. 4,8 dB względem NRZ; FEC KP4 — próg BER ok. $2\text{,}4\cdot 10^{-4}$

## Budżet łącza i lasery ([M12.06](../masters/M12-fotonika-krzemowa/06-lasery-integracja-i-budzet-lacza.md))

- $OMA = 2P_{śr}\frac{ER - 1}{ER + 1}$; zapas = OMA − czułość
- Energia na bit $E_b = P_{całk}/R_b$; moc lasera elektryczna = optyczna / sprawność ściany

## Centra danych i obliczenia ([M12.07](../masters/M12-fotonika-krzemowa/07-lacza-optyczne-w-centrach-danych.md)) ([M12.08](../masters/M12-fotonika-krzemowa/08-projektowanie-i-obliczenia-fotoniczne.md))

- Moc optyki = przepustowość × pJ/bit (102,4 Tb/s × 5 pJ/b = 512 W)
- Siatka MZI $N\times N$: $N(N - 1)/2$ interferometrów; wierność $F = \left\lvert\text{tr}(U_0^\dagger U)/N\right\rvert^2$
- Przesuwnik termiczny $\frac{d\varphi}{dT} = \frac{2\pi L}{\lambda}\frac{dn}{dT}$, $\frac{dn}{dT} \approx 1\text{,}8\cdot 10^{-4}$ 1/K
