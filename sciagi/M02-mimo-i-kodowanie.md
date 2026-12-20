# Ściąga: M02 MIMO, kształtowanie wiązki i kodowanie

> Najważniejsze wzory modułu [M02](../masters/M02-mimo-i-kodowanie/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Kanał MIMO ([M02.01](../masters/M02-mimo-i-kodowanie/01-kanal-mimo-i-pojemnosc.md))

- $\mathbf{y} = H\mathbf{x} + \mathbf{n}$; pojemność $C = \log_2\det\left(I + \frac{\rho}{N_t}HH^H\right) = \sum_i\log_2\left(1 + \frac{\rho}{N_t}\sigma_i^2\right)$
- Wypełnianie wodą (znany kanał): $P_i = (\mu - N_0/\sigma_i^2)^+$
- Przy dużym SNR pojemność rośnie jak $\min(N_t, N_r)\log_2 SNR$

## Zróżnicowanie ([M02.02](../masters/M02-mimo-i-kodowanie/02-zroznicowanie-i-alamouti.md))

- MRC: $SNR = \sum SNR_i$; rząd zróżnicowania $L$: BER $\propto SNR^{-L}$
- Alamouti (2×1): pełne zróżnicowanie 2, szybkość 1 symbol na kanał

## Detekcja MIMO ([M02.03](../masters/M02-mimo-i-kodowanie/03-multipleksacja-i-detekcja.md))

- ZF $W = (H^HH)^{-1}H^H$; MMSE $W = (H^HH + \sigma^2I)^{-1}H^H$; ML — przegląd $M^{N_t}$ kombinacji

## Szyki i estymacja kierunku ([M02.04](../masters/M02-mimo-i-kodowanie/04-szyki-i-ksztaltowanie-wiazki.md))

- Wektor sterujący ULA $a_n = e^{-j2\pi nd\sin\theta/\lambda}$; $d \le \lambda/2$ — bez listków dyfrakcyjnych
- Szerokość wiązki ok. $\frac{0\text{,}886\lambda}{Nd\cos\theta}$ rad; zysk szyku $10\log_{10}N$
- MVDR $\mathbf{w} = \frac{R^{-1}\mathbf{a}}{\mathbf{a}^HR^{-1}\mathbf{a}}$; MUSIC — podprzestrzeń szumu

## Massive MIMO ([M02.05](../masters/M02-mimo-i-kodowanie/05-massive-mimo.md))

- Prekodowanie MRT $W \propto H^H$, ZF $W \propto H^H(HH^H)^{-1}$; zanieczyszczenie pilotów

## LDPC, kody polarne, granice ([M02.06](../masters/M02-mimo-i-kodowanie/06-kody-ldpc.md)) ([M02.07](../masters/M02-mimo-i-kodowanie/07-kody-polarne.md)) ([M02.08](../masters/M02-mimo-i-kodowanie/08-granice-i-krotkie-bloki.md))

- LLR $L = \ln\frac{P(b = 0)}{P(b = 1)}$; dla BPSK w AWGN $L = 2y/\sigma^2$
- Dekoder min-sum: wiadomość węzła kontrolnego $\prod\text{sign}\cdot\min\lvert L\rvert$
- Kody polarne: kanały spolaryzowane, bity zamrożone; dekodowanie SC i lista SCL z CRC
- Krótkie bloki (aproksymacja normalna): $R \approx C - \sqrt{V/n}\,Q^{-1}(\varepsilon)$
