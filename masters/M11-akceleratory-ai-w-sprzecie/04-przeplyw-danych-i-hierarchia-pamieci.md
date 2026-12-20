# M11.04 — Przepływ danych i hierarchia pamięci

> ścieżka magisterska (II stopień)

## Po co to jest

W akceleratorze AI więcej energii zużywa przesyłanie danych niż ich mnożenie. Odczyt bajtu z zewnętrznej pamięci DRAM kosztuje setki razy więcej niż z małej pamięci SRAM na układzie i tysiące razy więcej niż operacja MAC. Dlatego najważniejszą decyzją projektową jest **przepływ danych** (*dataflow*): które dane trzyma się blisko jednostek obliczeniowych, jak dzieli się obliczenia na kafelki i w jakiej kolejności wykonuje pętle. Ten temat uczy liczyć ruch danych i energię dla różnych wielkości buforów i kafelków.

## Teoria w pigułce

### Hierarchia pamięci

| Poziom | Pojemność | Energia dostępu (rząd wielkości) |
|---|---|---|
| rejestry PE (RF) | bajty–setki bajtów | ≈ MAC |
| sieć między PE | — | kilka × MAC |
| bufor globalny (SRAM) | kilkaset kB – kilkadziesiąt MB | kilka–kilkanaście × MAC |
| DRAM / HBM | GB | setki–tysiące × MAC |

### Ponowne użycie danych

- **Wag** (splot: ta sama waga dla wszystkich pozycji wyjścia; FC: dla wszystkich elementów wsadu),
- **aktywacji** (ta sama wartość wejściowa dla wielu filtrów i pozycji jądra),
- **sum częściowych** (akumulacja w miejscu zamiast zapisu i odczytu).

Celem jest, by każda dana była czytana z drogiego poziomu jak najrzadziej, a wielokrotnie używana z taniego.

### Gniazdo pętli i kafelkowanie

Splot to 7 zagnieżdżonych pętli (wsad, kanały wyjściowe, kanały wejściowe, wysokość, szerokość wyjścia, dwa wymiary jądra). **Przepływ danych** to wybór, które pętle są rozwinięte przestrzennie (równolegle w PE), które czasowo i w jakiej kolejności, oraz rozmiary kafelków na każdym poziomie pamięci. Dla mnożenia macierzy $M\times K\times N$ z kafelkiem wyników $T_m\times T_n$ trzymanym na układzie ruch DRAM wynosi w przybliżeniu

$$D \approx MK\left\lceil \frac{N}{T_n}\right\rceil + KN\left\lceil\frac{M}{T_m}\right\rceil + MN$$

— większy kafelek (większy bufor) to mniej powtórnych odczytów. Dolna granica to każda dana raz: $MK + KN + MN$.

### Taksonomia przepływów

- **Wagi stacjonarne** (TPU, NVDLA) — minimalizuje odczyty wag.
- **Wyniki stacjonarne** (ShiDianNao) — minimalizuje ruch sum częściowych.
- **Brak lokalnego ponownego użycia** — wszystko z bufora globalnego.
- **Wiersze stacjonarne** (Eyeriss) — wiersz jądra i wiersz wejścia w PE, równoważy ponowne użycie wszystkich typów danych; najlepsza energia dla splotów w porównaniach autorów.
- Narzędzia do eksploracji przestrzeni odwzorowań (np. Timeloop/Accelergy) szacują energię i czas dla zadanej architektury i odwzorowania.

### Inne techniki

Kompresja aktywacji (zera po ReLU — kodowanie długości serii), pomijanie obliczeń dla zer (rzadkość), fuzja warstw (wynik jednej warstwy zużywany na układzie przez następną), pamięć 3D (HBM), chiplety, przetwarzanie blisko pamięci.

## Przykład rozwiązany

Mnożenie 1024 × 1024 × 1024 (1,07 mld MAC, INT8; dolna granica ruchu 3,1 MB). Model energii: DRAM 160 pJ/B, SRAM 1,25 pJ/B (operandy rozgłaszane do 16 PE), rejestry 0,1 pJ na dostęp, MAC 0,3 pJ:

| Bufor | Najlepszy kafel | Ruch DRAM | Energia | DRAM / SRAM / RF / MAC | TOPS/W |
|---|---|---|---|---|---|
| 8 kB | 16 × 32 | 101,7 MB | 17 085,9 µJ | 95,2 / 1,0 / 1,9 / 1,9% | 0,13 |
| 32 kB | 64 × 64 | 34,6 MB | 6348,5 µJ | 87,2 / 2,6 / 5,1 / 5,1% | 0,34 |
| 256 kB | 128 × 256 | 13,6 MB | 2993,1 µJ | 72,9 / 5,6 / 10,8 / 10,8% | 0,72 |
| 2 MB | 512 × 512 | 5,2 MB | 1650,9 µJ | 50,8 / 10,2 / 19,5 / 19,5% | 1,30 |

Ten sam układ MAC zużywa 10 razy mniej energii na zadanie tylko dzięki większemu buforowi i lepszemu kafelkowaniu; nawet przy 2 MB DRAM to połowa energii.

## Typowe pułapki

- **Optymalizacja liczby MAC zamiast ruchu danych** — sieć o mniejszej liczbie operacji może zużywać więcej energii, jeśli ma mało ponownego użycia.
- **Bufor za mały na kafelek warstwy** — każdy dodatkowy przebieg po danych to kolejne odczyty z DRAM.
- **Kolejność pętli dobrana „na oko”** — różnice energii między odwzorowaniami tej samej warstwy sięgają rzędu wielkości.
- **Pomijanie energii sieci między PE i bufora** — przy dużym buforze SRAM też jest kosztowny (energia rośnie z pojemnością).

