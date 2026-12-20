# M10.07 — Fuzja danych z czujników inercjalnych (IMU/AHRS)

> ścieżka magisterska (II stopień)

## Po co to jest

Żaden pojedynczy czujnik nie mierzy orientacji dobrze: żyroskop jest dokładny krótkoterminowo, ale jego całka dryfuje; akcelerometr wskazuje pion tylko w spoczynku, a każde przyspieszenie ruchu go zaburza; magnetometr wskazuje północ, ale zakłócają go metal i prądy w pobliżu. Połączenie ich — filtrem komplementarnym, Madgwicka, Mahony'ego lub Kalmana — daje stabilną orientację w dronach, robotach, telefonach, goglach VR i rejestratorach ruchu. To praktyczne zastosowanie estymacji z [M01.07](../M01-estymacja-detekcja-filtracja/07-filtr-kalmana.md) i [M01.08](../M01-estymacja-detekcja-filtracja/08-nieliniowe-filtry-i-fuzja.md).

## Teoria w pigułce

### Reprezentacje orientacji

Kąty Eulera (przechylenie, pochylenie, odchylenie) — intuicyjne, ale z osobliwością przy pochyleniu ±90° (gimbal lock); **kwaterniony** jednostkowe $q$ — bez osobliwości, prosta kinematyka $\dot q = \frac{1}{2}q\otimes(0, \boldsymbol\omega)$; macierze obrotu.

### Pomiary

- Żyroskop: $\boldsymbol\omega_m = \boldsymbol\omega + \mathbf{b} + \mathbf{n}$ — całkowanie daje orientację z narastającym błędem (bias × czas + ARW·√t).
- Akcelerometr: $\mathbf{a}_m = R^T(\mathbf{a} - \mathbf{g}) + \mathbf{n}$ — w spoczynku daje kierunek pionu (przechylenie i pochylenie), nie daje kursu.
- Magnetometr: kierunek pola Ziemi (po kalibracji hard/soft iron i kompensacji pochylenia) — kurs; inklinacja pola w Polsce ok. 65–70° (pole głównie pionowe, składowa pozioma ok. 20 µT).

### Filtry

- **Komplementarny:** $\hat\theta_k = \alpha(\hat\theta_{k-1} + \omega_k\Delta t) + (1 - \alpha)\theta_{acc,k}$, $\alpha = \tau/(\tau + \Delta t)$ — górnoprzepustowo żyroskop, dolnoprzepustowo akcelerometr; stała czasowa $\tau$ to kompromis: duża — odporność na przyspieszenia, ale błąd ustalony od biasu żyroskopu $\approx b\tau$; mała — szybka korekcja, ale przyspieszenia ruchu przenikają do wyniku.
- **Mahony** (komplementarny nieliniowy na kwaternionach z członem PI — całkowanie estymuje bias) i **Madgwick** (korekcja kwaternionu krokiem gradientu funkcji błędu pomiarów akcelerometru/magnetometru, 1–2 parametry) — popularne w systemach wbudowanych.
- **Filtr Kalmana** (EKF, filtr błędu stanu — error-state/multiplicative EKF): stan zawiera orientację i bias żyroskopu (oraz biasy akcelerometru), szumy procesu z wariancji Allana ([06](06-wariancja-allana.md)); adaptacja $R$ akcelerometru, gdy $\lVert\mathbf{a}_m\rVert \ne g$ (ruch).
- **Nawigacja inercjalna:** podwójne całkowanie przyspieszenia (po odjęciu grawitacji) daje położenie z błędem rosnącym jak $t^2$–$t^3$ — bez GNSS ([M07.08](../M07-radiolokacja-i-radionawigacja/08-pozycjonowanie-gnss-i-radionawigacja.md)), kroków (PDR) czy ograniczeń (ZUPT w butach) użyteczna tylko przez sekundy.

## Przykład rozwiązany

Pochylenie w jednej osi (200 Hz, 60 s): żyroskop z biasem 0,5 °/s i szumem 0,05 °/s/√Hz, akcelerometr z szumem 0,05 m/s², przyspieszenia ruchu 2 m/s² w sekundach 30–40:

| Metoda | RMS błędu bez ruchu | RMS błędu podczas przyspieszeń |
|---|---|---|
| całkowanie żyroskopu | 10,13° | 17,09° |
| tylko akcelerometr | 0,29° | 7,97° |
| komplementarny τ = 1 s | 0,50° | 1,06° |
| komplementarny τ = 0,1 s | 0,07° | 5,75° |
| Kalman (kąt + bias) | 0,06° | 0,43° |

