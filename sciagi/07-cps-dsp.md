# Ściąga: 07 Cyfrowe przetwarzanie sygnałów

> Najważniejsze wzory modułu [07 CPS / DSP](../modules/07-cps-dsp/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Przetwarzanie A/C ([07.01](../modules/07-cps-dsp/01-przetwarzanie-ac.md))

- Krok kwantyzacji $\Delta = U_{FS}/2^N$; szum kwantyzacji $\sigma^2 = \Delta^2/12$
- SNR idealnego przetwornika (pełny sinus): $6\text{,}02N + 1\text{,}76$ dB
- Nadpróbkowanie o $K$: zysk $10\log_{10}K$ dB (bez kształtowania szumu)

## DFT i FFT ([07.02](../modules/07-cps-dsp/02-dft-i-fft.md))

- $X[k] = \sum_{n=0}^{N-1}x[n]e^{-j2\pi kn/N}$; rozdzielczość $\Delta f = f_s/N$
- FFT: ok. $\frac{N}{2}\log_2 N$ mnożeń zespolonych zamiast $N^2$
- Sinus o amplitudzie $A$ trafiający w prążek: $\lvert X[k]\rvert = AN/2$

## Okna ([07.03](../modules/07-cps-dsp/03-okna-i-analiza-widmowa.md))

- Prostokątne: listek boczny −13 dB, najwęższy listek główny
- Hann: −31 dB, ENBW 1,5 prążka; Hamming: −43 dB; Blackman-Harris: −92 dB
- Strata przecieku (scalloping) dla prostokątnego do 3,9 dB, dla Hanna 1,4 dB

## Filtry FIR ([07.04](../modules/07-cps-dsp/04-filtry-fir.md))

- $y[n] = \sum_{k=0}^{M}b_kx[n - k]$; symetryczne współczynniki → faza liniowa, opóźnienie $M/2$ próbek
- Szacowanie rzędu (Kaiser/Harris): $N \approx \frac{A_{dB}}{22\,\Delta f/f_s}$
- Metoda okien: $h[n] = h_{ideal}[n]\,w[n]$; projekt optymalny — Parks–McClellan

## Filtry IIR ([07.05](../modules/07-cps-dsp/05-filtry-iir.md))

- $H(z) = \frac{\sum b_kz^{-k}}{1 + \sum a_kz^{-k}}$
- Transformacja biliniowa $s = \frac{2}{T}\frac{1 - z^{-1}}{1 + z^{-1}}$ z predystorsją $\omega_a = \frac{2}{T}\tan\frac{\omega_dT}{2}$
- Filtr 1. rzędu (wygładzanie wykładnicze) $y[n] = y[n-1] + \alpha(x[n] - y[n-1])$

## Realizacja ([07.06](../modules/07-cps-dsp/06-realizacja-filtrow.md))

- Format Q$m$.$n$: zakres $[-2^m, 2^m - 2^{-n}]$, rozdzielczość $2^{-n}$
- IIR wyższego rzędu realizuje się jako kaskadę sekcji 2. rzędu (biquad)
- Iloczyn dwóch liczb Q15 to Q30 — przesunięcie o 15 bitów

## Zmiana częstotliwości próbkowania ([07.07](../modules/07-cps-dsp/07-zmiana-czestotliwosci-probkowania.md))

- Decymacja o $M$: filtr dolnoprzepustowy do $f_s/(2M)$, potem co $M$-ta próbka
- Interpolacja o $L$: wstawienie $L - 1$ zer, filtr, wzmocnienie $L$
- Filtry polifazowe i CIC (CIC: wzmocnienie $(RM)^N$)

## Zastosowania ([07.08](../modules/07-cps-dsp/08-zastosowania.md))

- Algorytm Goertzla: $s[n] = x[n] + 2\cos(2\pi k/N)s[n-1] - s[n-2]$
- LMS: $\mathbf{w}_{n+1} = \mathbf{w}_n + \mu e[n]\mathbf{x}_n$, stabilność dla $0 < \mu < 2/(\lambda_{max})$
