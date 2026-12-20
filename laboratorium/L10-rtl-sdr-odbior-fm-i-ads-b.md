# L10 — Odbiornik RTL-SDR: radio FM i ADS-B

> Laboratorium domowe · moduły [13 Telekomunikacja](../modules/13-telekomunikacja/), [11 Pole EM, linie, anteny](../modules/11-pole-em-linie-anteny/) i [M05 SDR w praktyce](../masters/M05-sdr-w-praktyce/)

## Cel

Odebrać i zdemodulować radio FM i sygnały ADS-B samolotów tanim odbiornikiem RTL-SDR, zrozumieć dobór częstotliwości próbkowania, zbudować prostą antenę i porównać zasięg z budżetem łącza.

## Potrzebne wyposażenie

- odbiornik RTL-SDR (najlepiej wersja z TCXO), antena teleskopowa,
- do ADS-B: antena ćwierćfalowa 1090 MHz (ok. 6,9 cm pręt nad płaszczyzną z kilku przewodów) lub kolinearna, opcjonalnie LNA z filtrem 1090 MHz,
- komputer z GNU Radio lub Pythonem (`pyrtlsdr`) oraz programem `dump1090`.

## Przepisy

Odbiór jest dozwolony, ale treść nieprzeznaczonych dla ogółu transmisji objęta jest tajemnicą komunikacji — nie wolno jej rozpowszechniać ani wykorzystywać. Nie nadawaj niczego bez uprawnień.

## Przebieg

1. Uruchom odbiór pasma 88–108 MHz z próbkowaniem 2,4 MS/s. Obejrzyj widmo, znajdź stacje, zobacz szerokość ich widma.
2. Zdemoduluj FM: przesunięcie częstotliwości, filtr i decymacja do 240 lub 480 kS/s, dyskryminator fazy ($\arg(s[n]s^*[n-1])$), deemfaza 50 µs, decymacja do 48 kHz.
3. W widmie sygnału po demodulacji znajdź pilot stereo 19 kHz, sygnał różnicowy 38 kHz i RDS 57 kHz.
4. Zbuduj antenę ćwierćfalową 1090 MHz; uruchom `dump1090` i zbierz pozycje samolotów przez godzinę. Wyznacz maksymalny zasięg.
5. Porównaj zasięg z obliczonym budżetem łącza i horyzontem radiowym; sprawdź efekt LNA lub lepszej lokalizacji anteny.

## Czego się spodziewać

```python
import numpy as np
c, k = 2.998e8, 1.380649e-23

# RTL-SDR: odbiór radia FM i sygnałów ADS-B
# 1) FM: dewiacja 75 kHz, pasmo akustyczne (z pilotem stereo i RDS) do ok. 60 kHz
dev, fm = 75e3, 15e3
print(f"pasmo Carsona (mono, 15 kHz): {2*(dev + fm)/1e3:.0f} kHz; z sygnałem stereo i RDS (do ok. 60 kHz): {2*(dev + 60e3)/1e3:.0f} kHz")
fs = 2.4e6
for dec in (5, 10):
    print(f"próbkowanie {fs/1e6} MS/s, decymacja ×{dec}: {fs/dec/1e3:.0f} kS/s — "
          f"{'wystarcza' if fs/dec > 2*(dev + 60e3) else 'za mało'} dla pełnego multipleksu")
print(f"8-bitowy przetwornik: teoretyczny zakres dynamiki {6.02*8 + 1.76:.0f} dB (praktycznie mniej)")

# 2) ADS-B 1090 MHz: zasięg z budżetu łącza i z horyzontu radiowego
f = 1090e6; lam = c/f
Pt_dBm = 10*np.log10(250)+30                      # nadajnik transpondera ok. 250 W
for nazwa, NF, Gr in [("RTL-SDR bez LNA, antena ćwierćfalowa", 7.0, 2.0), ("z LNA i filtrem 1090 MHz", 1.5, 2.0)]:
    N = -174 + NF + 10*np.log10(2e6)              # szum w paśmie ok. 2 MHz
    Pmin = N + 12                                 # wymagany SNR ok. 12 dB dla impulsów PPM
    Lmax = Pt_dBm + 0 + Gr - 3 - Pmin             # antena samolotu 0 dBi, straty kabla 3 dB
    d = 10**(Lmax/20)*lam/(4*np.pi)
    print(f"{nazwa}: czułość {Pmin:.0f} dBm, zasięg z budżetu (wolna przestrzeń) {d/1e3:.0f} km")
for h_ant in (5, 30):
    for h_sam in (3000, 11000):
        d_h = 4.12*(np.sqrt(h_ant) + np.sqrt(h_sam))  # horyzont radiowy (k = 4/3), km
        print(f"antena {h_ant:2d} m, samolot {h_sam:5d} m: horyzont radiowy {d_h:.0f} km")
```

Stacja FM zajmuje ok. 180 kHz (Carson dla 15 kHz), a z sygnałem stereo i RDS ok. 270 kHz — decymacja z 2,4 MS/s do 480 kS/s wystarcza, do 240 kS/s obcina multipleks. Teoretyczny zakres dynamiki 8-bitowego przetwornika to ok. 50 dB. Dla ADS-B budżet łącza w wolnej przestrzeni daje setki kilometrów (ok. 390 km bez LNA, ok. 730 km z LNA), ale realny zasięg ogranicza horyzont radiowy: dla anteny na 5 m i samolotu na 11 km — ok. 440 km, dla samolotu na 3 km — ok. 235 km — oraz przeszkody terenowe i budynki.

## Pytania kontrolne

1. Dlaczego do demodulacji FM wystarcza faza między kolejnymi próbkami?
2. Po co jest deemfaza i dlaczego w Europie ma 50 µs?
3. Dlaczego LNA przy antenie poprawia czułość bardziej niż wzmacniacz za kablem?
4. Czemu ADS-B ma zasięg ograniczony bardziej przez horyzont niż przez moc?

<details>
<summary>Odpowiedzi</summary>

1. Częstotliwość chwilowa to pochodna fazy; różnica faz kolejnych próbek pomnożona przez $f_s/(2\pi)$ to częstotliwość chwilowa, czyli sygnał modulujący
2. Nadajnik podbija wysokie częstotliwości (preemfaza), bo szum po demodulacji FM rośnie z częstotliwością; odbiornik je tłumi, poprawiając SNR. Stała 50 µs to norma europejska (w USA 75 µs)
3. Ze wzoru Friisa: straty kabla przed pierwszym wzmacniaczem dodają się wprost do współczynnika szumu; LNA przy antenie ustala współczynnik szumu całego toru
4. Fale 1090 MHz rozchodzą się praktycznie po linii prostej; nadajnik ma setki watów, więc budżet daje zasięg większy niż odległość, z której samolot jest w ogóle widoczny nad horyzontem
</details>

## Powiązane tematy

- [13.02](../modules/13-telekomunikacja/02-modulacje-analogowe.md) Modulacje analogowe: AM i FM
- [11.08](../modules/11-pole-em-linie-anteny/08-propagacja-i-budzet-lacza.md) Propagacja fal radiowych i budżet łącza
- [M05.04](../masters/M05-sdr-w-praktyce/04-demodulacja-analogowa.md) Demodulacja analogowa
- [M05.08](../masters/M05-sdr-w-praktyce/08-praktyka-ads-b-i-przepisy.md) Praktyka: dekodowanie ADS-B
