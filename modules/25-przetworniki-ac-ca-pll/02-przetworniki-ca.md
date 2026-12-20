# 25.02 — Przetworniki C/A

## Po co to jest

Przetwornik cyfrowo-analogowy zamyka każdy tor, w którym cyfra ma wrócić do świata analogowego: dźwięk, generator sygnałów, nadajnik radiowy z modulacją I/Q, napięcie zadane regulatora, kalibracja czujnika, wnętrze przetwornika SAR. Jego architektura decyduje o monotoniczności (ważnej w pętlach regulacji), o zakłóceniach przy przełączaniu kodów i o tym, jaki filtr rekonstrukcyjny trzeba dodać.

## Teoria w pigułce

### Architektury

| Architektura | Zasada | Zalety | Wady |
|---|---|---|---|
| Dzielnik rezystorowy (string) | $2^N$ rezystorów, przełącznik wybiera węzeł | Zawsze monotoniczny | $2^N$ elementów — do ok. 8–12 bitów, często z segmentacją |
| Rezystory ważone binarnie | $R, 2R, 4R, \ldots$ | Prosty | Rozpiętość wartości $2^N$, trudne dopasowanie |
| Drabinka R-2R | Tylko dwie wartości rezystorów, każdy węzeł dzieli prąd na pół | Dobre dopasowanie, scalanie | Błąd MSB = suma błędów — DNL przy przejściu 0111…→1000… |
| Źródła prądowe (current steering) | Przełączane źródła prądowe, MSB jako kod termometryczny (segmentacja) | Bardzo szybki (GS/s) | Dopasowanie źródeł, zakłócenia przełączania |
| Kondensatory przełączane | Podział ładunku | Mały pobór — wnętrze SAR | Upływność, tylko krótkotrwałe utrzymanie |
| PWM / sigma-delta + filtr | Strumień 1-bitowy uśredniany filtrem | Liniowość z natury, tani | Ograniczone pasmo, duży filtr |

**Segmentacja:** najstarsze bity realizuje się kodem termometrycznym (np. 4 MSB → 15 jednakowych elementów), resztę binarnie. Przejście przez połowę zakresu zmienia wtedy stan jednego elementu, a nie wszystkich — mniejsze DNL i mniejsze impulsy szpilkowe (glitch).

### Parametry dynamiczne

- **Czas ustalania** do ±½ LSB po skoku pełnego zakresu.
- **Energia impulsu szpilkowego** (glitch impulse, w pV·s) — przy zmianie wielu bitów jednocześnie różne opóźnienia przełączników tworzą krótkie impulsy; zmniejsza je segmentacja i układ próbkująco-pamiętający na wyjściu.
- **Ekstrapolator zerowego rzędu:** wyjście „schodkowe” ma charakterystykę $\dfrac{\sin(\pi f/f_s)}{\pi f/f_s}$ — spadek −3,92 dB przy $f_s/2$ — oraz obrazy widma wokół $kf_s$. Rozwiązania: filtr rekonstrukcyjny, korekcja odwrotna sinc w cyfrze, interpolacja (nadpróbkowanie) przed przetwornikiem, co przesuwa obrazy daleko i upraszcza filtr.

## Przykład rozwiązany

**Drabinka R-2R, 10 bitów** — 100 egzemplarzy z losowym rozrzutem rezystorów (analiza węzłowa całej drabinki):

| Rozrzut R | średnio max. DNL (moduł) | średnio max. INL (moduł) | niemonotoniczne egzemplarze |
|---|---|---|---|
| 0,05% | 0,25 LSB | 0,15 LSB | 0% |
| 0,2% | 1,16 LSB | 0,68 LSB | 26% |
| 0,5% | 2,70 LSB | 1,61 LSB | 55% |

Błąd MSB jest porównywany z 1 LSB, czyli z $2^{-10} \approx 0\text{,}1\%$ zakresu — dlatego 10-bitowa drabinka wymaga dopasowania rezystorów rzędu 0,05% (laserowe przycinanie, segmentacja, kalibracja). Rezystory 1% z szuflady dają w praktyce przetwornik 6–7-bitowy.

Ekstrapolator zerowego rzędu tłumi: −0,14 dB przy $f/f_s = 0\text{,}1$, −0,91 dB przy 0,25, −2,42 dB przy 0,4 i −3,92 dB przy 0,5.

## Typowe pułapki

- **Rezystory 1% w drabince 8–12-bitowej** — brakujące poziomy i niemonotoniczność.
- **Brak filtru rekonstrukcyjnego** — obrazy widma i ostre zbocza na wyjściu (zakłócenia, intermodulacja w dalszym torze).
- **Ignorowanie spadku sinc** przy sygnałach blisko $f_s/2$ — błąd amplitudy kilku dB.
- **PWM z mikrokontrolera jako „przetwornik”** bez analizy tętnień — filtr RC pierwszego rzędu przy zbyt małej częstotliwości PWM zostawia tętnienia większe niż 1 LSB.
- **Obciążenie wyjścia drabinki** (wysoka rezystancja wyjściowa) bez bufora — błąd wzmocnienia zależny od obciążenia.

## Ćwiczenie komputerowe

Drabinka R-2R z rozrzutem rezystorów (DNL, INL, monotoniczność) i charakterystyka ekstrapolatora zerowego rzędu:

