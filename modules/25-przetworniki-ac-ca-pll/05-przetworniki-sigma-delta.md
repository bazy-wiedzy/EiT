# 25.05 — Przetworniki sigma-delta

## Po co to jest

Przetworniki audio 24-bitowe, wagi tensometryczne, mierniki energii, czujniki biomedyczne i coraz więcej odbiorników radiowych używają modulacji sigma-delta: kwantyzator ma 1 lub kilka bitów, ale dzięki nadpróbkowaniu i **kształtowaniu widma szumu** wynik po filtracji ma 16–24 bity. Ta sama idea pracuje w syntezatorach częstotliwości ([08](08-synteza-czestotliwosci.md)), wzmacniaczach klasy D i przetwornikach C/A audio.

## Teoria w pigułce

### Nadpróbkowanie i kształtowanie szumu

- **Nadpróbkowanie** o współczynnik OSR $= f_s/(2B)$ samo daje $10\log_{10}\mathrm{OSR}$ (0,5 bitu na podwojenie).
- **Modulator** umieszcza kwantyzator w pętli sprzężenia zwrotnego z integratorami: sygnał przechodzi bez zmian ($\mathrm{STF} \approx 1$, z opóźnieniem), a szum kwantyzacji jest filtrowany górnoprzepustowo ($\mathrm{NTF} = (1 - z^{-1})^L$ dla rzędu $L$) — wypychany poza pasmo użyteczne.
- Teoretyczny SQNR (model liniowy, sinus w pełnym zakresie, kwantyzator $N$-bitowy):

$$\mathrm{SQNR} = 6\text{,}02N + 1\text{,}76 + 10\log_{10}\frac{2L + 1}{\pi^{2L}} + (2L + 1)\,10\log_{10}\mathrm{OSR}.$$

Dla $L = 1$: $-5\text{,}17 + 30\log_{10}\mathrm{OSR}$ (9 dB, czyli 1,5 bitu na podwojenie OSR); dla $L = 2$: $-12\text{,}9 + 50\log_{10}\mathrm{OSR}$ (2,5 bitu na podwojenie).

### Filtr decymacyjny

Strumień 1-bitowy z dużą częstotliwością → filtr dolnoprzepustowy usuwający ukształtowany szum (zwykle CIC/sinc$^{L+1}$ + korekcyjny FIR) → decymacja do $2B$. To filtr decymacyjny wyznacza opóźnienie i czas ustalania (ważne przy multipleksowaniu kanałów).

### Praktyka

- **Kwantyzator 1-bitowy** jest liniowy z natury (dwa poziomy zawsze wyznaczają prostą) — stąd świetna liniowość bez dopasowania elementów; wielobitowy wymaga technik dopasowania (DEM) w wewnętrznym przetworniku C/A.
- **Stabilność:** modulatory rzędu ≥ 3 z kwantyzatorem 1-bitowym mogą się destabilizować przy dużych sygnałach — ograniczony zakres wejściowy (np. −2 … −6 dBFS).
- **Tony jałowe** (idle tones) przy stałym wejściu — prążki w paśmie; rozprasza je dither.
- **Odmiany:** z czasem dyskretnym (kondensatory przełączane) i z czasem ciągłym (wbudowany filtr antyaliasingowy — w odbiornikach radiowych), MASH (kaskada stabilnych modulatorów niskiego rzędu).

## Przykład rozwiązany

Modulator z 1-bitowym kwantyzatorem, sinus −6 dBFS w 1/5 pasma użytecznego, 65 536 próbek:

| Rząd | OSR | SQNR zmierzony | model liniowy |
|---|---|---|---|
| 1 | 32 | 38,1 dB | 41,7 dB |
| 1 | 64 | 46,3 dB | 50,8 dB |
| 1 | 128 | 54,2 dB | 59,8 dB |
| 2 | 32 | 55,1 dB | 64,1 dB |
| 2 | 64 | 70,3 dB | 79,2 dB |
| 2 | 128 | 84,9 dB | 94,2 dB |

Nachylenia zgadzają się z teorią (ok. 8 dB i 15 dB na podwojenie OSR); wartości bezwzględne są niższe o 4–9 dB, bo model liniowy zakłada stałe „wzmocnienie” kwantyzatora 1-bitowego, które w rzeczywistości zależy od sygnału. Po filtrze decymacyjnym (FIR z oknem Kaisera, tłumienie ok. 120 dB) i decymacji 64× z jednobitowego strumienia modulatora 2. rzędu otrzymuje się SNR 74,9 dB — ok. 13,2 bitu efektywnego.

## Typowe pułapki

- **Wejście blisko pełnego zakresu** w modulatorach wysokiego rzędu — niestabilność i nagły skok szumu.
- **Słaby filtr decymacyjny** — ukształtowany szum z wysokich częstotliwości wraca przez aliasing do pasma (szum za filtrem kilkadziesiąt dB większy niż powinien).
- **Multipleksowanie kanałów** bez uwzględnienia czasu ustalania filtru decymacyjnego — pierwsze próbki po przełączeniu są błędne.
- **Porównanie z sygnałem odniesienia bez uwzględnienia opóźnienia modulatora i filtru** — fałszywie duży „błąd”.
- **Oczekiwanie, że 24 bity w karcie to 24 bity efektywne** — szum analogowy i odniesienie ograniczają zwykle do 19–22 bitów.

## Ćwiczenie komputerowe

Modulatory 1. i 2. rzędu, SQNR w funkcji OSR i decymacja strumienia 1-bitowego:

