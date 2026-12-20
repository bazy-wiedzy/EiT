# M11.02 — Arytmetyka i kwantyzacja

> ścieżka magisterska (II stopień)

## Po co to jest

Sieci neuronowe trenuje się zwykle w liczbach zmiennoprzecinkowych 32- lub 16-bitowych, ale do wnioskowania wystarcza znacznie mniejsza precyzja. Mnożenie 8-bitowe zużywa kilkanaście razy mniej energii i powierzchni niż 32-bitowe zmiennoprzecinkowe, a mniejsze wagi to mniej bajtów do przesłania z pamięci — co przy ograniczeniu pamięcią ([01](01-obciazenia-sieci-i-model-roofline.md)) przekłada się wprost na szybkość. Kwantyzacja jest dziś podstawowym narzędziem każdego akceleratora; ten temat uczy, jak ją robić dobrze i jak ocenić jej koszt w dokładności.

## Teoria w pigułce

### Formaty liczb

| Format | Bity (znak/wykładnik/mantysa) | Zakres i zastosowanie |
|---|---|---|
| FP32 | 1/8/23 | trening, referencja |
| FP16 | 1/5/10 | trening z mieszaną precyzją, wnioskowanie; mały zakres (do 65 504) |
| BF16 | 1/8/7 | zakres FP32 przy 16 bitach — trening |
| FP8 E4M3 / E5M2 | 1/4/3, 1/5/2 | trening i wnioskowanie w nowych GPU; E4M3 do ±448 |
| FP4 / MXFP4, NVFP4 | 1/2/1 + wspólna skala bloku | formaty mikroskalowane: blok 16–32 wartości dzieli wykładnik |
| INT8 / INT4 | całkowite + skala | wnioskowanie; akumulacja w INT32 |

### Kwantyzacja całkowitoliczbowa

- Odwzorowanie afiniczne: $x \approx s\,(q - z)$, gdzie $s$ — skala, $z$ — punkt zerowy (dla wartości symetrycznych wokół zera $z = 0$). $q = \text{clip}(\text{round}(x/s) + z)$.
- **Symetryczna** (wagi): $s = \max\lvert x\rvert/(2^{b-1} - 1)$; **asymetryczna** (aktywacje po ReLU, wartości dodatnie): pełny zakres $0\ldots 2^b - 1$.
- **Ziarnistość skali**: na tensor, **na kanał** (osobna skala dla każdego kanału wyjściowego wag — standard dla splotów), na grupę/blok (np. 64–128 wartości — konieczne przy INT4 w modelach językowych).
- **Błąd kwantyzacji**: równomierny o mocy $s^2/12$; każdy bit dodaje ok. 6 dB SQNR ([25](../../modules/25-przetworniki-ac-ca-pll/)). Wartości odstające rozciągają zakres i zwiększają $s$ dla wszystkich pozostałych — stąd obcinanie (clipping) z kalibracji, skale na kanał, wygładzanie (np. przeniesienie skali z aktywacji na wagi) i obsługa odstających osobno.
- **PTQ** (kwantyzacja po treningu) — kalibracja zakresów na kilkuset przykładach; **QAT** (trening świadomy kwantyzacji) — symulowana kwantyzacja w przejściu w przód i estymator prostego przejścia gradientu; konieczny przy 4 bitach i mniej.
- W sprzęcie: mnożenie INT8×INT8 → akumulacja INT32 → **rekwantyzacja** (mnożenie przez stałą stałoprzecinkową i przesunięcie) do INT8 dla następnej warstwy.

### Energia operacji

Według danych Horowitza (45 nm): dodawanie INT8 0,03 pJ, mnożenie INT8 0,2 pJ, mnożenie FP16 1,1 pJ, mnożenie FP32 3,7 pJ, odczyt 32 bitów z SRAM 8 kB 5 pJ, z DRAM 640 pJ. Odczyt z DRAM kosztuje tysiące razy więcej niż sama operacja — kwantyzacja wag oszczędza energię głównie przez mniejszy ruch danych, nie przez tańsze mnożenie. W nowszych technologiach liczby są mniejsze, ale proporcje podobne.

### Inne techniki zmniejszania kosztu

