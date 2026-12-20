# M09.05 — Pulsoksymetria i fotopletyzmografia

> ścieżka magisterska (II stopień)

## Po co to jest

Pulsoksymetr na palec, czujnik w smartwatchu, monitor na sali operacyjnej — wszystkie mierzą nasycenie krwi tętniczej tlenem (SpO2) i tętno, świecąc diodami przez tkankę. To jeden z najważniejszych pomiarów w medycynie (wykrywanie niedotlenienia), a jednocześnie piękny przykład łączenia optyki z [22](../../modules/22-optoelektronika-fotonika/), elektroniki analogowej (wzmacniacz transimpedancyjny, tłumienie światła otoczenia) i przetwarzania sygnałów — oraz przykład, dlaczego urządzenia medyczne wymagają empirycznej kalibracji i walidacji klinicznej.

## Teoria w pigułce

### Zasada pomiaru

- Hemoglobina utlenowana (HbO2) i odtlenowana (Hb) mają różne widma absorpcji: przy 660 nm (czerwień) Hb pochłania znacznie silniej, przy 940 nm (podczerwień) — nieco słabiej niż HbO2.
- **Prawo Beera–Lamberta:** $I = I_0 e^{-\varepsilon c d}$. Tkanka, krew żylna i stała część krwi tętniczej dają dużą składową stałą (DC); pulsujący przyrost objętości krwi tętniczej — małą składową zmienną (AC, indeks perfuzji 0,1–5%).
- **Stosunek stosunków:**
  $$R = \frac{AC_{660}/DC_{660}}{AC_{940}/DC_{940}}$$
  normalizacja przez DC usuwa wpływ natężenia diody, grubości palca i pigmentacji (w pierwszym przybliżeniu). $R$ maleje ze wzrostem nasycenia.
- **Kalibracja:** prosty model Beera–Lamberta nie uwzględnia rozpraszania (droga fotonów zależy od długości fali), więc zależność $R \to \mathrm{SpO_2}$ wyznacza się empirycznie na ochotnikach z kontrolowaną desaturacją i pomiarem gazometrycznym krwi (np. przybliżenie liniowe $\mathrm{SpO_2} \approx 110 - 25R$ w notach aplikacyjnych, w urządzeniach — krzywa kalibracyjna danego czujnika).

### Elektronika

Diody czerwona i IR zasilane impulsowo naprzemiennie (z przerwą na pomiar światła otoczenia), fotodioda + wzmacniacz transimpedancyjny, odejmowanie światła otoczenia, regulacja prądu diod i wzmocnienia (zakres dynamiki DC), przetwornik o dużej rozdzielczości (AC to ułamek procenta DC). Czujniki transmisyjne (palec, ucho) i odbiciowe (nadgarstek, czoło — mniejsze AC, większa podatność na ruch).

### Ograniczenia i błędy

- **Ruch** — artefakt o widmie pokrywającym się z tętnem, wspólny dla obu długości fali — zawyża lub zaniża $R$; algorytmy z akcelerometrem, filtracją adaptacyjną, metody oparte na widmie (np. DST).
- **Niska perfuzja** (zimne dłonie, wstrząs) — mały AC, szum.
- **Karboksyhemoglobina** (zatrucie CO) — pochłania przy 660 nm jak HbO2, pulsoksymetr pokazuje fałszywie wysokie SpO2; methemoglobina — odczyt dąży do ok. 85%.
- **Pigmentacja skóry** — wykazane systematyczne zawyżanie SpO2 u osób o ciemnej karnacji w części urządzeń; wymagania walidacji uwzględniają dziś zróżnicowanie uczestników.
- Lakier do paznokci, światło otoczenia, ucisk czujnika.

### Fotopletyzmografia (PPG)

Sam sygnał AC (zwykle zielone światło w urządzeniach noszonych) służy do pomiaru tętna, HRV, oceny rytmu (wykrywanie migotania przedsionków), szacowania oddechu (modulacja amplitudy i linii podstawowej) i — z ograniczoną dokładnością — ciśnienia krwi.

## Przykład rozwiązany

