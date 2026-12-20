# 25.03 — Przetworniki równoległe (flash), potokowe i z przeplotem czasowym

## Po co to jest

Oscyloskop cyfrowy, odbiornik radiowy z bezpośrednim próbkowaniem, radar, łącze światłowodowe i stacja bazowa 5G potrzebują przetworników próbkujących z szybkością setek MS/s do dziesiątek GS/s. Osiąga się ją trzema pomysłami: wszystkie porównania naraz (flash), praca „taśmowa” wielu prostych etapów (potokowy) i kilka przetworników pracujących na zmianę (przeplot czasowy). Każdy z nich ma charakterystyczne błędy, które widać w widmie — i sposoby ich korekcji.

## Teoria w pigułce

### Flash

$2^N - 1$ komparatorów porównuje wejście jednocześnie z progami z dzielnika rezystorowego; wynik termometryczny koduje się na binarny. Jeden takt na konwersję — najszybsza architektura (GS/s), ale liczba komparatorów rośnie wykładniczo (8 bitów: 255), a z nią pobór mocy i pojemność wejściowa. Ograniczenia: **offset komparatorów** (porównywany z 1 LSB), błędy „pęcherzykowe” w kodzie termometrycznym, metastabilność. Praktycznie 4–8 bitów, często jako część większych przetworników.

### Przetwornik potokowy

Kaskada etapów; każdy etap: mały przetwornik A/C (1–4 bity), przetwornik C/A, odjęcie i **wzmocnienie reszty** (MDAC — układ z kondensatorami przełączanymi), przekazanie do następnego etapu. Etapy pracują równolegle na kolejnych próbkach — przepustowość jak jednego etapu, opóźnienie (latencja) kilku taktów.

**Nadmiarowość (1,5 bita na etap):** etap ma dwa komparatory na ±¼ zakresu i trzy cyfry (−1, 0, +1). Reszta mieści się w zakresie kolejnego etapu nawet przy offsecie komparatora do ±¼ zakresu, a cyfrowa korekcja (dodawanie z przesunięciem) usuwa błąd. Komparatory mogą być więc proste i nieprecyzyjne — dokładność przenosi się na **wzmocnienie międzyetapowe** (2,000) i dopasowanie kondensatorów, które przy 12 bitach musi być lepsze niż ok. 0,05% (lub kalibrowane cyfrowo).

### Przeplot czasowy (time interleaving)

$M$ przetworników próbkuje na zmianę z przesunięciem fazowym zegara → szybkość $M\cdot f_{s,1}$. Niedopasowanie przesunięcia daje prążki na $kf_s/M$, niedopasowanie wzmocnienia i opóźnienia (skew) — kopie sygnału przy $kf_s/M \pm f_{in}$. Kalibracja (często w tle) jest konieczna; tak powstają przetworniki kilkudziesięciu GS/s w oscyloskopach i transceiverach.

## Przykład rozwiązany

**Flash 6-bitowy** z losowym offsetem komparatorów: ENOB 5,94 (idealny) → 5,81 (0,1 LSB rms) → 5,51 (0,3 LSB) → 5,01 b (0,6 LSB). Offset rzędu połowy LSB odbiera cały bit.

**Przetwornik potokowy 11 etapów + 2-bitowy etap końcowy** (13 bitów):

| Wariant | ENOB |
|---|---|
| etapy 1,5-bitowe, komparatory idealne | 12,94 b |
| etapy 1,5-bitowe, offset komparatorów 0,1 zakresu (losowy) | 12,94 b |
| etapy 1-bitowe (bez nadmiarowości), offset 0,1 zakresu | 5,23 b |
| etapy 1,5-bitowe, wzmocnienie międzyetapowe 2,01 zamiast 2 | 9,10 b |

Nadmiarowość całkowicie usuwa wpływ offsetu komparatorów, którego bez niej przetwornik nie przeżywa. Za to błąd wzmocnienia o 0,5% kosztuje prawie 4 bity — to on jest głównym problemem projektanta MDAC.

## Typowe pułapki

- **Etapy bez nadmiarowości** — offset komparatora wyprowadza resztę poza zakres i powstają duże błędy (brakujące kody).
- **Zignorowanie latencji** przetwornika potokowego w pętli regulacji lub sterowania — opóźnienie kilku taktów zmniejsza zapas fazy ([10.07](../10-automatyka/07-regulacja-cyfrowa.md)).
- **Prążki na $f_s/M$** w przetworniku z przeplotem wzięte za zakłócenie zewnętrzne.
- **Zegar z jitterem** przy szybkich przetwornikach — przy 1 GHz sygnału 100 fs jittera ogranicza SNR do 64 dB ([06](06-uklad-wokol-przetwornika.md)).
- **Wejście sterowane źle dopasowanym wzmacniaczem** — szybkie przetworniki mają wejścia różnicowe z kondensatorem próbkującym, który „kopie” ładunkiem; potrzebny driver i filtr dopasowany do nich.

## Ćwiczenie komputerowe

Flash z offsetem komparatorów oraz przetwornik potokowy z etapami 1,5- i 1-bitowymi, offsetem i błędem wzmocnienia:

```python
import numpy as np

rng = np.random.default_rng(3)
N, M = 8192, 1021
x = 0.95 * np.sin(2 * np.pi * M * np.arange(N) / N)          # wejście w zakresie -1..1

def enob(y):
    Y = np.abs(np.fft.rfft(y - y.mean()))**2
    sinad = 10 * np.log10(Y[M] / (Y.sum() - Y[M]))
    return (sinad - 1.76) / 6.02

# 1) Flash 6-bitowy: 63 komparatory z offsetem
def flash(x, bity, sigma_off):
    progi = (np.arange(1, 2**bity) - 2**(bity - 1)) * (2 / 2**bity) + sigma_off * rng.standard_normal(2**bity - 1)
    return (x[:, None] > progi).sum(1)                   # kod termometryczny -> liczba jedynek
for s in (0.0, 0.1, 0.3, 0.6):
    kod = flash(x, 6, s * 2 / 64)
    print(f"flash 6 b, offset komparatorów {s:.1f} LSB rms: ENOB {enob(kod):.2f} b")

# 2) Przetwornik potokowy z etapami 1,5-bitowymi i z etapami 1-bitowymi
def potokowy(x, etapy, off, gain_err=0.0, nadmiar=True):
    """Każdy etap: komparator(y) -> cyfra d, reszta v' = (2 + błąd) v - d; x = sum d_k / 2^(k+1) + v_K / 2^K."""
    v, wynik = x.copy(), np.zeros_like(x)
    for k in range(etapy):
        if nadmiar:     # etap 1,5-bitowy: progi +-1/4, cyfry -1, 0, +1 (nadmiarowość koryguje offsety)
            d = (v > 0.25 + off * rng.standard_normal()).astype(float) - (v < -0.25 + off * rng.standard_normal())
        else:           # etap 1-bitowy: próg 0, cyfry +-1 (bez nadmiarowości)
            d = np.where(v > off * rng.standard_normal(), 1.0, -1.0)
        wynik += d / 2**(k + 1)
        v = (2 + gain_err) * v - d
    return wynik + np.clip(np.round(v * 2) / 2, -1, 1) / 2**etapy    # ostatni, 2-bitowy przetwornik reszty


for nazwa, kw in (("1,5 b/etap, komparatory idealne", dict(off=0.0)),
                  ("1,5 b/etap, offset komparatorów 0,1 (10% zakresu)", dict(off=0.1)),
                  ("1 b/etap,   offset komparatorów 0,1", dict(off=0.1, nadmiar=False)),
                  ("1,5 b/etap, wzmocnienie międzyetapowe 2,01 zamiast 2", dict(off=0.0, gain_err=0.01))):
    print(f"potokowy 11 etapów ({nazwa:52s}): ENOB {enob(potokowy(x, 11, **kw)):.2f} b")
```

Rozszerzenia: dodaj cyfrową kalibrację wzmocnienia (estymacja rzeczywistego wzmocnienia każdego etapu metodą najmniejszych kwadratów ze znanego sygnału testowego i rekonstrukcja z rzeczywistymi wagami); zasymuluj przeplot dwóch przetworników z niedopasowaniem przesunięcia i opóźnienia zegara i znajdź prążki w widmie.

## Zadania

1. Ile komparatorów ma przetwornik flash 8-bitowy, a ile 10-bitowy? Co z tego wynika?
2. Dlaczego etap 1,5-bitowy toleruje offset komparatora do ±¼ zakresu?
3. Po pierwszym etapie potokowego przetwornika 12-bitowego zostaje 11 bitów do rozróżnienia. Z jaką dokładnością musi być zrealizowane wzmocnienie 2 tego etapu?
4. Przetwornik z przeplotem 4 × 250 MS/s ma niedopasowanie przesunięcia między kanałami. Gdzie w widmie pojawią się prążki?
5. Przetwornik potokowy ma latencję 9 taktów przy 100 MS/s. Jakie opóźnienie wnosi w pętli regulacji?

<details>
<summary>Odpowiedzi</summary>

1. $2^8 - 1 = 255$ i $2^{10} - 1 = 1023$ — pobór mocy, powierzchnia i pojemność wejściowa rosną wykładniczo; dlatego flash stosuje się do ok. 8 bitów
2. Reszta po etapie 1,5-bitowym przy idealnych progach zajmuje tylko połowę zakresu następnego etapu; przesunięcie progu o mniej niż ¼ zakresu zmienia wybraną cyfrę, ale reszta wciąż mieści się w zakresie i cyfrowa korekcja odtwarza poprawny wynik
3. Błąd wzmocnienia daje błąd reszty proporcjonalny do sygnału; musi być mniejszy niż ok. ½ LSB z 11 bitów: $2^{-12} \approx 0\text{,}025\%$ (rząd 0,02–0,05%) — stąd kalibracja cyfrowa w nowoczesnych przetwornikach
4. Na wielokrotnościach $f_s/4 = 250$ MHz: 250 MHz i 500 MHz (dla $f_s = 1$ GS/s, w zakresie do $f_s/2$)
5. $9/100\ \text{MHz} = 90$ ns (plus czas obliczeń); przy pętli o paśmie 1 MHz to ok. 32° fazy przy częstotliwości odcięcia ($360° \cdot 10^6 \cdot 90\cdot 10^{-9}$)
</details>

## Źródła

- [Analog Devices — The Data Conversion Handbook (darmowe rozdziały PDF)](https://www.analog.com/en/resources/technical-books/data-conversion-handbook.html) — rozdz. 3 (architektury przetworników A/C: flash, potokowe, z podziałem zakresu)
- [B. Murmann — ADC Performance Survey (GitHub)](https://github.com/bmurmann/ADC-survey) — porównanie architektur w funkcji szybkości i SINAD
- [M03.03 Podstawowe bloki analogowe](../../masters/M03-projektowanie-ukladow-scalonych/03-bloki-analogowe.md) — komparatory i układy z kondensatorami przełączanymi
