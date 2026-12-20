# M11.08 — Projekt i ocena akceleratora: metryki, modele językowe

> ścieżka magisterska (II stopień)

## Po co to jest

Akcelerator projektuje się dla konkretnych obciążeń i ocenia uczciwymi metrykami — inaczej łatwo zbudować układ o imponujących szczytowych TOPS, który na rzeczywistych sieciach wykorzystuje kilka procent swoich zasobów. Największym obciążeniem AI są dziś duże modele językowe, których wnioskowanie ma dwie zupełnie różne fazy: przetwarzanie promptu (ograniczone obliczeniami) i generowanie tokenów (ograniczone pamięcią). Ten temat zbiera metryki oceny i pokazuje, jak oszacować wydajność wnioskowania modeli językowych na różnym sprzęcie.

## Teoria w pigułce

### Metryki

- **Przepustowość** (inferencji/s, tokenów/s) i **opóźnienie** (czas do pierwszego tokenu, czas na token, percentyl 99%), **dokładność** po optymalizacjach.
- **Szczytowe TOPS** $= 2Nf$ ($N$ jednostek MAC przy częstotliwości $f$) i **wykorzystanie** — stosunek osiągniętej wydajności do szczytowej na konkretnym obciążeniu.
- **Efektywność energetyczna** (TOPS/W, energia na inferencję lub na token) — mierzona dla całego systemu (z pamięcią i zasilaniem), nie tylko rdzenia.
- **Gęstość** (TOPS/mm²) i **koszt** (powierzchnia, technologia, pamięć HBM, obudowa), całkowity koszt posiadania w centrum danych.
- **Elastyczność** — jakie warstwy, formaty i modele obsługuje, jak dojrzały jest kompilator.
- **MLPerf** (MLCommons) — porównywalne wyniki treningu i wnioskowania na ustalonych modelach i scenariuszach (offline, serwer, pojedynczy strumień, interaktywny) z wymaganą dokładnością; kategorie dla centrów danych, krawędzi, urządzeń mobilnych i TinyML.

### Wnioskowanie modeli językowych

- **Prefill** (przetwarzanie promptu): wszystkie tokeny promptu naraz — duże mnożenia macierzy, ograniczenie obliczeniami.
- **Dekodowanie**: jeden token na krok dla każdej sekwencji; każdy krok wymaga odczytu **wszystkich wag** i **pamięci KV** (klucze i wartości wszystkich poprzednich tokenów) przy ok. $2P$ operacjach na token ($P$ — liczba parametrów). Przy wsadzie 1 intensywność to ok. 1–2 op/B — ograniczenie przepustowością pamięci: $\text{tokeny/s} \lesssim BW/(\text{bajty wag} + \text{bajty KV})$.
- **Pamięć KV** na token: $2\cdot L_{warstw}\cdot n_{głów\,KV}\cdot d_{głowy}\cdot$ bajty; rośnie z długością kontekstu i wsadem; uwaga grupowana (GQA) i kwantyzacja KV ją zmniejszają.
- Techniki: kwantyzacja wag (INT8/INT4/FP8/FP4), większy wsad (*continuous batching*), dekodowanie spekulatywne, stronicowana pamięć KV, rozdzielenie prefill i dekodowania na różne maszyny, modele z mieszaniną ekspertów (mniej aktywnych parametrów na token).

### Proces projektowy

1. Charakterystyka obciążeń (warstwy, kształty, precyzje, wsady, wymagania opóźnień).
2. Eksploracja architektury: liczba i organizacja MAC, bufory, przepływ danych, pamięć zewnętrzna — modele analityczne (roofline, Timeloop), symulacja.
3. Kompilator i odwzorowanie sieci na sprzęt — często trudniejsze niż sam sprzęt.
4. Implementacja RTL, weryfikacja, synteza i analiza PPA (moc, wydajność, powierzchnia — [M03](../M03-projektowanie-ukladow-scalonych/)); prototyp na FPGA.
5. Ocena na rzeczywistych modelach i iteracja.

## Przykład rozwiązany

Model językowy ok. 8 mld parametrów (32 warstwy, uwaga grupowana: 8 głów KV × 128, kontekst 4096 tokenów, KV w FP16 — 0,54 GB na sekwencję):

