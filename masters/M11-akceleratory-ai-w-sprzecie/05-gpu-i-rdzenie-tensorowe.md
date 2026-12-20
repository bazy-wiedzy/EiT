# M11.05 — GPU i rdzenie tensorowe

> ścieżka magisterska (II stopień)

## Po co to jest

Większość obliczeń AI na świecie wykonują procesory graficzne. Ich przewaga nie wynika tylko z liczby rdzeni, ale z dojrzałego ekosystemu oprogramowania i wyspecjalizowanych **rdzeni tensorowych**, które od 2017 r. wykonują mnożenia małych macierzy w jednej instrukcji. Zrozumienie, jak GPU dzieli pracę na kafelki i fale, wyjaśnia, dlaczego wymiary macierzy „ładne” (wielokrotności 64 lub 128) działają szybciej i dlaczego wydajność wnioskowania tak silnie zależy od rozmiaru wsadu.

## Teoria w pigułce

### Architektura

- **Multiprocesory strumieniowe** (SM, dziesiątki–ponad sto na układzie), każdy z rdzeniami skalarnymi, jednostkami specjalnymi, **rdzeniami tensorowymi**, rejestrami (setki kB) i pamięcią współdzieloną/L1; wspólna pamięć L2 (dziesiątki MB) i HBM (dziesiątki–setki GB, kilka TB/s).
- **SIMT**: wątki grupowane w „osnowy” (*warp*, 32 wątki) wykonujące tę samą instrukcję; rozbieżne gałęzie są serializowane. Wiele osnów na SM ukrywa opóźnienia pamięci (gdy jedna czeka, druga liczy) — **zajętość** (*occupancy*) zależy od rejestrów i pamięci współdzielonej na blok.
- **Rdzenie tensorowe**: mnożenie i akumulacja małych bloków macierzy (np. $16\times 16\times 16$) w FP16/BF16/TF32/FP8/INT8/FP4 z akumulacją w wyższej precyzji; obsługa rzadkości 2:4. Dają rząd wielkości więcej operacji na takt niż rdzenie skalarne.

### Jak GPU liczy GEMM

1. Macierz wyników dzieli się na **kafelki bloków wątków** (np. 128 × 128 lub 256 × 128); każdy blok wczytuje odpowiednie paski $A$ i $B$ do pamięci współdzielonej (kafelkowanie po $K$), a osnowy liczą podkafelki na rdzeniach tensorowych.
2. Bloki rozdziela się na SM falami: przy $T$ kafelkach i $S$ multiprocesorach potrzeba $\lceil T/S\rceil$ fal.
3. **Kwantyzacja kafelków**: wymiar niebędący wielokrotnością kafelka marnuje część ostatniego kafelka.
4. **Kwantyzacja fal**: jeśli liczba kafelków nieznacznie przekracza wielokrotność liczby SM, ostatnia fala jest prawie pusta.
5. Biblioteki (cuBLAS, CUTLASS, rocBLAS) dobierają kafelki do kształtu; wymiary będące wielokrotnościami 8/16 (zależnie od typu) pozwalają użyć rdzeni tensorowych.

### Wnioskowanie

- **Wsad** zwiększa intensywność arytmetyczną warstw ([01](01-obciazenia-sieci-i-model-roofline.md)) — przepustowość rośnie prawie liniowo, dopóki warstwa jest ograniczona pamięcią, a czas jednego przejścia prawie się nie zmienia. Serwery wnioskowania łączą żądania w wsady dynamicznie (*continuous batching*) i kompromisowo ustalają opóźnienie.
- **Fuzja jąder** (np. FlashAttention — uwaga liczona kafelkami w pamięci współdzielonej bez zapisu macierzy $L\times L$ do HBM), grafy wykonania, kwantyzacja wag ([02](02-arytmetyka-i-kwantyzacja.md)).
- Skalowanie na wiele GPU: połączenia o dużej przepustowości (NVLink, sieci z RDMA), równoległość danych, tensorowa i potokowa — tu wraca temat łączy optycznych ([M12.07](../M12-fotonika-krzemowa/07-lacza-optyczne-w-centrach-danych.md)).

