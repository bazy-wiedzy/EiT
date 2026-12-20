# Ściąga: 27 Obraz, wideo i kompresja

> Najważniejsze wzory modułu [27 Obraz, wideo i kompresja](../modules/27-obraz-wideo-kompresja/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Obraz i kolor ([27.01](../modules/27-obraz-wideo-kompresja/01-obraz-cyfrowy-i-kolor.md))

- Luminancja (BT.601) $Y = 0\text{,}299R + 0\text{,}587G + 0\text{,}114B$; BT.709: $0\text{,}2126R + 0\text{,}7152G + 0\text{,}0722B$
- Podpróbkowanie chrominancji 4:2:0 — połowa danych w porównaniu z 4:4:4
- Gamma: $V = L^{1/2\text{,}2}$ (w przybliżeniu)

## Filtracja i segmentacja ([27.02](../modules/27-obraz-wideo-kompresja/02-filtracja-obrazu.md)) ([27.03](../modules/27-obraz-wideo-kompresja/03-segmentacja-i-morfologia.md))

- Splot 2D $g = f * h$; filtr Gaussa rozdzielny (dwa przejścia 1D)
- Sobel: $G = \sqrt{G_x^2 + G_y^2}$
- Próg Otsu — maksimum wariancji międzyklasowej; otwarcie = erozja + dylatacja

## DCT i JPEG ([27.04](../modules/27-obraz-wideo-kompresja/04-transformaty-i-kompresja-obrazu.md))

- DCT 8×8, kwantyzacja macierzą $Q$, zygzak, kodowanie serii i Huffmana
- PSNR $= 10\log_{10}\frac{255^2}{MSE}$ dB

## Kodowanie entropijne ([27.05](../modules/27-obraz-wideo-kompresja/05-kodowanie-entropijne.md))

- Granica: $H$ bitów na symbol; Huffman — średnio $< H + 1$; kodowanie arytmetyczne — bliżej $H$

## Wideo i audio ([27.06](../modules/27-obraz-wideo-kompresja/06-kompresja-wideo.md)) ([27.07](../modules/27-obraz-wideo-kompresja/07-kodeki-audio.md))

- Przepływność surowa $W\cdot H\cdot fps\cdot$ bity na piksel (1080p60 4:2:0 8 bit ≈ 1,49 Gb/s)
- Ramki I, P, B; kompensacja ruchu; kodeki H.264, H.265, AV1
- MDCT z oknami nakładającymi się w 50%; przydział bitów według progu maskowania

## Telewizja i strumieniowanie ([27.08](../modules/27-obraz-wideo-kompresja/08-telewizja-cyfrowa-i-strumieniowanie.md))

- DVB-T2: OFDM, LDPC; strumieniowanie adaptacyjne (HLS, DASH) — przepływność dobierana do łącza
