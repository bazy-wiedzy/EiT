# M07.01 — Równanie radarowe i wykrywanie celów w szumie

> ścieżka magisterska (II stopień)

## Po co to jest

Każdy projekt radaru — od samochodowego czujnika 77 GHz po radar kontroli lotów — zaczyna się od pytania: z jakiej odległości wykryjemy cel o danej skutecznej powierzchni odbicia z wymaganym prawdopodobieństwem wykrycia i dopuszczalną liczbą fałszywych alarmów? Odpowiada na nie równanie radarowe połączone z teorią detekcji z [M01.01](../M01-estymacja-detekcja-filtracja/01-teoria-detekcji.md). Ten rachunek pozwala dobrać moc nadajnika, antenę, czas obserwacji i liczbę impulsów, zanim powstanie jakikolwiek sprzęt.

## Teoria w pigułce

### Równanie radarowe

Gęstość mocy u celu $P_tG/(4\pi R^2)$; cel o skutecznej powierzchni odbicia (RCS) $\sigma$ rozprasza moc $\sigma\cdot$ gęstość; antena odbiorcza o powierzchni skutecznej $A_e = G\lambda^2/(4\pi)$ zbiera ją po drodze powrotnej. Stosunek sygnału do szumu dla jednego impulsu:

$$\mathrm{SNR} = \frac{P_t G^2 \lambda^2 \sigma}{(4\pi)^3 R^4\, k T_0 B F L}$$

- $R^4$ — podwojenie zasięgu wymaga 16 razy (12 dB) więcej mocy lub czułości.
- $kT_0B F$ — moc szumu odbiornika ($kT_0 = -174$ dBm/Hz, $F$ — współczynnik szumu, [21](../../modules/21-procesy-losowe-szum/)); $L$ — straty (linie, radom, przetwarzanie, atmosfera).
- Dla impulsu z kompresją ([02](02-kompresja-impulsu.md)) w SNR liczy się energia impulsu $P_t\tau$, a nie moc szczytowa: $\mathrm{SNR} \propto P_t\tau/(kT_0F)$.
- RCS: kula o promieniu $a \gg \lambda$ — $\pi a^2$; człowiek ok. 1 m², samochód 10–100 m², ptak 0,01 m², samolot myśliwski 1–10 m², obiekty o obniżonej wykrywalności — rzędy wielkości mniej. RCS silnie zależy od kąta i częstotliwości (fluktuacje — modele Swerlinga).

### Wykrywanie

Detektor porównuje moc w komórce z progiem. Przy szumie gaussowskim zespolonym moc ma rozkład wykładniczy, więc próg dla prawdopodobieństwa fałszywego alarmu $P_{fa}$ wynosi $-\ln P_{fa}$ (w jednostkach mocy szumu). Prawdopodobieństwo wykrycia $P_d$ dla celu o stałym RCS daje funkcja Marcuma; przybliżenie Albersheima wymaganego SNR na impuls (w dB) przy $N$ impulsach całkowanych niekoherentnie:

$$\mathrm{SNR}_{dB} \approx -5\log_{10}N + \Big(6\text{,}2 + \frac{4\text{,}54}{\sqrt{N + 0\text{,}44}}\Big)\log_{10}\big(A + 0\text{,}12AB + 1\text{,}7B\big), \quad A = \ln\frac{0\text{,}62}{P_{fa}},\ B = \ln\frac{P_d}{1 - P_d}$$

Dla $P_d = 0\text{,}9$, $P_{fa} = 10^{-6}$ i $N = 1$ to ok. 13,1 dB.

### Całkowanie impulsów

- **Koherentne** (z zachowaniem fazy — np. FFT dopplerowskie): zysk $N$ razy (10 lg $N$ dB).
- **Niekoherentne** (sumowanie mocy po detekcji): zysk mniejszy, rośnie wolniej niż $N$ (straty całkowania).
- Fluktuujące cele (Swerling 1–4) wymagają przy pojedynczym impulsie znacznie większego SNR dla wysokiego $P_d$ — różnorodność częstotliwościowa lub wiele obserwacji pomaga.

