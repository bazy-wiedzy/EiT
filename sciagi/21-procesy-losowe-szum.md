# Ściąga: 21 Procesy losowe i szum

> Najważniejsze wzory modułu [21 Procesy losowe i szum](../modules/21-procesy-losowe-szum/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Zmienne i procesy losowe ([21.01](../modules/21-procesy-losowe-szum/01-zmienne-i-wektory-losowe.md)) ([21.02](../modules/21-procesy-losowe-szum/02-procesy-losowe.md))

- Rozkład normalny $f(x) = \frac{1}{\sigma\sqrt{2\pi}}e^{-(x - \mu)^2/(2\sigma^2)}$; suma niezależnych — wariancje się sumują
- Stacjonarność w szerokim sensie: stała średnia, $R(\tau)$ zależy tylko od $\tau$

## Autokorelacja i widmo ([21.03](../modules/21-procesy-losowe-szum/03-autokorelacja-i-widmo-mocy.md)) ([21.04](../modules/21-procesy-losowe-szum/04-procesy-w-ukladach-liniowych.md))

- $S(f) = \int R(\tau)e^{-j2\pi f\tau}d\tau$; moc $= R(0) = \int S(f)df$
- Przez układ LTI: $S_y = \lvert H\rvert^2S_x$
- Pasmo szumowe równoważne $B_n = \frac{1}{\lvert H_0\rvert^2}\int_0^\infty\lvert H(f)\rvert^2df$; filtr RC: $B_n = \frac{\pi}{2}f_{3dB}$

## Estymacja widma ([21.05](../modules/21-procesy-losowe-szum/05-estymacja-widma.md))

- Periodogram: wariancja nie maleje z długością — uśrednianie (Welch): wariancja ~ $1/K$ segmentów
- Rozdzielczość $f_s/N_{seg}$ × ENBW okna

## Szum w układach ([21.06](../modules/21-procesy-losowe-szum/06-szum-w-ukladach-elektronicznych.md))

- Termiczny $\overline{u_n^2} = 4kTRB$ (1 kΩ: ok. 4 nV/√Hz w 300 K); $kT/C$ na kondensatorze: $\sqrt{kT/C}$
- Śrutowy $\overline{i_n^2} = 2qIB$
- 1/f: $S(f) = K/f$; częstotliwość narożna $f_c$
- Wzmacniacz: szum wejściowy $e_n^2 + (i_nR_s)^2 + 4kTR_s$; współczynnik szumu $F = 1 + \frac{e_n^2 + i_n^2R_s^2}{4kTR_s}$

## Szum w systemach cyfrowych ([21.07](../modules/21-procesy-losowe-szum/07-szum-w-systemach-cyfrowych.md))

- Kwantyzacja $\Delta^2/12$; jitter zegara ogranicza SNR: $SNR = -20\log_{10}(2\pi f\sigma_t)$

## Szum wąskopasmowy i procesy punktowe ([21.08](../modules/21-procesy-losowe-szum/08-szum-waskopasmowy-i-procesy-punktowe.md))

- Obwiednia szumu gaussowskiego — rozkład Rayleigha; z sygnałem — Rice'a
- Proces Poissona: liczba zdarzeń w czasie $T$ ma wariancję $\lambda T$
