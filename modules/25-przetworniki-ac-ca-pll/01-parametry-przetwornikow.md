# 25.01 — Parametry przetworników: kwantyzacja, SINAD, ENOB, DNL i INL

## Po co to jest

Karta katalogowa przetwornika A/C zawiera kilkanaście parametrów: rozdzielczość, SNR, SINAD, ENOB, SFDR, THD, DNL, INL, błąd przesunięcia i wzmocnienia. Rozdzielczość („16 bitów”) mówi najmniej — przetwornik 16-bitowy może mieć tylko 13 bitów efektywnych, a 24-bitowy przetwornik sigma-delta 20. Kto umie zmierzyć i zinterpretować te parametry, ten dobiera przetwornik do zadania (pomiar precyzyjny, audio, radio, oscyloskop) i wie, który błąd ograniczy cały tor.

## Teoria w pigułce

### Kwantyzacja

Przetwornik $N$-bitowy o zakresie $U_{FS}$ ma krok $q = U_{FS}/2^N$ (1 LSB). Błąd kwantyzacji dla sygnału obejmującego wiele kroków jest w przybliżeniu jednostajny w $\pm q/2$, o wartości skutecznej $q/\sqrt{12}$, rozłożony równomiernie od 0 do $f_s/2$. Dla sinusa w pełnym zakresie:

$$\mathrm{SNR} = 6\text{,}02N + 1\text{,}76\ \text{dB}\quad(\text{w paśmie } 0 \ldots f_s/2).$$

Jeśli interesuje nas tylko pasmo $B < f_s/2$, dochodzi **zysk przetwarzania** $10\log_{10}\dfrac{f_s}{2B}$ — podstawa nadpróbkowania i przetworników sigma-delta ([05](05-przetworniki-sigma-delta.md)).

### Parametry dynamiczne (test sinusem i FFT)

| Parametr | Definicja |
|---|---|
| SNR | Moc sygnału do mocy szumu (bez harmonicznych) |
| THD | Suma mocy harmonicznych do mocy sygnału |
| SINAD (SNDR) | Moc sygnału do mocy szumu **i** zniekształceń |
| ENOB | $(\mathrm{SINAD} - 1\text{,}76)/6\text{,}02$ — liczba bitów idealnego przetwornika o tym samym SINAD |
| SFDR | Sygnał do najsilniejszej składowej niepożądanej (harmonicznej lub prążka) — kluczowy w radiu |

Pomiar: **próbkowanie koherentne** — w oknie $N$ próbek mieści się całkowita liczba $M$ okresów, $M$ i $N$ względnie pierwsze (każdy punkt przebiegu trafia w inną fazę). Wtedy nie trzeba okna i cała moc sygnału leży w jednym prążku FFT.

### Parametry statyczne

- **Błąd przesunięcia i wzmocnienia** — prosta przejściowa przesunięta i pochylona; usuwa się je kalibracją dwupunktową.
- **DNL** (nieliniowość różniczkowa): odchyłka szerokości każdego kodu od 1 LSB. DNL = −1 LSB — **brakujący kod**.
- **INL** (nieliniowość całkowa): odchyłka progów od prostej (najlepszego dopasowania lub łączącej końce) — suma DNL; daje harmoniczne.
- **Monotoniczność** — wyjście rośnie przy rosnącym wejściu (ważne w pętlach regulacji).

**Test histogramowy:** na wejście podaje się sinus (lub piłę) lekko przesterowany i zlicza wystąpienia kodów. Rozkład wartości sinusa jest znany (arcsinus), więc z histogramu odtwarza się położenie wszystkich progów — a z nich DNL i INL.

### Wskaźniki porównawcze

Wskaźnik Waldena $\mathrm{FOM}_W = \dfrac{P}{2^{\mathrm{ENOB}}f_s}$ (J na krok konwersji) i Schreiera $\mathrm{FOM}_S = \mathrm{SINAD} + 10\log_{10}\dfrac{f_s/2}{P}$ pozwalają porównać przetworniki o różnych szybkościach i rozdzielczościach — zbiór danych publikowanych przetworników prowadzi B. Murmann (źródła).

## Przykład rozwiązany

Przetwornik 12-bitowy, sinus prawie w pełnym zakresie, 8192 próbki z 1021 okresami (próbkowanie koherentne):

