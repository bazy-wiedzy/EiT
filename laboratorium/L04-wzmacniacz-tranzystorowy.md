# L04 — Wzmacniacz tranzystorowy w układzie wspólnego emitera

> Laboratorium domowe · moduły [03 Przyrządy półprzewodnikowe](../modules/03-przyrzady-polprzewodnikowe/) i [04 Układy analogowe](../modules/04-uklady-analogowe/)

## Cel

Zaprojektować, zbudować i zmierzyć wzmacniacz na jednym tranzystorze: punkt pracy, wzmocnienie z różnym sprzężeniem emiterowym, rezystancję wejściową, pasmo i obcinanie sygnału.

## Potrzebne wyposażenie

- zasilacz 9 V (lub bateria), tranzystor BC547B, rezystory 47 kΩ, 10 kΩ, 4,7 kΩ, 1 kΩ, 100 Ω, 910 Ω, kondensatory 1 µF, 10 µF, 100 µF,
- generator (może być karta dźwiękowa lub mikrokontroler z filtrem) i oscyloskop, multimetr.

## Przebieg

1. Zbuduj układ: dzielnik bazy 47 kΩ / 10 kΩ, $R_C$ = 4,7 kΩ, $R_E$ = 1 kΩ (wariant drugi: 100 Ω + 910 Ω, z których 910 Ω zbocznikowane kondensatorem 100 µF), kondensatory sprzęgające 1 µF lub 10 µF.
2. Zmierz napięcia stałe $U_B$, $U_E$, $U_C$ i oblicz $I_C$; porównaj z obliczeniami.
3. Podaj sinus 1 kHz o amplitudzie 10–50 mV i zmierz wzmocnienie dla trzech wariantów: $R_E$ niezbocznikowany, częściowo zbocznikowany (100 Ω w obwodzie sygnału), w pełni zbocznikowany.
4. Zmierz rezystancję wejściową: wstaw szeregowo z generatorem rezystor 10 kΩ i porównaj amplitudy przed i za nim.
5. Zwiększaj amplitudę, aż sygnał zacznie się obcinać — sprawdź, z której strony najpierw i porównaj z obliczonymi zapasami.
6. Zmierz charakterystykę częstotliwościową od 10 Hz do 1 MHz; wyznacz dolną i górną częstotliwość graniczną.

## Czego się spodziewać

```python
import numpy as np
UT = 0.02585
# Wzmacniacz w układzie wspólnego emitera na BC547B, zasilanie 9 V
Ucc, R1, R2, Rc, Re, beta = 9.0, 47e3, 10e3, 4.7e3, 1e3, 300
Uth, Rth = Ucc*R2/(R1 + R2), R1*R2/(R1 + R2)
Ib = (Uth - 0.65)/(Rth + (beta + 1)*Re)
Ic = beta*Ib
Uce = Ucc - Ic*Rc - (Ic + Ib)*Re
print(f"punkt pracy: I_C = {Ic*1e3:.3f} mA, U_CE = {Uce:.2f} V, U_C = {Ucc - Ic*Rc:.2f} V")
for b in (200, 450):
    ib = (Uth - 0.65)/(Rth + (b + 1)*Re)
    print(f"  dla β = {b}: I_C = {b*ib*1e3:.3f} mA (dzielnik stabilizuje punkt pracy)")
gm = Ic/UT; re = 1/gm; rpi = beta/gm
print(f"g_m = {gm*1e3:.1f} mS, r_e = {re:.1f} Ω, r_π = {rpi/1e3:.2f} kΩ")
# Wzmocnienie: bez kondensatora na Re, z pełnym zbocznikowaniem, z częściowym (Re = 100 Ω + 900 Ω zbocznikowane)
for nazwa, Re_ac in [("R_E niezbocznikowany", Re), ("R_E zbocznikowany", 0.0), ("100 Ω niezbocznikowane", 100.0)]:
    A = -Rc/(re + Re_ac)
    Rin_t = rpi + (beta + 1)*Re_ac
    Rin = 1/(1/R1 + 1/R2 + 1/Rin_t)
    print(f"{nazwa:24s}: wzmocnienie {A:7.1f} ({20*np.log10(abs(A)):.1f} dB), R_we = {Rin/1e3:.2f} kΩ")
# Maksymalna amplituda wyjściowa bez obcinania (symetrycznie wokół U_C)
Uc = Ucc - Ic*Rc
print(f"zapas w górę {Ucc - Uc:.2f} V, w dół do nasycenia ok. {Uc - (Ic*Re + 0.2):.2f} V")
# Dolna częstotliwość graniczna od kondensatorów sprzęgających 1 µF (wejście, wariant 100 Ω niezbocznikowane)
Rin = 1/(1/R1 + 1/R2 + 1/(rpi + (beta + 1)*100))
for C in (1e-6, 10e-6):
    print(f"C_we = {C*1e6:4.0f} µF: f_d = {1/(2*np.pi*Rin*C):.1f} Hz (rezystancja źródła pominięta)")
```

