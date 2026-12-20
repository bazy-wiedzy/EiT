# 25.04 — Przetwornik z sukcesywną aproksymacją (SAR)

## Po co to jest

Przetwornik SAR siedzi w niemal każdym mikrokontrolerze, w przetwornikach precyzyjnych 16–20 bitów do pomiarów i w nowoczesnych przetwornikach wysokiej sprawności energetycznej — w zestawieniach przetworników ma najlepsze wskaźniki energii na konwersję w zakresie od kHz do setek MS/s. Działa jak ważenie na wadze szalkowej odważnikami binarnymi. Zrozumienie jego budowy wyjaśnia, dlaczego wejście przetwornika w mikrokontrolerze trzeba sterować z małej impedancji i ile to kosztuje w czasie próbkowania.

## Teoria w pigułce

### Algorytm

1. Próbkowanie: kondensatory macierzy C/A ładują się do napięcia wejściowego (układ próbkująco-pamiętający jest wbudowany w macierz).
2. Dla każdego bitu od MSB: ustaw bit na 1, przetwornik C/A daje napięcie próby, komparator rozstrzyga — bit zostaje lub jest zerowany (wyszukiwanie binarne).
3. Po $N$ porównaniach gotowy kod; całość trwa $N$ (plus kilka) taktów zegara.

### Macierz kondensatorów

Kondensatory $C, 2C, 4C, \ldots, 2^{N-1}C$ (plus jeden $C$ zakończenia); redystrybucja ładunku zamiast prądu — **pobór energii tylko przy przełączaniu**, co daje doskonałą skalowalność z procesem CMOS. Ograniczenia:

- **Niedopasowanie kondensatorów** (prawo Pelgroma: $\sigma \propto 1/\sqrt{\text{pole}}$) — błędy DNL przy przejściach starszych bitów; dla wysokich rozdzielczości kalibracja.
- **Szum $kT/C$:** szum próbkowania $\sqrt{kT/C}$ musi być mniejszy od szumu kwantyzacji — przy 16 bitach wymaga to setek pF; pojemność rośnie 4 razy na każdy bit (więcej energii i trudniejsze sterowanie).
- **Szum i offset komparatora**, metastabilność przy wolnych decyzjach.
- **Macierze dzielone** (split capacitor) zmniejszają sumaryczną pojemność; **nadmiarowość** (wagi niebinarne, np. 1,8 zamiast 2) toleruje błędne decyzje przy niecałkowicie ustalonym przetworniku C/A — wyższa szybkość.

### Odmiany

Przetworniki SAR z kształtowaniem szumu (noise-shaping SAR) i hybrydy SAR + potokowe łączą sprawność SAR z rozdzielczością sigma-delta lub szybkością potokowych.

## Przykład rozwiązany

**Konwersja 10-bitowa** $U_{we} = 0\text{,}6180$ V (odniesienie 1 V, 1 LSB = 0,977 mV):

| Bit | Próba | $U_{C/A}$ | Decyzja |
|---|---|---|---|
| 9 | 512 | 0,5000 V | zostaje 1 |
| 8 | 768 | 0,7500 V | zerowany |
| 7 | 640 | 0,6250 V | zerowany |
| 6 | 576 | 0,5625 V | zostaje 1 |
| 5 | 608 | 0,5938 V | zostaje 1 |
| 4 | 624 | 0,6094 V | zostaje 1 |
| 3 | 632 | 0,6172 V | zostaje 1 |
| 2 | 636 | 0,6211 V | zerowany |
| 1 | 634 | 0,6191 V | zerowany |
| 0 | 633 | 0,6182 V | zerowany |

Wynik: kod 632 (0,6172 V) — przetwornik SAR obcina (632,8 → 632); przesunięcie progów o ½ LSB zamienia obcięcie na zaokrąglenie.

**Rozrzut kondensatora jednostkowego**, 12 bitów (średnio z 5 egzemplarzy): 0% — 11,98 b; 0,5% — 11,87 b; 1% — 11,57 b; 2% — 11,27 b; 5% — 10,13 b.

## Typowe pułapki

- **Źródło sygnału o dużej rezystancji** podłączone wprost do wejścia przetwornika w mikrokontrolerze — kondensator próbkujący nie zdąży się naładować (błąd zależny od poprzedniej próbki); wydłuż czas próbkowania lub dodaj bufor i kondensator na wejściu ([06](06-uklad-wokol-przetwornika.md)).
- **Zakłócenia od przełączających się wyjść cyfrowych** w trakcie konwersji — błędne decyzje komparatora przy starszych bitach.
- **Niestabilne napięcie odniesienia** — macierz pobiera z niego impulsy prądu w każdym kroku; odsprzęganie odniesienia jest równie ważne jak sygnału.
- **Oczekiwanie 16 bitów od przetwornika mikrokontrolera z „16-bitowym rejestrem”** — rozdzielczość rejestru to nie rozdzielczość przetwornika.

## Ćwiczenie komputerowe

Przetwornik SAR z macierzą kondensatorów: przebieg wyszukiwania binarnego i wpływ niedopasowania na ENOB:

```python
import numpy as np

rng = np.random.default_rng(4)
N, M = 8192, 1021
x = 0.49 * np.sin(2 * np.pi * M * np.arange(N) / N) + 0.5      # wejście 0..1 (Uref = 1 V)

def enob(y):
    Y = np.abs(np.fft.rfft(y - y.mean()))**2
    return (10 * np.log10(Y[M] / (Y.sum() - Y[M])) - 1.76) / 6.02

def sar(vin, bity, sigma_c=0.0, offset=0.0, sledz=False):
    """Przetwornik SAR z ważoną binarnie macierzą kondensatorów (pojemność jednostkowa C, rozrzut sigma_c)."""
    jednostki = [2**k for k in range(bity)]                       # kondensator bitu k = 2^k C
    C = np.array([rng.normal(n, sigma_c * np.sqrt(n)) for n in jednostki])   # Pelgrom: sigma ~ sqrt(pola)
    C_dummy = rng.normal(1, sigma_c)                              # kondensator „zakończenia” (1 C)
    C_suma = C.sum() + C_dummy
    kod = np.zeros_like(vin, dtype=int)
    for k in reversed(range(bity)):                               # od MSB do LSB
        proba = kod | (1 << k)
        v_dac = ((proba[:, None] >> np.arange(bity)) & 1) @ C / C_suma
        decyzja = vin + offset > v_dac
        kod = np.where(decyzja, proba, kod)
        if sledz:
            print(f"  bit {k}: próba {proba[0]:4d} -> U_DAC = {v_dac[0]:.4f} V, {'zostaje 1' if decyzja[0] else 'zerowany'}")
    return kod

print("przebieg konwersji 10-bitowej dla U_we = 0,6180 V:")
k = sar(np.array([0.618]), 10, sledz=True)
print(f"wynik: kod {k[0]} -> {k[0] / 1024:.4f} V")

for s in (0.0, 0.005, 0.01, 0.02, 0.05):
    e = np.mean([enob(sar(x, 12, s) / 2**12) for _ in range(5)])
    print(f"SAR 12 b, rozrzut kondensatora jednostkowego {100 * s:.1f}%: ENOB {e:.2f} b")
print(f"czas konwersji: {12} cykli porównania + próbkowanie; przy zegarze 20 MHz i 2 cyklach próbkowania"
      f" -> {20e6 / 14 / 1e6:.2f} MS/s")
```

Rozszerzenia: dodaj szum komparatora i zbadaj, które bity są na niego wrażliwe; zaimplementuj wagi nadmiarowe (np. podstawa 1,85) i pokaż, że błędne decyzje w starszych bitach są korygowane w młodszych; dodaj kalibrację wag (pomiar każdego kondensatora młodszymi bitami).

## Zadania

1. Przetwornik SAR 16-bitowy ma pracować z szybkością 1 MS/s; próbkowanie zajmuje 2 takty. Jaki zegar jest potrzebny?
2. Dlaczego dla $U_{we} = 0\text{,}618$ V przetwornik 10-bitowy zwraca kod 632, a nie 633?
3. Macierz 10-bitowa ma kondensator jednostkowy 10 fF. Ile wynosi suma pojemności i szum $kT/C$ w temperaturze 300 K? Porównaj z 1 LSB przy zakresie 1 V.
4. Ile musiałaby wynosić pojemność próbkująca, by szum $kT/C$ był równy szumowi kwantyzacji przetwornika 16-bitowego o zakresie 1 V?
5. Dlaczego przetworniki SAR wypierają inne architektury przy średnich szybkościach i rozdzielczościach?

<details>
<summary>Odpowiedzi</summary>

1. $(16 + 2)\cdot 1\ \text{MHz} = 18$ MHz (plus zapas na czas ustalania C/A i komparatora)
2. $0\text{,}618/0\text{,}000977 = 632\text{,}8$; SAR wyznacza największy kod, którego napięcie nie przekracza wejścia — obcina część ułamkową
3. $1024\cdot 10\ \text{fF} = 10\text{,}24$ pF; $\sqrt{kT/C} = \sqrt{4\text{,}14\cdot 10^{-21}/10\text{,}24\cdot 10^{-12}} \approx 20$ µV — znacznie mniej niż 1 LSB = 977 µV
4. $q = 1/65\,536 = 15\text{,}3$ µV, szum kwantyzacji $q/\sqrt{12} = 4\text{,}4$ µV; $C = kT/(q^2/12) \approx 213$ pF
5. Energia zużywana tylko przy przełączaniu (brak wzmacniaczy operacyjnych o dużym prądzie spoczynkowym), prawie cała logika jest cyfrowa i skaluje się z procesem, a kalibracja cyfrowa usuwa niedopasowanie — najlepsze wskaźniki energii na konwersję
</details>

## Źródła

- [Analog Devices — The Data Conversion Handbook (darmowe rozdziały PDF)](https://www.analog.com/en/resources/technical-books/data-conversion-handbook.html) — rozdz. 3 (przetworniki z sukcesywną aproksymacją)
- [B. Murmann — ADC Performance Survey (GitHub)](https://github.com/bmurmann/ADC-survey) — przewaga energetyczna SAR w danych
- [M03.08 Weryfikacja, układy mieszane i produkcja](../../masters/M03-projektowanie-ukladow-scalonych/08-weryfikacja-mieszane-tapeout.md) — projekt przetwornika SAR w układzie scalonym
- [09.04 ADC, DAC i DMA](../09-mikrokontrolery-embedded/04-adc-dac-dma.md) — przetwornik w mikrokontrolerze
