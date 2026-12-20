# Ściąga: 23 Technologia mikroelektroniczna

> Najważniejsze wzory modułu [23 Technologia mikroelektroniczna](../modules/23-technologia-mikroelektroniczna/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Płytka i utlenianie ([23.01](../modules/23-technologia-mikroelektroniczna/01-krzem-i-plytka.md)) ([23.02](../modules/23-technologia-mikroelektroniczna/02-utlenianie-i-cienkie-warstwy.md))

- Model Deala–Grove'a $x^2 + Ax = B(t + \tau)$; dla cienkich warstw liniowo, dla grubych $x \approx \sqrt{Bt}$
- Grubość tlenku: ok. 44% krzemu zużywa się na każdą jednostkę grubości tlenku

## Fotolitografia ([23.03](../modules/23-technologia-mikroelektroniczna/03-fotolitografia.md))

- Rozdzielczość (kryterium Rayleigha) $CD = k_1\frac{\lambda}{NA}$; głębia ostrości $DOF = k_2\frac{\lambda}{NA^2}$
- EUV: $\lambda$ = 13,5 nm; ArF immersyjna: 193 nm, $NA$ do 1,35

## Domieszkowanie ([23.04](../modules/23-technologia-mikroelektroniczna/04-dyfuzja-i-implantacja.md))

- Dyfuzja ze źródła ograniczonego: rozkład gaussowski, długość dyfuzji $2\sqrt{Dt}$; ze źródła stałego: $\text{erfc}$
- $D = D_0e^{-E_a/(kT)}$
- Implantacja: dawka $\Phi = \frac{It}{qA}$, zasięg $R_p$ i rozrzut $\Delta R_p$
- Rezystancja powierzchniowa $R_\square = \frac{1}{q\mu N x_j}$ (przybliżenie dla stałego profilu)

## Trawienie i metalizacja ([23.05](../modules/23-technologia-mikroelektroniczna/05-trawienie-i-metalizacja.md))

- Anizotropia $A = 1 - r_{bok}/r_{pion}$; selektywność — stosunek szybkości trawienia materiałów
- Elektromigracja: $MTTF = AJ^{-n}e^{E_a/(kT)}$ (Black), $n \approx 2$

## Proces CMOS i skalowanie ([23.06](../modules/23-technologia-mikroelektroniczna/06-proces-cmos.md)) ([23.07](../modules/23-technologia-mikroelektroniczna/07-skalowanie-uzysk-koszt.md))

- Skalowanie Dennarda o $\kappa$: wymiary i napięcie $/\kappa$, gęstość $\kappa^2$, opóźnienie $/\kappa$, moc na powierzchnię stała
- Uzysk (model Poissona) $Y = e^{-D_0A}$; Murphy $Y = \left(\frac{1 - e^{-D_0A}}{D_0A}\right)^2$
- Liczba struktur na płytce $\approx \frac{\pi d^2}{4A} - \frac{\pi d}{\sqrt{2A}}$

## Montaż i niezawodność ([23.08](../modules/23-technologia-mikroelektroniczna/08-obudowy-i-niezawodnosc.md))

- Przyspieszenie Arrheniusa $AF = e^{\frac{E_a}{k}\left(\frac{1}{T_u} - \frac{1}{T_s}\right)}$
- Cykle termiczne (Coffin–Manson) $N_f \propto \Delta T^{-n}$
