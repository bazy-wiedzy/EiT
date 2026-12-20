# M11.03 — Tablice systoliczne

> ścieżka magisterska (II stopień)

## Po co to jest

Mnożenie macierzy to serce sieci neuronowych — sploty, warstwy w pełni połączone i uwaga sprowadzają się do niego. **Tablica systoliczna** to siatka prostych procesorów (PE), przez którą dane „przepływają” rytmicznie jak krew przez serce: każda dana wczytana z pamięci jest używana przez wiele PE po kolei, przekazywana tylko do sąsiada, bez kosztownych globalnych połączeń. Ten pomysł (H. T. Kung, lata 70.) stał się podstawą TPU Google i wielu innych akceleratorów. Ten temat pokazuje, jak tablica działa takt po takcie i od czego zależy jej wykorzystanie.

## Teoria w pigułce

### Zasada

- Tablica $R\times C$ PE; każdy PE ma mnożarkę, sumator i kilka rejestrów, a łączy się tylko z sąsiadami.
- Dane wchodzą od krawędzi z **przesunięciem w czasie** (skos, *skew*), tak by właściwe pary operandów spotkały się w odpowiednim PE w odpowiednim takcie.
- Ponowne użycie: element macierzy wczytany na krawędzi jest użyty przez $R$ lub $C$ PE — przepustowość pamięci rośnie liniowo z bokiem tablicy, a liczba operacji z jej powierzchnią.

### Warianty przepływu

- **Wyniki stacjonarne** (*output stationary*): każdy PE akumuluje jeden element wyniku $C_{ij}$; wiersze $A$ płyną w prawo, kolumny $B$ w dół. Po $K + R + C - 2$ taktach wynik jest gotowy i trzeba go wyprowadzić.
- **Wagi stacjonarne** (*weight stationary*, TPU v1): każdy PE trzyma jedną wagę; aktywacje płyną w poprzek, sumy częściowe w dół. Wagi ładuje się raz na wiele wektorów wejściowych — opłacalne przy dużym wsadzie.
- **Wejścia stacjonarne** i warianty mieszane (np. *row stationary* w Eyeriss, [04](04-przeplyw-danych-i-hierarchia-pamieci.md)).

### Wykorzystanie i opóźnienie

- Opóźnienie jednego kafelka: $K + R + C - 2$ taktów (napełnienie i opróżnienie potoku); wykorzystanie bez nakładania kafelków $K/(K + R + C - 2)$.
- **Kafelkowanie**: macierz $M\times N$ wyników dzieli się na kafelki $R\times C$; niepełne kafelki na brzegach marnują PE. Przy $M$ = 1 (wsad 1, dekodowanie modelu językowego) tablica 128×128 wykorzystuje jeden wiersz z 128 — poniżej 1%.
- **Nakładanie kafelków** (podwójne buforowanie, wstępne ładowanie kolejnych wag w tle) ukrywa napełnianie potoku.
- Szczytowa wydajność: $2\cdot R\cdot C\cdot f$ operacji na sekundę (np. 256 × 256 przy 700 MHz to ok. 92 TOPS — TPU v1).

### Projekt PE

Mnożarka INT8 (lub FP16/BF16/FP8), akumulator INT32/FP32, rejestry potokowe, sterowanie. Krytyczne są: ścieżka sumatora (potokowanie akumulacji), rozprowadzenie zegara i rezetu w dużej tablicy, wyprowadzanie wyników (dodatkowe ścieżki lub przesuwanie przez tablicę), zasilanie (tysiące mnożarek przełączających naraz — prąd szczytowy i spadki napięcia, [M03](../M03-projektowanie-ukladow-scalonych/)).

## Przykład rozwiązany

Symulacja takt po takcie tablicy 8×8 ze stacjonarnymi wynikami dla $A$ (8×16) i $B$ (16×8): wynik zgodny z numpy po 30 taktach ($K + 2(N - 1)$ = 16 + 14); wykorzystanie PE w tym pojedynczym zadaniu — 53%.

Wykorzystanie tablicy 128×128 przy kafelkowaniu:

| GEMM $M\times K\times N$ | Bez nakładania | Z nakładaniem |
|---|---|---|
| 128 × 128 × 128 | 33,5% | 100,0% |
| 256 × 1024 × 256 | 80,1% | 100,0% |
| 1 × 4096 × 4096 | 0,7% | 0,8% |
| 64 × 4096 × 4096 | 47,1% | 50,0% |
| 100 × 300 × 70 | 23,1% | 42,7% |

Krótkie $K$ i niepełne kafelki obniżają wykorzystanie; wsad 1 praktycznie wyłącza tablicę. Tablica 256 × 256 przy 700 MHz daje 91,8 TOPS szczytowo (8 bitów).

## Typowe pułapki

- **Tablica dopasowana do szczytowych TOPS, nie do kształtów warstw** — duża tablica na małe warstwy lub wsad 1 to głównie bezczynne PE.
- **Ignorowanie napełniania i opróżniania potoku** — przy krótkim $K$ dominuje.
- **Brak przepustowości na krawędziach** — tablica 256 × 256 wymaga dostarczenia 256 wartości na takt z każdej strony; bez odpowiednich buforów stoi.
- **Akumulatory za wąskie** — przepełnienie przy długich sumach.
- **Rozwiązanie „jedna tablica do wszystkiego”** — splot głębokościowy, normalizacje i funkcje nieliniowe potrzebują osobnych jednostek wektorowych.

