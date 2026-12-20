# M10.02 — Akcelerometr pojemnościowy

> ścieżka magisterska (II stopień)

## Po co to jest

Akcelerometr MEMS to najczęściej produkowany czujnik mechaniczny: obraca ekran telefonu, liczy kroki, wyzwala poduszki powietrzne, stabilizuje drona, monitoruje drgania maszyn i budzi mikrokontroler, gdy urządzenie zostanie podniesione. Zrozumienie jego modelu (masa–sprężyna–tłumik), mechanizmów szumu i ograniczeń pasma pozwala czytać karty katalogowe ze zrozumieniem i wybrać czujnik do zadania: inny do nawigacji, inny do analizy drgań, inny do urządzenia noszonego.

## Teoria w pigułce

### Model

Obudowa przyspiesza z $a$, masa sejsmiczna $m$ zawieszona na sprężynach $k$ przesuwa się względem niej o $x$:

$$\ddot x + \frac{\omega_0}{Q}\dot x + \omega_0^2x = -a \quad\Rightarrow\quad x \approx -\frac{a}{\omega_0^2}\ \text{dla}\ \omega \ll \omega_0$$

Czułość mechaniczna $1/\omega_0^2$ — kompromis: niższy rezonans daje większe przesunięcie (czułość), ale mniejsze pasmo i większą wrażliwość na wstrząsy. Przy 5 kHz przesunięcie na 1 g to ok. 10 nm. Dobroć $Q$ ≈ 0,5–1 (tłumienie gazowe) — płaska charakterystyka i brak dzwonienia; przy dużym $Q$ skok przyspieszenia wywołuje długotrwałe drgania.

### Odczyt

Różnicowy kondensator: masa pomiędzy elektrodami stałymi, $C_{1,2} = C_0g_0/(g_0 \mp x)$, $\Delta C \approx 2C_0x/g_0$ — zmiany rzędu fF na g i aF na mg. Wzmacniacz ładunkowy z przełączanymi pojemnościami, modulacja (pobudzenie prostokątne) i demodulacja synchroniczna — odporność na 1/f i pojemności pasożytnicze; przetwornik Σ-Δ, często z zamkniętą pętlą elektromechaniczną (siła elektrostatyczna sprowadza masę do położenia zerowego — lepsza liniowość i zakres).

### Szum i błędy

- **Szum termomechaniczny (browna):** $a_n = \sqrt{4k_BT\omega_0/(mQ)}$ [m/s²/√Hz] — maleje z większą masą i dobrocią; dla masy kilku µg kilkadziesiąt µg/√Hz.
- Szum elektroniki (wzmacniacz ładunkowy, kTC) — często porównywalny lub większy.
- Szum RMS w paśmie $B$: $a_n\sqrt{B}$ (dla szumu białego).
- **Przesunięcie zera** (offset) i jego dryf z temperaturą (mg/°C), błąd skali, nieliniowość, czułość skrośna (cross-axis), nieortogonalność osi — kalibracja ([05](05-odczyt-i-kalibracja-czujnikow.md)); stabilność długoterminowa (starzenie, naprężenia od lutowania).
- Zakresy: ±2…±16 g (konsumenckie), ±200 g (zderzenia), czujniki drgań z pasmem do kilkunastu kHz; czujniki nawigacyjne o niskim szumie (µg/√Hz) i stabilnym zerze.

## Przykład rozwiązany

Masa 2 µg, rezonans 5 kHz, $Q$ = 0,7: sztywność 1,97 N/m, przesunięcie 9,94 nm na 1 g; przy $C_0$ = 200 fF i szczelinie 1,5 µm zmiana pojemności różnicowej 2,65 fF na g (2,65 aF na mg). Szum browna 62,2 µg/√Hz; z szumem elektroniki 30 µg/√Hz szum RMS wynosi 0,218 mg w paśmie 10 Hz, 0,690 mg w 100 Hz i 2,18 mg w 1 kHz.

Charakterystyka: czułość względna 1,000 przy 10 Hz, 0,998 przy 1 kHz (faza −16,6°), 0,935 przy 3 kHz, 0,700 przy 5 kHz (−90°). Skok 1 g: przeregulowanie 4,1% przy $Q$ = 0,7, 72,9% przy $Q$ = 5, 96,9% przy $Q$ = 50.

## Typowe pułapki

- **Mylenie gęstości szumu (µg/√Hz) z szumem RMS** — szum RMS zależy od pasma (filtra cyfrowego w czujniku, ODR).
- **Wybór częstotliwości próbkowania bez filtru antyaliasingowego** — drgania silnika czy wentylatora powyżej ODR/2 aliasują do pasma pomiaru (część czujników ma filtr cyfrowy zależny od ODR, część nie).
- **Montaż czujnika na giętkiej płytce lub blisko śrub** — rezonanse mechaniczne płytki dodają się do pomiaru.
- **Kalibracja tylko w temperaturze pokojowej** — dryf zera z temperaturą zdominuje błąd pochylenia.
- **Przekroczenie zakresu przy wstrząsach** (nasycenie, „przyklejenie”) — dobór zakresu i odczyt flag przepełnienia.

## Ćwiczenie komputerowe

Model akcelerometru: czułość mechaniczna, zmiana pojemności, szum browna i RMS w paśmie, charakterystyka częstotliwościowa i odpowiedź na skok przy różnych dobrociach:

```python
import numpy as np
from scipy import signal

kB, T, g = 1.380649e-23, 300.0, 9.81
eps0 = 8.854e-12
# Akcelerometr pojemnościowy: masa sejsmiczna, sprężyny, tłumienie gazowe (squeeze film)
m, f0, Q = 2e-9, 5e3, 0.7                      # 2 µg, rezonans 5 kHz, Q = 0,7 (prawie krytycznie tłumiony)
w0 = 2*np.pi*f0
k = m * w0**2
b = m * w0 / Q
x_g = g / w0**2                                # przesunięcie na 1 g (poniżej rezonansu)
print(f"sztywność {k:.2f} N/m, tłumienie {b:.2e} N·s/m, przesunięcie na 1 g: {x_g*1e9:.2f} nm")
# pojemność różnicowa: palce grzebienia, łączna pojemność spoczynkowa C0 po każdej stronie
C0, g0 = 200e-15, 1.5e-6
dC = 2 * C0 * x_g / g0                         # C1 - C2 dla małych przesunięć
print(f"zmiana pojemności różnicowej na 1 g: {dC*1e15:.2f} fF ({dC/1000*1e18:.2f} aF na mg)")
# Szum termomechaniczny (browna): TNEA = sqrt(4 kB T w0 / (m Q))
tnea = np.sqrt(4 * kB * T * w0 / (m * Q))
print(f"szum browna masy: {tnea/g*1e6:.1f} µg/√Hz; dla porównania szum elektroniki 30 µg/√Hz")
for B in (10, 100, 1000):
    calk = np.sqrt(tnea**2 + (30e-6*g)**2) * np.sqrt(B)
    print(f"pasmo {B:5d} Hz: szum RMS {calk/g*1e3:.3f} mg")
# Charakterystyka częstotliwościowa a(t) -> x(t): H(s) = 1/(s^2 + (w0/Q)s + w0^2)
sys = signal.TransferFunction([1], [1, w0/Q, w0**2])
for f in (10, 1000, 3000, 5000, 10000):
    _, H = signal.freqresp(sys, [2*np.pi*f])
    print(f"f = {f:5d} Hz: czułość względna {abs(H[0])*w0**2:.3f}, faza {np.degrees(np.angle(H[0])):7.1f}°")
# Odpowiedź na uderzenie 1 g trwające 50 µs (krótsze niż okres rezonansu)
t = np.linspace(0, 1e-3, 5001)
a = np.where(t < 50e-6, g, 0.0)
_, x, _ = signal.lsim(sys, a, t)
print(f"uderzenie 1 g przez 50 µs: szczytowe przesunięcie {x.max()*1e9:.3f} nm (statycznie dla 1 g {x_g*1e9:.2f} nm)")
for Qv in (0.7, 5, 50):
    s2 = signal.TransferFunction([1], [1, w0/Qv, w0**2])
    _, xs, _ = signal.lsim(s2, np.full_like(t, g), t)
    przer = (xs.max()/x_g - 1)*100
    print(f"Q = {Qv:4}: skok 1 g -> przeregulowanie {przer:5.1f}%")
```

Rozszerzenia: dodaj nieliniowość odczytu płytkowego $C = \varepsilon_0A/(g_0 - x)$ i wyznacz nieliniowość w % pełnej skali dla ±16 g; zasymuluj drgania 3 kHz (powyżej ODR 400 Hz) i pokaż aliasing przy próbkowaniu bez filtru; zaprojektuj pętlę zamkniętą z siłą elektrostatyczną i porównaj zakres liniowy.

## Zadania

1. Ile wynosi przesunięcie masy na 1 g dla akcelerometru o rezonansie 2 kHz?
2. Oblicz szum browna dla masy 10 µg, rezonansu 2 kHz i $Q$ = 1 w temperaturze 300 K.
3. Akcelerometr ma gęstość szumu 100 µg/√Hz. Ile wynosi szum RMS w paśmie 400 Hz?
4. Dlaczego akcelerometry MEMS projektuje się z $Q$ bliskim 0,7?
5. Jakie błędy deterministyczne usuwa kalibracja akcelerometru 3-osiowego?

<details>
<summary>Odpowiedzi</summary>

1. $x = g/\omega_0^2 = 9\text{,}81/(2\pi\cdot 2000)^2 \approx 62$ nm
2. $\sqrt{4k_BT\omega_0/(mQ)} \approx 1\text{,}44\cdot 10^{-4}$ m/s²/√Hz ≈ 14,7 µg/√Hz
3. $100\cdot\sqrt{400} = 2000$ µg = 2 mg
4. Daje najbardziej płaską charakterystykę amplitudową (zbliżoną do Butterwortha) i szybkie ustalanie bez dzwonienia, przy zachowaniu możliwie szerokiego pasma
5. Przesunięcie zera (bias), błędy wzmocnienia (skali) każdej osi, nieortogonalność i czułość skrośną osi, a przy kalibracji w kilku temperaturach — także ich dryf temperaturowy
</details>

## Źródła

- [MIT 6.777J Design and Fabrication of Microelectromechanical Devices](https://ocw.mit.edu/courses/6-777j-design-and-fabrication-of-microelectromechanical-devices-spring-2007/) — wykład o akcelerometrach, odczyt pojemnościowy, szum
- [10 Automatyka](../../modules/10-automatyka/) — układ drugiego rzędu, dobroć, odpowiedź skokowa
- S. D. Senturia — *Microsystem Design* (książka płatna)
