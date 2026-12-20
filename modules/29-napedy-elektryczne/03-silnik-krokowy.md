# 29.03 — Silnik krokowy i mikrokrokowanie

## Po co to jest

Silnik krokowy obraca się o stały kąt na każdy impuls — pozycjonuje bez czujnika położenia. Dlatego napędza drukarki 3D, plotery, frezarki CNC, zawory, teleskopy, kamery PTZ. Wystarczy sterownik zamieniający impulsy STEP/DIR na prądy faz. Ograniczenia — utrata kroków przy przeciążeniu, rezonanse, spadek momentu przy dużych prędkościach i hałas — wynikają wprost z fizyki silnika i dobrze je rozumieć, zanim dobierze się napięcie zasilania i tryb mikrokroku.

## Teoria w pigułce

### Rodzaje i budowa

- **Z magnesem trwałym** (PM, tani, 7,5–15°), **reluktancyjny** (VR, wirnik zębaty z żelaza), **hybrydowy** (połączenie: magnes osiowy + zęby; typowo 50 zębów wirnika → **1,8°**, 200 kroków/obr).
- Uzwojenia **bipolarne** (dwie fazy, każda zasilana mostkiem H w obu kierunkach — pełny moment) lub **unipolarne** (z odczepem środkowym — prostszy sterownik, gorsze wykorzystanie miedzi).
- Rozmiary NEMA 17, 23, 34 — wymiar kołnierza (1,7″, 2,3″, 3,4″).

### Moment i sterowanie

Moment hybrydowego silnika dwufazowego (przy pominięciu momentu zaczepowego):

$$T = k_T\big(-i_a\sin(N_r\theta) + i_b\cos(N_r\theta)\big)$$

$N_r$ — liczba zębów wirnika. Przy prądach $i_a = I\cos\varphi$, $i_b = I\sin\varphi$ wirnik dąży do położenia $N_r\theta = \varphi$ — ustawiając kąt elektryczny $\varphi$, ustawia się położenie.

- **Pełny krok:** $\varphi$ skacze co 90° (fale lub dwie fazy naraz — moment ×√2).
- **Półkrok:** co 45°.
- **Mikrokrok 1/n:** prądy sinus/kosinus w $n$ poziomach na krok — gładszy ruch, mniej rezonansu i hałasu; dokładność pozycji pośrednich ograniczona momentem zaczepowym i nieidealnością silnika (rozdzielczość ≠ dokładność).

Wokół położenia równowagi wirnik zachowuje się jak masa na sprężynie o sztywności $K = N_r k_T I$: częstotliwość drgań własnych $f_0 = \frac{1}{2\pi}\sqrt{K/J}$ (zwykle 100–300 Hz) przy słabym tłumieniu. Praca pełnokrokowa w pobliżu $f_0$ (lub jej podharmonicznych) powoduje **rezonans średnich prędkości** i utratę kroków.

### Sterownik prądowy (chopper) i prędkość

Uzwojenie to obwód RL z SEM. Stała czasowa $L/R$ ogranicza szybkość zmiany prądu: przy dużej prędkości prąd nie zdąży narosnąć w czasie kroku i moment spada. Rozwiązanie: **zasilanie napięciem wielokrotnie wyższym od znamionowego** z ograniczeniem prądu przez chopper PWM (sterowniki stałoprądowe, np. 24–48 V dla silnika o napięciu znamionowym 3 V). Tryby zaniku prądu (slow/fast/mixed decay) wpływają na dokładność mikrokroku. Współczesne sterowniki mają ciche tryby (modulacja napięciowa), wykrywanie przeciążenia na podstawie SEM (sensorless stall detection), a coraz częściej sterowanie w pętli zamkniętej z enkoderem.

### Krzywa momentu i rampy

Moment maleje z prędkością (charakterystyka pull-out). Startu nie można wykonać od razu z dużą częstotliwością kroków (pull-in) — konieczne **rampy przyspieszania** (trapezowe lub S) generowane przez sterownik ruchu (np. firmware drukarki 3D).