| Sprzęt / wagi | Wsad 1 | Wsad 32 |
|---|---|---|
| HBM 8 TB/s, wagi FP16 (16,0 GB) | 484 tokenów/s | 7716 tokenów/s |
| HBM 8 TB/s, wagi INT8 (8,0 GB) | 937 tokenów/s | 10 167 tokenów/s |
| HBM 8 TB/s, wagi INT4 (4,0 GB) | 1763 tokenów/s | 12 087 tokenów/s |
| układ brzegowy 120 GB/s, wagi FP16 | 7 tokenów/s | 116 tokenów/s |
| układ brzegowy 120 GB/s, wagi INT8 | 14 tokenów/s | 153 tokenów/s |
| układ brzegowy 120 GB/s, wagi INT4 | 26 tokenów/s | 181 tokenów/s |

We wszystkich przypadkach dekodowanie jest ograniczone pamięcią. Przy wsadzie 1 kwantyzacja wag niemal liniowo przyspiesza generowanie; przy wsadzie 32 dominuje już pamięć KV (17,18 GB), więc INT4 daje mniej — trzeba kwantyzować też KV. (Na układzie brzegowym 17 GB pamięci KV w ogóle by się nie zmieściło.) Prefill 2048 tokenów na akceleratorze 2000 TOPS przy 60% wykorzystania trwa ok. 27,3 ms.

Metryki układów: NPU w smartfonie (16 384 MAC, 1 GHz, 4 W, 10 mm²) — 33 TOPS szczytowo, 8,2 TOPS/W, 3,28 TOPS/mm², przy 30% wykorzystania 10 TOPS efektywnie; akcelerator centrum danych (512 × 1024 MAC, 1,8 GHz, 700 W, 800 mm²) — 1887 TOPS, 2,7 TOPS/W, 2,36 TOPS/mm², efektywnie 566 TOPS przy 30%.

## Typowe pułapki

- **Szczytowe TOPS jako miara** — o wydajności decyduje wykorzystanie na rzeczywistych modelach i pamięć.
- **TOPS/W samego rdzenia** — bez DRAM, zasilania i chłodzenia obraz jest zbyt optymistyczny.
- **Ocena modelu językowego tylko przez prefill** — użytkownik czeka głównie na dekodowanie.
- **Pomijanie pamięci KV** przy długim kontekście i dużym wsadzie — może przewyższać rozmiar wag.
- **Projekt sprzętu bez kompilatora** — nawet najlepsza architektura nic nie da, jeśli sieci nie da się na nią sprawnie odwzorować.

## Ćwiczenie komputerowe

Szacunek przepustowości dekodowania modelu językowego dla różnych formatów wag i wsadów, czas prefill i metryki układów:

```python
import numpy as np

# Wnioskowanie dużego modelu językowego (dekoder): faza prefill (cały prompt naraz) i dekodowanie (token po tokenie)
def llm(P_mld, bajt_w, warstwy, d_model, kv_glowy_dim, L_ctx, batch, P_szczyt, BW):
    W = P_mld*1e9*bajt_w                                    # bajty wag
    kv_na_token = 2*warstwy*kv_glowy_dim*2                  # K i V, FP16
    kv = kv_na_token*L_ctx*batch
    # dekodowanie: każdy krok czyta wszystkie wagi i całą pamięć KV, wykonuje ok. 2·P operacji na token
    t_pam = (W + kv)/BW
    t_obl = 2*P_mld*1e9*batch/P_szczyt
    t_krok = max(t_pam, t_obl)
    return W, kv, batch/t_krok, t_pam > t_obl
konfig = dict(warstwy=32, d_model=4096, kv_glowy_dim=8*128)  # model ok. 8 mld parametrów z GQA (8 głów KV × 128)
for nazwa, P, BW in [("akcelerator z HBM (2000 TOPS, 8 TB/s)", 2000e12, 8e12), ("układ brzegowy (40 TOPS, 120 GB/s)", 40e12, 120e9)]:
    print(nazwa)
    for bajt, typ in [(2, "FP16"), (1, "INT8"), (0.5, "INT4")]:
        for batch in (1, 32):
            W, kv, tps, pam = llm(8, bajt, L_ctx=4096, batch=batch, P_szczyt=P, BW=BW, **konfig)
            print(f"  wagi {typ} ({W/1e9:4.1f} GB), KV {kv/1e9:5.2f} GB, batch {batch:2d}: {tps:9.0f} tokenów/s "
                  f"({'pamięć' if pam else 'obliczenia'})")
# Prefill: 2048 tokenów promptu — ograniczenie obliczeniami
t_pref = 2*8e9*2048/(2000e12*0.6)
print(f"prefill 2048 tokenów (60 % szczytu): {t_pref*1e3:.1f} ms")
# Metryki układu: N MAC przy f, moc P -> TOPS, TOPS/W, TOPS/mm²
for nazwa, N, f, Pw, A in [("NPU w smartfonie", 16384, 1.0e9, 4.0, 10.0), ("akcelerator centrum danych", 512*1024, 1.8e9, 700.0, 800.0)]:
    tops = 2*N*f/1e12
    print(f"{nazwa}: {tops:.0f} TOPS szczytowo, {tops/Pw:.1f} TOPS/W, {tops/A:.2f} TOPS/mm² "
          f"(przy wykorzystaniu 30 %: {0.3*tops:.0f} TOPS efektywnie)")
```

