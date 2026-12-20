# L03 — Charakterystyka diody i tranzystor jako klucz

> Laboratorium domowe · moduły [03 Przyrządy półprzewodnikowe](../modules/03-przyrzady-polprzewodnikowe/) i [09 Mikrokontrolery](../modules/09-mikrokontrolery-embedded/)

## Cel

Zmierzyć charakterystykę prądowo-napięciową diody, używając mikrokontrolera jako „charakterografu”, dopasować równanie Shockleya i zaprojektować tranzystorowy klucz sterujący diodą LED.

## Potrzebne wyposażenie

- mikrokontroler z A/C 12-bitowym (np. płytka z STM32, RP2040 lub ESP32) i wyjściem C/A lub PWM z filtrem RC,
- dioda 1N4148, rezystory 1 kΩ, 1,2 kΩ, 150 Ω, tranzystor NPN (BC547 lub 2N3904), dioda LED,
- multimetr do sprawdzenia kilku punktów.

## Układ

```
wyjście C/A (lub PWM + RC) ──┬── A/C kanał 1 (U_we)
                              │
                            [1 kΩ]
                              │
                              ├── A/C kanał 2 (U_D)
                              │
                            dioda (anoda u góry)
                              │
                             GND
```

## Przebieg

1. Zmieniaj napięcie wyjściowe od 0,2 do 3,3 V w 32 krokach; w każdym kroku zmierz $U_{we}$ i $U_D$ (uśrednij kilkanaście próbek) i oblicz $I = (U_{we} - U_D)/R$.
2. Prześlij wyniki przez UART do komputera i narysuj $I(U_D)$ w skali liniowej i logarytmicznej.
3. Dopasuj prostą do $\ln I$ w funkcji $U_D$ (dla $I$ > 50 µA) i wyznacz $I_S$ oraz współczynnik idealności $n$.
4. Ogrzej diodę palcem lub suszarką i obserwuj zmianę napięcia przy stałym prądzie (ok. −2 mV/K).
5. Zbuduj klucz: wyjście cyfrowe 3,3 V → rezystor bazy → tranzystor NPN → LED z rezystorem 150 Ω do 5 V. Zmierz $U_{CE}$ w stanie włączenia.

## Czego się spodziewać

```python
import numpy as np
from scipy.optimize import curve_fit
rng = np.random.default_rng(3)
UT = 0.02585

# Pomiar charakterystyki diody mikrokontrolerem: wyjście PWM+RC (lub C/A) przez rezystor 1 kΩ do diody,
# dwa wejścia A/C mierzą napięcie przed rezystorem i na diodzie; prąd I = (U_we − U_D)/R
R, Is, n = 1e3, 4e-9, 1.9            # dioda 1N4148 (parametry przybliżone)
Uwe = np.linspace(0.2, 3.3, 32)
def dioda(Uw):
    UD = np.empty_like(Uw)
    for i, u in enumerate(Uw):         # rozwiązanie U_we = I·R + U_D metodą Newtona
        x = 0.5
        for _ in range(60):
            f = u - x - R*Is*(np.exp(x/(n*UT)) - 1)
            df = -1 - R*Is/(n*UT)*np.exp(x/(n*UT))
            x -= f/df
        UD[i] = x
    return UD
UD = dioda(Uwe)
lsb = 3.3/4095                          # 12-bitowy A/C 3,3 V
Uwe_m = np.round((Uwe + rng.normal(0, 2e-3, Uwe.size))/lsb)*lsb
UD_m = np.round((UD + rng.normal(0, 2e-3, UD.size))/lsb)*lsb
I_m = (Uwe_m - UD_m)/R
for k in (5, 15, 31):
    print(f"U_we = {Uwe[k]:.2f} V: U_D = {UD_m[k]*1e3:.0f} mV, I = {I_m[k]*1e3:.3f} mA")
# Dopasowanie równania Shockleya do punktów z prądem > 50 µA
m = I_m > 50e-6
f = lambda U, lnIs, n: lnIs + U/(n*UT)
(lnIs, nf), _ = curve_fit(f, UD_m[m], np.log(I_m[m]), p0=(-20, 2))
print(f"dopasowanie: I_S = {np.exp(lnIs):.2e} A, n = {nf:.2f}; rezystancja dynamiczna przy 1 mA: {nf*UT/1e-3:.1f} Ω")
print(f"zmiana napięcia na dekadę prądu: {nf*UT*np.log(10)*1e3:.0f} mV")

# Tranzystor NPN jako klucz: dobór rezystora bazy dla LED 20 mA z wyjścia 3,3 V (β_min = 100, wymuszone β = 10)
Ic, beta_f, Ube = 20e-3, 10, 0.7
print(f"rezystor bazy: R_B = {(3.3 - Ube)/(Ic/beta_f):.0f} Ω (najbliższy szeregu E12: 1,2 kΩ)")
```

Przy $U_{we}$ = 0,70 V dioda ma ok. 527 mV i 0,17 mA, przy 1,70 V — 616 mV i 1,08 mA, przy 3,3 V — 660 mV i 2,64 mA. Dopasowanie daje $n \approx 1\text{,}9$ (typowe dla 1N4148), rezystancję dynamiczną ok. 50 Ω przy 1 mA i ok. 115 mV wzrostu napięcia na dekadę prądu. Dla prądu LED 20 mA i wymuszonego wzmocnienia 10 rezystor bazy wychodzi 1,3 kΩ — wybiera się 1,2 kΩ z szeregu E12 (trochę większy prąd bazy daje pewne nasycenie).

## Pytania kontrolne

1. Dlaczego do dopasowania używa się $\ln I$, a nie samego $I$?
2. Co oznacza $n$ ≈ 2 zamiast 1?
3. Po co w kluczu stosuje się wymuszone wzmocnienie 10, skoro tranzystor ma $\beta$ ≥ 100?
4. Jak duży jest błąd pomiaru prądu przy $I$ = 10 µA, jeśli A/C ma rozdzielczość 0,8 mV?

<details>
<summary>Odpowiedzi</summary>

1. Zależność wykładnicza staje się liniowa; dopasowanie jest dobrze uwarunkowane w całym zakresie prądów
2. Znaczący udział rekombinacji w warstwie zubożonej (dioda nie jest idealna); napięcie rośnie ok. 120 mV na dekadę zamiast 60 mV
3. Gwarantuje głębokie nasycenie (małe $U_{CE,sat}$) mimo rozrzutu $\beta$ i temperatury
4. Prąd wynika z różnicy dwóch napięć, każde z błędem rzędu 1 LSB — ok. 1,1 mV na 1 kΩ to ok. 1 µA, czyli ok. 10% przy 10 µA (dla małych prądów trzeba większego rezystora)
</details>

## Powiązane tematy

- [03.02](../modules/03-przyrzady-polprzewodnikowe/02-dioda-modele.md) Dioda: charakterystyka, modele, punkt pracy
- [03.07](../modules/03-przyrzady-polprzewodnikowe/07-mosfet-model-i-klucz.md) MOSFET jako klucz (porównaj z tranzystorem bipolarnym)
- [03.04](../modules/03-przyrzady-polprzewodnikowe/04-bjt.md) Tranzystor bipolarny
- [09.04](../modules/09-mikrokontrolery-embedded/04-adc-dac-dma.md) Przetwornik A/C, C/A i DMA
