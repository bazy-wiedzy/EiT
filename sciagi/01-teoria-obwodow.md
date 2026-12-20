# Ściąga: 01 Teoria obwodów

> Najważniejsze wzory modułu [01 Teoria obwodów](../modules/01-teoria-obwodow/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Prawa podstawowe ([01.01](../modules/01-teoria-obwodow/01-pojecia-i-prawa.md))

- Prawo Ohma $U = RI$; moc $P = UI = I^2R = U^2/R$
- Prądowe prawo Kirchhoffa: $\sum I_{wpływające} = \sum I_{wypływające}$; napięciowe: $\sum U = 0$ w oczku
- Szeregowo $R = R_1 + R_2$; równolegle $R = \frac{R_1R_2}{R_1 + R_2}$
- Dzielnik napięcia $U_2 = U\frac{R_2}{R_1 + R_2}$; dzielnik prądu $I_2 = I\frac{R_1}{R_1 + R_2}$
- Kondensator $i = C\frac{du}{dt}$, $W = \frac12 CU^2$; cewka $u = L\frac{di}{dt}$, $W = \frac12 LI^2$

## Metody analizy i twierdzenia ([01.02](../modules/01-teoria-obwodow/02-metody-analizy.md)) ([01.03](../modules/01-teoria-obwodow/03-twierdzenia.md))

- Metoda węzłowa: $G\mathbf{V} = \mathbf{I}$; oczkowa: $R\mathbf{I} = \mathbf{E}$
- Thévenin: $U_{Th} = U_{jałowe}$, $R_{Th} = U_{jałowe}/I_{zwarcia}$; Norton: $I_N = I_{zwarcia}$, $R_N = R_{Th}$
- Superpozycja — tylko w obwodach liniowych (wyłączone źródła: napięciowe zwarte, prądowe rozwarte)
- Dopasowanie na maksimum mocy: $R_L = R_{Th}$, $P_{max} = U_{Th}^2/(4R_{Th})$; dla impedancji $Z_L = Z_{Th}^*$

## Stany nieustalone 1. rzędu ([01.04](../modules/01-teoria-obwodow/04-stany-nieustalone-1-rzedu.md))

- $\tau = RC$ lub $\tau = L/R$; $x(t) = x_\infty + (x_0 - x_\infty)e^{-t/\tau}$
- Po $\tau$ — 63,2% zmiany, po $3\tau$ — 95%, po $5\tau$ — 99,3%
- Czas narastania 10–90%: $t_r \approx 2\text{,}2\tau$; pasmo $f_{3dB} = 1/(2\pi\tau)$, więc $t_r \approx 0\text{,}35/f_{3dB}$
- Napięcie na kondensatorze i prąd cewki są ciągłe

## Obwody RLC ([01.05](../modules/01-teoria-obwodow/05-obwody-2-rzedu.md)) ([01.07](../modules/01-teoria-obwodow/07-rezonans-i-charakterystyki.md))

- Szeregowy: $\omega_0 = 1/\sqrt{LC}$, $\zeta = \frac{R}{2}\sqrt{C/L}$, $Q = \frac{1}{R}\sqrt{L/C} = \frac{1}{2\zeta}$
- Równoległy: $Q = R\sqrt{C/L}$
- Pasmo 3 dB rezonansu: $B = f_0/Q$
- Przepięcie w rezonansie szeregowym: $U_L = U_C = QU$

## Prąd sinusoidalny ([01.06](../modules/01-teoria-obwodow/06-analiza-ac-fazory.md))

- Impedancje: $Z_R = R$, $Z_L = j\omega L$, $Z_C = \frac{1}{j\omega C}$
- Moc pozorna zespolona $S = UI^* = P + jQ$; $P = UI\cos\varphi$, $Q = UI\sin\varphi$, $\lvert S\rvert = UI$ (wartości skuteczne)
- Współczynnik mocy $\cos\varphi = P/\lvert S\rvert$; kompensacja: $Q_C = P(\tan\varphi_1 - \tan\varphi_2)$

## Metoda operatorowa i czwórniki ([01.08](../modules/01-teoria-obwodow/08-laplace-w-obwodach.md)) ([01.09](../modules/01-teoria-obwodow/09-czworniki.md))

- $Z_L(s) = sL$ (ze źródłem $Li(0^-)$), $Z_C(s) = \frac{1}{sC}$ (ze źródłem $u(0^-)/s$)
- Transmitancja $H(s) = U_{wy}(s)/U_{we}(s)$; $s = j\omega$ daje charakterystykę częstotliwościową
- Parametry Z: $\mathbf{U} = Z\mathbf{I}$; Y: $\mathbf{I} = Y\mathbf{U}$; łańcuchowe ABCD — mnoży się je przy połączeniu kaskadowym

## Transformator i trójfaza ([01.10](../modules/01-teoria-obwodow/10-sprzezenia-magnetyczne.md)) ([01.11](../modules/01-teoria-obwodow/11-obwody-trojfazowe.md))

- Idealny transformator: $U_1/U_2 = n$, $I_1/I_2 = 1/n$, impedancja przeniesiona $Z' = n^2 Z$
- Sprzężenie: $M = k\sqrt{L_1L_2}$
- Gwiazda: $U_p = \sqrt3\,U_f$, $I_p = I_f$; trójkąt: $U_p = U_f$, $I_p = \sqrt3\,I_f$
- Moc układu symetrycznego $P = \sqrt3\,U_pI_p\cos\varphi$
