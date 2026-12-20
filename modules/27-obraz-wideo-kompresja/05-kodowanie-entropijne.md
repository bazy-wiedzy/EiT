# 27.05 — Kodowanie entropijne: Huffman, kodowanie arytmetyczne, serie

## Po co to jest

Po transformacie i kwantyzacji zostają symbole o bardzo nierównych prawdopodobieństwach: mnóstwo zer, trochę małych wartości, rzadko duże. Kodowanie entropijne zamienia je na bity bez żadnej straty, zbliżając się do granicy Shannona ([13.01](../13-telekomunikacja/01-teoria-informacji.md)). Ten etap stosuje się w każdym kodeku obrazu, dźwięku i wideo, w archiwach (ZIP, zstd), w protokołach i w transmisji danych z czujników — i często daje 20–40% dodatkowej oszczędności przy zerowym koszcie jakości.

## Teoria w pigułce

### Entropia i kody prefiksowe

- **Entropia** źródła bez pamięci $H = -\sum p_i\log_2 p_i$ — dolna granica średniej długości kodu (twierdzenie o kodowaniu źródła).
- **Kod prefiksowy** — żadne słowo nie jest początkiem innego, więc strumień dekoduje się jednoznacznie bez separatorów.
- **Kod Huffmana:** łączy rekurencyjnie dwa najmniej prawdopodobne symbole; optymalny wśród kodów przypisujących całkowitą liczbę bitów każdemu symbolowi: $H \leq \bar L < H + 1$.

### Ograniczenie całkowitej liczby bitów

Symbol o $p = 0\text{,}95$ niesie tylko 0,074 bitu, a Huffman musi mu dać co najmniej 1 bit. Rozwiązania:

- **Kodowanie bloków symboli** — Huffman na parach, czwórkach… zbliża się do $H$ kosztem wielkości słownika.
- **Kodowanie arytmetyczne** — cały komunikat jako jeden przedział liczb rzeczywistych zawężany zgodnie z prawdopodobieństwami; ułamkowe bity na symbol. **Kodowanie kontekstowe adaptacyjne** (CABAC w H.264/HEVC) uczy się prawdopodobieństw w locie.
- **ANS** (asymmetric numeral systems) — szybkość Huffmana i skuteczność arytmetycznego; używane w zstd, JPEG XL, kodekach sprzętowych.

### Wykorzystanie zależności

- **Kodowanie serii** (RLE): pary (liczba zer, wartość) — w JPEG po zygzaku.
- **Kodowanie różnicowe** (DPCM): przesyłanie różnicy względem przewidywania (składowe stałe sąsiednich bloków, próbki audio).
- **Słownikowe** (LZ77/LZ78, Deflate): powtórzenia ciągów — dane ogólne, tekst, PNG.

## Przykład rozwiązany

