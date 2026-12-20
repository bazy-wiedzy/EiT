# L05 — Wzmacniacz operacyjny i filtr aktywny

> Laboratorium domowe · moduł [04 Układy analogowe](../modules/04-uklady-analogowe/)

## Cel

Zbudować filtr dolnoprzepustowy Sallen-Key 2. rzędu, zmierzyć jego charakterystykę amplitudową i fazową, porównać z modelem i ocenić wpływ tolerancji elementów oraz ograniczeń wzmacniacza.

## Potrzebne wyposażenie

- wzmacniacz operacyjny rail-to-rail (MCP6002) lub TL072 (wtedy zasilanie ±9 V),
- rezystory 11 kΩ (2 szt.), kondensatory 22 nF i 10 nF (najlepiej C0G/foliowe),
- generator i oscyloskop; alternatywnie karta dźwiękowa z programem do pomiaru charakterystyki.

## Przebieg

1. Oblicz elementy filtru Butterwortha 1 kHz ze wzmocnieniem 1 ($C_1$ w pętli sprzężenia, $C_2$ do masy, $C_1/C_2 \approx 2$) i dobierz wartości z szeregów.
2. Zasilając MCP6002 napięciem 3,3 V, ustaw składową stałą wejścia w połowie zasilania (dzielnik i kondensator sprzęgający).
3. Zmierz amplitudę i fazę wyjścia dla częstotliwości 100 Hz – 10 kHz (co najmniej 10 punktów).
4. Narysuj charakterystykę Bodego pomiarów na tle modelu; wyznacz $f_0$ i $Q$ z pomiaru.
5. Podaj sinus 10 kHz o dużej amplitudzie i sprawdź, czy wyjście nie jest ograniczone szybkością narastania.
6. (Opcjonalnie) Zastąp jeden kondensator innym egzemplarzem i zobacz, jak zmienia się charakterystyka.

## Czego się spodziewać

```python
import numpy as np
from scipy import signal

# Filtr dolnoprzepustowy Sallen-Key 2. rzędu (Butterworth, f_c = 1 kHz, wzmocnienie 1) na wzmacniaczu MCP6002 / TL072
fc = 1e3
C1, C2 = 22e-9, 10e-9                    # C1 — w pętli sprzężenia, C2 — do masy
# Dla wzmocnienia 1 i R1 = R2 = R: Q = √(C1/C2)/2 -> dobór C1/C2 = 2 dla Q = 0,707 (tu 2,2 — najbliższa para)
Q = np.sqrt(C1/C2)/2
R = 1/(2*np.pi*fc*np.sqrt(C1*C2))
print(f"R1 = R2 = {R:.0f} Ω (najbliższa wartość szeregu E24: 11 kΩ), Q = {Q:.3f}")
R = 11e3
w0 = 1/(R*np.sqrt(C1*C2))
Q = np.sqrt(R*R*C1*C2)/(C2*(2*R))
b, a = [w0**2], [1, w0/Q, w0**2]
f = np.array([100, 500, 1000, 2000, 5000, 10000])
_, H = signal.freqs(b, a, worN=2*np.pi*f)
print(f"z elementami z szeregu: f_0 = {w0/2/np.pi:.0f} Hz, Q = {Q:.3f}")
for fi, h in zip(f, H):
    print(f"  {fi:6.0f} Hz: {20*np.log10(abs(h)):6.2f} dB, faza {np.degrees(np.angle(h)):7.1f}°")
# Ograniczenia wzmacniacza: GBW 1 MHz (MCP6002) — dla wtórnika zapas ok. 1000×; szybkość narastania 0,6 V/µs
SR, Um = 0.6e6, 1.5
print(f"pasmo mocy dla amplitudy {Um} V: {SR/(2*np.pi*Um)/1e3:.0f} kHz")
# Rozrzut elementów ±5 % (Monte Carlo): rozkład f_0 i Q
rng = np.random.default_rng(5)
n = 20000
r1, r2 = R*(1 + rng.uniform(-.05, .05, (2, n)))
c1, c2 = C1*(1 + rng.uniform(-.05, .05, n)), C2*(1 + rng.uniform(-.05, .05, n))
f0 = 1/(2*np.pi*np.sqrt(r1*r2*c1*c2)); q = np.sqrt(r1*r2*c1*c2)/(c2*(r1 + r2))
print(f"rozrzut ±5 %: f_0 = {f0.mean():.0f} ± {f0.std():.0f} Hz, Q = {q.mean():.3f} ± {q.std():.3f}")
```

Obliczony rezystor 10,73 kΩ zastępuje się 11 kΩ; z kondensatorami 22 nF i 10 nF filtr ma $f_0$ ≈ 975 Hz i $Q$ ≈ 0,742 (blisko Butterwortha). Przy 1 kHz tłumienie wynosi ok. −2,8 dB, przy 2 kHz ok. −12,5 dB, przy 10 kHz ok. −40 dB (40 dB na dekadę). Rozrzut elementów ±5% daje $f_0$ = 977 ± 28 Hz i $Q$ = 0,742 ± 0,015. Pasmo mocy MCP6002 dla amplitudy 1,5 V to ok. 64 kHz — w paśmie filtru szybkość narastania nie ogranicza.

## Pytania kontrolne

1. Dlaczego w filtrze o wzmocnieniu 1 dobroć zależy tylko od stosunku kondensatorów?
2. Co się stanie z charakterystyką przy bardzo wysokich częstotliwościach (powyżej 100 kHz) i dlaczego?
3. Dlaczego do filtrów lepiej używać kondensatorów C0G niż X7R?
4. Jak zrobić filtr 4. rzędu Butterwortha?

<details>
<summary>Odpowiedzi</summary>

1. Przy $R_1 = R_2 = R$ i wzmocnieniu 1: $Q = \frac{1}{2}\sqrt{C_1/C_2}$, a $R$ ustala tylko częstotliwość
2. Tłumienie przestaje rosnąć, a nawet maleje — sygnał przenika przez $C_1$ na wyjście, a wzmacniacz o skończonym paśmie ma rosnącą impedancję wyjściową
3. X7R zmieniają pojemność z napięciem, temperaturą i czasem oraz wprowadzają zniekształcenia (efekt piezoelektryczny i nieliniowość); C0G są stabilne i liniowe
4. Kaskadą dwóch sekcji 2. rzędu o tej samej $f_0$ i dobrociach 0,541 i 1,307
</details>

## Powiązane tematy

- [04.07](../modules/04-uklady-analogowe/07-wzmacniacz-operacyjny-idealny.md) Wzmacniacz operacyjny: układy podstawowe
- [04.08](../modules/04-uklady-analogowe/08-wzmacniacz-operacyjny-rzeczywisty.md) Wzmacniacz operacyjny: parametry rzeczywiste
- [04.09](../modules/04-uklady-analogowe/09-filtry-aktywne.md) Filtry aktywne
- [08.05](../modules/08-miernictwo/05-impedancja-i-charakterystyki.md) Pomiary impedancji i charakterystyk częstotliwościowych
