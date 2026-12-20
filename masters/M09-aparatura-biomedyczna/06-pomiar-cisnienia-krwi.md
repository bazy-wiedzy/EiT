# M09.06 — Pomiar ciśnienia krwi i przepływu

> ścieżka magisterska (II stopień)

## Po co to jest

Ciśnienie tętnicze to jeden z podstawowych parametrów życiowych, a nadciśnienie — jeden z głównych czynników ryzyka chorób serca. Automatyczne ciśnieniomierze naramienne, monitory przyłóżkowe, pomiary inwazyjne podczas operacji i próby pomiaru bezmankietowego w urządzeniach noszonych opierają się na kilku zasadach fizycznych i na algorytmach, które w dużej mierze są empiryczne. Zrozumienie, jak z niewielkich oscylacji ciśnienia w mankiecie wyznacza się wartości skurczowe i rozkurczowe — i jakie błędy przy tym powstają — to dobra lekcja pomiaru pośredniego z [08](../../modules/08-miernictwo/).

## Teoria w pigułce

### Metody pomiaru ciśnienia

- **Inwazyjna:** cewnik w tętnicy wypełniony płynem + przetwornik piezorezystancyjny (mostek Wheatstone'a, [M10.04](../M10-mems-i-czujniki-inteligentne/04-czujniki-cisnienia-i-mikrofony.md)); pełny przebieg w czasie rzeczywistym; dynamika układu cewnik–przetwornik (rezonans, tłumienie) zniekształca przebieg — test płukania (flush test).
- **Osłuchowa (Korotkowa):** mankiet spuszczany powoli, dźwięki turbulentnego przepływu pojawiają się przy ciśnieniu skurczowym (SBP) i zanikają przy rozkurczowym (DBP); metoda odniesienia przy walidacji urządzeń automatycznych.
- **Oscylometryczna** (większość automatycznych ciśnieniomierzy): przy spuszczaniu mankietu czujnik ciśnienia rejestruje małe oscylacje (1–3 mmHg) wywołane pulsowaniem tętnicy pod mankietem. Amplituda oscylacji jest największa, gdy ciśnienie w mankiecie jest bliskie **średniemu ciśnieniu tętniczemu (MAP)** — wtedy ściana tętnicy pracuje w punkcie największej podatności (ciśnienie transmuralne bliskie zeru). SBP i DBP wyznacza się empirycznie — np. metodą stałych współczynników: ciśnienie mankietu, przy którym amplituda wynosi ok. 0,5–0,55 maksimum (po stronie wyższych ciśnień) to SBP, a ok. 0,7–0,85 maksimum (po stronie niższych) — DBP. Współczynniki są kalibrowane na populacji i są tajemnicą producentów.
- **Bezmankietowa:** czas przejścia fali tętna (PTT, z EKG i PPG) lub analiza kształtu PPG; wymaga kalibracji indywidualnej i dryfuje — obecnie raczej śledzenie zmian niż pomiar bezwzględny.

Walidacja (protokół AAMI/ESH/ISO 81060-2): średnia różnica względem odniesienia ≤ 5 mmHg i odchylenie standardowe ≤ 8 mmHg.

### Średnie ciśnienie

$\mathrm{MAP} = \frac{1}{T}\int_0^T p(t)dt$; przybliżenie $\mathrm{DBP} + (\mathrm{SBP} - \mathrm{DBP})/3$ jest słuszne tylko dla typowego kształtu przebiegu i spoczynkowego tętna.

### Przepływ krwi

- **Ultradźwiękowy Doppler:** $f_d = 2f_0v\cos\theta/c$ (5 MHz, 0,5 m/s, 60° → ok. 1,6 kHz — pasmo akustyczne); fala ciągła (CW) — brak rozdzielczości głębokości; impulsowa (PW) — wybór głębokości, ale limit Nyquista prędkości; obrazowanie dopplerowskie kolorowe ([07](07-ultrasonografia.md)).
- **Elektromagnetyczny przepływomierz** (prawo Faradaya, $U = Bdv$) — chirurgia naczyniowa; **termodylucja** — rzut serca.

## Przykład rozwiązany

Symulacja pomiaru oscylometrycznego: przebieg ciśnienia tętniczego 120/80 mmHg (średnia z przebiegu 97,1 mmHg; przybliżenie DBP + PP/3 dałoby 93,3 mmHg), tętno 70/min, mankiet spuszczany z 180 mmHg z szybkością 3 mmHg/s, sigmoidalna krzywa objętość–ciśnienie transmuralne tętnicy. W pomiarze 58 uderzeń, maksymalna amplituda oscylacji 1,69 mmHg.

| Współczynniki SBP/DBP | MAP | SBP | DBP |
|---|---|---|---|
| 0,55 / 0,85 | 99,6 | 125,3 | 86,8 |
| 0,50 / 0,70 | 99,6 | 127,9 | 81,6 |
| 0,45 / 0,75 | 99,6 | 130,4 | 81,6 |

MAP wyznaczony z maksimum oscylacji różni się od rzeczywistego o 2,5 mmHg (rozdzielczość: jedno uderzenie to ok. 2,6 mmHg spadku ciśnienia mankietu), a SBP i DBP zależą od przyjętych współczynników o 5–10 mmHg — dlatego algorytmy wymagają walidacji klinicznej.

## Typowe pułapki

- **Zbyt szybkie spuszczanie mankietu** — za mało uderzeń, rozdzielczość pomiaru kilka mmHg; przy arytmii — nieregularne oscylacje.
- **Zły rozmiar mankietu** (za mały na grube ramię) — zawyżenie ciśnienia; mankiet poniżej/powyżej poziomu serca — błąd hydrostatyczny ok. 0,8 mmHg/cm.
- **Traktowanie MAP = DBP + PP/3 jako definicji** — to przybliżenie zależne od kształtu fali.
- **Pomiar inwazyjny z niedotłumionym układem cewnika** — fałszywie wysokie skurczowe (przeregulowanie).
- **Doppler przy kącie bliskim 90°** — $\cos\theta \to 0$, ogromny błąd prędkości.

## Ćwiczenie komputerowe

Symulacja pomiaru oscylometrycznego: obwiednia oscylacji, MAP z maksimum i SBP/DBP metodą stałych współczynników:

```python
import numpy as np
from scipy import signal

rng = np.random.default_rng(6)
fs = 100
SBP, DBP, HR = 120.0, 80.0, 70.0
MAP_wzor = DBP + (SBP - DBP)/3
# Krzywa objętość–ciśnienie transmuralne tętnicy pod mankietem (sigmoida): największa podatność przy 0 mmHg
def V(Ptm): return 1 / (1 + np.exp(-Ptm / 12.0))
t = np.arange(0, 50, 1/fs)
P_cuff = np.clip(180 - 3.0*t, 0, None)          # spust 3 mmHg/s od 180 mmHg
faza = (t * HR/60) % 1
P_art = DBP + (SBP - DBP) * np.where(faza < 0.3, np.sin(np.pi*faza/0.6), np.exp(-(faza - 0.3)/0.25)*1.0)
P_art = DBP + (P_art - P_art.min()) / (P_art.max() - P_art.min()) * (SBP - DBP)
MAP_true = P_art.mean()                          # rzeczywiste średnie ciśnienie (średnia z przebiegu)
# zmiana objętości tętnicy przenosi się na ciśnienie w mankiecie (mała, ok. 1–3 mmHg)
osc_true = 2.5 * V(P_art - P_cuff)
p_mank = P_cuff + osc_true + 0.05*rng.standard_normal(len(t))
# Algorytm: odfiltrowanie oscylacji (0,5–5 Hz), obwiednia amplitud międzyszczytowych dla każdego uderzenia
b, a = signal.butter(2, [0.5, 5], "bandpass", fs=fs)
osc = signal.filtfilt(b, a, p_mank)
szczyty, _ = signal.find_peaks(osc, distance=int(0.5*fs))
doliny, _ = signal.find_peaks(-osc, distance=int(0.5*fs))
amp, pc = [], []
for s in szczyty:
    d = doliny[doliny < s]
    if len(d): amp.append(osc[s] - osc[d[-1]]); pc.append(P_cuff[s])
amp, pc = np.array(amp), np.array(pc)
amp_g = signal.savgol_filter(amp, 9, 2)          # wygładzona obwiednia
i_max = np.argmax(amp_g)
MAP = pc[i_max]
def przeciecie(ratio, strona):
    idx = range(i_max, -1, -1) if strona == "S" else range(i_max, len(amp_g))
    for i in idx:
        if amp_g[i] < ratio * amp_g[i_max]: return pc[i]
for rs, rd in ((0.55, 0.85), (0.50, 0.70), (0.45, 0.75)):
    print(f"współczynniki {rs:.2f}/{rd:.2f}: MAP {MAP:5.1f}, SBP {przeciecie(rs, 'S'):5.1f}, DBP {przeciecie(rd, 'D'):5.1f} mmHg "
          f"(prawda: MAP {MAP_true:.1f}, {SBP:.0f}/{DBP:.0f}; wzór DBP+PP/3 = {MAP_wzor:.1f})")
print(f"liczba uderzeń w pomiarze: {len(amp)}, maks. amplituda oscylacji {amp.max():.2f} mmHg")
```

Rozszerzenia: zmień szybkość spustu (2, 3, 5 mmHg/s) i porównaj błędy; zmień sztywność tętnicy (szerokość sigmoidy) — jak zmieniają się „najlepsze” współczynniki?; dodaj artefakt ruchu ręki i reguły odrzucania nietypowych oscylacji.

## Zadania

1. Dlaczego amplituda oscylacji w mankiecie jest największa w pobliżu średniego ciśnienia tętniczego?
2. Oblicz przybliżone MAP dla 140/90 mmHg.
3. Mankiet znajduje się 10 cm poniżej poziomu serca. Jaki błąd wprowadzi ciśnienie hydrostatyczne?
4. Oblicz przesunięcie dopplerowskie dla 5 MHz, prędkości krwi 0,5 m/s, kąta 60° i $c$ = 1540 m/s.
5. Jakie kryteria dokładności musi spełnić automatyczny ciśnieniomierz w walidacji klinicznej?

<details>
<summary>Odpowiedzi</summary>

1. Przy ciśnieniu mankietu bliskim średniemu ciśnieniu tętniczemu ciśnienie transmuralne ściany tętnicy oscyluje wokół zera, gdzie podatność (nachylenie krzywej objętość–ciśnienie) jest największa — ta sama zmiana ciśnienia w tętnicy daje największą zmianę objętości i oscylację w mankiecie
2. $90 + 50/3 \approx 106\text{,}7$ mmHg
3. Ok. $+7\text{,}7$ mmHg (słup krwi 10 cm: $\rho gh \approx 1050\cdot 9\text{,}81\cdot 0\text{,}1$ Pa ≈ 1030 Pa ≈ 7,7 mmHg) — odczyt zawyżony
4. $f_d = 2\cdot 5\cdot 10^6\cdot 0\text{,}5\cdot\cos 60°/1540 \approx 1\text{,}62$ kHz
5. Wg protokołu ISO 81060-2 (AAMI/ESH): średnia różnica względem metody odniesienia nie większa niż 5 mmHg i odchylenie standardowe nie większe niż 8 mmHg (dla odpowiednio licznej i zróżnicowanej grupy)
</details>

## Źródła

- [MIT HST.582J Biomedical Signal and Image Processing](https://ocw.mit.edu/courses/hst-582j-biomedical-signal-and-image-processing-spring-2007/) — sygnały układu krążenia
- [PhysioNet](https://physionet.org/) — bazy z przebiegami ciśnienia tętniczego i PPG
- [08 Miernictwo](../../modules/08-miernictwo/) — pomiary pośrednie i niepewność
- J. G. Webster (red.) — *Medical Instrumentation: Application and Design* — rozdziały o ciśnieniu i przepływie (książka płatna)
