# Ściąga: M03 Projektowanie układów scalonych

> Najważniejsze wzory modułu [M03](../masters/M03-projektowanie-ukladow-scalonych/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Tranzystor dla projektanta: gm/ID ([M03.01](../masters/M03-projektowanie-ukladow-scalonych/01-przeplyw-i-pdk.md)) ([M03.02](../masters/M03-projektowanie-ukladow-scalonych/02-mosfet-dla-projektanta-gm-id.md))

- $g_m/I_D$: 5–10 1/V silna inwersja (szybko), 15–25 1/V słaba (oszczędnie)
- Szerokość z prądu: $W = I_D/(I_D/W)$ z tablic dla danego $g_m/I_D$ i $L$
- Wzmocnienie własne $g_mr_o$; częstotliwość $f_T = \frac{g_m}{2\pi C_{gg}}$

## Bloki analogowe ([M03.03](../masters/M03-projektowanie-ukladow-scalonych/03-bloki-analogowe.md))

- Wspólne źródło $A = -g_m(r_{o1}\parallel r_{o2})$; kaskoda: $R_{wy} \approx g_mr_o^2$
- Para różnicowa z lustrem: $A_d = g_m(r_{on}\parallel r_{op})$

## Wzmacniacz dwustopniowy ([M03.04](../masters/M03-projektowanie-ukladow-scalonych/04-wzmacniacz-operacyjny-cmos.md))

- $A_0 = g_{m1}R_1\,g_{m2}R_2$; $GBW = \frac{g_{m1}}{2\pi C_c}$; drugi biegun $p_2 \approx \frac{g_{m2}}{C_L}$
- Zero w prawej półpłaszczyźnie $z = g_{m2}/C_c$ — rezystor $R_z = 1/g_{m2}$ (lub większy)
- Zapas fazy 60°: $p_2 \approx 2\text{,}2\,GBW$ (przy dalekim zerze); $SR = I_{ogona}/C_c$

## Niedopasowanie i szum ([M03.05](../masters/M03-projektowanie-ukladow-scalonych/05-niedopasowanie-szum-layout.md))

- Pelgrom $\sigma(\Delta U_{th}) = \frac{A_{Vt}}{\sqrt{WL}}$
- Szum termiczny $\overline{u_n^2} = \frac{4kT\gamma}{g_m}$; migotania $\frac{K}{C_{ox}WLf}$
- $kT/C$: 1 pF → ok. 64 µV RMS

## Logika CMOS ([M03.06](../masters/M03-projektowanie-ukladow-scalonych/06-logika-cmos.md))

- Opóźnienie $t_p \approx 0\text{,}69R_{eq}C_L$; wysiłek logiczny $d = gh + p$; optymalny wysiłek etapu ok. 4
- Liczba etapów $N = \log_4 F$, $F = GBH$
- Moc $P = \alpha CU^2f + I_{leak}U$; energia na przełączenie $CU^2$

## Przepływ cyfrowy i weryfikacja ([M03.07](../masters/M03-projektowanie-ukladow-scalonych/07-przeplyw-cyfrowy-i-sta.md)) ([M03.08](../masters/M03-projektowanie-ukladow-scalonych/08-weryfikacja-mieszane-tapeout.md))

- Zapas setup $T - t_{CQ} - t_{komb} - t_{su} - t_{skew} - t_{jitter}$
- Spadek IR w siatce zasilania, elektromigracja, kontrola DRC/LVS