Punkt pracy: $I_C$ ≈ 0,90 mA, $U_{CE}$ ≈ 3,9 V, $U_C$ ≈ 4,8 V; zmiana $\beta$ od 200 do 450 zmienia $I_C$ tylko o ok. 2,5% — dzielnik z $R_E$ stabilizuje punkt pracy. Wzmocnienie: ok. −4,6 przy niezbocznikowanym $R_E$, ok. −36,5 przy 100 Ω w obwodzie sygnału i ok. −164 przy pełnym zbocznikowaniu (wtedy silnie zależy od $I_C$ i temperatury i ma największe zniekształcenia). Rezystancja wejściowa maleje z 8,0 do 4,2 kΩ. Dolna częstotliwość graniczna od kondensatora wejściowego 1 µF to ok. 23 Hz, dla 10 µF — ok. 2,3 Hz.

## Pytania kontrolne

1. Dlaczego niezbocznikowany $R_E$ zmniejsza wzmocnienie, ale poprawia liniowość i stabilność?
2. Skąd bierze się górna częstotliwość graniczna wzmacniacza?
3. Dlaczego przy dużej amplitudzie wyjście jest niesymetryczne jeszcze przed obcięciem?
4. Jak zmieni się wzmocnienie po dołączeniu obciążenia 4,7 kΩ przez kondensator?

<details>
<summary>Odpowiedzi</summary>

1. Wprowadza ujemne sprzężenie zwrotne: wzmocnienie ≈ $-R_C/(r_e + R_E)$ przestaje zależeć od $g_m$, które zmienia się z prądem i temperaturą; zniekształcenia wykładniczej charakterystyki maleją
2. Z pojemności tranzystora ($C_\pi$ i pojemności Millera $C_\mu(1 + \lvert A\rvert)$) z rezystancjami źródła i obciążenia
3. Transkonduktancja zależy od chwilowego prądu kolektora — przy dużych amplitudach wzmocnienie jest większe dla jednej połówki sygnału niż dla drugiej (zniekształcenia parzyste)
4. Efektywna rezystancja kolektora spada do $4\text{,}7\,\text{k}\parallel 4\text{,}7\,\text{k} = 2\text{,}35$ kΩ — wzmocnienie maleje mniej więcej o połowę
</details>

## Powiązane tematy

- [04.02](../modules/04-uklady-analogowe/02-polaryzacja-tranzystorow.md) Polaryzacja tranzystorów i punkt pracy
- [04.03](../modules/04-uklady-analogowe/03-wzmacniacze-jednotranzystorowe.md) Wzmacniacze jednotranzystorowe i ich pasmo
- [03.05](../modules/03-przyrzady-polprzewodnikowe/05-bjt-model-malosygnalowy.md) Model małosygnałowy tranzystora bipolarnego
