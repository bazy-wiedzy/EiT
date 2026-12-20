# Ściąga: 11 Pole EM, linie transmisyjne i anteny

> Najważniejsze wzory modułu [11 Pole EM, linie, anteny](../modules/11-pole-em-linie-anteny/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Równania Maxwella i fale płaskie ([11.01](../modules/11-pole-em-linie-anteny/01-rownania-maxwella.md)) ([11.02](../modules/11-pole-em-linie-anteny/02-fale-plaskie.md))

- $\nabla\cdot\mathbf{D} = \rho$, $\nabla\cdot\mathbf{B} = 0$, $\nabla\times\mathbf{E} = -\frac{\partial\mathbf{B}}{\partial t}$, $\nabla\times\mathbf{H} = \mathbf{J} + \frac{\partial\mathbf{D}}{\partial t}$
- Impedancja falowa $\eta = \sqrt{\mu/\varepsilon}$; próżnia $\eta_0 \approx 377$ Ω
- Gęstość mocy $S = E^2/\eta_0$ (wartość skuteczna); $\lambda = c/(f\sqrt{\varepsilon_r})$

## Linie transmisyjne ([11.03](../modules/11-pole-em-linie-anteny/03-linie-transmisyjne.md)) ([11.05](../modules/11-pole-em-linie-anteny/05-stany-nieustalone-na-liniach.md))

- $Z_0 = \sqrt{\frac{R + j\omega L}{G + j\omega C}} \approx \sqrt{L/C}$; prędkość $v = 1/\sqrt{LC}$
- Współczynnik odbicia $\Gamma = \frac{Z_L - Z_0}{Z_L + Z_0}$; WFS $= \frac{1 + \lvert\Gamma\rvert}{1 - \lvert\Gamma\rvert}$; RL $= -20\log_{10}\lvert\Gamma\rvert$
- Impedancja wejściowa $Z_{we} = Z_0\frac{Z_L + jZ_0\tan\beta l}{Z_0 + jZ_L\tan\beta l}$
- Transformator ćwierćfalowy $Z_T = \sqrt{Z_0Z_L}$
- Linia jest „długa”, gdy czas narastania < ok. 2 × opóźnienie linii

## Wykres Smitha i dopasowanie ([11.04](../modules/11-pole-em-linie-anteny/04-wykres-smitha-i-dopasowanie.md))

- $\Gamma = \frac{z - 1}{z + 1}$, $z = Z/Z_0$; obrót o $2\beta l$ wzdłuż linii (pół fali = pełny obrót)
- Dopasowanie stubem: przesunięcie do okręgu $g = 1$, kompensacja susceptancji

## Linie praktyczne ([11.06](../modules/11-pole-em-linie-anteny/06-linie-praktyczne-i-falowody.md))

- Koncentryk $Z_0 = \frac{60}{\sqrt{\varepsilon_r}}\ln\frac{D}{d}$
- Mikropasek: $\varepsilon_{eff} \approx \frac{\varepsilon_r + 1}{2} + \frac{\varepsilon_r - 1}{2}\frac{1}{\sqrt{1 + 12h/w}}$
- Falowód prostokątny: częstotliwość odcięcia modu TE10 $f_c = \frac{c}{2a}$

## Anteny ([11.07](../modules/11-pole-em-linie-anteny/07-anteny.md))

- Zysk $G = \eta D$; apertura efektywna $A_e = \frac{G\lambda^2}{4\pi}$
- Dipol półfalowy: $G$ = 2,15 dBi, $R_{prom}$ ≈ 73 Ω; antena paraboliczna $G \approx \eta\left(\frac{\pi D}{\lambda}\right)^2$
- Strefa daleka $r > 2D^2/\lambda$; szerokość wiązki ok. $70°\lambda/D$

## Propagacja i budżet łącza ([11.08](../modules/11-pole-em-linie-anteny/08-propagacja-i-budzet-lacza.md))

- Wzór Friisa $P_r = P_tG_tG_r\left(\frac{\lambda}{4\pi d}\right)^2$; FSPL $= 20\log_{10}\frac{4\pi df}{c}$ dB
- Model dwóch promieni (duże odległości): $P_r \propto d^{-4}$
- Strefa Fresnela $r_1 = \sqrt{\lambda d_1d_2/(d_1 + d_2)}$
- Moc szumu $N = kTB$; $-174$ dBm/Hz w 290 K