## Przykład rozwiązany

Silnik 1,8°, faza: $L = 3$ mH, $R = 1\text{,}5$ Ω, $I_n = 1\text{,}5$ A (napięcie znamionowe 2,25 V). Czas narastania prądu do 90% $I_n$: przy 12 V — 0,370 ms (maks. ok. 1350 kroków/s, 406 obr/min, jeśli narastanie ma zająć najwyżej pół kroku), przy 24 V — 0,176 ms (851 obr/min), przy 48 V — 0,086 ms (1740 obr/min). Przy 3 V prąd ledwie przekracza znamionowy w stanie ustalonym — silnik zasilany „napięciem z tabliczki” jest bardzo wolny.

Dynamika wirnika (ćwiczenie, $J = 5\cdot 10^{-6}$ kg·m², tłumienie 0,05): częstotliwość drgań własnych 308 Hz. Przy 100 krokach/s (30 obr/min) prędkość chwilowa waha się z odchyleniem standardowym 856% średniej przy pełnym kroku (wirnik „skacze” i dzwoni po każdym kroku), 200% przy 1/4 i tylko 5,7% przy 1/16 kroku.

## Typowe pułapki

- **Zasilanie napięciem znamionowym bez choppera** — moment szybko spada z prędkością.
- **Brak rampy** — utrata kroków przy starcie i zatrzymaniu, a bez enkodera system o tym nie wie.
- **Prąd ustawiony na maksimum przy postoju** — silnik grzeje się do 80–100 °C; sterowniki redukują prąd w spoczynku.
- **Traktowanie rozdzielczości mikrokroku jako dokładności** — 1/256 kroku nie daje 1/256 kroku dokładności.
- **Odłączanie silnika przy włączonym sterowniku** — przepięcie z indukcyjności uszkadza mostek.

## Ćwiczenie komputerowe

Czas narastania prądu w uzwojeniu i dynamika wirnika przy pełnym kroku i mikrokroku:

```python
import numpy as np

# Hybrydowy silnik krokowy 1,8° (200 kroków/obr), 50 zębów wirnika, dwie fazy
Nr, kroki = 50, 200
L, R, I_zn = 3.0e-3, 1.5, 1.5                  # H, Ω, A (prąd znamionowy fazy)
Kt, J, B = 0.25, 5e-6, 1e-3                    # N·m/A (amplituda momentu na 1 A), kg·m², N·m·s/rad (z obciążeniem)
print(f"kąt kroku {360 / kroki}°, przy mikrokroku 1/16: {360 / kroki / 16:.4f}° ({kroki * 16} pozycji na obrót)")

# Narastanie prądu w uzwojeniu (bez SEM): i(t) = U/R (1 - e^{-tR/L}); sterownik z chopperem ogranicza prąd do I_zn
for U in (3.0, 12.0, 24.0, 48.0):
    if U / R <= I_zn * 0.9:
        print(f"U = {U:4.0f} V: prąd ustalony {U/R:.1f} A — za mało, nawet bez choppera"); continue
    t90 = -L / R * np.log(1 - 0.9 * I_zn * R / U)
    print(f"U = {U:4.0f} V: 90% prądu znamionowego po {t90*1e3:.3f} ms -> maks. ok. {1/(2*t90):.0f} kroków/s "
          f"({1/(2*t90)/kroki*60:.0f} obr/min), jeśli narastanie ma zająć najwyżej pół kroku")

# Dynamika wirnika przy pracy pełnokrokowej i mikrokrokowej (sterownik prądowy, prądy zadane idealnie)
def symuluj(mikro, f_krokow, czas=0.5, dt=2e-6):
    th = w = 0.0
    ws = []
    for n in range(int(czas / dt)):
        t = n * dt
        kat_el = np.pi / 2 * np.floor(t * f_krokow * mikro) / mikro      # kąt elektryczny zadanego prądu
        ia, ib = I_zn * np.cos(kat_el), I_zn * np.sin(kat_el)
        T = Kt * (-ia * np.sin(Nr * th) + ib * np.cos(Nr * th))
        w += dt * (T - B * w) / J
        th += dt * w
        if t > czas / 2: ws.append(w)
    ws = np.array(ws)
    return ws.mean(), ws.std(), th
K_sz = Nr * Kt * I_zn                          # sztywność „sprężyny magnetycznej” wokół położenia równowagi, N·m/rad
print(f"częstotliwość drgań własnych wirnika {np.sqrt(K_sz / J) / (2*np.pi):.0f} Hz, "
      f"współczynnik tłumienia {B / (2 * np.sqrt(K_sz * J)):.2f}")
f = 100.0                                       # 100 pełnych kroków/s = 30 obr/min
for mikro in (1, 4, 16):
    sr, odch, th = symuluj(mikro, f)
    print(f"mikrokrok 1/{mikro:2d}: prędkość średnia {sr*60/(2*np.pi):5.1f} obr/min, "
          f"wahania prędkości (odch. std.) {odch/sr*100:5.1f}% średniej")
```

