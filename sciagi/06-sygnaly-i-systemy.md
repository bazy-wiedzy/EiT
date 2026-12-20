# Ściąga: 06 Sygnały i systemy

> Najważniejsze wzory modułu [06 Sygnały i systemy](../modules/06-sygnaly-i-systemy/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Sygnały i układy LTI ([06.01](../modules/06-sygnaly-i-systemy/01-sygnaly.md)) ([06.02](../modules/06-sygnaly-i-systemy/02-uklady-lti-i-splot.md))

- Energia $E = \int\lvert x\rvert^2dt$, moc średnia $P = \lim\frac1T\int_T\lvert x\rvert^2dt$
- Splot $y(t) = \int x(\tau)h(t - \tau)\,d\tau$; dyskretny $y[n] = \sum_k x[k]h[n - k]$
- Stabilność BIBO: $\int\lvert h(t)\rvert dt < \infty$; przyczynowość: $h(t) = 0$ dla $t < 0$

## Szereg i przekształcenie Fouriera ([06.03](../modules/06-sygnaly-i-systemy/03-szereg-fouriera.md)) ([06.04](../modules/06-sygnaly-i-systemy/04-przeksztalcenie-fouriera.md))

- $X(f) = \int x(t)e^{-j2\pi ft}dt$, $x(t) = \int X(f)e^{j2\pi ft}df$
- Pary: prostokąt o szerokości $T$ ↔ $T\,\text{sinc}(fT)$; $\delta(t)$ ↔ 1; $\cos 2\pi f_0t$ ↔ $\frac12[\delta(f - f_0) + \delta(f + f_0)]$
- Własności: przesunięcie $x(t - t_0)$ ↔ $X(f)e^{-j2\pi ft_0}$; modulacja $x(t)e^{j2\pi f_0t}$ ↔ $X(f - f_0)$; splot ↔ iloczyn
- Parseval: $\int\lvert x\rvert^2dt = \int\lvert X\rvert^2df$
- Fala prostokątna (wypełnienie 50%): harmoniczne nieparzyste o amplitudach $\frac{4A}{\pi k}$

## Transmitancja ([06.05](../modules/06-sygnaly-i-systemy/05-transmitancja-i-bieguny.md))

- $H(s) = \frac{B(s)}{A(s)}$; układ ciągły stabilny, gdy bieguny w lewej półpłaszczyźnie
- Biegun rzeczywisty: −20 dB/dek, faza −90°; zero: +20 dB/dek
- Opóźnienie grupowe $\tau_g = -\frac{d\varphi}{d\omega}$

## Próbkowanie ([06.06](../modules/06-sygnaly-i-systemy/06-probkowanie.md))

- Twierdzenie o próbkowaniu: $f_s > 2f_{max}$; widmo powiela się co $f_s$
- Aliasing: składowa $f$ pojawia się przy $\lvert f - kf_s\rvert$
- Rekonstrukcja z podtrzymaniem zerowego rzędu: tłumienie $\text{sinc}(f/f_s)$ (−3,9 dB przy $f_s/2$)

## Układy dyskretne ([06.07](../modules/06-sygnaly-i-systemy/07-czas-dyskretny-i-transformata-z.md))

- $X(z) = \sum x[n]z^{-n}$; opóźnienie o jedną próbkę: $z^{-1}$
- Stabilność: bieguny wewnątrz koła jednostkowego
- Charakterystyka częstotliwościowa: $H(e^{j\omega})$, $\omega = 2\pi f/f_s$

## Sygnały losowe ([06.08](../modules/06-sygnaly-i-systemy/08-sygnaly-losowe.md))

- Autokorelacja $R_x(\tau) = E[x(t)x(t + \tau)]$; gęstość widmowa $S_x(f) = \mathcal{F}\{R_x\}$ (Wiener–Chinczyn)
- Przez układ LTI: $S_y(f) = \lvert H(f)\rvert^2S_x(f)$
- Szum biały o gęstości $N_0/2$ w paśmie $B$: moc $N_0B$