| Przypadek | SINAD | ENOB | SFDR | THD |
|---|---|---|---|---|
| idealny | 73,9 dB | 11,99 b | 94,2 dB | −106,6 dB |
| szum 0,5 LSB rms | 68,0 dB | 11,00 b | 94,6 dB | −98,8 dB |
| szum 0,5 LSB + nieliniowość (INL ok. 2 LSB) | 64,0 dB | 10,35 b | 66,3 dB | −66,3 dB |

Szum 0,5 LSB rms (porównywalny z szumem kwantyzacji $q/\sqrt{12} = 0\text{,}29$ LSB) kosztuje cały bit. Nieliniowość prawie nie zmienia szumu, ale trzecia harmoniczna obniża SFDR o 28 dB — w zastosowaniach radiowych to ona decyduje.

Test histogramowy 6-bitowego przetwornika z losowymi błędami progów i jednym progiem przesuniętym o 0,6 LSB: odtworzone progi zgadzają się z prawdziwymi z dokładnością 0,04 LSB, max |DNL| = 0,83 LSB (właśnie przy przesuniętym progu), max |INL| = 0,71 LSB.

## Typowe pułapki

- **Utożsamianie rozdzielczości z dokładnością** — 16 bitów rozdzielczości i ENOB 13 to dwie różne rzeczy.
- **Pomiar FFT bez próbkowania koherentnego i bez okna** — przeciek widma przypisany przetwornikowi.
- **SNR z karty katalogowej przy innym poziomie sygnału** (−1 dBFS zamiast pełnego zakresu) lub w innym paśmie — przeliczaj do wspólnych warunków.
- **ENOB mierzony przy jednej częstotliwości** — przy wyższych częstotliwościach wejściowych spada przez jitter i zniekształcenia układu próbkującego ([06](06-uklad-wokol-przetwornika.md)).
- **Generator testowy gorszy od przetwornika** — harmoniczne generatora przypisane przetwornikowi; potrzebny filtr pasmowy na wejściu.

## Ćwiczenie komputerowe

Pomiar SINAD, ENOB, SFDR i THD z FFT oraz test histogramowy DNL/INL:

```python
import numpy as np

# Pomiar dynamiczny przetwornika A/C: SINAD, ENOB, SFDR z FFT (próbkowanie koherentne)
rng = np.random.default_rng(1)
N, M = 8192, 1021                      # liczba próbek i liczba okresów (M nieparzyste, względnie pierwsze z N)
n = np.arange(N)
x = 0.999 * np.sin(2 * np.pi * M * n / N)   # sinus prawie w pełnym zakresie -1..1

def adc(x, bity, inl_lsb=0.0, szum_lsb=0.0):
    q = 2 / 2**bity
    znieksz = x + inl_lsb * q * (1 - 2 * x**2) * x * 4     # nieliniowość statyczna (3. harmoniczna)
    znieksz = znieksz + szum_lsb * q * rng.standard_normal(len(x))
    return np.clip(np.round(znieksz / q), -2**(bity - 1), 2**(bity - 1) - 1) * q

def analiza(y):
    Y = np.abs(np.fft.rfft(y))**2
    Y[0] = 0
    p_sig = Y[M]
    harm = [(k * M) % N for k in range(2, 6)]
    harm = [h if h <= N // 2 else N - h for h in harm]
    p_szum_znieksz = Y.sum() - p_sig
    sinad = 10 * np.log10(p_sig / p_szum_znieksz)
    sfdr = 10 * np.log10(p_sig / np.max(np.delete(Y, M)))
    thd = 10 * np.log10(sum(Y[h] for h in harm) / p_sig)
    return sinad, (sinad - 1.76) / 6.02, sfdr, thd

for opis, y in (("12 bitów, idealny", adc(x, 12)),
                ("12 bitów, szum 0,5 LSB rms", adc(x, 12, szum_lsb=0.5)),
                ("12 bitów, szum 0,5 LSB + INL ok. 2 LSB", adc(x, 12, inl_lsb=0.5, szum_lsb=0.5))):
    sinad, enob, sfdr, thd = analiza(y)
    print(f"{opis:40s}: SINAD {sinad:5.1f} dB, ENOB {enob:5.2f} b, SFDR {sfdr:5.1f} dB, THD {thd:6.1f} dB")
print(f"teoria idealnego 12-bitowego: SNR = 6,02*12 + 1,76 = {6.02 * 12 + 1.76:.1f} dB")

# Statyczny test histogramowy: DNL i INL z rozkładu kodów dla sinusa
bity = 6
q = 2 / 2**bity
progi = (np.arange(1, 2**bity) - 2**(bity - 1)) * q + rng.normal(0, 0.15 * q, 2**bity - 1)  # błędy progów
progi[31] += 0.6 * q                      # jeden wyraźnie przesunięty próg
xs = 1.05 * np.sin(2 * np.pi * rng.random(400_000))          # lekko przesterowany sinus
kody = np.searchsorted(np.sort(progi), xs)
hist = np.bincount(kody, minlength=2**bity)[1:-1].astype(float)   # bez kodów skrajnych
# szerokości kodów z rozkładu arcsinus: odwrócenie dystrybuanty
cum = np.cumsum(np.bincount(kody, minlength=2**bity)) / len(xs)
T = -1.05 * np.cos(np.pi * cum[:-1])      # odtworzone progi
szer = np.diff(T) / q
dnl = szer - 1
inl = np.cumsum(dnl)
print(f"test histogramowy (6 bitów): max|DNL| = {np.max(np.abs(dnl)):.2f} LSB (kod {np.argmax(np.abs(dnl)) + 1}),"
      f" max|INL| = {np.max(np.abs(inl - inl.mean())):.2f} LSB")
print(f"progi odtworzone z histogramu vs prawdziwe: błąd RMS {np.std(T - np.sort(progi)) / q:.3f} LSB")
```