- **Rzadkość** (sparsity): przycinanie wag; nieustrukturyzowana trudna do wykorzystania w sprzęcie, ustrukturyzowana 2:4 (dwie niezerowe na cztery) obsługiwana w rdzeniach tensorowych.
- **Destylacja wiedzy**, mniejsze architektury, **współdzielenie wag**, kodowanie (np. Huffman) wag w pamięci.

## Przykład rozwiązany

Wagi warstwy 256 × 1024 (kanały o różnym rozrzucie):

| Format | Jedna skala | Skala na kanał |
|---|---|---|
| INT8 | 35,0 dB | 42,0 dB |
| INT6 | 22,7 dB | 29,8 dB |
| INT4 | 10,1 dB | 16,9 dB |

Po dodaniu 20 wartości odstających (12-krotnie większych): INT8 z jedną skalą spada do 28,4 dB, INT4 do 4,5 dB, a skala na kanał prawie nie traci (41,1 dB i 15,9 dB) — odstające psują tylko swój kanał. Format FP8 E4M3 z jedną skalą daje 31,5 dB mimo odstających (zmienny krok kwantyzacji).

Wynik całej warstwy (aktywacje UINT8, wagi INT8 na kanał): SQNR 40,8 dB; z wagami INT4: 16,6 dB — przy 4 bitach potrzebne są skale grupowe lub QAT.

Energia warstwy FC 1024 × 256 z wagami z DRAM: INT8 — obliczenia 78,6 nJ, odczyt wag 41 943,0 nJ (pamięć to 99,8% energii); FP32 — 1205,9 nJ i 167 772,2 nJ (99,3%).

## Typowe pułapki

- **Jedna skala na cały tensor wag** w splotach — kanały o małym rozrzucie tracą większość poziomów kwantyzacji.
- **Kalibracja aktywacji na nietypowych danych** — zbyt wąski zakres obcina, zbyt szeroki marnuje rozdzielczość.
- **Akumulacja w zbyt małej precyzji** — suma tysięcy iloczynów INT8 przepełnia 16 bitów; standardem jest INT32.
- **Pierwsza i ostatnia warstwa w niskiej precyzji** — często najbardziej wrażliwe; zostawia się je w wyższej precyzji.
- **Ocena tylko SQNR** — ostateczną miarą jest dokładność zadania (np. top-1, perplexity) na zbiorze walidacyjnym.

## Ćwiczenie komputerowe

Kwantyzacja wag z jedną skalą i na kanał, wpływ wartości odstających, SQNR wyniku warstwy, emulacja FP8 i energia warstwy z odczytem wag z DRAM:

```python
import numpy as np
rng = np.random.default_rng(2)

def kwant_sym(x, bity, os=None):
    """Symetryczna kwantyzacja całkowitoliczbowa z jedną skalą (os=None) lub skalą na kanał (os=0)."""
    qmax = 2**(bity - 1) - 1
    amax = np.max(np.abs(x)) if os is None else np.max(np.abs(x), axis=1, keepdims=True)
    s = amax/qmax
    return np.clip(np.round(x/s), -qmax, qmax)*s
def sqnr(x, xq):
    return 10*np.log10(np.sum(x**2)/np.sum((x - xq)**2))
# Wagi warstwy: 256 kanałów wyjściowych o różnych rozrzutach + rzadkie wartości odstające
W = rng.normal(0, 1, (256, 1024))*rng.uniform(0.2, 2.0, (256, 1))
W_odst = W.copy(); W_odst[rng.integers(0, 256, 20), rng.integers(0, 1024, 20)] *= 12
for nazwa, w in [("wagi bez wartości odstających", W), ("wagi z 20 wartościami odstającymi", W_odst)]:
    print(nazwa)
    for b in (8, 6, 4):
        print(f"  INT{b}: jedna skala SQNR {sqnr(w, kwant_sym(w, b)):5.1f} dB, skala na kanał {sqnr(w, kwant_sym(w, b, os=0)):5.1f} dB")
# Wpływ na wynik mnożenia macierzy (aktywacje po ReLU, kwantyzacja INT8 asymetryczna 0..255)
X = np.maximum(rng.normal(0, 1, (64, 1024)), 0)
def kwant_asym(x, bity=8):
    s = x.max()/(2**bity - 1)
    return np.round(x/s)*s
Y = X @ W.T
for b in (8, 4):
    Yq = kwant_asym(X) @ kwant_sym(W, b, os=0).T
    print(f"wynik warstwy (aktywacje UINT8, wagi INT{b} na kanał): SQNR {sqnr(Y, Yq):.1f} dB")
# FP8 E4M3 (4 bity wykładnika, 3 bity mantysy) — emulacja przez zaokrąglenie mantysy
def fp8_e4m3(x):
    m, e = np.frexp(x)                                     # x = m·2^e, 0,5 ≤ |m| < 1
    m = np.round(m*16)/16                                  # 1 bit ukryty + 3 bity mantysy
    y = np.ldexp(m, e)
    return np.clip(y, -448, 448)
skala = 448/np.max(np.abs(W_odst))
print(f"FP8 E4M3 (z jedną skalą) dla wag z wartościami odstającymi: SQNR {sqnr(W_odst, fp8_e4m3(W_odst*skala)/skala):.1f} dB")
# Energia operacji (45 nm, Horowitz ISSCC 2014) i koszt warstwy FC 1024×256 z wagami z DRAM
E = {"INT8 dodawanie": 0.03, "INT8 mnożenie": 0.2, "INT32 dodawanie": 0.1, "FP16 mnożenie": 1.1,
     "FP32 mnożenie": 3.7, "FP32 dodawanie": 0.9, "odczyt 32 b SRAM 8 kB": 5.0, "odczyt 32 b DRAM": 640.0}
n_mac = 256*1024
for typ, e_mac, bajty in [("INT8", E["INT8 mnożenie"] + E["INT32 dodawanie"], 1), ("FP32", E["FP32 mnożenie"] + E["FP32 dodawanie"], 4)]:
    E_obl = n_mac*e_mac
    E_dram = n_mac*bajty/4*E["odczyt 32 b DRAM"]
    print(f"{typ}: obliczenia {E_obl/1e3:7.1f} nJ, odczyt wag z DRAM {E_dram/1e3:8.1f} nJ -> pamięć to {E_dram/(E_obl + E_dram)*100:.1f} % energii")
```

