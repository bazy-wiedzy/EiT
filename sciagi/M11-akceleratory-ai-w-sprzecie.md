# Ściąga: M11 Akceleratory AI w sprzęcie

> Najważniejsze wzory modułu [M11](../masters/M11-akceleratory-ai-w-sprzecie/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Obciążenia i roofline ([M11.01](../masters/M11-akceleratory-ai-w-sprzecie/01-obciazenia-sieci-i-model-roofline.md))

- Warstwa w pełni połączona $N_{we}\times N_{wy}$: $N_{we}N_{wy}$ MAC; splot: $H_{wy}W_{wy}C_{wy}K^2C_{we}$ MAC
- Intensywność arytmetyczna $I = \frac{\text{operacje}}{\text{bajty z pamięci}}$; wydajność $P = \min(P_{szczyt}, I\cdot B_{pam})$
- Punkt załamania $I^* = P_{szczyt}/B_{pam}$

## Arytmetyka i kwantyzacja ([M11.02](../masters/M11-akceleratory-ai-w-sprzecie/02-arytmetyka-i-kwantyzacja.md))

- Kwantyzacja afiniczna $x \approx s(q - z)$, $s = \frac{x_{max} - x_{min}}{2^b - 1}$; SQNR ok. 6 dB na bit
- Energia mnożenia rośnie ok. z kwadratem liczby bitów; dostęp do DRAM kosztuje setki razy więcej niż MAC

## Tablice systoliczne ([M11.03](../masters/M11-akceleratory-ai-w-sprzecie/03-tablice-systoliczne.md))

- Tablica $N\times N$: $N^2$ MAC na takt; opóźnienie napełniania ok. $2N$ taktów
- Wykorzystanie spada, gdy wymiary macierzy nie są wielokrotnością $N$

## Przepływ danych i pamięć ([M11.04](../masters/M11-akceleratory-ai-w-sprzecie/04-przeplyw-danych-i-hierarchia-pamieci.md))

- Strategie: stałe wagi, stałe wyjścia, stały wiersz; ponowne użycie danych zmniejsza ruch do DRAM
- Kafelkowanie: rozmiar kafelka dobrany do bufora na układzie

## GPU i rdzenie tensorowe ([M11.05](../masters/M11-akceleratory-ai-w-sprzecie/05-gpu-i-rdzenie-tensorowe.md))

- Wydajność szczytowa = jednostki × MAC na takt × 2 × częstotliwość
- Wykorzystanie przy małych partiach ograniczone przepustowością pamięci

## FPGA, obliczenia w pamięci ([M11.06](../masters/M11-akceleratory-ai-w-sprzecie/06-akceleratory-fpga-i-tinyml.md)) ([M11.07](../masters/M11-akceleratory-ai-w-sprzecie/07-obliczenia-w-pamieci-i-analogowe.md))

- Liczba MAC na FPGA ≈ liczba bloków DSP (× 2 przy pakowaniu int8)
- Macierz rezystywna: $I_j = \sum_iG_{ij}U_i$ (prawo Ohma i Kirchhoffa); ograniczenia: szum, dryf, przetworniki A/C

## Ocena akceleratora i LLM ([M11.08](../masters/M11-akceleratory-ai-w-sprzecie/08-projekt-i-ocena-akceleratora.md))

- TOPS/W, wnioskowania/s, opóźnienie; MLPerf
- LLM: pamięć wag = parametry × bajty na parametr; generacja tokenu ograniczona przepustowością: $\text{tokeny/s} \approx \frac{B_{pam}}{\text{rozmiar wag}}$ (partia 1)
- Pamięć podręczna KV $= 2\cdot L\cdot d\cdot n_{ctx}\cdot$ bajty (na sekwencję)