Filtr komplementarny z τ = 1 s ma błąd ustalony ok. 0,5° (bias × τ); Kalman estymuje bias (0,497 °/s wobec 0,5) i łączy zalety obu. Kalibracja magnetometru (hard iron 15 / −8 µT, soft iron do 15%): wyznaczony hard iron 14,99 / −7,91 µT; maksymalny błąd kursu 68,4° przed i 1,8° po kalibracji.

## Typowe pułapki

- **Kąty Eulera w pełnym zakresie ruchu** — osobliwość przy pochyleniu 90° (dron w akrobacji, rejestrator ruchu); kwaterniony.
- **Ufanie akcelerometrowi podczas manewrów** — w zakręcie samolot „widzi” pion w złym miejscu; adaptacja wag lub odrzucanie pomiaru, gdy $\lVert\mathbf{a}\rVert$ odbiega od $g$.
- **Magnetometr obok silników i przewodów prądowych** — zakłócenia zmienne w czasie (prąd silnika) nie dają się skalibrować; separacja przestrzenna i kontrola modułu pola.
- **Różne znaczniki czasu czujników** — przy szybkich obrotach opóźnienie między żyroskopem a akcelerometrem daje błędy.
- **Zbyt agresywna estymacja biasu** — przy długich obrotach w jedną stronę filtr „uczy się” fałszywego biasu.

## Ćwiczenie komputerowe

Pochylenie z żyroskopu, akcelerometru, filtrów komplementarnych i Kalmana (kąt + bias); kalibracja magnetometru dopasowaniem elipsy i błąd kursu:

```python
import numpy as np

rng = np.random.default_rng(7)
# 1) Pochylenie w jednej osi: żyroskop (bias + szum) + akcelerometr (szum + przyspieszenia ruchu)
fs, T = 200.0, 60.0
dt = 1/fs
t = np.arange(0, T, dt)
kat = 20*np.sin(2*np.pi*0.2*t) * (t > 5)                       # prawdziwy kąt [°]
omega = np.gradient(kat, dt)
gyro = omega + 0.5 + 0.05*np.sqrt(fs)*rng.standard_normal(len(t))      # bias 0,5 °/s, szum 0,05 °/s/√Hz
ax_lin = 2.0*np.sin(2*np.pi*1.5*t) * ((t > 30) & (t < 40))             # przyspieszenia liniowe 2 m/s² (ruch)
ax = 9.81*np.sin(np.radians(kat)) + ax_lin + 0.05*rng.standard_normal(len(t))
az = 9.81*np.cos(np.radians(kat)) + 0.05*rng.standard_normal(len(t))
kat_acc = np.degrees(np.arctan2(ax, az))
kat_gyro = np.cumsum(gyro) * dt
def komplementarny(tau):
    a = tau / (tau + dt)
    k = np.zeros(len(t)); k[0] = kat_acc[0]
    for i in range(1, len(t)):
        k[i] = a*(k[i-1] + gyro[i]*dt) + (1 - a)*kat_acc[i]
    return k
def kalman():
    x = np.array([kat_acc[0], 0.0]); P = np.diag([10.0, 1.0])
    F = np.array([[1, -dt], [0, 1]]); Q = np.diag([0.05**2*dt, 1e-6]); R = 3.0**2
    wynik = np.zeros(len(t))
    for i in range(len(t)):
        x = F @ x + np.array([gyro[i]*dt, 0]); P = F @ P @ F.T + Q
        K = P[:, 0] / (P[0, 0] + R)
        x = x + K * (kat_acc[i] - x[0]); P = P - np.outer(K, P[0, :])
        wynik[i] = x[0]
    return wynik, x[1]
def rms(e, sl): return np.sqrt(np.mean(e[sl]**2))
spok, ruch = (t > 10) & (t < 30), (t > 30) & (t < 40)
kal, bias = kalman()
for nazwa, est in (("całkowanie żyroskopu", kat_gyro), ("tylko akcelerometr", kat_acc),
                   ("komplementarny τ = 1 s", komplementarny(1.0)), ("komplementarny τ = 0,1 s", komplementarny(0.1)),
                   ("Kalman (kąt + bias żyroskopu)", kal)):
    print(f"{nazwa:30s}: RMS błędu bez ruchu {rms(est - kat, spok):6.2f}°, podczas przyspieszeń {rms(est - kat, ruch):6.2f}°")
print(f"bias żyroskopu oszacowany przez filtr Kalmana: {bias:.3f} °/s (prawdziwy 0,5)")

# 2) Kalibracja magnetometru (hard iron + soft iron) w płaszczyźnie poziomej i błąd kursu
B = 20.0                                       # składowa pozioma pola Ziemi ok. 20 µT
psi = np.radians(np.arange(0, 360, 5))
hard = np.array([15.0, -8.0])                  # namagnesowane elementy płytki [µT]
soft = np.array([[1.15, 0.10], [0.10, 0.90]])  # materiały ferromagnetyczne zniekształcają pole
m = (soft @ np.c_[B*np.cos(psi), -B*np.sin(psi)].T).T + hard + 0.2*rng.standard_normal((len(psi), 2))
def kurs(mx, my): return np.degrees(np.arctan2(-my, mx)) % 360
e_bez = (kurs(m[:, 0], m[:, 1]) - np.degrees(psi) + 180) % 360 - 180
# dopasowanie elipsy: x^T A x + b^T x + c = 0 -> środek i macierz przekształcenia
x, y = m[:, 0], m[:, 1]
D = np.c_[x**2, x*y, y**2, x, y, np.ones_like(x)]
_, _, Vt = np.linalg.svd(D); a_, b_, c_, d_, e_, f_ = Vt[-1]
Am = np.array([[a_, b_/2], [b_/2, c_]]); srodek = -0.5*np.linalg.solve(Am, [d_, e_])
w_, V = np.linalg.eigh(Am / (srodek @ Am @ srodek - f_))
W = V @ np.diag(np.sqrt(w_)) @ V.T * B         # macierz przywracająca okrąg o promieniu B
mk = (W @ (m - srodek).T).T
e_po = (kurs(mk[:, 0], mk[:, 1]) - np.degrees(psi) + 180) % 360 - 180
print(f"magnetometr: wyznaczony hard iron {np.round(srodek, 2)} µT (prawdziwy {hard}); "
      f"błąd kursu maks. {np.abs(e_bez).max():.1f}° przed i {np.abs(e_po).max():.1f}° po kalibracji")
```

