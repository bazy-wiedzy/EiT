# Ściąga: M14 Technika kwantowa

> Najważniejsze wzory modułu [M14](../masters/M14-technika-kwantowa/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Kubit ([M14.01](../masters/M14-technika-kwantowa/01-kubit-i-podstawy-kwantowe.md))

- $\lvert\psi\rangle = \cos\frac\theta2\lvert 0\rangle + e^{j\varphi}\sin\frac\theta2\lvert 1\rangle$; $P(1) = \lvert\beta\rvert^2$
- Rabi: $P_1 = \frac{\Omega^2}{\Omega^2 + \Delta^2}\sin^2\left(\frac{\sqrt{\Omega^2 + \Delta^2}}{2}t\right)$; impuls π: $t = \pi/\Omega$
- $H = \frac{1}{\sqrt2}\begin{bmatrix}1 & 1 \\ 1 & -1\end{bmatrix}$; czystość $\text{tr}(\rho^2)$

## Transmon ([M14.02](../masters/M14-technika-kwantowa/02-kubity-nadprzewodzace.md))

- $H = 4E_C(\hat n - n_g)^2 - E_J\cos\hat\varphi$, $E_C = \frac{e^2}{2C}$, $E_J = \frac{\hbar I_c}{2e}$
- $f_{01} \approx \sqrt{8E_JE_C} - E_C$, $\alpha \approx -E_C$; Ambegaokar–Baratoff $I_cR_N = \frac{\pi\Delta}{2e}$

## Dekoherencja ([M14.03](../masters/M14-technika-kwantowa/03-dekoherencja-i-szum.md))

- $\frac{1}{T_2} = \frac{1}{2T_1} + \frac{1}{T_\varphi}$; populacja termiczna $\frac{1}{1 + e^{hf/kT}}$
- Purcell $T_1 \le \frac{(\Delta/g)^2}{\kappa}$; błąd bramki $\varepsilon \approx \frac{t_g}{3}\left(\frac{1}{T_1} + \frac{1}{T_\varphi}\right)$

## Sterowanie ([M14.04](../masters/M14-technika-kwantowa/04-bramki-i-sterowanie-mikrofalowe.md))

- DRAG: $\Omega_y(t) = -\beta\frac{\dot\Omega_x(t)}{\alpha}$ ($\beta \approx 0\text{,}5$ — błąd fazy, $\beta \approx 1$ — wyciek)

## Kriogenika i odczyt ([M14.05](../masters/M14-technika-kwantowa/05-kriogenika-i-elektronika-sterujaca.md)) ([M14.06](../masters/M14-technika-kwantowa/06-odczyt-i-wzmacniacze-kwantowe.md))

- $n_{th} = \frac{1}{e^{hf/kT} - 1}$; po tłumiku $n_{wy} = \frac{n_{we}}{A} + \left(1 - \frac1A\right)n_{th}(T)$
- Granica kwantowa wzmacniacza $T_n \ge \frac{hf}{2k}$; Friis jak w torze RF
- Błąd odczytu $P_e = \frac12\text{erfc}\frac{SNR}{2\sqrt2}$ + relaksacja $\approx\frac{\tau}{2T_1}$; optimum $2\chi \approx \kappa$

## Algorytmy i korekcja ([M14.07](../masters/M14-technika-kwantowa/07-algorytmy-i-korekcja-bledow.md))

- Grover: $\frac\pi4\sqrt N$ iteracji; kod powtórzeniowy $p_L = \sum_{k > n/2}\binom nkp^k(1 - p)^{n - k}$
- Kod powierzchniowy: $2d^2 - 1$ kubitów, $\varepsilon_d \propto (p/p_{thr})^{(d+1)/2}$ — spadek o Λ na każde $d + 2$

## Komunikacja i kryptografia ([M14.08](../masters/M14-technika-kwantowa/08-komunikacja-kwantowa-i-kryptografia.md))

- BB84: część klucza $r = 1 - 2h(Q)$, próg Q ≈ 11%; atak „przechwyć i wyślij” → QBER 25%
- Grover na kluczu symetrycznym: $2^{n/2}$; PQC: ML-KEM (FIPS 203), ML-DSA (204), SLH-DSA (205)
