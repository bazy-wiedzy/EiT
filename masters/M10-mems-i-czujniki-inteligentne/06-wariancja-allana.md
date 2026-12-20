# M10.06 — Wariancja Allana i charakteryzacja szumu czujników inercjalnych

> ścieżka magisterska (II stopień)

## Po co to jest

Karta katalogowa żyroskopu podaje „gęstość szumu”, „ARW”, „niestabilność biasu” — a przydatność czujnika do nawigacji, stabilizacji czy pomiaru drgań zależy od tego, jak szum zachowuje się w różnych skalach czasu. Zwykłe odchylenie standardowe tego nie pokazuje (dla błądzenia losowego nawet nie istnieje w sensie ustalonym). Wariancja Allana, wymyślona do badania stabilności zegarów atomowych, rozdziela poszczególne procesy szumowe na jednym wykresie i jest standardową metodą charakteryzacji czujników inercjalnych (IEEE Std 952 dla żyroskopów). Wykorzystuje teorię procesów losowych z [21](../../modules/21-procesy-losowe-szum/).

## Teoria w pigułce

### Definicja

Dla nieruchomego czujnika rejestruje się długi przebieg $\Omega(t)$ (godziny). Dla czasu uśredniania $\tau = m\tau_0$:

$$\sigma^2(\tau) = \frac{1}{2}\big\langle(\bar\Omega_{k+1} - \bar\Omega_k)^2\big\rangle = \frac{1}{2\tau^2}\big\langle(\theta_{k+2m} - 2\theta_{k+m} + \theta_k)^2\big\rangle$$

gdzie $\bar\Omega_k$ — średnie w kolejnych przedziałach $\tau$, a $\theta = \int\Omega\,dt$ (estymator z nakładaniem, liczony z sumy skumulowanej). Odchylenie Allana $\sigma(\tau)$ rysuje się w skali log–log.

### Procesy szumowe i ich nachylenia

| Proces | Nachylenie $\sigma(\tau)$ | Odczyt parametru |
|---|---|---|
| szum kwantyzacji | −1 | — |
| **ARW** (biały szum prędkości → błądzenie losowe kąta) | −1/2 | $N = \sigma(\tau = 1\text{ s})$ |
| **niestabilność biasu** (szum $1/f$) | 0 (płaski) | $B = \sigma_{min}/0\text{,}664$ |
| **RRW** (błądzenie losowe prędkości) | +1/2 | $K = \sigma(\tau = 3\text{ s})$ na prostej +1/2 |
| dryf liniowy (rampa) | +1 | — |

Jednostki: ARW w °/√h (= gęstość szumu w °/h/√Hz podzielona przez 60), niestabilność biasu w °/h. ARW wyznacza błąd kąta po całkowaniu: $\sigma_\theta(t) = N\sqrt{t}$. Stały bias nie wpływa na wariancję Allana (różnice średnich) — trzeba go mierzyć osobno.

### Zastosowania

- Porównanie czujników i weryfikacja karty katalogowej.
- Parametry modelu szumu do filtru Kalmana (gęstości szumu procesu — [07](07-fuzja-danych-imu.md), [M01.07](../M01-estymacja-detekcja-filtracja/07-filtr-kalmana.md)).
- Dobór czasu uśredniania (minimum wykresu — optymalny czas uśredniania biasu).
- To samo narzędzie służy do akcelerometrów (VRW — velocity random walk), zegarów i oscylatorów ([25.07](../../modules/25-przetworniki-ac-ca-pll/07-petla-pll.md)).

## Przykład rozwiązany

Symulacja 3 godzin danych żyroskopu (100 Hz) z ARW 0,3 °/√h, niestabilnością biasu ok. 5 °/h (suma procesów Gaussa–Markowa o stałych czasowych 10, 100 i 1000 s), RRW 0,5 °/h/√h i stałym biasem 0,01 °/s:

- odczyt przy τ = 1 s: ARW 0,303 °/√h;
- minimum odchylenia Allana 3,32 °/h przy τ = 273 s → niestabilność biasu ≈ 5,00 °/h;
- wartości $\sigma_A$: 57,0 °/h (0,1 s), 18,2 °/h (1 s), 6,31 °/h (10 s), 3,61 °/h (100 s), 3,64 °/h (1000 s).

Sam ARW daje po minucie całkowania błąd kąta 0,039°, po godzinie 0,30° (1σ) — niestabilność biasu dokłada znacznie więcej przy dłuższym działaniu.

## Typowe pułapki

- **Za krótki zapis** — długie τ mają mało niezależnych przedziałów i dużą niepewność (końcówka wykresu jest bezwartościowa); potrzeba czasu wielokrotnie dłuższego niż największe interesujące τ.
- **Zapis podczas nagrzewania** — dryf temperaturowy wygląda jak rampa lub RRW.
- **Drgania i ruch podczas pomiaru** — czujnik musi stać na stabilnym podłożu.
- **Mylenie jednostek** (°/s, °/h, °/√h, °/h/√Hz) — błędy o czynniki 60 i 3600.
- **Odczytywanie niestabilności biasu jako minimum bez dzielenia przez 0,664** lub odwrotnie — konwencje różnią się między producentami.

## Ćwiczenie komputerowe

