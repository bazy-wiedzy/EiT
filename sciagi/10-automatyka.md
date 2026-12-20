# Ściąga: 10 Podstawy automatyki

> Najważniejsze wzory modułu [10 Automatyka](../modules/10-automatyka/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Modele i schematy ([10.01](../modules/10-automatyka/01-modele-obiektow.md))

- Szeregowo $G = G_1G_2$; równolegle $G_1 + G_2$; pętla ujemna $\frac{G}{1 + GH}$
- Obiekt inercyjny $\frac{K}{Ts + 1}$; z opóźnieniem $\frac{K e^{-sT_0}}{Ts + 1}$; oscylacyjny $\frac{K\omega_0^2}{s^2 + 2\zeta\omega_0s + \omega_0^2}$

## Odpowiedzi i uchyb ([10.02](../modules/10-automatyka/02-odpowiedzi-czasowe-i-uchyb.md))

- Przeregulowanie $M_p = e^{-\pi\zeta/\sqrt{1 - \zeta^2}}$; czas ustalania (2%) $t_s \approx 4/(\zeta\omega_0)$
- Uchyb ustalony na skok: $e_\infty = \frac{1}{1 + K_p}$, $K_p = \lim_{s\to 0}G(s)$; typ 1 — uchyb zerowy

## Stabilność ([10.03](../modules/10-automatyka/03-stabilnosc.md)) ([10.04](../modules/10-automatyka/04-linie-pierwiastkowe.md))

- Kryterium Routha: brak zmian znaku w pierwszej kolumnie
- Zapas wzmocnienia (przy fazie −180°) i zapas fazy (przy wzmocnieniu 0 dB)
- Zapas fazy $\varphi_m$ ↔ tłumienie: $\zeta \approx \varphi_m/100°$ (dla $\varphi_m$ < 70°)
- Linie pierwiastkowe: zaczynają się w biegunach, kończą w zerach

## PID ([10.05](../modules/10-automatyka/05-regulatory-pid.md))

- $u = K_p\left(e + \frac{1}{T_i}\int e\,dt + T_d\frac{de}{dt}\right)$
- Ziegler–Nichols (oscylacje): $K_p = 0\text{,}6K_{kr}$, $T_i = 0\text{,}5T_{kr}$, $T_d = 0\text{,}125T_{kr}$
- Anti-windup: ograniczenie całki przy nasyceniu wyjścia

## Przestrzeń stanów ([10.06](../modules/10-automatyka/06-przestrzen-stanow.md))

- $\dot{\mathbf{x}} = A\mathbf{x} + B\mathbf{u}$, $\mathbf{y} = C\mathbf{x} + D\mathbf{u}$; $G(s) = C(sI - A)^{-1}B + D$
- Sterowalność: $\text{rank}[B, AB, \dots, A^{n-1}B] = n$; obserwowalność analogicznie z $C$
- Sprzężenie od stanu $u = -K\mathbf{x}$: bieguny $\text{eig}(A - BK)$

## Regulacja cyfrowa ([10.07](../modules/10-automatyka/07-regulacja-cyfrowa.md))

- Próbkowanie 10–30 razy szybsze niż pasmo pętli
- Opóźnienie próbkowania i obliczeń zmniejsza zapas fazy o $\omega T_s\cdot\frac{180°}{\pi}$ (pełny okres) 
- PID dyskretny (Euler wstecz): $u[n] = u[n-1] + K_p(e[n] - e[n-1]) + K_i T_s e[n] + \frac{K_d}{T_s}(e[n] - 2e[n-1] + e[n-2])$

## Zastosowania ([10.08](../modules/10-automatyka/08-zastosowania-w-elektronice.md))

- Przetwornica: kompensator typu II/III; PLL: pętla z integratorem; silnik: kaskada prąd–prędkość–położenie
