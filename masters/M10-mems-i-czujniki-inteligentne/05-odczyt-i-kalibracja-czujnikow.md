# M10.05 — Odczyt i kalibracja czujników

> ścieżka magisterska (II stopień)

## Po co to jest

Surowy czujnik MEMS ma przesunięcia zera, błędy skali, nieortogonalne osie i dryf temperaturowy rzędu procentów — a aplikacja potrzebuje kąta pochylenia z dokładnością ułamka stopnia, kursu z dokładnością kilku stopni, wysokości z dokładnością metra. Różnicę robią układ odczytu (często wbudowany w czujnik ASIC) i kalibracja: fabryczna, przy montażu i w trakcie pracy. Ten temat to praktyczne zastosowanie najmniejszych kwadratów z [M01.03](../M01-estymacja-detekcja-filtracja/03-ml-i-najmniejsze-kwadraty.md) i metrologii z [08](../../modules/08-miernictwo/).

## Teoria w pigułce

### Układy odczytu pojemnościowego

- **Wzmacniacz ładunkowy z przełączanymi pojemnościami:** pobudzenie napięciem $V_{ex}$, ładunek $V_{ex}\Delta C$ na kondensatorze sprzężenia zwrotnego $C_f$: $V_{out} = V_{ex}\Delta C/C_f$. Rozdzielczości rzędu aF wymagają kompensacji pojemności pasożytniczych (ekranowanie, odczyt różnicowy), technik korelowanego podwójnego próbkowania (CDS) i chopperów przeciw szumowi 1/f, z uwzględnieniem szumu kTC.
- **Przetworniki C/D Σ-Δ** — pojemność czujnika bezpośrednio w modulatorze; pętle zamknięte (force feedback).
- Cyfrowe przetwarzanie w ASIC: filtry decymacyjne zależne od ODR, kompensacja temperatury (czujnik temperatury w układzie), interfejs I²C/SPI/I3C, FIFO, przerwania.

### Model błędów czujnika 3-osiowego

$$\mathbf{y} = \mathbf{K}\,\mathbf{M}\,\mathbf{x} + \mathbf{b} + \mathbf{n}$$

$\mathbf{K}$ — wzmocnienia osi, $\mathbf{M}$ — nieortogonalność (czułość skrośna), $\mathbf{b}$ — przesunięcie zera, $\mathbf{n}$ — szum; wszystkie mogą zależeć od temperatury. Kalibracja wyznacza odwrotność: $\hat{\mathbf{x}} = \mathbf{A}(\mathbf{y} - \mathbf{b})$.

### Metody kalibracji

- **Akcelerometr:** w spoczynku mierzy tylko grawitację, $\lVert\mathbf{x}\rVert = g$. Pomiary w wielu orientacjach leżą na elipsoidzie; dopasowanie (nieliniowe najmniejsze kwadraty) parametrów $\mathbf{A}$ i $\mathbf{b}$ sprowadza je na sferę. Wariant prosty: 6 położeń (każda oś w górę i w dół) — przesunięcie zera i skala. Pełny obrót układu osi względem obudowy wymaga dodatkowego odniesienia (np. stół obrotowy).
- **Magnetometr:** to samo dla pola Ziemi — **hard iron** (stałe pola od namagnesowanych elementów — przesunięcie) i **soft iron** (materiały ferromagnetyczne zniekształcające pole — macierz); kalibracja przez obracanie urządzenia we wszystkich kierunkach ([07](07-fuzja-danych-imu.md)).
- **Żyroskop:** bias — uśrednienie w spoczynku (przy każdym starcie lub ciągle, gdy wykryto bezruch); skala — obroty o znany kąt lub stół obrotowy.
- **Temperatura:** pomiary w komorze klimatycznej, wielomian współczynników w funkcji temperatury (zapisany w pamięci czujnika lub urządzenia).
- **Kalibracja w trakcie pracy:** wykrywanie bezruchu, estymacja biasu w filtrze Kalmana, adaptacyjne dopasowanie elipsoidy magnetometru.