Symulacja szumu żyroskopu (ARW, niestabilność biasu, RRW), estymator wariancji Allana z nakładaniem i odczyt parametrów:

```python
import numpy as np
from scipy.signal import lfilter

rng = np.random.default_rng(6)
fs = 100.0
N = int(3600*3*fs)                             # 3 godziny danych z nieruchomego żyroskopu
t0 = 1/fs
# Model szumu: ARW (biały szum prędkości), niestabilność biasu (suma procesów Gaussa–Markowa ~ 1/f), RRW (błądzenie losowe)
ARW = 0.3 / 60                                 # 0,3 °/√h  ->  °/√s
w = ARW / np.sqrt(t0) * rng.standard_normal(N)
B_true = 5.0 / 3600                            # niestabilność biasu ok. 5 °/h
bi = np.zeros(N)
for tau_c in (10.0, 100.0, 1000.0):            # rozłożone stałe czasowe dają płaski fragment wykresu Allana
    a = np.exp(-t0/tau_c)
    s = B_true * np.sqrt(1 - a**2) * 0.9
    e = s * rng.standard_normal(N)
    bi += lfilter([1], [1, -a], e)
K = 0.5 / 3600 / 60                            # RRW 0,5 °/h/√h -> °/s/√s
rrw = np.cumsum(K * np.sqrt(t0) * rng.standard_normal(N))
omega = w + bi + rrw + 0.01                    # + stały bias 0,01 °/s (36 °/h) — nie wpływa na wariancję Allana

def allan(omega, m_lista):
    theta = np.cumsum(omega) * t0
    wynik = []
    for m in m_lista:
        d = theta[2*m:] - 2*theta[m:-m] + theta[:-2*m]
        wynik.append(np.sqrt(np.mean(d**2) / (2 * (m*t0)**2)))
    return np.array(wynik)
m = np.unique(np.logspace(0, np.log10(N/10), 60).astype(int))
tau = m * t0
ad = allan(omega, m)
# odczyty parametrów: N z prostej -1/2 przy tau = 1 s, B z minimum / 0,664, K z prostej +1/2 przy tau = 3 s
N_est = np.interp(np.log(1.0), np.log(tau), np.log(ad)); N_est = np.exp(N_est)
i_min = np.argmin(ad)
print(f"ARW: odczyt przy τ = 1 s: {N_est*60:.3f} °/√h (zadane 0,300)")
print(f"minimum odchylenia Allana {ad[i_min]*3600:.2f} °/h przy τ = {tau[i_min]:.0f} s -> niestabilność biasu ≈ {ad[i_min]/0.664*3600:.2f} °/h")
for tt in (0.1, 1, 10, 100, 1000):
    print(f"τ = {tt:6.1f} s: σ_A = {np.exp(np.interp(np.log(tt), np.log(tau), np.log(ad)))*3600:7.2f} °/h")
# skutek dla nawigacji: błąd kąta po całkowaniu przez 60 s i 1 h z samego ARW
for T in (60, 3600):
    print(f"po {T/60:.0f} min całkowania sam ARW daje błąd kąta ok. {ARW*np.sqrt(T):.3f}° (1σ)")
```

Rozszerzenia: narysuj wykres log–log $\sigma(\tau)$ z prostymi o nachyleniach −1/2, 0 i +1/2; dodaj dryf liniowy temperatury i zobacz nachylenie +1; zarejestruj 1–2 godziny danych prawdziwego żyroskopu (np. czujnika IMU na płytce z mikrokontrolerem) i porównaj z kartą katalogową.

## Zadania

1. Jak wygląda wykres odchylenia Allana dla czystego białego szumu prędkości kątowej?
2. Gęstość szumu żyroskopu wynosi 0,01 °/s/√Hz. Ile wynosi ARW w °/√h?
3. Żyroskop ma ARW 0,2 °/√h. Jaki błąd kąta (1σ) narośnie przez 10 minut od samego ARW?
4. Dlaczego stały bias nie jest widoczny na wykresie wariancji Allana?
5. Minimum odchylenia Allana wynosi 2 °/h. Ile wynosi niestabilność biasu wg konwencji IEEE?

<details>
<summary>Odpowiedzi</summary>

1. Prosta o nachyleniu −1/2 w skali log–log: $\sigma(\tau) = N/\sqrt\tau$
2. $0\text{,}01$ °/s/√Hz $= 36$ °/h/√Hz; ARW $= 36/60 = 0\text{,}6$ °/√h
3. $0\text{,}2\cdot\sqrt{1/6} \approx 0\text{,}082°$ (10 min = 1/6 h)
4. Wariancja Allana opiera się na różnicach kolejnych średnich — stała składowa się znosi
5. $B = 2/0\text{,}664 \approx 3$ °/h
</details>

## Źródła

- [MathWorks — Inertial Sensor Noise Analysis Using Allan Variance](https://www.mathworks.com/help/nav/ug/inertial-sensor-noise-analysis-using-allan-variance.html) — estymator z nakładaniem i odczyt parametrów N, B, K
- [21 Procesy losowe i szum](../../modules/21-procesy-losowe-szum/)
- IEEE Std 952 — specyfikacja i procedury testów żyroskopów (norma płatna)
