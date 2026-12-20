# M11 — Akceleratory AI w sprzęcie

> ścieżka magisterska (II stopień)

## Cel modułu

Rozumieć i projektować sprzęt do obliczeń sieci neuronowych: analizować obciążenia (operacje, ruch danych, intensywność arytmetyczna, model roofline), dobierać arytmetykę i kwantyzację (INT8, INT4, FP8, skale na kanał), projektować tablice systoliczne i przepływy danych z hierarchią pamięci minimalizującą energię, rozumieć architekturę GPU z rdzeniami tensorowymi i efekty kwantyzacji kafelków, projektować akceleratory na FPGA i uruchamiać sieci na mikrokontrolerach (TinyML), oceniać obliczenia w pamięci i analogowe oraz porównywać akceleratory metrykami wydajności, energii i powierzchni — także dla wnioskowania dużych modeli językowych.

## Wymagania wstępne

- [05 Technika cyfrowa](../../modules/05-technika-cyfrowa/) i [17 FPGA i HDL](../../modules/17-fpga-hdl/).
- [19 Programowanie](../../modules/19-programowanie/) — Python, numpy.
- [M03 Projektowanie układów scalonych](../M03-projektowanie-ukladow-scalonych/) — energia przełączania, pamięci, PPA.
- [M06 Sterowanie zaawansowane i uczenie maszynowe](../M06-sterowanie-zaawansowane-i-uczenie-maszynowe/) — sieci neuronowe od strony algorytmów.
- Pomocniczo: [25 Przetworniki A/C i C/A](../../modules/25-przetworniki-ac-ca-pll/) (temat 07).

## Tematy

| # | Temat | Czas |
|---|---|---|
| 01 | [Obciążenia sieci neuronowych i model roofline](01-obciazenia-sieci-i-model-roofline.md) | 7 h |
| 02 | [Arytmetyka i kwantyzacja](02-arytmetyka-i-kwantyzacja.md) | 8 h |
| 03 | [Tablice systoliczne](03-tablice-systoliczne.md) | 8 h |
| 04 | [Przepływ danych i hierarchia pamięci](04-przeplyw-danych-i-hierarchia-pamieci.md) | 8 h |
| 05 | [GPU i rdzenie tensorowe](05-gpu-i-rdzenie-tensorowe.md) | 7 h |
| 06 | [Akceleratory na FPGA i TinyML](06-akceleratory-fpga-i-tinyml.md) | 8 h |
| 07 | [Obliczenia w pamięci i analogowe](07-obliczenia-w-pamieci-i-analogowe.md) | 7 h |
| 08 | [Projekt i ocena akceleratora: metryki, modele językowe](08-projekt-i-ocena-akceleratora.md) | 8 h |

## Test wejściowy (diagnoza)

Około 40 minut.

1. Ile mnożeń wymaga iloczyn macierzy $M\times K$ przez $K\times N$?
2. Czym różni się liczba całkowita ze znakiem w kodzie U2 od liczby zmiennoprzecinkowej i co oznacza „8-bitowa kwantyzacja”?
3. Co to jest potokowanie (pipelining) i co ogranicza przepustowość potoku?
4. Od czego zależy energia dynamiczna układu CMOS?
5. Neuron: $y = \text{ReLU}(\mathbf w^T\mathbf x + b)$. Ile operacji MAC wykonuje warstwa w pełni połączona 1000 → 100?
6. Co to jest pamięć podręczna (cache) i dlaczego lokalność danych przyspiesza programy?

<details>
<summary>Odpowiedzi</summary>

1. $M\cdot K\cdot N$ (i tyle samo dodawań w akumulacji)
2. U2 reprezentuje liczby całkowite z jednakowym krokiem; liczba zmiennoprzecinkowa ma znak, wykładnik i mantysę (zmienny krok, duży zakres); kwantyzacja 8-bitowa odwzorowuje wartości rzeczywiste na 256 poziomów ze współczynnikiem skali
3. Podział operacji na etapy wykonywane równolegle na kolejnych danych; przepustowość ogranicza najwolniejszy etap (i zależności między danymi)
4. $P = \alpha C V^2 f$ — od aktywności, pojemności przełączanej, kwadratu napięcia i częstotliwości
5. 100 000 MAC
6. Mała, szybka pamięć blisko procesora przechowująca ostatnio używane dane; lokalność czasowa i przestrzenna sprawia, że większość dostępów trafia do cache zamiast do wolnej i energochłonnej pamięci głównej

