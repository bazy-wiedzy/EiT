# Ściąga: 24 Elektroakustyka

> Najważniejsze wzory modułu [24 Elektroakustyka](../modules/24-elektroakustyka/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Akustyka ([24.01](../modules/24-elektroakustyka/01-podstawy-akustyki.md))

- Poziom ciśnienia $L_p = 20\log_{10}(p/20\,\mu\text{Pa})$; mocy $L_W = 10\log_{10}(P/10^{-12}\,\text{W})$
- Prędkość dźwięku w powietrzu ok. 343 m/s (20 °C); $\lambda = c/f$
- Źródło punktowe: −6 dB przy podwojeniu odległości; sumowanie nieskorelowanych: $10\log_{10}\sum 10^{L_i/10}$

## Słuch ([24.02](../modules/24-elektroakustyka/02-sluch-i-psychoakustyka.md))

- Zakres 20 Hz – 20 kHz; krzywe jednakowej głośności; korekcja A
- Pasma krytyczne (Bark), maskowanie częstotliwościowe i czasowe

## Mikrofony ([24.03](../modules/24-elektroakustyka/03-mikrofony.md))

- Czułość [mV/Pa] lub dBV/Pa; szum własny w dB(A) SPL; SNR = 94 dB − szum własny
- Pojemnościowy: polaryzacja (lub elektret) i przedwzmacniacz o dużej impedancji

## Głośniki i obudowy ([24.04](../modules/24-elektroakustyka/04-glosniki-i-obudowy.md))

- Parametry Thiele–Small: $f_s$, $Q_{ts}$, $V_{as}$
- Obudowa zamknięta: $f_c = f_s\sqrt{1 + V_{as}/V_b}$, $Q_{tc} = Q_{ts}\sqrt{1 + V_{as}/V_b}$
- Skuteczność $\eta_0 = \frac{4\pi^2f_s^3V_{as}}{c^3Q_{es}}$; poziom przy 1 W/1 m ok. $112 + 10\log_{10}\eta_0$ dB
- Rezonator Helmholtza (bas-refleks) $f_b = \frac{c}{2\pi}\sqrt{\frac{S}{V l_{eff}}}$

## Zwrotnice ([24.05](../modules/24-elektroakustyka/05-zwrotnice.md))

- 1. rząd: $C = \frac{1}{2\pi fR}$, $L = \frac{R}{2\pi f}$
- Linkwitz–Riley 4. rzędu: sumowanie płaskie, sekcje −6 dB przy częstotliwości podziału

## Wzmacniacze audio ([24.06](../modules/24-elektroakustyka/06-wzmacniacze-audio.md))

- Moc na obciążeniu $P = \frac{U_m^2}{2R}$; współczynnik tłumienia $DF = R_L/R_{wy}$
- THD+N, SNR, pasmo; klasa D: filtr LC wyjściowy

## Audio cyfrowe ([24.07](../modules/24-elektroakustyka/07-audio-cyfrowe.md))

- Zakres dynamiki $6\text{,}02N + 1\text{,}76$ dB (16 bit: 98 dB); 44,1/48 kHz
- Dither TPDF o amplitudzie ±1 LSB linearyzuje kwantyzację

## Pomieszczenia i pomiary ([24.08](../modules/24-elektroakustyka/08-akustyka-pomieszczen-i-pomiary.md))

- Czas pogłosu Sabine'a $T_{60} = 0\text{,}161\frac{V}{A}$, $A = \sum\alpha_iS_i$
- Częstotliwość Schroedera $f_S \approx 2000\sqrt{T_{60}/V}$
- Mody pomieszczenia $f = \frac{c}{2}\sqrt{(n_x/L_x)^2 + (n_y/L_y)^2 + (n_z/L_z)^2}$
