# L02 — Stany nieustalone RC i oscyloskop

> Laboratorium domowe · moduły [01 Teoria obwodów](../modules/01-teoria-obwodow/) i [08 Miernictwo](../modules/08-miernictwo/)

## Cel

Zobaczyć na oscyloskopie ładowanie i rozładowanie kondensatora, wyznaczyć stałą czasową trzema sposobami i przekonać się, jak sonda oscyloskopu wpływa na obwody o dużej impedancji.

## Potrzebne wyposażenie

- oscyloskop (stacjonarny, przenośny lub tani oscyloskop USB) z sondą 1:1/10:1,
- generator funkcyjny albo mikrokontroler generujący falę prostokątną 0–5 V (lub 0–3,3 V),
- rezystory 10 kΩ, 100 kΩ, kondensatory 10 nF, 100 pF.

## Przebieg

1. Skompensuj sondę 10:1 na sygnale kalibracyjnym oscyloskopu (prostokąt bez przerzutów i zaokrągleń).
2. Zbuduj układ RC (10 kΩ, 10 nF) zasilany falą prostokątną 100 Hz. Zmierz czas narastania 10–90% kursorami i oblicz $\tau = t_r/2\text{,}2$.
3. Zmierz $\tau$ drugim sposobem: czas, po którym napięcie osiąga 63,2% wartości końcowej.
4. Zapisz przebieg (eksport CSV) i wyznacz $\tau$ z nachylenia $\ln(U_\infty - u)$ w funkcji czasu.
5. Zwiększ częstotliwość do 1 kHz i 10 kHz — zmierz napięcie międzyszczytowe na kondensatorze i porównaj z obliczeniami.
6. Zbuduj obwód 100 kΩ, 100 pF i zmierz jego stałą czasową sondą 1:1 i 10:1. Porównaj z wartością nominalną 10 µs.

## Czego się spodziewać

```python
import numpy as np

# Odpowiedź RC na falę prostokątną z generatora (lub wyjścia mikrokontrolera) — R = 10 kΩ, C = 10 nF
R, C = 10e3, 10e-9
tau = R*C
print(f"τ = {tau*1e6:.0f} µs, f_3dB = {1/(2*np.pi*tau):.0f} Hz, czas narastania 10–90 % = {2.197*tau*1e6:.0f} µs")
# Kształt przebiegu przy różnych częstotliwościach fali prostokątnej 0–5 V
for f in (100, 1e3, 10e3):
    T = 1/f
    a = np.exp(-T/2/tau)
    Umin = 5*a/(1 + a)                      # stan ustalony: napięcie na początku połówki wysokiej
    Umax = 5 - Umin
    print(f"f = {f:6.0f} Hz: napięcie na C od {Umin:.2f} do {Umax:.2f} V (międzyszczytowe {Umax - Umin:.2f} V)")

# Wpływ sondy oscyloskopu na obwód o dużej impedancji: R = 100 kΩ, C = 100 pF (τ = 10 µs)
# sonda 1:1 — ok. 1 MΩ i 100 pF (z kablem), sonda 10:1 — ok. 10 MΩ i 12 pF
R2, C2 = 100e3, 100e-12
for nazwa, Rp, Cp in [("sonda 1:1", 1e6, 100e-12), ("sonda 10:1", 10e6, 12e-12)]:
    Reff, Ceff = R2*Rp/(R2 + Rp), C2 + Cp
    print(f"{nazwa}: zmierzone τ = {Reff*Ceff*1e6:.1f} µs zamiast {R2*C2*1e6:.0f} µs, "
          f"wartość końcowa {Rp/(R2 + Rp)*100:.1f} % napięcia źródła")

# Wyznaczenie τ z „pomiaru”: logarytm odległości od wartości końcowej
t = np.linspace(0, 400e-6, 41)
u = 5*(1 - np.exp(-t/tau)) + np.random.default_rng(2).normal(0, 0.02, t.size)
m = u < 4.8
p = np.polyfit(t[m], np.log(5 - u[m]), 1)
print(f"τ z nachylenia ln(U∞ − u): {-1/p[0]*1e6:.1f} µs")
```

Dla 10 kΩ i 10 nF: $\tau$ = 100 µs, czas narastania 220 µs, częstotliwość graniczna 1592 Hz. Przy 100 Hz kondensator ładuje się w pełni (0–5 V), przy 1 kHz prawie w pełni (0,03–4,97 V), przy 10 kHz napięcie waha się tylko od 1,89 do 3,11 V — układ uśrednia sygnał. Dopasowanie logarytmu daje $\tau$ ≈ 100,4 µs z zaszumionych danych. W obwodzie 100 kΩ / 100 pF sonda 1:1 zawyża stałą czasową do 18,2 µs i obniża napięcie końcowe do 90,9%, sonda 10:1 — do 11,1 µs i 99,0%.

## Pytania kontrolne

1. Dlaczego czas narastania 10–90% wynosi ok. $2\text{,}2\tau$?
2. Jakie pasmo musi mieć oscyloskop, żeby zmierzyć czas narastania 10 ns z błędem poniżej 5%?
3. Czemu sonda 10:1 zaburza obwód mniej niż 1:1?
4. Co się stanie z przebiegiem, gdy sonda 10:1 będzie nieskompensowana?

<details>
<summary>Odpowiedzi</summary>

1. $t_{10} = \tau\ln(1/0\text{,}9) = 0\text{,}105\tau$, $t_{90} = \tau\ln 10 = 2\text{,}303\tau$, różnica $2\text{,}197\tau$
2. Czas narastania oscyloskopu powinien być ok. 3 razy mniejszy (błąd $\sqrt{1 + 1/9} - 1 \approx 5\text{,}4\%$, więc nieco mniejszy — ok. 3,2 ns); $B \approx 0\text{,}35/3\text{,}2\,\text{ns} \approx 110$ MHz
3. Ma 10 razy większą rezystancję i kilkakrotnie mniejszą pojemność widzianą przez obwód (kompensowany dzielnik RC)
4. Prostokąt będzie miał przerzuty (przekompensowanie) lub zaokrąglone zbocza (niedokompensowanie) — zniekształcenie pochodzi z sondy, nie z badanego układu
</details>

## Powiązane tematy

- [01.04](../modules/01-teoria-obwodow/04-stany-nieustalone-1-rzedu.md) Stany nieustalone w obwodach 1. rzędu
- [08.03](../modules/08-miernictwo/03-oscyloskop.md) Oscyloskop i sondy
- [06.05](../modules/06-sygnaly-i-systemy/05-transmitancja-i-bieguny.md) Transmitancja, bieguny i zera