## Przykład rozwiązany

Radar nawigacyjny pasma X: 25 kW, antena 30 dBi, 9,4 GHz, impuls 1 µs ($B = 1$ MHz), $F = 4$ dB, straty 6 dB.

| Cel | 5 km | 20 km | 40 km |
|---|---|---|---|
| łódź 10 m² | 37,1 dB | 13,0 dB | 1,0 dB |
| boja 1 m² | 27,1 dB | 3,0 dB | −9,0 dB |
| ptak 0,01 m² | 7,1 dB | −17,0 dB | −29,0 dB |

Wymagany SNR na impuls dla $P_d = 0\text{,}9$, $P_{fa} = 10^{-6}$ (cel o stałym RCS): 13,18 dB dla jednego impulsu; przy 10 impulsach całkowanych niekoherentnie 5,27 dB (koherentnie wystarczyłoby 3,18 dB), przy 100 impulsach −1,26 dB (koherentnie −6,82 dB). Zasięg wykrycia łodzi: 19,8 km dla jednego impulsu, 31,2 km dla 10 impulsów.

## Typowe pułapki

- **Mylenie zysku anteny w dB z liniowym** albo podstawianie $G$ zamiast $G^2$ (antena nadawcza i odbiorcza).
- **Pominięcie strat** (zwykle 5–15 dB łącznie) — zasięg z równania jest wtedy o kilkadziesiąt procent zawyżony.
- **Liczenie szumu w paśmie innym niż pasmo filtru dopasowanego** — przy kompresji impulsu SNR zależy od energii, nie od mocy szczytowej.
- **Stały RCS dla rzeczywistych celów** — fluktuacje wymagają większego zapasu SNR.
- **Zapominanie, że $P_{fa}$ dotyczy każdej komórki** — przy milionach komórek odległość–prędkość–kąt na sekundę $P_{fa} = 10^{-6}$ to nadal kilka fałszywych alarmów na sekundę.

## Ćwiczenie komputerowe

Równanie radarowe, wymagany SNR dla zadanych $P_d$ i $P_{fa}$ (rozkłady chi-kwadrat) i zasięg wykrycia przy całkowaniu impulsów:

```python
import numpy as np
from scipy.stats import ncx2, chi2

k, T0 = 1.380649e-23, 290.0
c = 299_792_458.0

def snr_radar(Pt, G, f, sigma, R, B, F_dB, L_dB):
    """Równanie radarowe (pojedynczy impuls): SNR = Pt G^2 λ^2 σ / ((4π)^3 R^4 k T0 B F L)."""
    lam = c / f
    F, L = 10**(F_dB/10), 10**(L_dB/10)
    return Pt * G**2 * lam**2 * sigma / ((4*np.pi)**3 * R**4 * k * T0 * B * F * L)

# Radar nawigacyjny pasma X: 25 kW, antena 30 dBi, impuls 1 µs (B = 1 MHz), szum 4 dB, straty 6 dB
Pt, G, f, B, F_dB, L_dB = 25e3, 10**3.0, 9.4e9, 1e6, 4.0, 6.0
for nazwa, sigma in (("łódź 10 m²", 10.0), ("boja 1 m²", 1.0), ("ptak 0,01 m²", 0.01)):
    for R_km in (5, 20, 40):
        snr = snr_radar(Pt, G, f, sigma, R_km*1e3, B, F_dB, L_dB)
        print(f"{nazwa:13s} R = {R_km:2d} km: SNR = {10*np.log10(snr):6.1f} dB")

# Wykrywanie: prawdopodobieństwo fałszywego alarmu 1e-6, cel o stałym RCS (Swerling 0), detektor kwadratowy
Pfa = 1e-6
def Pd_niekoherentnie(snr1, N):
    """N impulsów sumowanych niekoherentnie (detektor energii): statystyka ~ chi^2 (niecentralny)."""
    prog = chi2.isf(Pfa, 2*N)                 # próg dla szumu (2N stopni swobody, wariancja 1/2 na składową)
    return ncx2.sf(prog, 2*N, 2*N*snr1)
def snr_wymagany(Pd, N):
    lo, hi = -10.0, 30.0
    for _ in range(60):
        mid = (lo + hi) / 2
        if Pd_niekoherentnie(10**(mid/10), N) < Pd: lo = mid
        else: hi = mid
    return mid
for N in (1, 10, 100):
    s = snr_wymagany(0.9, N)
    print(f"Pd = 0,9, Pfa = 1e-6, N = {N:3d} impulsów (niekoherentnie): SNR na impuls {s:5.2f} dB "
          f"(całkowanie koherentne wymagałoby {snr_wymagany(0.9, 1) - 10*np.log10(N):5.2f} dB)")

# Zasięg dla łodzi 10 m² przy wymaganym SNR (1 impuls i 10 impulsów)
for N in (1, 10):
    s = 10**(snr_wymagany(0.9, N)/10)
    R_max = (snr_radar(Pt, G, f, 10.0, 1.0, B, F_dB, L_dB) / s) ** 0.25
    print(f"zasięg wykrycia łodzi 10 m² (Pd 0,9) przy N = {N:2d}: {R_max/1e3:5.1f} km")
```