## Ćwiczenie komputerowe

Symulacja takt po takcie tablicy systolicznej ze stacjonarnymi wynikami, weryfikacja z numpy i wykorzystanie tablicy przy kafelkowaniu różnych mnożeń macierzy:

```python
import numpy as np
rng = np.random.default_rng(3)

def systoliczna_os(A, B):
    """Tablica systoliczna N×N ze stacjonarnymi wynikami (output stationary), symulacja takt po takcie.
    Wiersze A wchodzą od lewej z opóźnieniem i (skos), kolumny B od góry z opóźnieniem j."""
    M, K = A.shape
    _, N = B.shape
    a_reg = np.zeros((M, N)); b_reg = np.zeros((M, N)); acc = np.zeros((M, N))
    takty = 0
    for t in range(K + M + N - 2):
        # przesunięcie rejestrów: a w prawo, b w dół
        a_reg[:, 1:] = a_reg[:, :-1].copy()
        b_reg[1:, :] = b_reg[:-1, :].copy()
        for i in range(M):
            k = t - i
            a_reg[i, 0] = A[i, k] if 0 <= k < K else 0.0
        for j in range(N):
            k = t - j
            b_reg[0, j] = B[k, j] if 0 <= k < K else 0.0
        acc += a_reg*b_reg                                  # każdy PE: jedno MAC na takt
        takty += 1
    return acc, takty
A = rng.integers(-8, 8, (8, 16)).astype(float)
B = rng.integers(-8, 8, (16, 8)).astype(float)
C, takty = systoliczna_os(A, B)
print(f"tablica 8×8, K = 16: wynik zgodny z numpy: {np.allclose(C, A @ B)}, takty {takty} "
      f"(= K + 2(N−1)), wykorzystanie {8*8*16/(8*8*takty)*100:.0f} %")
# Wykorzystanie przy kafelkowaniu dużego mnożenia na tablicę R×C (bez nakładania kafelków w czasie)
def wykorzystanie(M, K, N, R, C, nakladanie=False):
    kafle = int(np.ceil(M/R)*np.ceil(N/C))
    t_kafla = K + (0 if nakladanie else R + C - 2)
    return M*N*K/(R*C*kafle*t_kafla)
for (M, K, N) in [(128, 128, 128), (256, 1024, 256), (1, 4096, 4096), (64, 4096, 4096), (100, 300, 70)]:
    u1 = wykorzystanie(M, K, N, 128, 128)
    u2 = wykorzystanie(M, K, N, 128, 128, nakladanie=True)
    print(f"GEMM {M}×{K}×{N} na tablicy 128×128: wykorzystanie {u1*100:5.1f} % (z nakładaniem kafelków {u2*100:5.1f} %)")
# TPU v1: 256×256 MAC, 700 MHz -> szczyt
print(f"tablica 256×256 przy 700 MHz: {256*256*2*700e6/1e12:.1f} TOPS szczytowo (8-bit)")
```

Rozszerzenia: zaimplementuj wariant ze stacjonarnymi wagami i porównaj liczbę taktów dla wsadu 1, 16 i 256; napisz moduł PE w Verilog/VHDL i zweryfikuj tablicę 4×4 w symulatorze (Icarus, GHDL, Verilator) względem tego modelu ([17](../../modules/17-fpga-hdl/)); policz, ile bajtów na takt musi dostarczyć pamięć do tablicy 128×128 przy wagach stacjonarnych.

## Zadania

1. Ile taktów potrzebuje tablica 16×16 ze stacjonarnymi wynikami na pomnożenie $A$ (16×64) przez $B$ (64×16)?
2. Jaka jest szczytowa wydajność tablicy 128×128 przy 1 GHz?
3. Dlaczego wsad 1 źle wykorzystuje tablicę z wagami stacjonarnymi?
4. Co daje nakładanie kafelków (podwójne buforowanie)?
5. Dlaczego tablica systoliczna potrzebuje mniejszej przepustowości pamięci na operację niż zestaw niezależnych jednostek MAC?

<details>
<summary>Odpowiedzi</summary>

1. $K + 2(N - 1) = 64 + 30 = 94$ takty
2. $2\cdot 128\cdot 128\cdot 10^9 \approx 32\text{,}8$ TOPS
3. Wagi ładuje się do tablicy, a potem przepuszcza przez nią wektory wejściowe; przy jednym wektorze każda wczytana waga jest użyta raz, a czas ładowania wag dominuje — tablica głównie czeka
4. Ładowanie danych następnego kafelka (i wyprowadzanie wyników poprzedniego) odbywa się w czasie obliczeń bieżącego, więc napełnianie i opróżnianie potoku nie przerywa pracy PE
5. Dane wchodzą tylko na krawędziach i są przekazywane między sąsiadami — każda wczytana wartość jest użyta przez cały wiersz lub kolumnę PE; ruch z pamięci rośnie z obwodem tablicy, a obliczenia z jej powierzchnią
</details>

## Źródła

- [N. Jouppi i in. — In-Datacenter Performance Analysis of a TPU (arXiv)](https://arxiv.org/abs/1704.04760)
- [V. Sze i in. — Efficient Processing of DNNs (arXiv)](https://arxiv.org/abs/1703.09039) — architektury przestrzenne
- [MIT 6.5930/1 Hardware Architecture for Deep Learning](https://csg.csail.mit.edu/6.5930/index.html)
- [17 FPGA i HDL](../../modules/17-fpga-hdl/)
