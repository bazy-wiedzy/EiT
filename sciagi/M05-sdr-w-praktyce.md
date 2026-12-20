# Ściąga: M05 Radio programowalne (SDR)

> Najważniejsze wzory modułu [M05](../masters/M05-sdr-w-praktyce/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Architektura i I/Q ([M05.01](../masters/M05-sdr-w-praktyce/01-architektura-odbiornika-sdr.md)) ([M05.02](../masters/M05-sdr-w-praktyce/02-sygnaly-iq-i-przetwarzanie-wstepne.md))

- Sygnał zespolony $s = I + jQ$; pasmo widoczne $= f_s$ (od $-f_s/2$ do $f_s/2$)
- Przesunięcie częstotliwości $s[n]e^{-j2\pi f_0n/f_s}$
- Zakres dynamiki 8-bitowego A/C ok. 50 dB; składowa stała i lustro przy niezrównoważeniu IQ

## GNU Radio ([M05.03](../masters/M05-sdr-w-praktyce/03-gnu-radio.md))

- Decymacja przy filtracji: `Frequency Xlating FIR Filter`; szybkość próbek po każdym bloku musi się zgadzać

## Demodulacja analogowa ([M05.04](../masters/M05-sdr-w-praktyce/04-demodulacja-analogowa.md))

- FM: $\Delta\varphi[n] = \arg(s[n]s^*[n-1])$, $f = \frac{f_s}{2\pi}\Delta\varphi$; deemfaza 50 µs (Europa)
- AM: $\lvert s\rvert$; SSB: odfiltrowanie jednej wstęgi w sygnale zespolonym

## Synchronizacja ([M05.05](../masters/M05-sdr-w-praktyce/05-synchronizacja.md))

- Estymacja przesunięcia częstotliwości (QPSK): $\hat f = \frac{f_s}{2\pi\cdot 4}\arg\sum(s[n]s^*[n-1])^4$
- Detektor Gardnera $e = \text{Re}\{(y_{k} - y_{k-1})y^*_{k-1/2}\}$
- Pętla Costasa (QPSK); pętla 2. rzędu: $K_p$, $K_i$ z pasma pętli $B_L$ i tłumienia

## Odbiornik pakietowy i OFDM ([M05.06](../masters/M05-sdr-w-praktyce/06-odbiornik-cyfrowy-od-zera.md)) ([M05.07](../masters/M05-sdr-w-praktyce/07-ofdm-w-sdr.md))

- Filtr RRC po obu stronach — razem podniesiony kosinus
- Detekcja preambuły korelacją; OFDM: estymacja kanału $\hat H_k = Y_k/X_k$ na pilotach, korelacja prefiksu cyklicznego

## Praktyka ([M05.08](../masters/M05-sdr-w-praktyce/08-praktyka-ads-b-i-przepisy.md))

- ADS-B: 1090 MHz, PPM 1 Mb/s, preambuła 8 µs, komunikat 112 bitów, CRC 24