## Przykład rozwiązany

Akcelerometr z wzmocnieniami 1,02 / 0,97 / 1,01, nieortogonalnością do 1,2% i przesunięciami zera 0,12 / −0,20 / 0,35 m/s². Z 24 statycznych orientacji dopasowanie elipsoidy wyznaczyło przesunięcia 0,121 / −0,200 / 0,349 m/s². Moduł przyspieszenia przed kalibracją: 9,221–10,274 m/s², po kalibracji: 9,800–9,819 m/s². Błąd kąta pochylenia na 500 nowych orientacjach: maks. 3,25° bez kalibracji i 0,07° po niej.

Odczyt: zmiana pojemności 2,65 fF na g (z [02](02-akcelerometr-pojemnosciowy.md)), wzmacniacz ładunkowy $C_f$ = 100 fF, pobudzenie 1,8 V: 47,7 mV na g; rozdzielczość 1 mg wymaga rozróżnienia 2,7 aF, czyli 47,7 µV na wyjściu.

## Typowe pułapki

- **Kalibracja z danych w ruchu** — przyspieszenia liniowe zaburzają dopasowanie; potrzebne odcinki statyczne (detekcja bezruchu).
- **Za mało różnorodnych orientacji** — źle uwarunkowane zadanie, parametry z dużą niepewnością.
- **Kalibracja magnetometru przed montażem w obudowie** — hard i soft iron zależą od otoczenia (bateria, głośnik, śruby).
- **Kalibracja bez temperatury** — w urządzeniu nagrzewającym się (telefon, samochód) błąd wraca.
- **Nadpisywanie fabrycznej kalibracji czujnika własną bez zrozumienia** — część czujników ma już wbudowaną kompensację.

## Ćwiczenie komputerowe

Kalibracja akcelerometru 3-osiowego dopasowaniem elipsoidy (nieliniowe najmniejsze kwadraty) i rozdzielczość odczytu pojemnościowego:

```python
import numpy as np
from scipy.optimize import least_squares

rng = np.random.default_rng(5)
g = 9.81
# Model błędów akcelerometru 3-osiowego: a_m = K·M·a + b + szum (K — wzmocnienia, M — nieortogonalność osi)
K = np.diag([1.02, 0.97, 1.01])
M = np.array([[1, 0.010, -0.005], [0, 1, 0.012], [0, 0, 1]])
b = np.array([0.12, -0.20, 0.35])              # m/s² (ok. 12–35 mg)
def pomiar(a): return (K @ M @ a.T).T + b + 0.003*rng.standard_normal(a.shape)
# 24 statyczne orientacje (czujnik obracany ręcznie w różne położenia)
u = rng.standard_normal((24, 3)); u /= np.linalg.norm(u, axis=1, keepdims=True)
am = pomiar(g*u)
def resid(p):
    A = np.array([[p[0], p[1], p[2]], [0, p[3], p[4]], [0, 0, p[5]]])   # macierz górnotrójkątna (bez obrotu)
    return np.linalg.norm((am - p[6:9]) @ A.T, axis=1) - g
p0 = np.array([1, 0, 0, 1, 0, 1, 0, 0, 0], float)
sol = least_squares(resid, p0)
A = np.array([[sol.x[0], sol.x[1], sol.x[2]], [0, sol.x[3], sol.x[4]], [0, 0, sol.x[5]]])
print(f"przed kalibracją: |a| w zakresie {np.linalg.norm(am, axis=1).min():.3f}…{np.linalg.norm(am, axis=1).max():.3f} m/s²")
print(f"wyznaczone przesunięcia zera {np.round(sol.x[6:9], 3)} m/s² (prawdziwe {b})")
# test na nowych orientacjach: błąd kąta pochylenia
ut = rng.standard_normal((500, 3)); ut /= np.linalg.norm(ut, axis=1, keepdims=True)
amt = pomiar(g*ut)
akal = (amt - sol.x[6:9]) @ A.T
def pochylenie(a): return np.degrees(np.arccos(np.clip(a[:, 2]/np.linalg.norm(a, axis=1), -1, 1)))
print(f"po kalibracji: |a| w zakresie {np.linalg.norm(akal, axis=1).min():.3f}…{np.linalg.norm(akal, axis=1).max():.3f} m/s²")
e0 = np.abs(pochylenie(amt) - pochylenie(ut)); e1 = np.abs(pochylenie(akal) - pochylenie(ut))
print(f"błąd kąta pochylenia: bez kalibracji maks. {e0.max():.2f}°, po kalibracji maks. {e1.max():.2f}° "
      f"(pozostaje nieznany obrót całego układu osi względem obudowy)")

# Odczyt pojemności: przetwornik ładunkowy C/U, wymagana rozdzielczość
C0, dC_g = 200e-15, 2.65e-15                   # pojemność spoczynkowa i zmiana na 1 g (z akcelerometru w 02)
Cf, Vex = 100e-15, 1.8
print(f"wzmacniacz ładunkowy (Cf = {Cf*1e15:.0f} fF, pobudzenie {Vex} V): {Vex*dC_g/Cf*1e3:.1f} mV na 1 g; "
      f"rozdzielczość 1 mg wymaga {dC_g*1e-3*1e18:.1f} aF, czyli {Vex*dC_g*1e-3/Cf*1e6:.1f} µV")
```