Rozszerzenia: porównaj wynik z przybliżeniem Albersheima dla $N = 1, 10, 100$; dodaj fluktuacje RCS Swerling 1 (amplituda Rayleigha) i policz wymagany SNR metodą Monte Carlo; narysuj $P_d$ w funkcji odległości dla łodzi i boi.

## Zadania

1. Jak zmieni się SNR, gdy odległość do celu wzrośnie dwukrotnie?
2. Ile razy trzeba zwiększyć moc nadajnika, aby podwoić zasięg wykrycia?
3. Radar: $P_t = 1$ kW, $G = 30$ dB, $f = 10$ GHz, $\sigma = 1$ m², $R = 10$ km, $B = 1$ MHz, $F = 3$ dB, $L = 3$ dB. Oblicz SNR.
4. Jaki zysk daje koherentne całkowanie 10 impulsów?
5. Dlaczego przy kompresji impulsu w równaniu radarowym liczy się energia impulsu, a nie moc szczytowa?

<details>
<summary>Odpowiedzi</summary>

1. Spadnie 16-krotnie, czyli o 12 dB
2. 16 razy
3. $\lambda = 0\text{,}03$ m; $\mathrm{SNR} = \dfrac{10^3\cdot 10^6\cdot 9\cdot 10^{-4}\cdot 1}{(4\pi)^3\cdot 10^{16}\cdot 4\cdot 10^{-21}\cdot 10^6\cdot 2\cdot 2} \approx 2\text{,}8$, czyli ok. 4,5 dB
4. 10 dB (10-krotny wzrost SNR)
5. Filtr dopasowany daje na wyjściu SNR $= 2E/N_0$ niezależnie od kształtu impulsu; długi impuls o niskiej mocy szczytowej i dużej energii po kompresji daje ten sam SNR co krótki, silny impuls o tej samej energii
</details>

## Źródła

- [MIT RES.LL-001 Introduction to Radar Systems (MIT Lincoln Laboratory, 2007)](https://ocw.mit.edu/courses/res-ll-001-introduction-to-radar-systems-spring-2007/) — wykłady wideo i slajdy: równanie radarowe, RCS, detekcja w szumie
- [MIT RES.LL-003 Build a Small Radar System (2011)](https://ocw.mit.edu/courses/res-ll-003-build-a-small-radar-system-capable-of-sensing-range-doppler-and-synthetic-aperture-radar-imaging-january-iap-2011/) — budowa prostego radaru krok po kroku
- [M01.01 Teoria detekcji](../M01-estymacja-detekcja-filtracja/01-teoria-detekcji.md)
- M. A. Richards — *Fundamentals of Radar Signal Processing* (książka płatna)
