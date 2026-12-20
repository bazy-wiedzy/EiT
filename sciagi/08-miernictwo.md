# Ściąga: 08 Miernictwo elektroniczne

> Najważniejsze wzory modułu [08 Miernictwo](../modules/08-miernictwo/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Niepewność ([08.01](../modules/08-miernictwo/01-metrologia-i-niepewnosc.md))

- Typ A: $u_A = s/\sqrt{n}$; typ B (rozkład prostokątny o granicy $a$): $u_B = a/\sqrt3$
- Niepewność złożona $u_c = \sqrt{\sum(\partial f/\partial x_i)^2u_i^2}$; rozszerzona $U = ku_c$, $k = 2$ (ok. 95%)
- Błąd multimetru: $\pm(\%\ \text{odczytu} + n\ \text{cyfr})$

## Pomiary podstawowe ([08.02](../modules/08-miernictwo/02-multimetr-i-pomiary-podstawowe.md))

- Błąd metody przy pomiarze napięcia: $U_m = U\frac{R_V}{R_V + R_{wy}}$
- Pomiar rezystancji: układ czteroprzewodowy (Kelvin) eliminuje rezystancję przewodów
- True RMS i współczynnik szczytu $CF = U_{max}/U_{RMS}$ (sinus: $\sqrt2$)

## Oscyloskop i sondy ([08.03](../modules/08-miernictwo/03-oscyloskop.md))

- Czas narastania toru $t_{r,zm} = \sqrt{t_{r,sygn}^2 + t_{r,osc}^2 + t_{r,sondy}^2}$; $t_r \approx 0\text{,}35/B$
- Pasmo oscyloskopu ≥ 3–5 × najwyższa interesująca częstotliwość
- Sonda 10:1: kompensacja $R_1C_1 = R_2C_2$; długa masa sondy (ok. 1 nH/mm) tworzy rezonans z pojemnością wejściową

## Generatory, częstościomierze, analizatory ([08.04](../modules/08-miernictwo/04-generatory-i-analizatory.md))

- Częstościomierz: błąd ±1 zliczenie; rozdzielczość $1/T_{bramki}$ (pomiar bezpośredni) lub z pomiaru okresu
- Analizator widma: poziom szumu $-174\,\text{dBm/Hz} + NF + 10\log_{10}RBW$

## Impedancja i charakterystyki ([08.05](../modules/08-miernictwo/05-impedancja-i-charakterystyki.md))

- Mostek Wheatstone'a w równowadze: $R_1R_4 = R_2R_3$
- Dobroć $Q = X/R$; współczynnik strat $D = 1/Q = \tan\delta$
- Charakterystyka z pomiaru: $H = U_{wy}/U_{we}$, faza z przesunięcia czasu $\varphi = 360°\,\Delta t\,f$

## Czujniki i tor pomiarowy ([08.06](../modules/08-miernictwo/06-czujniki-i-tor-pomiarowy.md))

- Pt100: $R = R_0(1 + AT + BT^2)$, $A = 3\text{,}9083\cdot 10^{-3}$ 1/°C
- Termistor NTC: $R = R_0e^{B(1/T - 1/T_0)}$
- Mostek z tensometrem (ćwierćmostek): $U_{wy} \approx U_z\frac{k\varepsilon}{4}$
- Termopara typu K: ok. 41 µV/°C

## Zakłócenia ([08.07](../modules/08-miernictwo/07-zaklocenia-i-ekranowanie.md))

- Sprzężenie pojemnościowe $I = C\frac{dU}{dt}$; indukcyjne $U = M\frac{dI}{dt}$
- Pętla masy: napięcie $I_{masy}R_{masy}$ dodaje się do sygnału — pomiar różnicowy, izolacja
- Napięcie szumów termicznych $\sqrt{4kTRB}$

## Automatyzacja ([08.08](../modules/08-miernictwo/08-automatyzacja-pomiarow.md))

- SCPI: `*IDN?`, `MEAS:VOLT:DC?`; interfejsy USBTMC, LXI (Ethernet), GPIB; biblioteka PyVISA