Rozszerzenia: zaimplementuj filtr Madgwicka na kwaternionach dla 3D (wg raportu Madgwicka lub dokumentacji biblioteki `ahrs`) i porównaj z filtrem komplementarnym przy obrotach w wielu osiach; dodaj adaptację szumu pomiaru akcelerometru zależną od $\lvert\lVert\mathbf{a}\rVert - g\rvert$; zasymuluj podwójne całkowanie przyspieszenia i pokaż narastanie błędu położenia.

## Zadania

1. Dlaczego nie wystarczy całkować żyroskopu, aby znać orientację?
2. Filtr komplementarny ma τ = 2 s, bias żyroskopu wynosi 0,3 °/s. Jaki błąd ustalony kąta powstanie?
3. Dlaczego akcelerometr nie pozwala wyznaczyć kursu?
4. Na czym polega przewaga kwaternionów nad kątami Eulera?
5. Jak filtr Kalmana może estymować bias żyroskopu, choć nie mierzy go bezpośrednio?

<details>
<summary>Odpowiedzi</summary>

1. Całkowanie kumuluje bias (błąd rośnie liniowo w czasie) i szum (błądzenie losowe ∝ √t); bez odniesienia absolutnego błąd orientacji rośnie bez ograniczeń
2. Ok. $b\tau = 0\text{,}3\cdot 2 = 0\text{,}6°$
3. W spoczynku akcelerometr mierzy tylko wektor grawitacji — obrót wokół osi pionowej go nie zmienia, więc kurs (odchylenie) jest nieobserwowalny
4. Brak osobliwości (gimbal lock), prosta i numerycznie stabilna kinematyka i składanie obrotów, łatwa normalizacja; kąty Eulera mają osobliwość przy pochyleniu ±90°
5. Bias jest częścią stanu: rozbieżność między orientacją przewidzianą przez całkowanie żyroskopu a pomiarem z akcelerometru/magnetometru narasta systematycznie, gdy bias jest źle oszacowany — korelacja w macierzy kowariancji pozwala przypisać tę rozbieżność biasowi (bias jest obserwowalny przez model)
</details>

## Źródła

- [S. Madgwick — Open source IMU and AHRS algorithms (x-io Technologies)](https://x-io.co.uk/open-source-imu-and-ahrs-algorithms/) — raport z wyprowadzeniem filtru i kod
- [AHRS — biblioteka Pythona z filtrami orientacji (Madgwick, Mahony, EKF) i dokumentacją teorii](https://ahrs.readthedocs.io/en/latest/filters/madgwick.html)
- [M01.07 Filtr Kalmana](../M01-estymacja-detekcja-filtracja/07-filtr-kalmana.md) i [M01.08 Nieliniowe filtry i fuzja](../M01-estymacja-detekcja-filtracja/08-nieliniowe-filtry-i-fuzja.md)