Rozszerzenia: zmierz ENOB przetwornika w swoim mikrokontrolerze (sinus z generatora przez filtr, próbki przez UART, ta sama analiza); porównaj z kartą katalogową; zastąp test histogramowy sinusem testem piłą i porównaj dokładność.

## Zadania

1. Przetwornik ma SINAD 68 dB. Ile wynosi ENOB?
2. Przetwornik 16-bitowy próbkuje z $f_s = 1$ MS/s, a sygnał zajmuje pasmo 10 kHz. Jaki SNR kwantyzacji można uzyskać po filtracji cyfrowej?
3. Ile wynosi 1 LSB przetwornika 12-bitowego o zakresie 0–3,3 V?
4. Co oznacza DNL = −1 LSB dla jednego z kodów?
5. Dlaczego przy próbkowaniu koherentnym liczba okresów $M$ powinna być względnie pierwsza z liczbą próbek $N$?

<details>
<summary>Odpowiedzi</summary>

1. $(68 - 1\text{,}76)/6\text{,}02 = 11\text{,}0$ bitu
2. $98\text{,}1 + 10\log_{10}(500\ \text{kHz}/10\ \text{kHz}) = 98\text{,}1 + 17\text{,}0 = 115\text{,}1$ dB (teoretycznie; w praktyce ograniczy szum analogowy)
3. $3\text{,}3/4096 = 0\text{,}806$ mV
4. Kod ma zerową szerokość — nigdy nie pojawia się na wyjściu (brakujący kod)
5. Wtedy kolejne okresy próbkują przebieg w różnych fazach i błąd kwantyzacji rozkłada się jak szum; przy wspólnym dzielniku te same punkty powtarzają się, a błąd kwantyzacji skupia się w harmonicznych
</details>

## Źródła

- [Analog Devices — The Data Conversion Handbook (W. Kester, darmowe rozdziały PDF)](https://www.analog.com/en/resources/technical-books/data-conversion-handbook.html) — rozdz. 2 (podstawy systemów próbkowanych) i 5 (testowanie przetworników)
- [Analog Devices MT-229 — wyprowadzenie wzoru SNR = 6,02N + 1,76 dB](https://www.analog.com/MT-229)
- [B. Murmann — ADC Performance Survey (GitHub)](https://github.com/bmurmann/ADC-survey) — dane publikowanych przetworników, wskaźniki FOM
- [07.01 Przetwarzanie A/C](../07-cps-dsp/01-przetwarzanie-ac.md)
