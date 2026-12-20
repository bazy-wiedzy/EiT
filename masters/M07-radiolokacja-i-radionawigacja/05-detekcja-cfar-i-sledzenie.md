# M07.05 — Detekcja CFAR i śledzenie celów

> ścieżka magisterska (II stopień)

## Po co to jest

Próg detekcji ustawiony na stałe działa tylko wtedy, gdy znamy moc szumu i zakłóceń — a ta zmienia się z odległością, pogodą, terenem i interferencjami. Detektory o stałym prawdopodobieństwie fałszywego alarmu (CFAR) estymują tło lokalnie i dopasowują próg na bieżąco. Pojedyncze detekcje to jednak dopiero punkty: z nich trzeba zbudować trajektorie (tracki), odrzucić fałszywe alarmy, przewidzieć ruch. Ten temat łączy statystykę detekcji z filtrem Kalmana z [M01.07](../M01-estymacja-detekcja-filtracja/07-filtr-kalmana.md).

## Teoria w pigułce

### CA-CFAR

Dla komórki testowej (CUT) uśrednia się moc w $N$ komórkach referencyjnych po obu stronach, z pominięciem kilku komórek ochronnych (echo celu rozlewa się na sąsiadów). Próg: $T = \alpha\hat\mu$. Dla szumu gaussowskiego zespolonego (moc wykładnicza):

$$P_{fa} = \Big(1 + \frac{\alpha}{N}\Big)^{-N} \quad\Rightarrow\quad \alpha = N\big(P_{fa}^{-1/N} - 1\big)$$

Estymata tła ma wariancję, więc próg musi być nieco wyżej niż przy znanym tle ($-\ln P_{fa}$) — **strata CFAR** (dla $N = 32$, $P_{fa} = 10^{-4}$ ok. 0,6 dB).

### Warianty

- **GO-CFAR** (greatest of) — większa z dwóch połówek: mniej fałszywych alarmów na krawędzi strefy zakłóceń, ale gorsze maskowanie.
- **SO-CFAR** (smallest of) — lepszy przy bliskich celach, gorszy na krawędziach.
- **OS-CFAR** (ordered statistic) — $k$-ta wartość posortowanych komórek referencyjnych (zwykle $k \approx 3N/4$): odporny na cele w oknie referencyjnym (**maskowanie**) i krawędzie; $P_{fa} = \prod_{i=0}^{k-1}\frac{N-i}{N-i+T}$.
- CFAR dwuwymiarowy na mapie odległość–Doppler (okno w kształcie pierścienia), CFAR dla clutteru o rozkładach z ciężkimi ogonami (Weibull, K) — adaptacja parametru kształtu.

### Śledzenie

1. **Predykcja** stanu (położenie, prędkość, ewentualnie przyspieszenie) modelem ruchu — filtr Kalmana (stała prędkość, stałe przyspieszenie), filtry α–β jako przypadek ustalony, IMM (kilka modeli manewru).
2. **Bramkowanie:** do tracku przypisuje się tylko pomiary w obszarze $d^2 = \nu^T S^{-1}\nu < \gamma$ (odległość Mahalanobisa, $\gamma$ z rozkładu $\chi^2$).
3. **Asocjacja:** najbliższy sąsiad (NN), globalny najbliższy sąsiad (przydział optymalny — algorytm węgierski), PDA/JPDA (ważenie wszystkich pomiarów w bramce), MHT (wiele hipotez).
4. **Zarządzanie trackami:** inicjacja regułą „M z N” (np. 3 detekcje w 4 skanach), utrzymanie, usuwanie po kilku brakach.

## Przykład rozwiązany

Profil 1000 komórek, od komórki 600 strefa deszczu +15 dB; cele 13 dB nad lokalnym tłem w komórkach 200, 204, 208 (grupa), 450, 606 (tuż za krawędzią), 800. CA-CFAR: $N = 32$, 2 komórki ochronne, $P_{fa} = 10^{-4}$ → $\alpha = 10\text{,}67$ (10,3 dB nad średnią), strata 0,64 dB; OS-CFAR $k = 24$, $T = 8\text{,}58$.

| Detektor | Wykryte cele | Fałszywe alarmy |
|---|---|---|
| próg stały (dla tła bez deszczu) | wszystkie | 290 (w strefie deszczu) |
| CA-CFAR | 450, 606, 800 | 0 |
| GO-CFAR | 450, 606, 800 | 0 |
| OS-CFAR | wszystkie 6 | 0 |

Grupa trzech bliskich celów wzajemnie podnosi sobie próg w CA- i GO-CFAR (maskowanie); OS-CFAR odrzuca najwyższe wartości z okna. Empiryczne $P_{fa}$ CA-CFAR w jednorodnym szumie: $1\text{,}1\cdot 10^{-4}$.

