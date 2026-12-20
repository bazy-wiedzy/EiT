# Ściąga: 17 FPGA i HDL

> Najważniejsze wzory i reguły modułu [17 FPGA i HDL](../modules/17-fpga-hdl/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Architektura ([17.01](../modules/17-fpga-hdl/01-architektura-i-przeplyw.md))

- Zasoby: LUT, przerzutniki, bloki pamięci (BRAM), DSP (mnożarki), PLL, I/O
- LUT $k$-wejściowa realizuje dowolną funkcję $k$ zmiennych ($2^k$ bitów konfiguracji)

## Verilog i symulacja ([17.02](../modules/17-fpga-hdl/02-verilog-podstawy.md)) ([17.03](../modules/17-fpga-hdl/03-symulacja-i-testbench.md))

- Logika kombinacyjna `always @*` z przypisaniem blokującym `=`; sekwencyjna `always @(posedge clk)` z nieblokującym `<=`
- Każda gałąź `case`/`if` w logice kombinacyjnej musi przypisywać wartość (inaczej zatrzask)
- Testbench: generacja zegara, porównanie z modelem, `$display`, `$finish`

## Automaty stanów ([17.04](../modules/17-fpga-hdl/04-automaty-stanow.md))

- Kodowanie binarne ($\lceil\log_2 N\rceil$ bitów) lub one-hot ($N$ przerzutników, szybsze)

## Analiza czasowa ([17.05](../modules/17-fpga-hdl/05-analiza-czasowa.md))

- Zapas setup: $T_{clk} - (t_{CQ} + t_{logic} + t_{route} + t_{su}) - t_{skew}$ ≥ 0
- Potokowanie: przepustowość rośnie, opóźnienie w cyklach rośnie
- Licznik binarny $N$-bitowy dzieli zegar przez $2^N$

## Domeny zegarowe i reset ([17.06](../modules/17-fpga-hdl/06-domeny-zegarowe-cdc.md))

- Pojedynczy bit — synchronizator 2–3 przerzutników; wiele bitów — kod Graya lub FIFO asynchroniczne
- Reset: asynchroniczne ustawienie, synchroniczne zwolnienie

## Interfejsy ([17.07](../modules/17-fpga-hdl/07-interfejsy-uart-spi-vga.md))

- UART: dzielnik $f_{clk}/baud$, próbkowanie w środku bitu (nadpróbkowanie ×16)
- VGA 640×480 @ 60 Hz: zegar piksela 25,175 MHz (800 × 525 taktów na klatkę)

## DSP i SoC ([17.08](../modules/17-fpga-hdl/08-dsp-i-soc.md))

- Mnożenie $a$- i $b$-bitowe daje $a + b$ bitów; suma $N$ składników — dodatkowe $\lceil\log_2 N\rceil$ bitów
- NCO: $f_{wy} = \frac{K f_{clk}}{2^N}$ (słowo fazy $N$ bitów)
- CORDIC: wzmocnienie ok. 1,6468