Model Beera–Lamberta bez rozpraszania (współczynniki ekstynkcji z tabel Prahla): $R$ = 0,263 dla SaO2 100%, 0,339 dla 97%, 0,525 dla 90%, 0,812 dla 80%, 1,127 dla 70%. Podstawienie tych wartości do empirycznej kalibracji $110 - 25R$ dałoby 103,4%, 101,5%, 96,9%, 89,7% i 81,8% — rozbieżność pokazuje, że prosty model fizyczny nie zastępuje kalibracji czujnika.

Symulowany PPG (tętno 72/min, indeks perfuzji IR 2%, oddech 0,25 Hz) z $R$ zgodnym z kalibracją urządzenia: dla zadanego SpO2 98% / 90% / 80% obliczono $R$ = 0,480 / 0,800 / 1,201 i odtworzono SpO2 98,0 / 90,0 / 80,0%, tętno 72/min. Z artefaktem ruchowym wspólnym dla obu długości fali (0,5–3 Hz) $R$ = 0,745 → SpO2 91,4% zamiast 98% — fałszywy alarm niedotlenienia.

## Typowe pułapki

- **Wzór kalibracyjny z noty aplikacyjnej w urządzeniu medycznym** — każdy czujnik (diody, geometria) wymaga własnej kalibracji i walidacji klinicznej (norma ISO 80601-2-61).
- **Brak kompensacji światła otoczenia** — migotanie oświetlenia 100 Hz wnika do sygnału.
- **Obliczanie AC jako wartości międzyszczytowej z jednego okresu** — duża wariancja; lepiej RMS po filtracji lub regresja czerwień–IR.
- **Ignorowanie ruchu** w urządzeniach noszonych — fałszywe odczyty SpO2 i tętna (np. tętno = częstotliwość kroków).
- **Odczyt SpO2 przy zatruciu CO jako miarodajny** — konieczny co-oksymetr.

## Ćwiczenie komputerowe

Stosunek $R$ z modelu Beera–Lamberta, synteza i analiza PPG dla dwóch długości fali, wpływ artefaktu ruchowego:

```python
import numpy as np
from scipy import signal

rng = np.random.default_rng(5)
# Molowe współczynniki ekstynkcji hemoglobiny [cm^-1/M] (tabele S. Prahla): 660 nm i 940 nm
eps = {660: {"HbO2": 319.6, "Hb": 3226.56}, 940: {"HbO2": 1214.0, "Hb": 693.44}}
def R_teoria(S):
    """Prosty model Beera–Lamberta (bez rozpraszania): R = ΔA_660 / ΔA_940 dla pulsującej krwi tętniczej."""
    a = lambda lam: S*eps[lam]["HbO2"] + (1 - S)*eps[lam]["Hb"]
    return a(660) / a(940)
for S in (1.0, 0.97, 0.90, 0.80, 0.70):
    print(f"SaO2 {S*100:5.1f}%: R z modelu Beera–Lamberta {R_teoria(S):.3f}, "
          f"SpO2 z empirycznej kalibracji 110 - 25R dla tego R: {110 - 25*R_teoria(S):6.1f}%")

# Synteza PPG: składowa stała + pulsacyjna (tętno 72/min) + oddech, R zadane przez kalibrację urządzenia
fs = 100
t = np.arange(0, 30, 1/fs)
def ppg(spo2, ruch=False):
    R = (110 - spo2) / 25                       # kalibracja odwrotna: R odpowiadające zadanemu SpO2
    puls = np.sin(2*np.pi*1.2*t) + 0.35*np.sin(2*np.pi*2.4*t + 0.8)
    oddech = 0.3*np.sin(2*np.pi*0.25*t)
    pi_ir = 0.02                                # indeks perfuzji IR 2%
    ir = 1.0*(1 - pi_ir*puls/2 + 0.002*oddech)
    red = 0.6*(1 - R*pi_ir*puls/2 + 0.002*oddech)
    if ruch:
        art = 0.03*signal.lfilter(*signal.butter(2, [0.5, 3], "bandpass", fs=fs), rng.standard_normal(len(t)))
        ir, red = ir*(1 + art), red*(1 + art)
    return red + 1e-4*rng.standard_normal(len(t)), ir + 1e-4*rng.standard_normal(len(t))
b, a = signal.butter(2, [0.5, 5], "bandpass", fs=fs)
def oblicz(red, ir):
    ac_r, ac_i = signal.filtfilt(b, a, red), signal.filtfilt(b, a, ir)
    R = (np.std(ac_r)/np.mean(red)) / (np.std(ac_i)/np.mean(ir))
    f, P = signal.welch(ac_i, fs=fs, nperseg=2048, nfft=16384)
    return R, 110 - 25*R, 60*f[np.argmax(P)]
for spo2 in (98, 90, 80):
    R, s, hr = oblicz(*ppg(spo2))
    print(f"zadane SpO2 {spo2}%: R = {R:.3f} -> SpO2 {s:5.1f}%, tętno {hr:.0f}/min")
R, s, hr = oblicz(*ppg(98, ruch=True))
print(f"z artefaktem ruchowym (wspólny dla obu długości fali, 0,5–3 Hz): R = {R:.3f} -> SpO2 {s:5.1f}% (prawda 98%)")
```

