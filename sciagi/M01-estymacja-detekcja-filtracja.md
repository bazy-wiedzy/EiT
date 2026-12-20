# Ściąga: M01 Detekcja, estymacja i filtracja optymalna

> Najważniejsze wzory modułu [M01](../masters/M01-estymacja-detekcja-filtracja/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Detekcja ([M01.01](../masters/M01-estymacja-detekcja-filtracja/01-teoria-detekcji.md))

- Test Neymana–Pearsona: $\Lambda(\mathbf{x}) = \frac{p(\mathbf{x}\mid H_1)}{p(\mathbf{x}\mid H_0)} \gtrless \gamma$ przy zadanym $P_{FA}$
- Znany sygnał w szumie białym: $P_D = Q\left(Q^{-1}(P_{FA}) - \sqrt{2E/N_0}\right)$
- Filtr dopasowany $h(t) = s(T - t)$, $SNR_{max} = 2E/N_0$

## Estymacja i granica Craméra–Rao ([M01.02](../masters/M01-estymacja-detekcja-filtracja/02-estymacja-i-crlb.md)) ([M01.03](../masters/M01-estymacja-detekcja-filtracja/03-ml-i-najmniejsze-kwadraty.md))

- $\text{var}(\hat\theta) \ge \frac{1}{I(\theta)}$, $I(\theta) = -E\left[\frac{\partial^2\ln p}{\partial\theta^2}\right]$
- Średnia z $N$ próbek w szumie $\sigma^2$: CRB $= \sigma^2/N$; częstotliwość sinusa: $\text{var}(\hat f) \ge \frac{12}{(2\pi)^2\,SNR\,N(N^2 - 1)}$ (w jednostkach $f_s$)
- Najmniejsze kwadraty $\hat{\boldsymbol\theta} = (H^TH)^{-1}H^T\mathbf{x}$; ważone $(H^TWH)^{-1}H^TW\mathbf{x}$

## Estymacja bayesowska ([M01.04](../masters/M01-estymacja-detekcja-filtracja/04-estymacja-bayesowska.md))

- MMSE: $\hat\theta = E[\theta\mid\mathbf{x}]$; MAP: $\arg\max p(\theta\mid\mathbf{x})$
- LMMSE: $\hat{\boldsymbol\theta} = \bar{\boldsymbol\theta} + C_{\theta x}C_{xx}^{-1}(\mathbf{x} - \bar{\mathbf{x}})$
- Gaussowski: $\hat\theta = \frac{\sigma_\theta^2}{\sigma_\theta^2 + \sigma^2/N}\bar{x} + \frac{\sigma^2/N}{\sigma_\theta^2 + \sigma^2/N}\mu_\theta$

## Filtr Wienera ([M01.05](../masters/M01-estymacja-detekcja-filtracja/05-filtr-wienera.md))

- Równania Wienera–Hopfa $R\mathbf{w} = \mathbf{p}$; w dziedzinie częstotliwości $H = \frac{S_{s}}{S_s + S_n}$

## Filtry adaptacyjne ([M01.06](../masters/M01-estymacja-detekcja-filtracja/06-filtry-adaptacyjne.md))

- LMS $\mathbf{w} \leftarrow \mathbf{w} + \mu e\mathbf{x}$; NLMS $\mu_n = \frac{\tilde\mu}{\epsilon + \lVert\mathbf{x}\rVert^2}$, $0 < \tilde\mu < 2$
- Niedopasowanie LMS $M \approx \frac{\mu}{2}\text{tr}(R)$
- RLS: współczynnik zapominania $\lambda$ (pamięć ok. $1/(1 - \lambda)$ próbek)

## Filtr Kalmana ([M01.07](../masters/M01-estymacja-detekcja-filtracja/07-filtr-kalmana.md)) ([M01.08](../masters/M01-estymacja-detekcja-filtracja/08-nieliniowe-filtry-i-fuzja.md))

- Predykcja: $\hat{\mathbf{x}}^- = F\hat{\mathbf{x}} + B\mathbf{u}$, $P^- = FPF^T + Q$
- Korekta: $K = P^-H^T(HP^-H^T + R)^{-1}$, $\hat{\mathbf{x}} = \hat{\mathbf{x}}^- + K(\mathbf{z} - H\hat{\mathbf{x}}^-)$, $P = (I - KH)P^-$
- EKF — jakobiany $F = \partial f/\partial\mathbf{x}$, $H = \partial h/\partial\mathbf{x}$; UKF — punkty sigma