## Ćwiczenie komputerowe

Ruch DRAM i rozkład energii mnożenia macierzy dla różnych wielkości bufora na układzie i optymalnie dobranych kafelków:

```python
import numpy as np

# Energia (45 nm, Horowitz 2014): DRAM 640 pJ / 32 b, SRAM 8 kB 5 pJ / 32 b, MAC INT8 ≈ 0,2 + 0,1 pJ
E_DRAM, E_SRAM, E_RF, E_MAC = 640/4, 5/4, 0.1, 0.3       # pJ na bajt (pamięci) i na MAC
M, K, N = 1024, 1024, 1024                                 # GEMM (np. warstwa FC z batch 1024 lub conv po im2col)
macs = M*K*N
def ruch_dram(Tm, Tn):
    """Kafelki wyjścia Tm×Tn trzymane na układzie; A i B wczytywane strumieniowo po K (INT8, wynik INT8)."""
    A = M*K*np.ceil(N/Tn)                                   # A czytane raz na każdą kolumnę kafelków
    B = K*N*np.ceil(M/Tm)
    C = M*N
    return A + B + C
def najlepszy_kafel(bufor):
    best = None
    for Tm in (8, 16, 32, 64, 128, 256, 512, 1024):
        for Tn in (8, 16, 32, 64, 128, 256, 512, 1024):
            Tk = 64
            zajete = Tm*Tn*4 + (Tm + Tn)*Tk*2               # akumulatory 32-bit + podwójne bufory wejść
            if zajete <= bufor:
                d = ruch_dram(Tm, Tn)
                if best is None or d < best[0]:
                    best = (d, Tm, Tn)
    return best
print(f"GEMM {M}×{K}×{N}: {macs/1e9:.2f} G MAC, minimalny ruch (każda dana raz): {(M*K + K*N + M*N)/1e6:.1f} MB")
for bufor in (8*1024, 32*1024, 256*1024, 2*1024*1024):
    d, Tm, Tn = najlepszy_kafel(bufor)
    e_dram = d*E_DRAM; e_sram = macs*2*E_SRAM/16; e_rf = macs*3*E_RF; e_mac = macs*E_MAC
    # SRAM: operandy z bufora dzielone przez 16 PE w rzędzie/kolumnie (rozgłaszanie), RF: odczyt 2 + zapis 1 na MAC
    E = e_dram + e_sram + e_rf + e_mac
    print(f"bufor {bufor/1024:6.0f} kB: kafel {Tm}×{Tn}, ruch DRAM {d/1e6:7.1f} MB, energia {E/1e6:6.1f} µJ "
          f"(DRAM {e_dram/E*100:4.1f} %, SRAM {e_sram/E*100:4.1f} %, RF {e_rf/E*100:4.1f} %, MAC {e_mac/E*100:4.1f} %), "
          f"{2*macs/E:.2f} TOPS/W")
```

Rozszerzenia: dodaj kafelkowanie po $K$ z zapisem sum częściowych do DRAM i porównaj; zamodeluj splot 3×3 (7 pętli) i porównaj przepływy z wagami i wynikami stacjonarnymi; zainstaluj Timeloop/Accelergy (repozytoria na GitHubie) i zamodeluj prostą architekturę.

## Zadania

1. Mnożenie 512 × 512 × 512 INT8: jaka jest dolna granica ruchu DRAM?
2. Dlaczego energia odczytu z SRAM rośnie z jej pojemnością?
3. Na czym polega przepływ z wagami stacjonarnymi i kiedy jest korzystny?
4. Kafel 64 × 64 zamiast 16 × 16 — ile razy (w przybliżeniu) zmniejszy się ruch wejść dla dużej macierzy?
5. Co to jest fuzja warstw i jaki ma wpływ na energię?

<details>
<summary>Odpowiedzi</summary>

1. $3\cdot 512^2 = 786\,432$ B ≈ 0,79 MB
2. Dłuższe linie słów i bitów (większa pojemność) i większy dekoder — więcej ładunku na dostęp; dlatego hierarchia: małe pamięci blisko PE
3. Każdy PE trzyma wagę (lub kilka) przez długi czas, a aktywacje i sumy częściowe przepływają; korzystny, gdy wagi są wielokrotnie używane (duży wsad, sploty z dużym wyjściem) i ich odczyt jest drogi
4. Ok. 4 razy (ruch wejść ∝ $1/T_m + 1/T_n$)
5. Wynik warstwy nie wraca do DRAM, tylko jest od razu zużywany na układzie przez następną warstwę — oszczędza zapis i odczyt aktywacji, czyli często największą część ruchu dla warstw o dużych mapach cech
</details>

## Źródła

- [V. Sze i in. — Efficient Processing of DNNs (arXiv)](https://arxiv.org/abs/1703.09039) — taksonomia przepływów danych, Eyeriss
- [MIT 6.5930/1 Hardware Architecture for Deep Learning](https://csg.csail.mit.edu/6.5930/index.html) — wykłady o przepływach i odwzorowaniach
- [M. Horowitz — Computing's Energy Problem (ISSCC 2014, DOI)](https://doi.org/10.1109/ISSCC.2014.6757323)
- [M03 Projektowanie układów scalonych](../M03-projektowanie-ukladow-scalonych/) — pamięci SRAM