### GPU a układy dedykowane

GPU są programowalne i elastyczne (nowe modele działają od razu), ale część powierzchni i energii przeznaczają na ogólność (rejestry, planowanie, cache). Układy dedykowane (TPU, NPU, akceleratory wnioskowania) mogą być wydajniejsze na wat dla ustalonych obciążeń, kosztem elastyczności i dojrzałości oprogramowania.

## Przykład rozwiązany

Model GPU: 132 SM, kafel 128 × 128, szczyt 990 TFLOPS (FP16/BF16 gęste), 3,35 TB/s (wartości rzędu GPU klasy H100):

| $M$ | $N$ | $K$ | Kafle | Fale | Ef. kafli | Ef. fal | Wykorzystanie | Ograniczenie |
|---|---|---|---|---|---|---|---|---|
| 4096 | 4096 | 4096 | 1024 | 8 | 100,0% | 97,0% | 97,0% | obliczenia |
| 4096 | 4224 | 4096 | 1056 | 8 | 100,0% | 100,0% | 100,0% | obliczenia |
| 4224 | 4224 | 4096 | 1089 | 9 | 100,0% | 91,7% | 91,7% | obliczenia |
| 1 | 8192 | 8192 | 64 | 1 | 0,8% | 48,5% | 0,3% | pamięć |
| 256 | 8192 | 8192 | 128 | 1 | 100,0% | 97,0% | 81,5% | pamięć |
| 1000 | 1000 | 1000 | 64 | 1 | 95,4% | 48,5% | 46,2% | obliczenia |

Większa macierz (4224 × 4224 zamiast 4096 × 4224) może liczyć się dłużej niż wynika z liczby operacji — dodatkowa, prawie pusta fala. Macierz 1000 × 1000 wypełnia tylko 64 ze 132 SM.

Warstwa 8192 × 8192 w funkcji wsadu: wsad 1 — 40,1 µs, 24 953 wektorów/s, wykorzystanie 0,3%; wsad 32 — 40,4 µs, 792 511 wektorów/s; wsad 128 — 41,3 µs, 3 097 997 wektorów/s (42,0%); wsad 512 — 71,6 µs, 7 152 557 wektorów/s, 97,0% (już ograniczenie obliczeniami). Do wsadu ok. 128 czas prawie się nie zmienia — przepustowość rośnie za darmo.

## Typowe pułapki

- **„Brzydkie” wymiary** (np. 1000, 4100) — kwantyzacja kafelków i fal oraz brak dostępu do rdzeni tensorowych; dopełnia się do wielokrotności 64 lub 128.
- **Pomiar wydajności z pierwszym uruchomieniem** — kompilacja jąder, rozgrzewanie zegarów i cache; mierzy się po rozgrzaniu, z synchronizacją.
- **Wnioskowanie po jednym żądaniu** na dużym GPU — wykorzystanie rzędu pojedynczych procent.
- **Ignorowanie transferów CPU↔GPU** i operacji poza GEMM (normalizacje, aktywacje), które przy małych warstwach dominują czas.

## Ćwiczenie komputerowe

Model wydajności GEMM na GPU z kwantyzacją kafelków i fal oraz ograniczeniem pamięcią; wpływ rozmiaru wsadu na czas i przepustowość:

