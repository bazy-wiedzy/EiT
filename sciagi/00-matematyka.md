# Ściąga: 00 Matematyka

> Najważniejsze wzory modułu [00 Matematyka](../modules/00-matematyka/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Liczby zespolone ([00.01](../modules/00-matematyka/01-liczby-zespolone.md))

- Postać algebraiczna i wykładnicza: $z = a + jb = r e^{j\varphi}$, $r = \sqrt{a^2 + b^2}$, $\varphi = \text{atan2}(b, a)$
- Wzór Eulera: $e^{j\varphi} = \cos\varphi + j\sin\varphi$; $\cos\varphi = \frac{e^{j\varphi} + e^{-j\varphi}}{2}$, $\sin\varphi = \frac{e^{j\varphi} - e^{-j\varphi}}{2j}$
- Mnożenie i dzielenie: moduły się mnożą (dzielą), argumenty dodają (odejmują); $z\bar{z} = \lvert z\rvert^2$
- Pierwiastki $n$-tego stopnia: $\sqrt[n]{r}\,e^{j(\varphi + 2k\pi)/n}$, $k = 0, \dots, n - 1$

## Rachunek różniczkowy i całkowy ([00.02](../modules/00-matematyka/02-rachunek-rozniczkowy-i-calkowy.md))

- $(fg)' = f'g + fg'$, $(f/g)' = (f'g - fg')/g^2$, $(f(g(x)))' = f'(g(x))\,g'(x)$
- Taylor: $f(x_0 + h) \approx f(x_0) + f'(x_0)h + \frac12 f''(x_0)h^2$; liniaryzacja w punkcie pracy
- Wartość średnia i skuteczna: $\bar{x} = \frac1T\int_0^T x\,dt$, $X_{RMS} = \sqrt{\frac1T\int_0^T x^2\,dt}$; sinus: $X_{RMS} = X_m/\sqrt2$
- Całkowanie przez części: $\int u\,dv = uv - \int v\,du$

## Równania różniczkowe ([00.03](../modules/00-matematyka/03-rownania-rozniczkowe.md))

- Pierwszego rzędu $\tau\dot{x} + x = K u$: odpowiedź na skok $x(t) = x_\infty + (x_0 - x_\infty)e^{-t/\tau}$
- Drugiego rzędu $\ddot{x} + 2\zeta\omega_0\dot{x} + \omega_0^2 x = \omega_0^2 u$: $\zeta < 1$ — oscylacje o częstości $\omega_d = \omega_0\sqrt{1 - \zeta^2}$; $\zeta = 1$ — tłumienie krytyczne
- Równanie charakterystyczne $s^2 + 2\zeta\omega_0 s + \omega_0^2 = 0$, pierwiastki $s = -\zeta\omega_0 \pm \omega_0\sqrt{\zeta^2 - 1}$

## Algebra liniowa ([00.04](../modules/00-matematyka/04-algebra-liniowa.md))

- Układ $A\mathbf{x} = \mathbf{b}$ ma jednoznaczne rozwiązanie, gdy $\det A \ne 0$; reguła Cramera $x_i = \det A_i / \det A$
- Macierz odwrotna 2×2: $\begin{bmatrix} a & b \\ c & d\end{bmatrix}^{-1} = \frac{1}{ad - bc}\begin{bmatrix} d & -b \\ -c & a\end{bmatrix}$
- Wartości własne: $\det(A - \lambda I) = 0$; $A = V\Lambda V^{-1}$
- Najmniejsze kwadraty: $\hat{\mathbf{x}} = (A^TA)^{-1}A^T\mathbf{b}$

## Szeregi Fouriera i transformata Laplace'a ([00.05](../modules/00-matematyka/05-szeregi-i-transformaty.md))

- Szereg Fouriera: $x(t) = \sum_k c_k e^{jk\omega_0 t}$, $c_k = \frac1T\int_T x(t)e^{-jk\omega_0 t}\,dt$
- Laplace: $\mathcal{L}\{f'\} = sF(s) - f(0^-)$, $\mathcal{L}\{\int f\} = F(s)/s$, $\mathcal{L}\{e^{-at}\} = \frac{1}{s + a}$, $\mathcal{L}\{\sin\omega t\} = \frac{\omega}{s^2 + \omega^2}$
- Twierdzenia graniczne: $f(0^+) = \lim_{s\to\infty} sF(s)$, $f(\infty) = \lim_{s\to 0} sF(s)$ (gdy granica istnieje)

## Prawdopodobieństwo i statystyka ([00.06](../modules/00-matematyka/06-prawdopodobienstwo-i-statystyka.md))

- $E[X] = \sum x_i p_i$, $\text{Var}(X) = E[X^2] - E[X]^2$; dla niezależnych $\text{Var}(X + Y) = \text{Var}X + \text{Var}Y$
- Rozkład normalny: $68\text{,}3\%$ w $\pm\sigma$, $95\text{,}4\%$ w $\pm 2\sigma$, $99\text{,}7\%$ w $\pm 3\sigma$
- Średnia z $N$ pomiarów: odchylenie standardowe średniej $\sigma/\sqrt{N}$
- Rozkład dwumianowy: $P(k) = \binom{n}{k}p^k(1 - p)^{n - k}$; Poissona: $P(k) = \lambda^k e^{-\lambda}/k!$

## Decybele ([00.07](../modules/00-matematyka/07-decybele.md))

- Moc: $10\log_{10}(P_2/P_1)$; napięcie (ta sama impedancja): $20\log_{10}(U_2/U_1)$
- 3 dB ≈ ×2 mocy, 10 dB = ×10, 20 dB = ×100; 6 dB ≈ ×2 napięcia
- dBm: $P[\text{dBm}] = 10\log_{10}(P/1\,\text{mW})$; 0 dBm = 1 mW, 30 dBm = 1 W; w 50 Ω 0 dBm ≈ 0,224 V RMS
- Wzmocnienia i tłumienia w dB się sumują

## Rachunek wektorowy ([00.08](../modules/00-matematyka/08-rachunek-wektorowy.md))

- Iloczyn skalarny $\mathbf{a}\cdot\mathbf{b} = ab\cos\theta$, wektorowy $\lvert\mathbf{a}\times\mathbf{b}\rvert = ab\sin\theta$
- Gradient $\nabla f$, dywergencja $\nabla\cdot\mathbf{F}$, rotacja $\nabla\times\mathbf{F}$
- Twierdzenie Gaussa: $\oint_S \mathbf{F}\cdot d\mathbf{S} = \int_V \nabla\cdot\mathbf{F}\,dV$; Stokesa: $\oint_L \mathbf{F}\cdot d\mathbf{l} = \int_S (\nabla\times\mathbf{F})\cdot d\mathbf{S}$