```python
import numpy as np
from scipy import signal

N = 2**16
def modulator(x, rzad):
    """Modulator sigma-delta z 1-bitowym kwantyzatorem (+-1), struktura z integratorami bez opóźnienia (CIFB)."""
    y = np.empty_like(x)
    i1 = i2 = 0.0
    for n, xn in enumerate(x):
        v = i2 if rzad == 2 else i1
        y[n] = 1.0 if v >= 0 else -1.0
        i1 += xn - y[n]
        if rzad == 2:
            i2 += i1 - y[n]
    return y

def sqnr_w_pasmie(y, k_sig, osr):
    w = np.blackman(N)
    Y = np.abs(np.fft.rfft(y * w))**2
    pasmo = N // (2 * osr)
    sig = Y[k_sig - 3:k_sig + 4].sum()
    szum = Y[1:pasmo].sum() - sig
    return 10 * np.log10(sig / szum)

A = 0.5                                                  # -6 dBFS
for rzad in (1, 2):
    for osr in (32, 64, 128):
        k = N // (2 * osr) // 5 | 1                      # ton w 1/5 pasma użytecznego
        x = A * np.sin(2 * np.pi * k * np.arange(N) / N)
        y = modulator(x, rzad)
        teoria = 6.02 + 1.76 - 6.02 + (-5.17 + 30 * np.log10(osr) if rzad == 1 else -12.9 + 50 * np.log10(osr))
        print(f"rząd {rzad}, OSR {osr:3d}: SQNR w paśmie {sqnr_w_pasmie(y, k, osr):5.1f} dB"
              f" (teoria liniowa dla -6 dBFS: {teoria:5.1f} dB)")

# Decymacja: filtr dolnoprzepustowy i co 64-ta próbka -> sygnał wielobitowy
osr = 64
k = N // (2 * osr) // 5 | 1
x = A * np.sin(2 * np.pi * k * np.arange(N) / N)
y = modulator(x, 2)
h = signal.firwin(1501, 0.8 / osr, window=('kaiser', 12))   # tłumienie ok. 120 dB poza pasmem
z = signal.lfilter(h, 1, y)[1501::osr]
# modulator opóźnia sygnał o kilka próbek (funkcja przenoszenia sygnału) — dobieramy opóźnienie odniesienia
blad = min((z - signal.lfilter(h, 1, np.r_[np.zeros(d), x[:N - d]])[1501::osr] for d in range(4)),
           key=lambda e: np.std(e))
print(f"po decymacji 64x: błąd RMS {np.std(blad):.2e} -> SNR {20 * np.log10(A / np.sqrt(2) / np.std(blad)):.1f} dB,"
      f" ok. {(20 * np.log10(A / np.sqrt(2) / np.std(blad)) + 6.02 - 1.76) / 6.02:.1f} bitów efektywnych z 1-bitowego strumienia")
```

Rozszerzenia: wykreśl widmo strumienia 1-bitowego w skali logarytmicznej i zmierz nachylenie szumu (20 i 40 dB/dekadę); zbuduj modulator 3. rzędu i znajdź amplitudę wejścia, przy której traci stabilność; zastąp FIR kaskadą CIC (sinc³) + FIR korekcyjny i porównaj liczbę operacji.

## Zadania

1. Jaki SQNR przewiduje model liniowy dla modulatora 2. rzędu z kwantyzatorem 1-bitowym, OSR = 64 i sinusa w pełnym zakresie?
2. O ile rośnie SQNR przy podwojeniu OSR dla modulatora rzędu $L$?
3. Przetwornik audio ma dawać próbki 48 kS/s przy OSR = 64. Z jaką częstotliwością pracuje modulator?
4. Dlaczego kwantyzator 1-bitowy jest idealnie liniowy?
5. Skąd biorą się tony jałowe i jak się ich pozbyć?

<details>
<summary>Odpowiedzi</summary>

1. $7\text{,}78 - 12\text{,}9 + 50\log_{10}64 \approx 85\text{,}2$ dB
2. O $3(2L + 1)$ dB, czyli $L + 0\text{,}5$ bitu (rząd 1: 9 dB, rząd 2: 15 dB)
3. $48\ \text{kHz}\cdot 64 = 3\text{,}072$ MHz
4. Charakterystyka o dwóch poziomach zawsze leży na prostej — nie ma punktów pośrednich, które mogłyby od niej odbiegać; błąd poziomów daje tylko błąd wzmocnienia i przesunięcia
5. Przy stałym (lub wolnozmiennym) wejściu sekwencja wyjściowa modulatora staje się okresowa i jej składowe mogą leżeć w paśmie; dodanie małego szumu (dither) przed kwantyzatorem burzy okresowość, a modulatory wyższego rzędu są na to mniej podatne
</details>

## Źródła

- [Analog Devices — The Data Conversion Handbook (darmowe rozdziały PDF)](https://www.analog.com/en/resources/technical-books/data-conversion-handbook.html) — rozdz. 3 (przetworniki sigma-delta) i 2 (nadpróbkowanie, zysk przetwarzania)
- [Analog Devices MT-229 — wyprowadzenie SNR = 6,02N + 1,76 dB](https://www.analog.com/MT-229)
- [21.07 Szum w systemach cyfrowych](../21-procesy-losowe-szum/07-szum-w-systemach-cyfrowych.md) — kwantyzacja i dither
- R. Schreier, G. C. Temes — *Understanding Delta-Sigma Data Converters* (płatna)