Rozszerzenia: dodaj kwantyzację grupową (bloki po 64 wartości) dla INT4 i porównaj; zaimplementuj obcinanie z kalibracji (percentyl 99,9%) dla aktywacji; skwantyzuj małą sieć w PyTorch (`torch.ao.quantization`) i zmierz spadek dokładności na MNIST lub CIFAR-10.

## Zadania

1. Wagi z zakresu ±0,8 kwantyzujemy symetrycznie do INT8. Ile wynosi skala i krok kwantyzacji?
2. O ile decybeli spadnie SQNR przy przejściu z INT8 na INT4 (przy tej samej skali względnej)?
3. Dlaczego aktywacje po ReLU kwantyzuje się asymetrycznie?
4. Po co skala na kanał w splotach?
5. Dlaczego kwantyzacja wag modelu językowego z FP16 do INT4 przyspiesza dekodowanie prawie czterokrotnie, choć mnożenia nadal wykonuje się w FP16?

<details>
<summary>Odpowiedzi</summary>

1. $s = 0\text{,}8/127 \approx 0\text{,}0063$ — to zarazem krok kwantyzacji
2. Ok. 24 dB (6 dB na bit)
3. Są nieujemne — symetryczny zakres marnowałby połowę poziomów na wartości ujemne, które nie występują
4. Kanały wyjściowe mają bardzo różne zakresy wag; wspólna skala dopasowana do największego kanału zostawia kanałom o małych wagach tylko kilka poziomów; osobna skala na kanał kosztuje mało (jedno mnożenie przy rekwantyzacji)
5. Dekodowanie jest ograniczone przepustowością pamięci (czytanie wszystkich wag na każdy token); wagi INT4 to 4 razy mniej bajtów, a ich dekwantyzacja do FP16 odbywa się na układzie, gdzie obliczeń jest pod dostatkiem
</details>

## Źródła

- [A. Gholami i in. — A Survey of Quantization Methods for Efficient Neural Network Inference (arXiv)](https://arxiv.org/abs/2103.13630)
- [V. Sze i in. — Efficient Processing of DNNs (arXiv)](https://arxiv.org/abs/1703.09039) — redukcja precyzji, rzadkość
- [M. Horowitz — Computing's Energy Problem (ISSCC 2014, DOI)](https://doi.org/10.1109/ISSCC.2014.6757323)
- [N. Jouppi i in. — TPU (arXiv)](https://arxiv.org/abs/1704.04760) — INT8 w praktyce
