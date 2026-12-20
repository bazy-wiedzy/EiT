# M10.03 — Żyroskop MEMS (wibracyjny)

> ścieżka magisterska (II stopień)

## Po co to jest

Żyroskop mierzy prędkość kątową — bez niego nie działa stabilizacja obrazu w aparacie, nawigacja w tunelu, sterowanie dronem, systemy ESP w samochodzie czy śledzenie ruchu głowy w goglach VR. Żyroskopy MEMS nie mają wirujących elementów: wykorzystują siłę Coriolisa działającą na drgającą masę. Są przy tym znacznie trudniejsze od akcelerometrów — sygnał jest bardzo mały, a błędy kwadraturowe i dryf zera wymagają starannego projektu mechaniki i elektroniki.

## Teoria w pigułce

### Zasada działania

Masa $m$ drga w osi napędu $x$ z amplitudą $X$ i częstotliwością $\omega_d$ (prędkość $v = \omega_dX\cos\omega_dt$). Obrót z prędkością $\Omega$ wokół osi prostopadłej wywołuje siłę Coriolisa w osi detekcji $y$:

$$F_c = 2m\Omega v = 2m\Omega\omega_dX\cos\omega_dt$$

Siła ma częstotliwość napędu i jest w fazie z prędkością (w kwadraturze z przesunięciem napędu) — przesunięcie w osi detekcji odczytuje się pojemnościowo i demoduluje synchronicznie z sygnałem napędu.

### Dopasowanie modów

Odpowiedź trybu detekcji na siłę przy $\omega_d$ zależy od różnicy częstotliwości rezonansowych napędu i detekcji:

- **Mody rozstrojone** (Δf rzędu setek Hz): wzmocnienie $\sim 1/(\omega_s^2 - \omega_d^2)$, pasmo ok. Δf/2, czułość mniejsza, ale stabilna i odporna na zmiany temperatury.
- **Mody dopasowane** (Δf ≈ 0): wzmocnienie mechaniczne $Q$-krotnie większe, ale pasmo tylko $f/(2Q)$ i silna zależność od dokładnego dopasowania — wymaga strojenia elektrostatycznego i pętli zamkniętej (force-rebalance).
- Konstrukcje: masy strojeniowe (tuning fork) — dwie masy drgające w przeciwfazie, odporność na przyspieszenia liniowe; żyroskopy pierścieniowe/dyskowe (BAW) — mody zdegenerowane.

### Elektronika

Pętla napędu: PLL lub układ samowzbudny utrzymuje rezonans, regulator AGC stałą amplitudę $X$ (skala zależy od $X$). Tor detekcji: wzmacniacz ładunkowy, demodulacja synchroniczna (faza z napędu), filtracja; pętla zamknięta detekcji poprawia pasmo i liniowość.

### Błędy

- **Kwadratura:** niedoskonałości (nieortogonalne sprężyny) sprzęgają ruch napędu bezpośrednio do osi detekcji — sygnał w kwadraturze z Coriolisem, często setki–tysiące °/s ekwiwalentu; błąd fazy demodulacji przenosi jego część do wyjścia. Kompensacja: elektrody korekcji kwadratury, dokładna faza.
- **Bias i jego dryf** (temperatura, naprężenia, starzenie), **błąd skali**, czułość na przyspieszenia liniowe (g-sensitivity) i drgania.
- **Szum:** ARW (angle random walk — biały szum prędkości kątowej) i niestabilność biasu — charakteryzowane wariancją Allana ([06](06-wariancja-allana.md)). Konsumenckie: ARW 0,1–0,5 °/√h, niestabilność biasu kilka °/h; taktyczne: < 0,1 °/√h, < 1 °/h.

## Przykład rozwiązany

Masa 5 µg, napęd 20 kHz z amplitudą 10 µm (prędkość 1,26 m/s): siła Coriolisa przy 1 °/s to 219 pN. Przesunięcie detekcji przy 1 °/s:

| Rozstrojenie modów | $Q_s$ | Przesunięcie | Pasmo (ok.) |
|---|---|---|---|
| 2000 Hz | 10 000 | 13,2 pm | 1000 Hz |
| 200 Hz | 10 000 | 138 pm | 100 Hz |
| 20 Hz | 10 000 | 1,39 nm | 10 Hz |
| 0 Hz | 10 000 | 27,8 nm | 1 Hz |
| 0 Hz | 1000 | 2,78 nm | 10 Hz |

Pikometry przesunięcia — mniej niż średnica atomu — pokazują skalę wymagań elektroniki. Szum browna przy dopasowanych modach: 0,530 °/h/√Hz (ARW 0,0088 °/√h). Kwadratura 1000 pm (sprzężenie $10^{-4}$ amplitudy napędu) odpowiada przy rozstrojeniu 200 Hz ok. 7 °/s; błąd fazy demodulacji 1 mrad przenosi z tego 0,01 °/s (36 °/h) do wyjścia.

## Typowe pułapki

- **Pomijanie wpływu drgań i przyspieszeń** — w dronie drgania śmigieł przy częstotliwości bliskiej napędu żyroskopu dają fałszywe prędkości kątowe; potrzebne tłumienie mechaniczne i właściwy wybór czujnika.
- **Brak kalibracji biasu przy starcie** — kilka °/s biasu po scałkowaniu daje setki stopni błędu kąta na minutę.
- **Utożsamianie rozdzielczości z dokładnością** — 16-bitowe wyjście nie oznacza stabilności biasu.
- **Ignorowanie zależności skali od temperatury** — błąd kąta przy dużych obrotach.
- **Zbyt niska częstotliwość próbkowania przy szybkich obrotach** — błędy całkowania (stożkowanie, coning) w 3D.

## Ćwiczenie komputerowe

Siła Coriolisa, odpowiedź trybu detekcji przy różnym rozstrojeniu modów, szum browna i wpływ kwadratury:

```python
import numpy as np

kB, T = 1.380649e-23, 300.0
# Żyroskop wibracyjny: tryb napędu (x) drga z amplitudą X przy fd; obrót Ω wokół z wywołuje siłę Coriolisa w osi y
m, fd, X, Qd = 5e-9, 20e3, 10e-6, 10000.0       # masa 5 µg, 20 kHz, amplituda napędu 10 µm (w próżni, wysoka dobroć)
wd = 2*np.pi*fd
v_max = wd * X
Omega = np.radians(1.0)                        # 1 °/s
F_c = 2 * m * Omega * v_max
print(f"prędkość masy {v_max:.2f} m/s, siła Coriolisa przy 1 °/s: {F_c*1e12:.2f} pN")

def odpowiedz_sense(df, Qs):
    """Amplituda drgań trybu detekcji (rezonans fs = fd + df) wymuszanych siłą Coriolisa przy fd."""
    ws = 2*np.pi*(fd + df)
    ks = m * ws**2
    H = 1 / np.sqrt((ks - m*wd**2)**2 + (m*ws*wd/Qs)**2)
    return F_c * H
for df, Qs in ((2000, 10000), (200, 10000), (20, 10000), (0, 10000), (0, 1000)):
    y = odpowiedz_sense(df, Qs)
    pasmo = (fd/(2*Qs)) if df == 0 else df/2   # przybliżone pasmo sygnału prędkości kątowej
    print(f"rozstrojenie modów {df:5d} Hz, Q_s = {Qs:5.0f}: przesunięcie przy 1 °/s {y*1e12:9.3f} pm, pasmo ok. {pasmo:7.1f} Hz")

# Szum browna (granica rozdzielczości) dla trybu detekcji przy dopasowanych modach
Qs = 10000
ws = wd
# ekwiwalentna prędkość kątowa szumu: Ω_n = sqrt(4 kB T ws / (m Qs)) / (2 v_max)  [rad/s/√Hz]
Om_n = np.sqrt(4 * kB * T * ws / (m * Qs)) / (2 * v_max)
print(f"szum browna: {np.degrees(Om_n)*3600:.3f} °/h/√Hz -> ARW {np.degrees(Om_n)*60:.4f} °/√h")
# Błąd kwadraturowy: sprzężenie mechaniczne napędu do detekcji (np. 1e-4 przesunięcia) w kwadraturze z sygnałem
kwad = 1e-4 * X                                 # przesunięcie kwadraturowe
y1 = odpowiedz_sense(200, 10000)
print(f"sygnał kwadratury {kwad*1e12:.0f} pm vs sygnał 1 °/s {y1*1e12:.2f} pm przy rozstrojeniu 200 Hz -> "
      f"odpowiednik {kwad/y1:.0f} °/s; błąd fazy demodulacji 1 mrad przenosi {kwad/y1*1e-3:.2f} °/s do wyjścia")
```