Śledzenie celu (Kalman, stała prędkość, pomiar odległości $\sigma = 15$ m, średnio 3 fałszywe pomiary na skan, bramka $\chi^2$ 9,21): RMS błędu odległości 9,0 m, prędkości 3,78 m/s; bramka odrzuciła 161 pomiarów.

## Typowe pułapki

- **Za mało komórek ochronnych** — energia celu (listki, rozmycie) trafia do okna referencyjnego i podnosi próg.
- **CA-CFAR w gęstym środowisku celów** (ruch drogowy, formacja samolotów) — maskowanie; lepszy OS-CFAR.
- **Założenie rozkładu wykładniczego dla clutteru morskiego lub miejskiego** — ciężkie ogony dają $P_{fa}$ o rzędy wielkości większe.
- **Zbyt ciasna bramka** przy manewrującym celu — track zostaje zgubiony; zbyt szeroka — przechwytuje fałszywe pomiary.
- **Inicjacja tracków z każdej detekcji** — tysiące fałszywych tracków; konieczna reguła potwierdzania.

## Ćwiczenie komputerowe

CA-, GO- i OS-CFAR na profilu z krawędzią tła i grupą celów, empiryczne $P_{fa}$ oraz śledzenie filtrem Kalmana z bramkowaniem:

```python
import numpy as np

rng = np.random.default_rng(5)

# Profil mocy (detektor kwadratowy): szum o mocy 1, od komórki 600 strefa zakłóceń (np. deszcz) +15 dB, cele
M = 1000
moc_tla = np.where(np.arange(M) < 600, 1.0, 10**1.5)
x = moc_tla * rng.exponential(1.0, M)          # |szum zespolony gaussowski|^2 ma rozkład wykładniczy
cele = {200: 13, 204: 13, 208: 13, 450: 13, 606: 13, 800: 13}   # komórka: SNR [dB] względem lokalnego tła
for k, snr in cele.items():
    x[k] += moc_tla[k] * 10**(snr/10)

Pfa, N, G = 1e-4, 32, 2                        # prawdopodobieństwo fałszywego alarmu, komórki referencyjne, ochronne
alfa = N * (Pfa**(-1/N) - 1)                   # CA-CFAR dla rozkładu wykładniczego
print(f"CA-CFAR: N = {N}, Pfa = {Pfa:g} -> współczynnik progu α = {alfa:.2f} ({10*np.log10(alfa):.1f} dB nad średnią)")
print(f"strata CFAR względem progu przy znanym tle (-ln Pfa = {np.log(1/Pfa):.2f}): {10*np.log10(alfa/np.log(1/Pfa)):.2f} dB")

# OS-CFAR: Pfa = prod_{i<k} (N-i)/(N-i+T) — współczynnik T wyznaczony numerycznie (bisekcja)
k_os = int(0.75 * N)
lo, hi = 0.1, 100.0
for _ in range(80):
    T_os = (lo + hi) / 2
    if np.prod([(N-i)/(N-i+T_os) for i in range(k_os)]) > Pfa: lo = T_os
    else: hi = T_os
print(f"OS-CFAR: k = {k_os}, współczynnik T = {T_os:.2f}")

def cfar(x, rodzaj):
    det = []
    h = N // 2
    for i in range(h + G, M - h - G):
        ref = np.r_[x[i-G-h:i-G], x[i+G+1:i+G+1+h]]
        if rodzaj == "CA":
            prog = alfa * ref.mean()
        elif rodzaj == "GO":                    # większa z dwóch połówek — odporność na krawędź tła
            prog = alfa * max(ref[:h].mean(), ref[h:].mean())
        else:                                   # OS: k-ta statystyka pozycyjna (odporność na sąsiednie cele)
            prog = T_os * np.sort(ref)[k_os-1]
        if x[i] > prog: det.append(i)
    return det
prog_staly = np.log(1/Pfa)                     # próg dla znanego tła = 1
det_staly = list(np.flatnonzero(x > prog_staly))
print(f"próg stały (dla tła 1): {len(det_staly)} detekcji, z czego fałszywych {sum(1 for d in det_staly if d not in cele)}")
for r in ("CA", "GO", "OS"):
    d = cfar(x, r)
    traf = sorted(k for k in cele if k in d)
    print(f"{r}-CFAR: wykryte cele {traf}, fałszywe alarmy {len([i for i in d if i not in cele])}")

# empiryczne Pfa CA-CFAR w jednorodnym szumie
proby = rng.exponential(1.0, (200000, N + 1))
fa = np.mean(proby[:, 0] > alfa * proby[:, 1:].mean(1))
print(f"empiryczne Pfa CA-CFAR w jednorodnym szumie: {fa:.1e}")

# Śledzenie: filtr Kalmana (stała prędkość) z bramkowaniem pomiarów
T, sig_r = 1.0, 15.0
F = np.array([[1, T], [0, 1]]); H = np.array([[1.0, 0.0]])
Q = 2.0**2 * np.array([[T**4/4, T**3/2], [T**3/2, T**2]]); Rm = np.array([[sig_r**2]])
x_t = np.array([5000.0, -40.0]); x_e = np.array([4950.0, 0.0]); P = np.diag([100.0**2, 50.0**2])
bledy, odrzucone = [], 0
for k in range(60):
    x_t = F @ x_t + rng.multivariate_normal([0, 0], Q)
    pomiary = [x_t[0] + sig_r*rng.standard_normal()] + list(rng.uniform(2000, 6000, rng.poisson(3)))   # + fałszywe
    x_p = F @ x_e; P_p = F @ P @ F.T + Q
    S_ = H @ P_p @ H.T + Rm
    d2 = [((z - (H @ x_p)[0])**2) / S_[0, 0] for z in pomiary]
    j = int(np.argmin(d2))
    odrzucone += len(pomiary) - (1 if d2[j] < 9.21 else 0)    # bramka chi^2 (1 st. swobody, 99,76%)
    if d2[j] < 9.21:
        K = P_p @ H.T / S_[0, 0]
        x_e = x_p + (K * (pomiary[j] - (H @ x_p)[0])).ravel(); P = (np.eye(2) - K @ H) @ P_p
    else:
        x_e, P = x_p, P_p
    if k >= 10: bledy.append(x_e - x_t)
b = np.array(bledy)
print(f"śledzenie (60 skanów, średnio 3 fałszywe pomiary na skan): RMS błędu odległości {np.sqrt(np.mean(b[:,0]**2)):.1f} m "
      f"(pomiar {sig_r:.0f} m), prędkości {np.sqrt(np.mean(b[:,1]**2)):.2f} m/s; odrzucone przez bramkę: {odrzucone}")
```

