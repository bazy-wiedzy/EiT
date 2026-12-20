# 27.06 — Kompresja wideo: predykcja ruchu i kodeki

## Po co to jest

Nieskompresowany strumień 1080p w 30 klatkach/s to ok. 750 Mb/s; kodek HEVC zmieści go w 3–5 Mb/s, czyli ok. 200 razy mniej. Tak działa telewizja cyfrowa, wideokonferencje, monitoring, serwisy strumieniowe i kamery w samochodach. Kluczem jest to, że kolejne klatki są do siebie podobne — wystarczy przesłać, jak się przesunęły fragmenty obrazu, i małą poprawkę. Elektronik spotyka to przy doborze kodeków sprzętowych, przepływności łączy, opóźnień i jakości obrazu w systemach wbudowanych.

## Teoria w pigułce

### Hybrydowy koder wideo

1. **Predykcja:** wewnątrzobrazowa (intra — z sąsiednich, już zakodowanych pikseli tej samej klatki) lub międzyobrazowa (inter — z wcześniejszych/późniejszych klatek przesuniętych o **wektory ruchu**).
2. **Reszta predykcji** → transformata (DCT całkowitoliczbowa) → kwantyzacja → kodowanie entropijne ([04](04-transformaty-i-kompresja-obrazu.md), [05](05-kodowanie-entropijne.md)).
3. Koder zawiera **dekoder** — przewiduje z klatek zrekonstruowanych (takich, jakie zobaczy odbiornik), inaczej błędy by się kumulowały; **filtr pętli** (odblokowujący, SAO) poprawia klatki odniesienia.

### Estymacja ruchu

- **Dopasowanie bloków:** dla każdego bloku szuka się w klatce odniesienia przesunięcia minimalizującego SAD (sumę modułów różnic). Pełne przeszukiwanie okna $\pm R$ to $(2R + 1)^2$ porównań — kosztowne; stosuje się szybkie wzorce (diament, przeszukiwanie hierarchiczne), predykcję wektorów z sąsiedztwa, dokładność ćwierćpikselową (interpolacja).
- Bloki zmiennej wielkości (od 4 × 4 do 64 × 64 w HEVC, do 128 × 128 w AV1/VVC) dopasowują się do granic obiektów.

### Typy klatek i struktura GOP

- **I** — tylko intra (punkt wejścia, odporność na błędy, największe);
- **P** — predykcja z wcześniejszych;
- **B** — predykcja z wcześniejszych i późniejszych (najmniejsze, ale wymagają zmiany kolejności → opóźnienie).

GOP (grupa obrazów) np. I B B P B B P… co 1–2 s klatka I. Dla małego opóźnienia (wideokonferencje, sterowanie dronem) — bez klatek B, odświeżanie intra rozłożone na wiele klatek.

### Kodeki i sterowanie przepływnością

H.264/AVC (powszechny, sprzętowe kodery wszędzie), H.265/HEVC (≈50% mniej bitów przy tej samej jakości), AV1 (otwarty, bez opłat licencyjnych), H.266/VVC. **Sterowanie przepływnością** (CBR — stała dla transmisji, VBR — zmienna dla plików, CRF — stała jakość) decyduje o kwantyzacji klatek; bufor kodera i dekodera (model VBV/HRD) ogranicza chwilowe skoki.

## Przykład rozwiązany

Dwie klatki 192 × 192: tło z teksturą przesuwa się o (1, 2) piksele (ruch kamery), obiekt 40 × 40 porusza się o (−4, 3); pełne przeszukiwanie bloków 16 × 16 w oknie ±7:

- energia błędu predykcji względem energii klatki: różnica klatek (bez kompensacji) — 54,5%, z kompensacją ruchu — **8,54%**;
- najczęstszy wektor (1, 2) w 113 ze 144 bloków (tło), blok leżący w całości na obiekcie — wektor (−4, 3), dokładnie prawdziwy ruch;
- reszta 8,5% pochodzi z bloków na granicy obiektu (dwa ruchy w jednym bloku), odsłanianego tła i szumu — stąd bloki zmiennej wielkości i predykcja dwukierunkowa;
- koszt: 7,1 mln odejmowań na klatkę 192 × 192, dla 1080p w 30 kl./s ok. 12 mld operacji/s — dlatego estymacja ruchu jest sprzętowa i używa szybkich algorytmów przeszukiwania.

## Typowe pułapki

- **Długi GOP bez klatek I** w transmisji z błędami — błąd propaguje się do następnej klatki I; czas „przełączania kanału” też rośnie.
- **Klatki B w systemie o małym opóźnieniu** — dodatkowe opóźnienie o kilka klatek.
- **Przepływność dobrana do „średniej” sceny** — sceny z dużym ruchem (sport, deszcz, konfetti) rozpadają się na bloki.
- **Szum czujnika** kamery w słabym świetle — ogromna przepływność (szum się nie przewiduje); odszumianie przed kodowaniem.
- **Porównywanie kodeków przy różnych ustawieniach** (profil, poziom, preset) — wyniki nieporównywalne.

## Ćwiczenie komputerowe

Estymacja ruchu metodą dopasowania bloków i kompensacja ruchu:

```python
import numpy as np
from scipy import ndimage

rng = np.random.default_rng(6)
N, B, R = 192, 16, 7                     # rozmiar klatki, blok 16x16, zakres przeszukiwania +-7

# Scena: tło z teksturą przesuwające się o (2, 1) px na klatkę (panorama kamery) + obiekt o ruchu (-3, 4)
tlo = ndimage.gaussian_filter(rng.random((N + 64, N + 64)), 2.0)
tlo = (tlo - tlo.min()) / np.ptp(tlo)
obiekt = ndimage.gaussian_filter(rng.random((40, 40)), 1.0) * 0.5 + 0.5

def klatka(t):
    f = tlo[32 + t:32 + t + N, 32 + 2 * t:32 + 2 * t + N].copy()
    oy, ox = 60 + 4 * t, 100 - 3 * t
    f[oy:oy + 40, ox:ox + 40] = obiekt
    return f + 0.005 * rng.standard_normal((N, N))

poprz, biez = klatka(0), klatka(1)

def dopasuj(poprz, biez):
    pred = np.zeros_like(biez); wektory = {}
    operacje = 0
    for by in range(0, N, B):
        for bx in range(0, N, B):
            blok = biez[by:by + B, bx:bx + B]
            najl, wek = np.inf, (0, 0)
            for dy in range(-R, R + 1):
                for dx in range(-R, R + 1):
                    y0, x0 = by + dy, bx + dx
                    if 0 <= y0 <= N - B and 0 <= x0 <= N - B:
                        sad = np.abs(blok - poprz[y0:y0 + B, x0:x0 + B]).sum()   # suma modułów różnic
                        operacje += B * B
                        if sad < najl:
                            najl, wek = sad, (dy, dx)
            wektory[(by, bx)] = wek
            pred[by:by + B, bx:bx + B] = poprz[by + wek[0]:by + wek[0] + B, bx + wek[1]:bx + wek[1] + B]
    return pred, wektory, operacje

pred, wektory, op = dopasuj(poprz, biez)
E_klatka = np.sum((biez - biez.mean())**2)
E_roznica = np.sum((biez - poprz)**2)
E_kompensacja = np.sum((biez - pred)**2)
print(f"energia błędu predykcji względem energii klatki: bez predykcji 100%, różnica klatek {100 * E_roznica / E_klatka:.1f}%,"
      f" kompensacja ruchu {100 * E_kompensacja / E_klatka:.2f}%")
licz = {}
for w in wektory.values():
    licz[w] = licz.get(w, 0) + 1
naj = sorted(licz.items(), key=lambda kv: -kv[1])[:3]
print("najczęstsze wektory (dy, dx) -> liczba bloków:", ", ".join(f"{w}: {n}" for w, n in naj),
      "| prawda dla tła: (1, 2)")
print(f"wektor bloku leżącego w całości na obiekcie: {wektory[(80, 112)]} (prawda: (-4, 3))")
print(f"pełne przeszukiwanie: {op / 1e6:.1f} mln odejmowań na klatkę {N}x{N}; dla 1080p przy 30 kl./s:"
      f" {op / N**2 * 1920 * 1080 * 30 / 1e9:.0f} mld operacji/s — stąd szybkie algorytmy przeszukiwania")
```

Rozszerzenia: zaimplementuj przeszukiwanie trójstopniowe (three-step search) i porównaj liczbę operacji oraz energię reszty z pełnym przeszukiwaniem; dodaj dokładność półpikselową (interpolacja dwuliniowa); zakoduj resztę predykcji schematem z [04](04-transformaty-i-kompresja-obrazu.md) i porównaj przepływność klatki P z klatką I.

## Zadania

1. Strumień 30 kl./s ma klatkę I co 30 klatek. Jak długo maksymalnie czeka widz po przełączeniu kanału na pierwszy pełny obraz?
2. Dlaczego klatki B zwiększają opóźnienie kodowania?
3. Ile pozycji sprawdza pełne przeszukiwanie w oknie ±7 pikseli?
4. Ile razy HEVC 4 Mb/s kompresuje nieskompresowany strumień 1080p, 30 kl./s, 4:2:0, 8 bitów?
5. Dlaczego w przykładzie po kompensacji ruchu zostaje 8,5% energii?

<details>
<summary>Odpowiedzi</summary>

1. Do 1 s (30 klatek) plus czas bufora dekodera
2. Klatka B korzysta z klatki późniejszej, więc koder musi najpierw zakodować (i odbiornik odebrać) tę późniejszą klatkę P — kolejność kodowania różni się od kolejności wyświetlania, a klatki B czekają w buforze
3. $(2\cdot 7 + 1)^2 = 225$
4. Nieskompresowany: $1920\cdot 1080\cdot 1\text{,}5\cdot 8\cdot 30 \approx 746$ Mb/s; $746/4 \approx 187$ razy
5. Bloki obejmujące jednocześnie tło i obiekt (jeden wektor nie opisze dwóch ruchów), obszary odsłonięte przez przesuwający się obiekt (nie ma ich w poprzedniej klatce) i szum, którego nie da się przewidzieć
</details>

## Źródła

- [Stanford EE368 Digital Image Processing — materiały wykładowe](https://web.stanford.edu/class/ee368/handouts.html) — kodowanie wideo, estymacja ruchu
- [R. Szeliski — Computer Vision: Algorithms and Applications, wyd. 2](https://szeliski.org/Book) — estymacja ruchu i przepływ optyczny
- [ITU-T H.222.0 — systemy MPEG-2 (strumień transportowy, dokument darmowy)](https://www.itu.int/rec/T-REC-H.222.0/en) — przenoszenie strumieni wideo