Rozszerzenia: zasymuluj w dziedzinie czasu układ dwóch oscylatorów (napęd + detekcja) z siłą Coriolisa i demodulacją synchroniczną, sprawdź pasmo dla rozstrojenia 200 Hz; dodaj błąd fazy demodulacji i kwadraturę i wyznacz bias wyjściowy; zaprojektuj prostą pętlę AGC amplitudy napędu.

## Zadania

1. Oblicz siłę Coriolisa dla masy 1 µg drgającej z amplitudą 5 µm przy 15 kHz i prędkości kątowej 10 °/s.
2. Dlaczego dopasowanie modów zwiększa czułość, ale zmniejsza pasmo?
3. Czym jest sygnał kwadraturowy i dlaczego jest groźny?
4. Gęstość szumu żyroskopu wynosi 0,53 °/h/√Hz. Ile wynosi ARW w °/√h?
5. Dlaczego konstrukcje typu „kamerton” (dwie masy w przeciwfazie) są odporne na przyspieszenia liniowe?

<details>
<summary>Odpowiedzi</summary>

1. $F_c = 2m\Omega\omega_dX = 2\cdot 10^{-9}\cdot 0\text{,}1745\cdot 2\pi\cdot 15\,000\cdot 5\cdot 10^{-6} \approx 164$ pN
2. Przy pokrywających się rezonansach siła Coriolisa pobudza tryb detekcji w rezonansie — przesunięcie jest $Q$-krotnie większe; ale odpowiedź rezonansowa narasta i zanika ze stałą czasową $2Q/\omega$, więc zmiany prędkości kątowej szybsze niż $f/(2Q)$ są tłumione (wąskie pasmo)
3. Ruch napędu przenoszony bezpośrednio (mechanicznie) do osi detekcji przez niedoskonałości konstrukcji — sygnał o częstotliwości napędu w kwadraturze z sygnałem Coriolisa, o amplitudzie odpowiadającej dziesiątkom–tysiącom °/s; niewielki błąd fazy demodulacji przenosi jego część do wyjścia jako bias zależny od temperatury
4. $0\text{,}53/60 \approx 0\text{,}0088$ °/√h
5. Przyspieszenie liniowe przesuwa obie masy w tym samym kierunku (tryb wspólny), a sygnał Coriolisa — w przeciwnych (masy mają przeciwne prędkości); odczyt różnicowy usuwa składową wspólną
</details>

## Źródła

- [MIT 6.777J Design and Fabrication of Microelectromechanical Devices](https://ocw.mit.edu/courses/6-777j-design-and-fabrication-of-microelectromechanical-devices-spring-2007/) — czujniki rezonansowe, szum, sprzężenie zwrotne
- [MathWorks — Inertial Sensor Noise Analysis Using Allan Variance](https://www.mathworks.com/help/nav/ug/inertial-sensor-noise-analysis-using-allan-variance.html) — parametry szumu żyroskopu
- V. Kempe — *Inertial MEMS: Principles and Practice* (książka płatna)
