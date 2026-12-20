# Ściąga: 20 Metody numeryczne

> Najważniejsze wzory modułu [20 Metody numeryczne](../modules/20-metody-numeryczne/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Arytmetyka zmiennoprzecinkowa ([20.01](../modules/20-metody-numeryczne/01-arytmetyka-i-bledy.md))

- Epsilon maszynowy: float32 $2^{-23} \approx 1\text{,}19\cdot 10^{-7}$, float64 $2^{-52} \approx 2\text{,}22\cdot 10^{-16}$
- Odejmowanie bliskich liczb — utrata cyfr znaczących; uwarunkowanie $\kappa = \lvert x f'(x)/f(x)\rvert$

## Równania nieliniowe ([20.02](../modules/20-metody-numeryczne/02-rownania-nieliniowe.md))

- Bisekcja: błąd po $n$ krokach $(b - a)/2^n$
- Newton: $x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)}$ — zbieżność kwadratowa blisko pierwiastka
- Sieczne: $x_{n+1} = x_n - f(x_n)\frac{x_n - x_{n-1}}{f(x_n) - f(x_{n-1})}$

## Układy liniowe ([20.03](../modules/20-metody-numeryczne/03-uklady-rownan-liniowych.md))

- Eliminacja Gaussa / rozkład LU: $O(n^3)$; z wyborem elementu głównego
- Błąd względny rozwiązania ≤ $\kappa(A)\cdot$ błąd względny danych; $\kappa(A) = \lVert A\rVert\lVert A^{-1}\rVert$
- Metody iteracyjne (Jacobi, Gauss–Seidel) — dla macierzy rzadkich

## Interpolacja i aproksymacja ([20.04](../modules/20-metody-numeryczne/04-interpolacja-i-aproksymacja.md))

- Lagrange: $p(x) = \sum y_i\prod_{j\ne i}\frac{x - x_j}{x_i - x_j}$; efekt Rungego przy równoodległych węzłach
- Splajny sześcienne — gładkie, bez oscylacji
- Najmniejsze kwadraty: $\hat{\boldsymbol{\theta}} = (X^TX)^{-1}X^T\mathbf{y}$

## Różniczkowanie i całkowanie ([20.05](../modules/20-metody-numeryczne/05-rozniczkowanie-i-calkowanie.md))

- Różnica centralna $f'(x) \approx \frac{f(x + h) - f(x - h)}{2h}$, błąd $O(h^2)$
- Trapezy: błąd $O(h^2)$; Simpson: $\frac{h}{3}(f_0 + 4f_1 + f_2)$, błąd $O(h^4)$

## Równania różniczkowe ([20.06](../modules/20-metody-numeryczne/06-rownania-rozniczkowe-zwyczajne.md))

- Euler jawny $y_{n+1} = y_n + hf(t_n, y_n)$ — stabilny dla $\lvert 1 + h\lambda\rvert \le 1$
- Euler niejawny — stabilny dla każdego $h$ przy $\lambda < 0$ (układy sztywne)
- RK4: błąd globalny $O(h^4)$

## SPICE ([20.07](../modules/20-metody-numeryczne/07-jak-dziala-spice.md))

- Zmodyfikowana analiza węzłowa (MNA); nieliniowości — Newton z linearyzacją (model zastępczy $g_{eq}$, $I_{eq}$)
- Analiza czasowa: kondensator jako model zastępczy z metody trapezów: $G_{eq} = 2C/h$

## Optymalizacja ([20.08](../modules/20-metody-numeryczne/08-optymalizacja-i-dopasowanie.md))

- Gradient prosty $\mathbf{x}_{k+1} = \mathbf{x}_k - \alpha\nabla f$; Gauss–Newton i Levenberg–Marquardt do dopasowania modeli
- Dopasowanie nieliniowe: `scipy.optimize.curve_fit` (skalować parametry do podobnych rzędów)
