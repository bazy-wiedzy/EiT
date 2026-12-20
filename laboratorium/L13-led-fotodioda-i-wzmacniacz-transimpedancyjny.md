# L13 — LED, fotodioda i wzmacniacz transimpedancyjny

> Laboratorium domowe · moduł [22 Optoelektronika i fotonika](../modules/22-optoelektronika-fotonika/)

## Cel

Zbudować proste łącze optyczne w otwartej przestrzeni: diodę LED sterowaną z mikrokontrolera i odbiornik z fotodiodą i wzmacniaczem transimpedancyjnym. Zmierzyć czułość, pasmo i szum odbiornika oraz dobrać kondensator kompensujący.

## Potrzebne wyposażenie

- dioda LED czerwona lub podczerwona (850–940 nm), fotodioda PIN (np. BPW34),
- wzmacniacz MCP6002, rezystory 100 kΩ i 1 MΩ, kondensatory 1–22 pF, rezystor do LED,
- mikrokontroler (sygnał prostokątny i transmisja UART przez światło), oscyloskop.

## Przebieg

1. Dobierz rezystor LED dla 5 i 20 mA; zmierz $U_F$ i oszacuj moc rozpraszaną.
2. Zbuduj TIA: fotodioda między wejściami (lub z polaryzacją zaporową dla mniejszej pojemności), $R_f$ = 100 kΩ, ustaw składową stałą wejścia nieodwracającego na ok. 0,2 V dla zasilania 3,3 V.
3. Oświetl fotodiodę LED modulowaną prostokątem 1 kHz z kilku odległości; zmierz amplitudę wyjścia i oblicz moc optyczną z czułości fotodiody.
4. Zwiększaj częstotliwość modulacji i wyznacz pasmo; obserwuj przerzuty bez $C_f$ i z dobranym $C_f$.
5. Zamień $R_f$ na 1 MΩ: porównaj czułość, pasmo i szum (oscyloskop przy zasłoniętej fotodiodzie).
6. Prześlij tekst UART 9600 b/s światłem z jednej płytki do drugiej.

## Czego się spodziewać

```python
import numpy as np

# LED i fotodioda: charakterystyka LED, łącze optyczne na krótkim dystansie, wzmacniacz transimpedancyjny
# 1) LED czerwona: rezystor szeregowy i moc
for U in (3.3, 5.0):
    for I in (5e-3, 20e-3):
        R = (U - 1.9)/I
        print(f"zasilanie {U} V, prąd {I*1e3:2.0f} mA: R = {R:.0f} Ω, moc w R {I**2*R*1e3:.0f} mW")
# 2) Fotodioda BPW34 (czułość ok. 0,6 A/W przy 850 nm, pojemność ok. 70 pF przy 0 V, 25 pF przy 5 V zaporowo)
P_opt = np.array([1e-6, 10e-6, 100e-6])
for Rf in (100e3, 1e6):
    wy = [0.6*p*Rf for p in P_opt]
    print(f"R_f = {Rf/1e3:5.0f} kΩ: dla 1, 10, 100 µW wyjście",
          ", ".join(f"{u*1e3:.0f} mV" if u < 3.2 else "nasycenie (> 3,2 V)" for u in wy))
# 3) Pasmo i kompensacja TIA (MCP6002: GBW 1 MHz, zasilanie 3,3 V) — C_f dla zapasu fazy ok. 45° (w praktyce trochę więcej)
for Cd in (70e-12, 25e-12):
    for Rf in (100e3, 1e6):
        Cin = Cd + 6e-12
        f3 = np.sqrt(1e6/(2*np.pi*Rf*Cin))
        Cf = np.sqrt(Cin/(2*np.pi*Rf*1e6))
        print(f"C_d = {Cd*1e12:2.0f} pF, R_f = {Rf/1e3:5.0f} kΩ: pasmo ok. {f3/1e3:5.1f} kHz, C_f ≈ {Cf*1e12:.1f} pF")
# 4) Szum: termiczny R_f i śrutowy prądu ciemnego (2 nA) w paśmie 10 kHz
B = 10e3
for Rf in (100e3, 1e6):
    i_th = np.sqrt(4*1.38e-23*300/Rf*B); i_sh = np.sqrt(2*1.602e-19*2e-9*B)
    print(f"R_f = {Rf/1e3:5.0f} kΩ: szum prądowy {np.hypot(i_th, i_sh)*1e12:.0f} pA RMS -> NEP-moc ok. {np.hypot(i_th, i_sh)/0.6*1e9:.2f} nW")
```

Przy 3,3 V i 20 mA rezystor LED to ok. 70 Ω, przy 5 V — ok. 155 Ω. Fotodioda o czułości 0,6 A/W z $R_f$ = 100 kΩ daje 60 mV przy 1 µW i 600 mV przy 10 µW; przy 100 µW wyjście się nasyca (przy $R_f$ = 1 MΩ — już przy 10 µW). Pasmo TIA z MCP6002 wynosi ok. 145 kHz dla 100 kΩ i 70 pF pojemności fotodiody, ok. 46 kHz dla 1 MΩ; polaryzacja zaporowa (25 pF) poszerza je do ok. 227 i 72 kHz. Kondensator kompensujący wychodzi 2–11 pF. Szum prądowy w paśmie 10 kHz to ok. 41 pA dla 100 kΩ i 13 pA dla 1 MΩ — większy rezystor sprzężenia daje lepszą czułość kosztem pasma.

## Pytania kontrolne

1. Dlaczego TIA zamiast zwykłego rezystora obciążenia fotodiody?
2. Jak polaryzacja zaporowa fotodiody wpływa na pasmo i prąd ciemny?
3. Dlaczego bez $C_f$ wzmacniacz może oscylować?
4. Jak oświetlenie zewnętrzne (światło dzienne, świetlówki) wpływa na odbiornik i jak się przed tym bronić?

<details>
<summary>Odpowiedzi</summary>

1. TIA utrzymuje stałe napięcie na fotodiodzie (wirtualna masa), więc pojemność fotodiody nie tworzy dużej stałej czasowej z rezystorem — pasmo jest znacznie szersze przy tym samym wzmocnieniu transimpedancyjnym
2. Pojemność złącza maleje (szersza warstwa zubożona) i nośniki szybciej są zbierane — pasmo rośnie; prąd ciemny i jego szum śrutowy rosną
3. Pojemność wejściowa z $R_f$ tworzy biegun w torze sprzężenia zwrotnego, który z biegunem wzmacniacza daje przesunięcie fazy bliskie 180° — zapas fazy maleje; $C_f$ wprowadza kompensujące zero
4. Dodaje składową stałą (może nasycić TIA) i zakłócenia 100 Hz z harmonicznymi; pomaga modulacja sygnału na wyższej częstotliwości i filtr górnoprzepustowy, filtr optyczny podczerwieni, osłona
</details>

## Powiązane tematy

- [22.02](../modules/22-optoelektronika-fotonika/02-diody-led.md) Diody LED i ich sterowanie
- [22.04](../modules/22-optoelektronika-fotonika/04-fotodetektory.md) Fotodetektory
- [22.05](../modules/22-optoelektronika-fotonika/05-wzmacniacz-transimpedancyjny.md) Wzmacniacz transimpedancyjny
- [21.06](../modules/21-procesy-losowe-szum/06-szum-w-ukladach-elektronicznych.md) Szum w układach elektronicznych