```python
import numpy as np

# Model GPU: 132 multiprocesory (SM), każdy liczy jeden kafel 128×128 wyniku naraz;
# rdzenie tensorowe: szczyt 990 TFLOPS (FP16/BF16 gęste), pamięć 3,35 TB/s (wartości rzędu GPU klasy H100)
SM, T, P, BW = 132, 128, 990e12, 3.35e12
def gemm(M, N, K, bajt=2):
    kafle = int(np.ceil(M/T)*np.ceil(N/T))
    fale = int(np.ceil(kafle/SM))
    ef_kafla = (M*N)/(np.ceil(M/T)*np.ceil(N/T)*T*T)       # kwantyzacja kafelków (dopełnienie zerami)
    ef_fali = kafle/(fale*SM)                               # kwantyzacja fal (ostatnia fala niepełna)
    flop = 2*M*N*K
    t_obl = flop/(P*ef_kafla*ef_fali)
    t_pam = (M*K + K*N + M*N)*bajt/BW
    t = max(t_obl, t_pam)
    return t, flop/t/P, kafle, fale, ef_kafla, ef_fali, t_pam > t_obl
print("   M      N      K   kafle fale  ef.kafli ef.fal  wykorzystanie  ograniczenie")
for M, N, K in [(4096, 4096, 4096), (4096, 4224, 4096), (4224, 4224, 4096), (1, 8192, 8192),
                (16, 8192, 8192), (256, 8192, 8192), (8192, 8192, 8192), (1000, 1000, 1000)]:
    t, u, kafle, fale, ek, ef, pam = gemm(M, N, K)
    print(f"{M:5d} {N:6d} {K:6d} {kafle:6d} {fale:4d} {ek*100:7.1f} % {ef*100:6.1f} % {u*100:9.1f} %    "
          f"{'pamięć' if pam else 'obliczenia'}")
# Rozmiar wsadu (batch) dla warstwy 8192×8192 w inferencji: kiedy przestaje ograniczać pamięć?
for b in (1, 8, 32, 128, 512):
    t, u, *_ , pam = gemm(b, 8192, 8192)
    print(f"batch {b:4d}: czas {t*1e6:7.1f} µs, {b/t:12.0f} wektorów/s, wykorzystanie {u*100:5.1f} % "
          f"({'pamięć' if pam else 'obliczenia'})")
```

Rozszerzenia: dodaj wybór kafelka (64, 128, 256) minimalizujący czas dla każdego kształtu, jak robią biblioteki; jeśli masz GPU, zmierz czas `torch.matmul` dla wymiarów 4096 i 4100 oraz dla różnych wsadów i porównaj z modelem; policz intensywność arytmetyczną uwagi z FlashAttention i bez.

## Zadania

1. GPU ma 108 SM, kafel 128 × 128. Ile fal i jaką efektywność fal da macierz wyników 2048 × 2048?
2. Dlaczego wymiar 4100 może być wolniejszy od 4096 bardziej, niż wynika z liczby operacji?
3. Co to jest zajętość SM i dlaczego wpływa na ukrywanie opóźnień pamięci?
4. Dlaczego przepustowość wnioskowania rośnie z wsadem prawie bez zmiany czasu przejścia?
5. Co daje fuzja jąder (np. FlashAttention)?

<details>
<summary>Odpowiedzi</summary>

1. $16\cdot 16 = 256$ kafli → $\lceil 256/108\rceil = 3$ fale; efektywność $256/324 \approx 79\%$
2. Kafelki na brzegu są prawie puste (4100 = 32 · 128 + 4), a dodatkowe kafle mogą wymagać kolejnej fali; ponadto wymiar niepodzielny przez 8 może uniemożliwić użycie rdzeni tensorowych lub wymusić wolniejszą ścieżkę
3. Liczba aktywnych osnów na SM względem maksimum; gdy osnowa czeka na dane z pamięci, planista przełącza się na inną — przy małej zajętości nie ma czym wypełnić czasu oczekiwania
4. Przy małym wsadzie czas wyznacza odczyt wag z pamięci, a jednostki obliczeniowe stoją; kolejne wektory używają tych samych wag, więc dodają obliczenia (których jest zapas), a nie ruch pamięci
5. Kilka operacji wykonuje się w jednym jądrze na danych w rejestrach i pamięci współdzielonej, bez zapisywania wyników pośrednich do HBM — mniejszy ruch pamięci (np. macierz uwagi $L\times L$ nigdy nie trafia do pamięci zewnętrznej) i mniej uruchomień jąder
</details>

## Źródła

- [MIT 6.5930/1 Hardware Architecture for Deep Learning](https://csg.csail.mit.edu/6.5930/index.html) — wykłady o GPU i rdzeniach tensorowych
- [V. Sze i in. — Efficient Processing of DNNs (arXiv)](https://arxiv.org/abs/1703.09039)
- [S. Williams i in. — Roofline (UCB, PDF)](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2008/EECS-2008-134.pdf)
- [19 Programowanie](../../modules/19-programowanie/)