Rozszerzenia: dodaj SEM ($e = k_T\omega$) i model RL uzwojeń z chopperem, wyznacz krzywą maksymalnego momentu w funkcji prędkości dla 12 i 48 V; zasymuluj rampę przyspieszania do 600 obr/min i znajdź najkrótszą rampę bez utraty kroków; ustaw częstotliwość pełnych kroków blisko 308 Hz i zaobserwuj rezonans.

## Zadania

1. Ile wynosi kąt kroku silnika hybrydowego z 50 zębami wirnika? Ile pozycji na obrót daje mikrokrok 1/32?
2. Śruba pociągowa o skoku 8 mm napędzana silnikiem 200 kroków/obr z mikrokrokiem 1/16. Jaka jest rozdzielczość przesuwu?
3. Uzwojenie: $L = 4$ mH, $R = 2$ Ω, prąd zadany 1 A. Po jakim czasie (w przybliżeniu) prąd osiągnie 1 A przy zasilaniu 40 V?
4. Dlaczego silniki krokowe zasila się napięciem kilkanaście razy wyższym od znamionowego?
5. Skąd bierze się rezonans silnika krokowego i jak go ograniczyć?

<details>
<summary>Odpowiedzi</summary>

1. $360°/(4\cdot 50) = 1\text{,}8°$; $200\cdot 32 = 6400$ pozycji
2. $8\text{ mm}/3200 = 2\text{,}5$ µm
3. Na początku $di/dt \approx U/L = 10^4$ A/s, więc ok. 0,1 ms (dokładniej $-\frac{L}{R}\ln(1 - IR/U) \approx 0\text{,}103$ ms)
4. Szybkość narastania prądu $\approx U/L$; wyższe napięcie pozwala ustalić prąd w krótkim czasie kroku przy dużych prędkościach (i pokonać SEM), a chopper utrzymuje prąd na poziomie znamionowym
5. Wirnik z polem magnetycznym tworzy słabo tłumiony układ masa–sprężyna; skokowe zmiany położenia równowagi przy pełnym kroku pobudzają drgania, które przy częstotliwości kroków bliskiej drganiom własnym narastają; ograniczenie: mikrokrok, tłumiki mechaniczne, unikanie zakresu rezonansowego, sterowanie w pętli zamkniętej
</details>

## Źródła

- [Microchip AN907 — Stepping Motors Fundamentals](https://www.microchip.com/en-us/application-notes/an907)
- [onsemi TND6197 — Stepping Motors and Stepping Motor Control System (PDF)](https://www.onsemi.com/pub/Collateral/TND6197-D.PDF)
- [MIT 6.685 Electric Machines](https://ocw.mit.edu/courses/6-685-electric-machines-fall-2013) — maszyny reluktancyjne i z magnesami
