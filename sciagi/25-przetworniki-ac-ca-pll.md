# Ściąga: 25 Przetworniki A/C, C/A i PLL

> Najważniejsze wzory modułu [25 Przetworniki A/C–C/A i PLL](../modules/25-przetworniki-ac-ca-pll/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Parametry przetworników ([25.01](../modules/25-przetworniki-ac-ca-pll/01-parametry-przetwornikow.md))

- $SNR_{id} = 6\text{,}02N + 1\text{,}76$ dB; $ENOB = \frac{SINAD - 1\text{,}76}{6\text{,}02}$
- DNL — odchylenie szerokości kodu od 1 LSB; INL — odchylenie charakterystyki od prostej
- Ograniczenie przez jitter: $SNR = -20\log_{10}(2\pi f_{we}\sigma_t)$

## C/A ([25.02](../modules/25-przetworniki-ac-ca-pll/02-przetworniki-ca.md))

- Drabinka R-2R: $U_{wy} = U_{ref}\frac{D}{2^N}$; odpowiedź podtrzymania: $\text{sinc}(f/f_s)$
- Przetwornik prądowy z elementami jednostkowymi: niedopasowanie $\sigma_{I}/I$ ↔ INL

## Flash, potokowe, z przeplotem ([25.03](../modules/25-przetworniki-ac-ca-pll/03-przetworniki-flash-i-potokowe.md))

- Flash $N$ bitów: $2^N - 1$ komparatorów
- Przeplot $M$ kanałów: niedopasowanie przesunięcia, wzmocnienia i opóźnienia daje prążki przy $kf_s/M \pm f_{we}$

## SAR ([25.04](../modules/25-przetworniki-ac-ca-pll/04-przetwornik-sar.md))

- $N$ cykli porównania; kondensatory binarnie ważone, całkowita pojemność $2^NC_u$
- Szum $kT/C$ musi być mniejszy od szumu kwantyzacji: $\sqrt{kT/C} < \frac{U_{FS}}{2^N\sqrt{12}}$

## Sigma-delta ([25.05](../modules/25-przetworniki-ac-ca-pll/05-przetworniki-sigma-delta.md))

- Modulator $L$-tego rzędu, nadpróbkowanie $OSR$: $SQNR \approx 6\text{,}02N + 1\text{,}76 - 10\log_{10}\frac{\pi^{2L}}{2L + 1} + (20L + 10)\log_{10}OSR$
- Kształtowanie szumu: każde podwojenie OSR daje $3(2L + 1)$ dB

## Układ wokół przetwornika ([25.06](../modules/25-przetworniki-ac-ca-pll/06-uklad-wokol-przetwornika.md))

- Ustalenie do $\frac12$ LSB: $t > \tau\ln(2^{N+1})$
- Filtr antyaliasingowy: tłumienie przy $f_s - f_{pasma}$ ≥ zakres dynamiki

## PLL ([25.07](../modules/25-przetworniki-ac-ca-pll/07-petla-pll.md))

- $f_{wy} = Nf_{ref}$; pętla 2. rzędu z pompą ładunku: $\omega_n = \sqrt{\frac{I_{cp}K_{VCO}}{2\pi NC}}$
- Szum w paśmie pętli — od odniesienia ($+20\log_{10}N$), poza pasmem — VCO
- Czas ustalania ok. $\frac{4}{\zeta\omega_n}$

## DDS i syntezery ułamkowe ([25.08](../modules/25-przetworniki-ac-ca-pll/08-synteza-czestotliwosci.md))

- DDS: $f_{wy} = \frac{FTW\cdot f_{clk}}{2^N}$, rozdzielczość $f_{clk}/2^N$
- Obcięcie fazy do $P$ bitów: prążki ok. $-6\text{,}02P$ dBc
- Ułamkowy-N: $N_{eff} = N + K/F$ z modulatorem sigma-delta przesuwającym szum na wysokie częstotliwości