```python
import numpy as np

rng = np.random.default_rng(2)

# Przetwornik C/A z drabinką R-2R: wpływ rozrzutu rezystorów na DNL i INL
def r2r_wyjscie(bity, sigma):
    """Napięcia wyjściowe drabinki R-2R (U = 1 V) dla wszystkich kodów, z losowym rozrzutem rezystorów."""
    R = 1 + sigma * rng.standard_normal(bity)              # rezystory szeregowe R (R[0] nieużywany)
    R2 = 2 * (1 + sigma * rng.standard_normal(bity + 1))   # R2[0] — terminacja, R2[k+1] — gałąź bitu k
    # analiza węzłowa: węzeł i leży przy bicie i (0 = LSB), wyjście to węzeł bitu MSB
    G = np.zeros((bity, bity))
    for i in range(bity):
        G[i, i] += 1 / R2[i + 1] + (1 / R2[0] if i == 0 else 0)
        if i > 0:
            g = 1 / R[i]
            G[i, i] += g; G[i - 1, i - 1] += g; G[i, i - 1] -= g; G[i - 1, i] -= g
    # układ liniowy: wkład każdego bitu osobno (superpozycja), źródło 1 V przez jego gałąź 2R
    wagi = np.array([np.linalg.solve(G, np.eye(bity)[k] / R2[k + 1])[-1] for k in range(bity)])
    kody = np.arange(2**bity)
    return ((kody[:, None] >> np.arange(bity)) & 1) @ wagi


def dnl_inl(v):
    lsb = (v[-1] - v[0]) / (len(v) - 1)
    dnl = np.diff(v) / lsb - 1
    inl = (v - v[0]) / lsb - np.arange(len(v))
    return np.max(np.abs(dnl)), np.max(np.abs(inl)), np.any(np.diff(v) < 0)

bity = 10
for sigma in (0.0005, 0.002, 0.005):
    wyn = np.array([dnl_inl(r2r_wyjscie(bity, sigma))[:2] for _ in range(100)])
    nm = np.mean([dnl_inl(r2r_wyjscie(bity, sigma))[2] for _ in range(100)])
    print(f"R-2R 10 bitów, rozrzut R {100 * sigma:.2f}%: średnio max|DNL| {wyn[:, 0].mean():.2f} LSB,"
          f" max|INL| {wyn[:, 1].mean():.2f} LSB, niemonotoniczne {100 * nm:.0f}% egzemplarzy")
print(f"idealny: wyjście kodu 1023 = {r2r_wyjscie(10, 0)[-1]:.4f} V (oczekiwane {1023 / 1024:.4f} V przy U = 1 V)")

# Ekstrapolator zerowego rzędu: spadek charakterystyki sin(x)/x
for f_fs in (0.1, 0.25, 0.4, 0.5):
    print(f"f/fs = {f_fs:.2f}: tłumienie ZOH {20 * np.log10(np.sinc(f_fs)):6.2f} dB")
```

Rozszerzenia: zamodeluj przetwornik segmentowany (4 MSB jako 15 jednakowych elementów, 6 LSB jako drabinka) z tym samym rozrzutem i porównaj DNL przy przejściu przez połowę zakresu; zaprojektuj filtr PWM (częstotliwość nośna, rząd filtru) dla 10-bitowego przetwornika o paśmie 1 kHz z tętnieniami poniżej ½ LSB.

## Zadania

1. Ile wynosi 1 LSB 10-bitowego przetwornika C/A z napięciem odniesienia 2,5 V?
2. Dlaczego drabinka R-2R jest łatwiejsza do scalenia niż przetwornik z rezystorami ważonymi binarnie?
3. Sygnał 40 kHz jest odtwarzany z $f_s = 100$ kS/s. O ile zostanie stłumiony przez ekstrapolator zerowego rzędu i jak to skorygować?
4. Przy którym przejściu kodu 10-bitowej drabinki DNL jest zwykle największe i dlaczego?
5. Jaki względny błąd prądu MSB jest dopuszczalny, by 10-bitowy przetwornik był monotoniczny?

<details>
<summary>Odpowiedzi</summary>

1. $2\text{,}5/1024 = 2\text{,}44$ mV
2. Ma tylko dwie wartości rezystorów (lub jedną: 2R to dwa R szeregowo), które łatwo dopasować w tym samym procesie; przy rezystorach ważonych rozpiętość wartości to $2^N$ (np. 1024 : 1)
3. $f/f_s = 0\text{,}4$ → $\mathrm{sinc}(0\text{,}4) = 0\text{,}757$ → −2,42 dB; korekcja filtrem cyfrowym o charakterystyce $1/\mathrm{sinc}$ przed przetwornikiem lub nadpróbkowanie (interpolacja), które przesuwa sygnał w zakres płaskiej charakterystyki
4. Przy przejściu 0111111111 → 1000000000 (połowa zakresu): MSB zastępuje wszystkie młodsze bity naraz, a jego błąd jest porównywany z sumą ich błędów
5. Błąd MSB musi być mniejszy niż 1 LSB względem wagi MSB = 512 LSB, czyli $< 1/512 \approx 0\text{,}2\%$ (dla bezpieczeństwa ok. połowy tej wartości)
</details>

## Źródła

- [Analog Devices — The Data Conversion Handbook (darmowe rozdziały PDF)](https://www.analog.com/en/resources/technical-books/data-conversion-handbook.html) — rozdz. 3 (architektury przetworników C/A) i 6 (współpraca z przetwornikami)
- [B. Murmann — ADC Performance Survey (GitHub)](https://github.com/bmurmann/ADC-survey)
- [M03.08 Weryfikacja, układy mieszane i produkcja](../../masters/M03-projektowanie-ukladow-scalonych/08-weryfikacja-mieszane-tapeout.md) — przetwornik SAR i kondensatorowy C/A w układzie scalonym
- [07.07 Zmiana częstotliwości próbkowania](../07-cps-dsp/07-zmiana-czestotliwosci-probkowania.md) — interpolacja przed przetwornikiem C/A