Rozszerzenia: dodaj kwantyzację pamięci KV do INT8 i sprawdź, przy jakim wsadzie przestaje dominować; policz maksymalny wsad mieszczący się w 80 GB pamięci; dodaj model mieszaniny ekspertów (np. 8 ekspertów, 2 aktywne) i porównaj z modelem gęstym o tej samej liczbie aktywnych parametrów; porównaj swoje szacunki z wynikami MLPerf Inference dla modelu podobnej wielkości.

## Zadania

1. Model 70 mld parametrów w INT8 na układzie z pamięcią 3,35 TB/s. Ile tokenów/s można (najwyżej) uzyskać przy wsadzie 1, pomijając pamięć KV?
2. Ile bajtów pamięci KV na token ma model z 40 warstwami, 8 głowami KV o wymiarze 128, w FP16?
3. Dlaczego prefill jest ograniczony obliczeniami, a dekodowanie pamięcią?
4. Układ ma 4096 MAC przy 800 MHz i pobiera 2 W. Ile wynosi szczytowe TOPS i TOPS/W?
5. Co mierzy scenariusz „server” w MLPerf Inference w odróżnieniu od „offline”?

<details>
<summary>Odpowiedzi</summary>

1. $3\text{,}35\cdot 10^{12}/70\cdot 10^9 \approx 48$ tokenów/s
2. $2\cdot 40\cdot 8\cdot 128\cdot 2 = 163\,840$ B ≈ 160 kB na token
3. W prefill wszystkie tokeny promptu przechodzą przez te same wagi naraz — duży „wsad” w wymiarze sekwencji i wysoka intensywność; w dekodowaniu na każdy krok przypada jeden token na sekwencję, więc każda wczytana waga jest użyta tylko kilka razy (tyle, ile sekwencji we wsadzie)
4. $2\cdot 4096\cdot 0\text{,}8\cdot 10^9 \approx 6\text{,}55$ TOPS; 3,3 TOPS/W
5. Scenariusz serwerowy wysyła zapytania losowo w czasie (proces Poissona) i wymaga, by określony percentyl opóźnienia nie przekroczył limitu — mierzy przepustowość przy ograniczeniu opóźnienia; offline podaje wszystkie dane naraz i mierzy maksymalną przepustowość bez wymagań opóźnienia
</details>

## Źródła

- [MLCommons — MLPerf](https://mlcommons.org/)
- [V. Sze i in. — Efficient Processing of DNNs (arXiv)](https://arxiv.org/abs/1703.09039) — metryki i ocena akceleratorów
- [N. Jouppi i in. — TPU (arXiv)](https://arxiv.org/abs/1704.04760) — ocena w centrum danych, percentyle opóźnień
- [MIT 6.5930/1 Hardware Architecture for Deep Learning](https://csg.csail.mit.edu/6.5930/index.html)