Rozszerzenia: zaimplementuj dwuwymiarowy CA-CFAR na mapie odległość–Doppler z [04](04-radar-fmcw.md); zastąp clutter rozkładem Weibulla i zmierz rzeczywiste $P_{fa}$; dodaj drugi cel krzyżujący się z pierwszym i porównaj asocjację NN z globalną (`scipy.optimize.linear_sum_assignment`); zaimplementuj inicjację „2 z 3”.

## Zadania

1. Oblicz współczynnik progu CA-CFAR dla $N = 16$ i $P_{fa} = 10^{-6}$. Ile wynosi strata CFAR względem progu przy znanym tle?
2. Dlaczego w CFAR stosuje się komórki ochronne?
3. Kiedy OS-CFAR jest lepszy od CA-CFAR, a kiedy gorszy?
4. Bramka $\chi^2$ dla pomiaru dwuwymiarowego (odległość, kąt) ma próg 9,21. Jakie jest prawdopodobieństwo, że prawdziwy pomiar wypadnie poza bramką?
5. Jak działa inicjacja tracku regułą „M z N” i co daje?

<details>
<summary>Odpowiedzi</summary>

1. $\alpha = 16(10^{6/16} - 1) \approx 21\text{,}9$; próg przy znanym tle $\ln 10^6 \approx 13\text{,}8$; strata $10\lg(21\text{,}9/13\text{,}8) \approx 2\text{,}0$ dB
2. Echo celu zajmuje kilka komórek (szerokość listka głównego, okno, rozmycie); bez komórek ochronnych energia celu podnosi estymatę tła i obniża $P_d$
3. Lepszy przy wielu celach w oknie referencyjnym (maskowanie) i na krawędziach clutteru; gorszy (nieco większa strata CFAR) w jednorodnym szumie i przy grupach wielu komórek o wysokiej mocy przekraczających $N - k$
4. Dla 2 stopni swobody $P(\chi^2_2 > 9\text{,}21) = e^{-9\text{,}21/2} \approx 1\%$
5. Track kandydujący jest potwierdzany, jeśli w $N$ kolejnych skanach co najmniej $M$ razy pojawi się pomiar w bramce; fałszywe alarmy rzadko układają się w spójną trajektorię, więc liczba fałszywych tracków maleje drastycznie przy niewielkim opóźnieniu potwierdzenia prawdziwych celów
</details>

## Źródła

- [MIT RES.LL-001 Introduction to Radar Systems — Detection, Tracking](https://ocw.mit.edu/courses/res-ll-001-introduction-to-radar-systems-spring-2007/)
- [M01.07 Filtr Kalmana](../M01-estymacja-detekcja-filtracja/07-filtr-kalmana.md) i [M01.08 Nieliniowe filtry i fuzja](../M01-estymacja-detekcja-filtracja/08-nieliniowe-filtry-i-fuzja.md)
- M. A. Richards — *Fundamentals of Radar Signal Processing* (książka płatna); Y. Bar-Shalom i in. — *Estimation with Applications to Tracking and Navigation* (książka płatna)