Rozszerzenia: wyznacz $R$ metodą regresji liniowej próbek AC czerwień–IR zamiast stosunku RMS i porównaj odporność na szum; dodaj sygnał akcelerometru skorelowany z artefaktem i usuń artefakt filtrem LMS ([M01.06](../M01-estymacja-detekcja-filtracja/06-filtry-adaptacyjne.md)); zasymuluj niską perfuzję (indeks 0,2%) i wyznacz rozrzut SpO2 w oknach 8 s.

## Zadania

1. Dlaczego w pulsoksymetrii używa się dwóch długości fali i dlaczego właśnie 660 i 940 nm?
2. Po co normalizuje się składowe AC przez DC?
3. Zmierzono AC/DC = 1,0% dla czerwieni i 2,0% dla IR. Oblicz $R$ i SpO2 z kalibracji $110 - 25R$.
4. Dlaczego pulsoksymetr zawyża odczyt przy zatruciu tlenkiem węgla?
5. Dlaczego artefakty ruchowe są szczególnie trudne do usunięcia w pulsoksymetrii?

<details>
<summary>Odpowiedzi</summary>

1. Dwie niewiadome (proporcja HbO2 i Hb) wymagają dwóch pomiarów; przy 660 nm różnica absorpcji Hb i HbO2 jest duża (Hb pochłania znacznie silniej), przy ok. 940 nm relacja jest odwrotna i słabsza, a tkanka jest przezroczysta — stosunek pomiarów silnie zależy od nasycenia
2. Usuwa wpływ czynników niezależnych od krwi tętniczej: natężenia diod, czułości fotodiody, grubości i koloru tkanki — zostaje względna zmiana absorpcji wywołana pulsem
3. $R = 1\text{,}0/2\text{,}0 = 0\text{,}5$; SpO2 = $110 - 12\text{,}5 = 97\text{,}5\%$
4. Karboksyhemoglobina pochłania światło 660 nm podobnie jak HbO2, a dwie długości fali nie pozwalają jej odróżnić — urządzenie interpretuje ją jako hemoglobinę utlenowaną
5. Artefakt ma widmo w paśmie tętna (0,5–3 Hz) i wpływa na obie długości fali podobnie, więc nie da się go usunąć filtracją pasmową, a zmienia stosunek AC/DC i w efekcie $R$
</details>

## Źródła

- [TI SLAA655 — How to Design SpO2 and Optical Heart Rate Monitoring Systems Using the AFE4403](https://www.ti.com/lit/pdf/slaa655) — stosunek stosunków i kalibracja
- [Analog Devices — How to Design a Better Pulse Oximeter](https://www.analog.com/en/resources/technical-articles/2021/06/02/18/46/how-to-design-a-better-pulse-oximeter.html)
- [TI SLAA274 — A Single-Chip Pulsoximeter Design Using the MSP430](https://www.ti.com/lit/pdf/slaa274)
- [22 Optoelektronika i fotonika](../../modules/22-optoelektronika-fotonika/) — diody LED, fotodiody, wzmacniacz transimpedancyjny
