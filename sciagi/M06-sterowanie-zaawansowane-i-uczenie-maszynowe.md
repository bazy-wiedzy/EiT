# Ściąga: M06 Sterowanie zaawansowane i uczenie maszynowe

> Najważniejsze wzory modułu [M06](../masters/M06-sterowanie-zaawansowane-i-uczenie-maszynowe/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## LQR i LQG ([M06.01](../masters/M06-sterowanie-zaawansowane-i-uczenie-maszynowe/01-lqr-i-lqg.md))

- Koszt $J = \int(\mathbf{x}^TQ\mathbf{x} + \mathbf{u}^TR\mathbf{u})dt$; $K = R^{-1}B^TP$, $A^TP + PA - PBR^{-1}B^TP + Q = 0$
- LQG = LQR + filtr Kalmana (zasada separacji)

## MPC ([M06.02](../masters/M06-sterowanie-zaawansowane-i-uczenie-maszynowe/02-sterowanie-predykcyjne-mpc.md))

- Minimalizacja $\sum_{k=0}^{N-1}(\mathbf{x}_k^TQ\mathbf{x}_k + \mathbf{u}_k^TR\mathbf{u}_k)$ z ograniczeniami; stosuje się tylko pierwszy krok (horyzont przesuwny)

## Sterowanie odporne ([M06.03](../masters/M06-sterowanie-zaawansowane-i-uczenie-maszynowe/03-sterowanie-odporne.md))

- Wrażliwość $S = \frac{1}{1 + L}$, komplementarna $T = \frac{L}{1 + L}$, $S + T = 1$
- Zapas modułu $1/\lVert S\rVert_\infty$; odporna stabilność przy niepewności multiplikatywnej: $\lVert W T\rVert_\infty < 1$

## Sterowanie nieliniowe ([M06.04](../masters/M06-sterowanie-zaawansowane-i-uczenie-maszynowe/04-sterowanie-nieliniowe.md))

- Lapunow: $V > 0$, $\dot V < 0$ → stabilność asymptotyczna
- Sterowanie ślizgowe: powierzchnia $s = \dot e + \lambda e$, $u = u_{eq} - k\,\text{sign}(s)$ (lub nasycenie zamiast sign)

## Identyfikacja ([M06.05](../masters/M06-sterowanie-zaawansowane-i-uczenie-maszynowe/05-identyfikacja-systemow.md))

- ARX: $y[n] = -\sum a_iy[n - i] + \sum b_iu[n - i] + e[n]$ — najmniejsze kwadraty
- Pobudzenie trwale pobudzające (PRBS, szum), walidacja na osobnych danych

## Uczenie maszynowe ([M06.06](../masters/M06-sterowanie-zaawansowane-i-uczenie-maszynowe/06-uczenie-maszynowe-podstawy.md)) ([M06.07](../masters/M06-sterowanie-zaawansowane-i-uczenie-maszynowe/07-sieci-neuronowe.md))

- Regresja logistyczna $p = \sigma(\mathbf{w}^T\mathbf{x} + b)$, entropia krzyżowa $-\sum y\ln p$
- Propagacja wsteczna: $\frac{\partial L}{\partial W^{(l)}} = \boldsymbol\delta^{(l)}\mathbf{a}^{(l-1)T}$, $\boldsymbol\delta^{(l)} = (W^{(l+1)T}\boldsymbol\delta^{(l+1)})\odot f'(\mathbf{z}^{(l)})$
- Spadek gradientu $\mathbf{w} \leftarrow \mathbf{w} - \eta\nabla L$; regularyzacja L2 $\lambda\lVert\mathbf{w}\rVert^2$

## Uczenie ze wzmocnieniem i TinyML ([M06.08](../masters/M06-sterowanie-zaawansowane-i-uczenie-maszynowe/08-uczenie-ze-wzmocnieniem-i-ml-wbudowane.md))

- Q-learning $Q(s, a) \leftarrow Q + \alpha[r + \gamma\max_{a'}Q(s', a') - Q]$
- Kwantyzacja int8: $x \approx s(q - z)$