**Ocena:** 1, 5 — tematy 01 i 03; 2 — 02; 3 — 03 i 06; 4 — 04 i 08; 6 — 04 i 05.
</details>

## Projekt modułowy: akcelerator mnożenia macierzy na FPGA z oceną energii

- [ ] **Analiza (tematy 01, 02):** wybrana sieć (np. MobileNet lub mały transformer) — liczba operacji i bajtów na warstwę, model roofline dla FPGA i dla mikrokontrolera; kwantyzacja INT8 w PyTorch lub TensorFlow Lite z oceną dokładności.
- [ ] **Sprzęt (tematy 03, 04, 06):** tablica systoliczna 8×8 lub 16×16 INT8 w Verilog/VHDL na płytce FPGA, bufory w BRAM, kafelkowanie, sterowanie z procesora (np. przez AXI lub UART); weryfikacja względem numpy.
- [ ] **Pomiar:** przepustowość, wykorzystanie tablicy dla różnych rozmiarów macierzy, zużycie zasobów (DSP, BRAM, LUT) i moc z narzędzi (lub pomiar prądu płytki).
- [ ] **Porównanie (tematy 05, 08):** ta sama warstwa na CPU, GPU (jeśli dostępne) i mikrokontrolerze z CMSIS-NN; TOPS i TOPS/W.
- [ ] **Raport:** wykres roofline z punktami pomiarowymi, analiza ograniczeń i propozycje poprawy.

## Sprawdzian końcowy modułu

- [ ] Liczę operacje, parametry i ruch danych warstw sieci; stosuję model roofline do oceny ograniczeń.
- [ ] Dobieram format liczb i kwantyzację (skale, punkty zerowe, kanały), oceniam SQNR i wpływ na dokładność.
- [ ] Projektuję tablicę systoliczną, liczę jej wykorzystanie i opóźnienie dla różnych kształtów macierzy.
- [ ] Projektuję przepływ danych i kafelkowanie z buforami, liczę ruch DRAM i rozkład energii.
- [ ] Wyjaśniam działanie GPU i rdzeni tensorowych, efekty kwantyzacji kafelków i fal, wpływ rozmiaru wsadu.
- [ ] Projektuję potokowy akcelerator na FPGA z równoważeniem etapów i uruchamiam sieć na mikrokontrolerze.
- [ ] Oceniam obliczenia analogowe w pamięci: szum, rozrzut, ADC, energię.
- [ ] Porównuję akceleratory metrykami (TOPS, TOPS/W, TOPS/mm², wykorzystanie, MLPerf) i szacuję wydajność wnioskowania dużych modeli językowych.

## Główne źródła modułu

| Źródło | Najlepsze do |
|---|---|
| [MIT 6.5930/1 Hardware Architecture for Deep Learning (V. Sze, J. Emer)](https://csg.csail.mit.edu/6.5930/index.html) | Pełny kurs: przepływy danych, akceleratory, rzadkość, nowe technologie |
| [V. Sze i in. — Efficient Processing of Deep Neural Networks: A Tutorial and Survey (arXiv)](https://arxiv.org/abs/1703.09039) | Przegląd całej dziedziny, taksonomia przepływów danych |
| [S. Williams, A. Waterman, D. Patterson — Roofline (raport UCB, PDF)](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2008/EECS-2008-134.pdf) | Model roofline |
| [N. Jouppi i in. — In-Datacenter Performance Analysis of a TPU (arXiv)](https://arxiv.org/abs/1704.04760) | Tablica systoliczna w praktyce, ograniczenia pamięciowe |
| [A. Gholami i in. — A Survey of Quantization Methods (arXiv)](https://arxiv.org/abs/2103.13630) | Kwantyzacja sieci neuronowych |
| [M. Horowitz — Computing's Energy Problem (ISSCC 2014, DOI)](https://doi.org/10.1109/ISSCC.2014.6757323) | Energia operacji i dostępu do pamięci (tabela powtórzona w wykładach MIT 6.5930) |
| [IBM Analog Hardware Acceleration Kit (GitHub)](https://github.com/IBM/aihwkit) | Symulacja obliczeń analogowych w pamięci |
| [MLCommons — MLPerf](https://mlcommons.org/) | Porównywalne wyniki wydajności sprzętu AI |
| V. Sze, Y.-H. Chen, T.-J. Yang, J. Emer — *Efficient Processing of Deep Neural Networks* (płatna) | Książka na bazie kursu MIT |
| J. Hennessy, D. Patterson — *Computer Architecture: A Quantitative Approach*, wyd. 6 (płatna) | Rozdział o architekturach dziedzinowych (DSA) |
