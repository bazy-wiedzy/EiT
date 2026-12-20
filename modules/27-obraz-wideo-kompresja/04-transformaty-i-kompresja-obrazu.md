# 27.04 — Transformaty i kompresja obrazu (DCT, JPEG)

## Po co to jest

JPEG kompresuje zdjęcie 10–20 razy bez widocznej straty i jest najczęściej używanym formatem obrazu od ponad 30 lat; ten sam schemat — transformata blokowa, kwantyzacja, kodowanie entropijne — siedzi w każdym kodeku wideo (H.264, HEVC, AV1), w kompresji obrazów medycznych i satelitarnych. Rozumiejąc go, rozumie się kompromis jakość–przepływność, skąd biorą się artefakty blokowe i dlaczego zrzut ekranu z tekstem nie nadaje się do JPEG.

## Teoria w pigułce

### Kodowanie transformatowe

1. Obraz dzieli się na bloki 8 × 8 (w nowszych kodekach bloki zmiennej wielkości 4–64).
2. **Dwuwymiarowa DCT** zamienia 64 piksele na 64 współczynniki: $C[0, 0]$ to średnia (składowa stała), dalsze — coraz wyższe częstotliwości przestrzenne. Dla obrazów naturalnych energia **skupia się** w kilku współczynnikach niskich częstotliwości — DCT jest bliska optymalnej transformacie Karhunena–Loève'a dla silnie skorelowanych pikseli, a w przeciwieństwie do DFT nie tworzy sztucznej nieciągłości na brzegach bloku.
3. **Kwantyzacja:** $C_q = \mathrm{round}(C/Q)$ z tablicą $Q$ grubszą dla wysokich częstotliwości (wzrok jest na nie mniej czuły). To jedyny etap stratny; współczynnik jakości skaluje tablicę.
4. **Odczyt zygzakiem** (od niskich do wysokich częstotliwości) daje długie serie zer na końcu.
5. **Kodowanie entropijne:** składowe stałe różnicowo (DPCM między blokami), pozostałe jako pary (długość serii zer, wartość) kodem Huffmana lub arytmetycznym ([05](05-kodowanie-entropijne.md)).

Chrominancja w 4:2:0 i z grubszą tablicą kwantyzacji ([01](01-obraz-cyfrowy-i-kolor.md)).

### Miary i artefakty

- **PSNR** $= 10\log_{10}(255^2/\mathrm{MSE})$ — prosta, ale słabo zgodna z oceną wzrokową; lepsze: SSIM, VMAF.
- **Przepływność** w bitach na piksel (b/piksel); obraz 8-bitowy w odcieniach szarości bez kompresji to 8 b/piksel.
- Artefakty: **blokowe** (nieciągłości na granicach 8 × 8), **dzwonienie** wokół ostrych krawędzi (obcięte wysokie częstotliwości), rozmycie tekstur. Nowsze kodeki dodają filtr odblokowujący i predykcję wewnątrzobrazową.

### Inne podejścia

JPEG 2000 (falki, bez bloków), formaty bezstratne (PNG — predykcja + Deflate), nowoczesne: WebP, AVIF (klatki AV1), JPEG XL.

## Przykład rozwiązany

Obraz 256 × 256 w odcieniach szarości (gradient, tekstura, figury), kwantyzacja tablicą luminancji JPEG skalowaną jak w bibliotece IJG, przepływność oszacowana entropią zerowego rzędu skwantowanych współczynników:

| Jakość | zerowe współczynniki AC | b/piksel | stopień kompresji | PSNR |
|---|---|---|---|---|
| 90 | 76,5% | 1,79 | 4,5 : 1 | 41,3 dB |
| 75 | 88,1% | 1,05 | 7,6 : 1 | 38,9 dB |
| 50 | 92,0% | 0,72 | 11,1 : 1 | 37,0 dB |
| 25 | 94,5% | 0,50 | 16,1 : 1 | 34,8 dB |
| 10 | 97,7% | 0,23 | 34,2 : 1 | 31,1 dB |

Sześć pierwszych współczynników AC w kolejności zygzaka niesie 82,6% energii zmienności bloków — to dlatego zerowanie większości współczynników prawie nie psuje obrazu. Rzeczywisty koder z kodowaniem serii zer i Huffmanem ma przepływność zbliżoną do tych oszacowań.

## Typowe pułapki

- **JPEG dla grafiki z tekstem i ostrymi krawędziami** (schematy, zrzuty ekranu) — dzwonienie i rozmyte barwy; właściwy jest PNG lub formaty bezstratne.
- **Wielokrotna kompresja JPEG** (edycja i zapis) — straty się kumulują.
- **Porównywanie jakości samym PSNR** — dwa obrazy o tym samym PSNR mogą wyglądać zupełnie inaczej.
- **Kwantyzacja chrominancji tak samo jak luminancji** — marnowanie bitów lub widoczne przebarwienia.
- **Zapomniany offset −128** przed DCT — ogromna składowa stała i zła kwantyzacja.

## Ćwiczenie komputerowe

Schemat JPEG: DCT bloków 8 × 8, kwantyzacja tablicą z parametrem jakości, oszacowanie przepływności i PSNR:

```python
import numpy as np
from scipy.fft import dctn, idctn

rng = np.random.default_rng(4)
N = 256
y, x = np.mgrid[0:N, 0:N]
img = 0.3 + 0.3 * x / N + 0.08 * np.sin(2 * np.pi * x / 23) * np.sin(2 * np.pi * y / 17)
img[(x - 90)**2 + (y - 100)**2 < 40**2] = 0.85
img[150:210, 140:230] = 0.15
img = np.clip(img + 0.01 * rng.standard_normal(img.shape), 0, 1) * 255     # 8 bitów

Q50 = np.array([[16, 11, 10, 16, 24, 40, 51, 61], [12, 12, 14, 19, 26, 58, 60, 55],
                [14, 13, 16, 24, 40, 57, 69, 56], [14, 17, 22, 29, 51, 87, 80, 62],
                [18, 22, 37, 56, 68, 109, 103, 77], [24, 35, 55, 64, 81, 104, 113, 92],
                [49, 64, 78, 87, 103, 121, 120, 101], [72, 92, 95, 98, 112, 100, 103, 99]])   # tablica luminancji JPEG

def tablica(jakosc):                                     # skalowanie jak w bibliotece IJG
    s = 5000 / jakosc if jakosc < 50 else 200 - 2 * jakosc
    return np.clip(np.floor((Q50 * s + 50) / 100), 1, 255)

bloki = (img - 128).reshape(N // 8, 8, N // 8, 8).transpose(0, 2, 1, 3)   # (32, 32, 8, 8)
C = dctn(bloki, axes=(2, 3), norm="ortho")

# Upakowanie energii: ile energii (bez składowej stałej) mieści się w 6 współczynnikach najniższych częstotliwości
idx_zz = sorted(((i, j) for i in range(8) for j in range(8)), key=lambda p: (p[0] + p[1], p[1] if (p[0] + p[1]) % 2 else p[0]))
E = np.array([np.sum(C[:, :, i, j]**2) for i, j in idx_zz])
print(f"energia AC w 6 pierwszych współczynnikach zygzaka: {100 * E[1:7].sum() / E[1:].sum():.1f}%")

def entropia(sym):
    _, n = np.unique(sym, return_counts=True)
    p = n / n.sum()
    return -np.sum(p * np.log2(p)) * len(sym)

for jakosc in (90, 75, 50, 25, 10):
    Q = tablica(jakosc)
    Cq = np.round(C / Q)
    rek = idctn(Cq * Q, axes=(2, 3), norm="ortho").transpose(0, 2, 1, 3).reshape(N, N) + 128
    mse = np.mean((np.clip(rek, 0, 255) - img)**2)
    dc = Cq[:, :, 0, 0].ravel()
    bity = entropia(np.diff(dc, prepend=0)) + entropia(Cq[:, :, :, :].reshape(-1, 64)[:, 1:].ravel())
    zera = np.mean(Cq.reshape(-1, 64)[:, 1:] == 0)
    print(f"jakość {jakosc:3d}: zerowych AC {100 * zera:4.1f}%, ok. {bity / N**2:.2f} b/piksel"
          f" (stopień kompresji {8 * N**2 / bity:4.1f}:1), PSNR {10 * np.log10(255**2 / mse):5.1f} dB")
```

Rozszerzenia: wyświetl obraz po kwantyzacji przy jakości 10 i znajdź artefakty blokowe i dzwonienie; dodaj prosty filtr odblokowujący (wygładzanie na granicach bloków tylko przy małych skokach) i porównaj PSNR; zastąp DCT transformatą falkową (np. Haara) na całym obrazie.

## Zadania

1. Dlaczego w kompresji obrazu stosuje się DCT, a nie DFT?
2. Skąd biorą się artefakty blokowe przy niskiej jakości?
3. Dlaczego tablica kwantyzacji ma większe wartości dla wysokich częstotliwości?
4. Obraz 8-bitowy skompresowano do 0,72 b/piksel. Jaki to stopień kompresji?
5. Który format wybierzesz dla schematu elektrycznego, a który dla zdjęcia płytki drukowanej?

<details>
<summary>Odpowiedzi</summary>

1. DCT odpowiada rozszerzeniu bloku przez symetryczne odbicie — brak sztucznej nieciągłości na brzegach (DFT zakłada okresowość, więc różnica lewego i prawego brzegu daje dużo wysokich częstotliwości); DCT ma rzeczywiste współczynniki i dla obrazów naturalnych lepiej skupia energię
2. Każdy blok jest kwantowany niezależnie; gdy zostaje tylko składowa stała i kilka współczynników, sąsiednie bloki mają różne przybliżone poziomy i na granicach pojawiają się skoki
3. Wzrok jest mniej czuły na błędy w drobnych szczegółach (wysokie częstotliwości przestrzenne), a współczynniki te mają małą energię — grubsza kwantyzacja zeruje je bez widocznej straty
4. $8/0\text{,}72 \approx 11\text{,}1 : 1$
5. Schemat — PNG (lub format wektorowy SVG/PDF): ostre linie i tekst bez artefaktów; zdjęcie płytki — JPEG (lub nowszy format stratny), który dobrze radzi sobie z gładkimi przejściami i teksturą
</details>

## Źródła

- [ITU-T T.81 — specyfikacja JPEG (PDF, W3C)](https://www.w3.org/Graphics/JPEG/itu-t81.pdf) — DCT, tablice kwantyzacji (aneks K), kodowanie Huffmana
- [Stanford EE368 Digital Image Processing — materiały wykładowe](https://web.stanford.edu/class/ee368/handouts.html) — kompresja obrazu
- [R. Szeliski — Computer Vision: Algorithms and Applications, wyd. 2](https://szeliski.org/Book) — transformaty obrazu