Rozszerzenia: porównaj kalibrację 6-pozycyjną (tylko przesunięcia i skale) z pełną; dodaj zależność przesunięcia zera od temperatury (2 mg/°C) i kalibrację w trzech temperaturach; zbadaj, jak niepewność parametrów zależy od liczby i rozkładu orientacji (macierz kowariancji z jakobianu).

## Zadania

1. Wzmacniacz ładunkowy: $C_f$ = 100 fF, $V_{ex}$ = 1,8 V. Jakie napięcie wyjściowe da zmiana pojemności 1 aF?
2. Dlaczego pomiary akcelerometru w spoczynku leżą na elipsoidzie, a nie na sferze?
3. Przesunięcie zera osi X wynosi 30 mg. Jaki błąd kąta pochylenia daje to przy orientacji poziomej?
4. Czym różnią się zniekształcenia hard iron i soft iron magnetometru?
5. Jak skalibrować bias żyroskopu w urządzeniu użytkownika?

<details>
<summary>Odpowiedzi</summary>

1. $1\text{,}8\cdot 10^{-18}/10^{-13} = 18$ µV
2. Różne wzmocnienia osi rozciągają sferę w elipsoidę, nieortogonalność ją skręca (pochyla osie), a przesunięcia zera przesuwają jej środek
3. $\arcsin(0\text{,}03) \approx 1\text{,}7°$
4. Hard iron — stałe pole magnetyczne elementów urządzenia (magnesy, namagnesowana stal), dodawane do pomiaru: przesunięcie środka; soft iron — materiały ferromagnetyczne zniekształcające pole zewnętrzne zależnie od kierunku: zamiana okręgu/sfery w elipsę/elipsoidę
5. Wykryć bezruch (np. mała wariancja żyroskopu i akcelerometru przez kilka sekund) i uśrednić wskazania żyroskopu jako bias; w trakcie pracy estymować bias w filtrze (Kalman, Madgwick z kompensacją biasu)
</details>

## Źródła

- [MIT 6.777J Design and Fabrication of Microelectromechanical Devices](https://ocw.mit.edu/courses/6-777j-design-and-fabrication-of-microelectromechanical-devices-spring-2007/) — układy odczytu, szum
- [M01.03 Estymatory ML i najmniejsze kwadraty](../M01-estymacja-detekcja-filtracja/03-ml-i-najmniejsze-kwadraty.md)
- [08 Miernictwo](../../modules/08-miernictwo/) — kalibracja i niepewność