**Skwantowane współczynniki** (rozkład Laplace'a, ok. 71% zer, 10 różnych symboli): entropia 1,283 b/symbol, Huffman 1,483 b/symbol (słowo dla 0: „1”, dla +1: „00”, dla −1: „011”). Z kodowaniem serii zer (pary długość–wartość + Huffman): 1,291 b/współczynnik — praktycznie entropia źródła bez pamięci.

**Źródło binarne** z $p(1) = 0\text{,}05$, entropia 0,288 b/bit:

| Huffman na blokach | b/bit |
|---|---|
| 1 bit | 1,000 |
| 2 bity | 0,574 |
| 4 bity | 0,368 |
| 8 bitów | 0,299 |

Na pojedynczych bitach Huffman nie kompresuje wcale; dopiero bloki 8 bitów (256 słów kodowych) zbliżają się do entropii — kodowanie arytmetyczne osiąga to bez słownika.

## Typowe pułapki

- **Prawdopodobieństwa z innego rodzaju danych** niż kodowane — kod staje się gorszy niż brak kompresji.
- **Huffman dla symboli o bardzo dużym prawdopodobieństwie** bez łączenia w bloki lub kodowania arytmetycznego — strata do 1 bitu na symbol.
- **Brak odporności na błędy** — jeden przekłamany bit w strumieniu kodu zmiennej długości psuje dekodowanie do najbliższego punktu synchronizacji (znaczniki restartu, nagłówki plastrów w wideo).
- **Kompresja danych już skompresowanych lub zaszyfrowanych** — nic nie daje (wysoka entropia).
- **Mylenie entropii zerowego rzędu z prawdziwą** — źródła z pamięcią (tekst, obraz) można skompresować znacznie lepiej, wykorzystując kontekst.

## Ćwiczenie komputerowe

Kod Huffmana dla współczynników, kodowanie bloków bitów i kodowanie serii zer:

```python
import heapq
import itertools
import numpy as np
from collections import Counter

rng = np.random.default_rng(5)

def huffman(czestosci):
    """Zwraca słownik symbol -> słowo kodowe (napis z 0/1)."""
    licz = itertools.count()
    kopiec = [(c, next(licz), {s: ""}) for s, c in czestosci.items()]
    heapq.heapify(kopiec)
    if len(kopiec) == 1:
        return {s: "0" for s in czestosci}
    while len(kopiec) > 1:
        c1, _, k1 = heapq.heappop(kopiec)
        c2, _, k2 = heapq.heappop(kopiec)
        polaczone = {s: "0" + w for s, w in k1.items()} | {s: "1" + w for s, w in k2.items()}
        heapq.heappush(kopiec, (c1 + c2, next(licz), polaczone))
    return kopiec[0][2]

def entropia(czestosci):
    p = np.array(list(czestosci.values()), float); p /= p.sum()
    return -np.sum(p * np.log2(p))

# 1) Skwantowane współczynniki transformaty: rozkład Laplace'a (dużo zer, rzadkie duże wartości)
wsp = np.round(rng.laplace(0, 1.0, 100_000) / 2.5).astype(int)   # ok. 2/3 zer, jak po kwantyzacji DCT
cz = Counter(wsp.tolist())
kod = huffman(cz)
srednia_w = sum(cz[s] * len(kod[s]) for s in cz) / len(wsp)
print(f"współczynniki: {len(cz)} symboli, entropia {entropia(cz):.3f} b/symbol, Huffman {srednia_w:.3f} b/symbol,"
      f" kod dla 0: '{kod[0]}', dla +1: '{kod[1]}', dla -1: '{kod[-1]}'")

# 2) Źródło binarne o dużej nierównowadze (np. mapa „czy blok się zmienił”): p(0) = 0,95
bity = (rng.random(200_000) > 0.95).astype(int)
H = entropia(Counter(bity.tolist()))
for k in (1, 2, 4, 8):
    grupy = [tuple(g) for g in bity[:len(bity) // k * k].reshape(-1, k)]
    cz = Counter(grupy)
    kod = huffman(cz)
    srednia = sum(cz[s] * len(kod[s]) for s in cz) / len(grupy) / k
    print(f"Huffman na blokach {k} bitów: {srednia:.3f} b/bit (entropia {H:.3f} b/bit)")

# 3) Kodowanie długości serii (RLE) zer przed Huffmanem: pary (liczba zer, wartość niezerowa)
pary, zera = [], 0
for v in wsp:
    if v == 0:
        zera += 1
    else:
        pary.append((zera, int(v))); zera = 0
cz = Counter(pary)
kod = huffman(cz)
bity_rle = sum(cz[s] * len(kod[s]) for s in cz)
print(f"RLE + Huffman: {len(pary)} par, {bity_rle / len(wsp):.3f} b/współczynnik (Huffman bez RLE: {srednia_w:.3f})")
```

Rozszerzenia: zaimplementuj dekoder Huffmana i sprawdź bezstratność; zaimplementuj kodowanie arytmetyczne (wersja z liczbami zmiennoprzecinkowymi dla krótkich komunikatów, potem całkowitoliczbowa) i porównaj z Huffmanem na źródle binarnym; zastosuj kodowanie do współczynników z [04](04-transformaty-i-kompresja-obrazu.md).

## Zadania

1. Symbole mają prawdopodobieństwa 0,5; 0,25; 0,125; 0,125. Podaj entropię i kod Huffmana.
2. Dlaczego kod Huffmana nie może zejść poniżej 1 bitu na symbol i jak obejść to ograniczenie?
3. Co oznacza, że kod jest prefiksowy, i dlaczego jest to ważne?
4. Kiedy kodowanie serii (RLE) poprawia kompresję?
5. Gdzie w praktyce stosuje się kodowanie arytmetyczne lub ANS?

<details>
<summary>Odpowiedzi</summary>

1. $H = 0\text{,}5\cdot 1 + 0\text{,}25\cdot 2 + 2\cdot 0\text{,}125\cdot 3 = 1\text{,}75$ b; kod: 0, 10, 110, 111 — średnio dokładnie 1,75 b (prawdopodobieństwa są potęgami ½)
2. Każdy symbol dostaje całkowitą liczbę bitów, co najmniej jeden; obejście: kodowanie bloków symboli, kodowanie arytmetyczne lub ANS (ułamkowe bity na symbol), kodowanie serii
3. Żadne słowo kodowe nie jest początkiem innego — strumień bitów można dekodować jednoznacznie, czytając bit po bicie, bez znaczników granic
4. Gdy w danych występują długie serie tego samego symbolu (zera po kwantyzacji, tło w obrazach binarnych, faksy)
5. CABAC w H.264/HEVC, kodowanie entropijne w AV1, JPEG 2000, JPEG XL i zstd (ANS), kompresory danych ogólnych
</details>

## Źródła

- [D. J. C. MacKay — Information Theory, Inference, and Learning Algorithms (darmowa wersja online)](http://www.inference.phy.cam.ac.uk/mackay/itila/) — część I: kompresja danych, kody symboli, kodowanie arytmetyczne
- [ITU-T T.81 — specyfikacja JPEG (PDF, W3C)](https://www.w3.org/Graphics/JPEG/itu-t81.pdf) — kodowanie Huffmana współczynników DCT
- [13.01 Teoria informacji](../13-telekomunikacja/01-teoria-informacji.md)
