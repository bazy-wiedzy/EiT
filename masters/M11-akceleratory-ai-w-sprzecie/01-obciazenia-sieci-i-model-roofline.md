# M11.01 — Obciążenia sieci neuronowych i model roofline

> ścieżka magisterska (II stopień)

## Po co to jest

Projekt akceleratora zaczyna się od zrozumienia, co ma liczyć: ile operacji wykonuje sieć, ile danych musi przy tym przesłać i w jakich proporcjach. Okazuje się, że o wydajności częściej decyduje przepustowość pamięci niż liczba jednostek mnożących — i że ta sama warstwa może być na jednym układzie ograniczona obliczeniami, a na innym pamięcią. **Model roofline** pozwala to zobaczyć na jednym wykresie i jest punktem wyjścia do wszystkich dalszych decyzji w module.

## Teoria w pigułce

### Podstawowe warstwy i ich koszt

- **W pełni połączona** (FC, macierz $N_{wy}\times N_{we}$, wsad $B$): $B\cdot N_{we}\cdot N_{wy}$ MAC, wagi $N_{we}N_{wy}$ — każda waga użyta tylko $B$ razy.
- **Splot** 2D ($H_o\times W_o$ wyjść, $C_{we}$ kanałów wejściowych, $C_{wy}$ wyjściowych, jądro $K\times K$): $H_oW_oC_{wy}C_{we}K^2$ MAC; wagi $C_{wy}C_{we}K^2$ — każda użyta $H_oW_o$ razy (duże ponowne użycie). Splot **głębokościowy** (depthwise) ma $C_{we}$ razy mniej operacji, ale mało ponownego użycia — słabo wykorzystuje akceleratory.
- **Uwaga** (transformer, sekwencja $L$, wymiar $d$): projekcje $Q,K,V,O$ to mnożenia macierzy ($\approx 4Ld^2$ MAC na warstwę), a $QK^T$ i mnożenie przez $V$ — $2L^2d$ MAC; koszt kwadratowy w $L$. Warstwy MLP transformera ($\approx 8Ld^2$ MAC) zwykle dominują.
- **1 MAC = 2 operacje** (mnożenie i dodawanie) — producenci podają TOPS lub TFLOPS w operacjach.

### Intensywność arytmetyczna i roofline

- **Intensywność arytmetyczna** $I$ = operacje / bajty przesłane z pamięci zewnętrznej [op/B].
- **Model roofline**: osiągalna wydajność $P = \min(P_{szczyt},\ I\cdot BW)$. Wykres w skali log–log: ukośna „ściana” pamięci i płaski „dach” obliczeń; punkt załamania $I^* = P_{szczyt}/BW$.
- Warstwa o $I < I^*$ jest **ograniczona pamięcią** — dodawanie jednostek MAC nic nie da, pomaga większy wsad (większe ponowne użycie wag), fuzja warstw, kompresja i kwantyzacja wag, większe bufory na układzie.
- Warstwa o $I > I^*$ jest **ograniczona obliczeniami** — liczy się liczba i wykorzystanie jednostek MAC.
- „Dachy” pośrednie: przepustowość pamięci na układzie, ograniczenia wektoryzacji, obciążenie instrukcjami. Model jest górnym ograniczeniem — rzeczywiste wykorzystanie jest niższe (kwantyzacja kafelków, synchronizacja, [05](05-gpu-i-rdzenie-tensorowe.md)).

### Wnioski praktyczne

- Akceleratory z ogromną mocą obliczeniową (setki–tysiące TOPS) mają wysoki punkt załamania (setki op/B) — wiele warstw sieci, a zwłaszcza dekodowanie modeli językowych przy małym wsadzie (intensywność ok. 1–2 op/B), jest na nich ograniczonych pamięcią ([08](08-projekt-i-ocena-akceleratora.md)).
- Liczba parametrów i liczba operacji to różne miary — sieć mała pod względem MAC może mieć dużo wag (FC) i odwrotnie (sploty).
- Latencja (pojedyncze zapytanie) i przepustowość (zapytań na sekundę) wymagają różnych kompromisów — wsad poprawia przepustowość kosztem opóźnienia.

## Przykład rozwiązany

Wybrane warstwy (INT8, uwaga w FP16):

| Warstwa | MAC | Bajty | Intensywność |
|---|---|---|---|
| splot 3×3, 56×56×64 → 64 | 115,6 M | 0,44 MB | 527,6 op/B |
| splot 1×1, 56×56×256 → 64 | 51,4 M | 1,02 MB | 100,8 op/B |
| splot głębokościowy 3×3, 112×112×32 | 3,6 M | 0,80 MB | 9,0 op/B |
| FC 4096 → 4096, wsad 1 | 16,8 M | 16,79 MB | 2,0 op/B |
| FC 4096 → 4096, wsad 64 | 1073,7 M | 17,30 MB | 124,1 op/B |
| uwaga $L$ = 2048, $d$ = 128 | 1073,7 M | 10,49 MB | 204,8 op/B |

Trzy platformy: mikrokontroler z NPU (0,5 TOPS, 4 GB/s, punkt załamania 125 op/B), układ brzegowy (26 TOPS, 60 GB/s, 433 op/B), akcelerator z HBM (2000 TOPS, 8 TB/s, 250 op/B). Splot 3×3 osiąga 100% szczytu wszędzie; FC z wsadem 1 tylko 1,6%, 0,5% i 0,8% szczytu; splot głębokościowy 7,2%, 2,1% i 3,6%. Wsad 64 podnosi FC na akceleratorze z HBM z 0,8% do 49,6% szczytu. Ten sam splot 1×1 jest na mikrokontrolerze prawie ograniczony obliczeniami (80,6%), a na układzie brzegowym wyraźnie pamięcią (23,3%).

## Typowe pułapki

- **Porównywanie układów po szczytowych TOPS** — bez przepustowości pamięci i wykorzystania liczba nic nie mówi o wydajności na konkretnej sieci.
- **Liczenie tylko MAC** — warstwy głębokościowe, normalizacje, aktywacje i przekształcenia danych mają mało operacji, ale potrafią zajmować dużą część czasu.
- **Pomijanie wsadu** w ocenie intensywności warstw FC i transformerów — wsad 1 i wsad 64 to zupełnie inne obciążenia.
- **Mieszanie op i MAC, TOPS i TFLOPS** oraz formatów danych w zestawieniach.

## Ćwiczenie komputerowe

Liczba MAC, ruch danych i intensywność arytmetyczna typowych warstw oraz ich położenie na modelu roofline trzech platform:

```python
import numpy as np

def conv(H, W, Cin, Cout, K, stride=1, bajt=1):
    Ho, Wo = H//stride, W//stride
    mac = Ho*Wo*Cout*Cin*K*K
    wagi = Cout*Cin*K*K
    we, wy = H*W*Cin, Ho*Wo*Cout
    return mac, (wagi + we + wy)*bajt
def fc(Nin, Nout, batch=1, bajt=1):
    return batch*Nin*Nout, (Nin*Nout + batch*(Nin + Nout))*bajt
def attn(L, d, bajt=2):
    """QK^T i AV dla jednej głowy, długość sekwencji L, wymiar d."""
    mac = 2*L*L*d
    return mac, (3*L*d + L*L + L*d)*bajt
warstwy = {
    "conv 3×3, 56×56×64→64":        conv(56, 56, 64, 64, 3),
    "conv 1×1, 56×56×256→64":       conv(56, 56, 256, 64, 1),
    "conv 3×3 depthwise 112×112×32": (112*112*32*9, (32*9 + 2*112*112*32)),
    "FC 4096→4096, batch 1":        fc(4096, 4096, 1),
    "FC 4096→4096, batch 64":       fc(4096, 4096, 64),
    "uwaga L=2048, d=128 (FP16)":   attn(2048, 128),
}
platformy = {"MCU z NPU (0,5 TOPS, 4 GB/s)": (0.5e12, 4e9),
             "układ brzegowy (26 TOPS, 60 GB/s)": (26e12, 60e9),
             "akcelerator z HBM (2000 TOPS, 8 TB/s)": (2000e12, 8e12)}
print("warstwa                              MAC [M]   bajty [MB]  intensywność [op/B]")
for n, (mac, b) in warstwy.items():
    print(f"{n:36s} {mac/1e6:9.1f} {b/1e6:11.2f} {2*mac/b:12.1f}")
for pn, (P, BW) in platformy.items():
    I_kol = P/BW
    print(f"\n{pn}: punkt załamania (ridge) {I_kol:.0f} op/B")
    for n, (mac, b) in warstwy.items():
        I = 2*mac/b
        osiag = min(P, I*BW)
        print(f"  {n:36s} {osiag/1e12:8.2f} TOPS ({osiag/P*100:5.1f} % szczytu) -> "
              f"{'ograniczenie pamięcią' if I < I_kol else 'ograniczenie obliczeniami'}")
```

Rozszerzenia: policz całą sieć ResNet-50 lub MobileNetV2 (lista warstw z publikacji) i narysuj punkty na wykresie roofline (matplotlib, skala log–log); dodaj dach pamięci na układzie (np. 50 TB/s) i sprawdź, które warstwy zyskują na buforowaniu; zbadaj wpływ fuzji splotu z aktywacją (aktywacje nie wracają do DRAM).

## Zadania

1. Ile MAC wykonuje splot 3×3 o wymiarach wyjścia 28×28, z 128 kanałami wejściowymi i 128 wyjściowymi?
2. Układ ma 100 TOPS i 200 GB/s. Gdzie leży punkt załamania i jaką wydajność osiągnie warstwa o intensywności 50 op/B?
3. Dlaczego warstwa FC przy wsadzie 1 ma intensywność ok. 2 op/B (INT8)?
4. Jak zwiększenie wsadu zmienia intensywność arytmetyczną warstwy FC?
5. Dlaczego splot głębokościowy słabo wykorzystuje akceleratory macierzowe?

<details>
<summary>Odpowiedzi</summary>

1. $28\cdot 28\cdot 128\cdot 128\cdot 9 \approx 115\text{,}6$ mln MAC
2. $I^* = 100\cdot 10^{12}/200\cdot 10^9 = 500$ op/B; $50\cdot 200$ GB/s = 10 TOPS (10% szczytu)
3. Każda waga (1 bajt) jest użyta raz w jednym MAC (2 operacje), a wag jest znacznie więcej niż aktywacji — stąd ok. 2 operacje na bajt
4. Wagi są czytane raz na cały wsad, a operacji jest $B$ razy więcej — intensywność rośnie prawie proporcjonalnie do $B$, dopóki dominuje ruch wag
5. Każdy kanał ma własne małe jądro i nie ma sumowania po kanałach — mało operacji na każdą wczytaną daną (niskie ponowne użycie), a wymiar sumowania (9) jest za mały dla dużej tablicy MAC
</details>

## Źródła

- [S. Williams, A. Waterman, D. Patterson — Roofline (UCB, PDF)](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2008/EECS-2008-134.pdf)
- [V. Sze i in. — Efficient Processing of DNNs (arXiv)](https://arxiv.org/abs/1703.09039) — rozdziały o warstwach i metrykach
- [MIT 6.5930/1 — wykład wstępny (PDF)](https://csg.csail.mit.edu/6.5930/lectures/L01-Intro_and_Applications.pdf)
- [M06 Sterowanie zaawansowane i uczenie maszynowe](../M06-sterowanie-zaawansowane-i-uczenie-maszynowe/)
