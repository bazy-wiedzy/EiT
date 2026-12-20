# 27.02 — Filtracja obrazu: splot, wygładzanie, krawędzie

## Po co to jest

Prawie każdy algorytm wizyjny zaczyna od filtracji: usunięcia szumu czujnika, wyostrzenia, wydobycia krawędzi, które opisują kształt obiektów. To bezpośrednie przeniesienie filtrów FIR ([07.04](../07-cps-dsp/04-filtry-fir.md)) na dwa wymiary — z jedną nowością: filtry nieliniowe (mediana), które w obrazach często działają lepiej niż jakikolwiek filtr liniowy. Te same operacje realizuje się w procesorach obrazu w kamerach, w FPGA i w GPU.

## Teoria w pigułce

### Splot 2D

$$g[m, n] = \sum_{k}\sum_{l}h[k, l]\,f[m - k, n - l]$$

Maska (jądro) $h$ o rozmiarze $K \times K$ kosztuje $K^2$ mnożeń na piksel. **Filtr separowalny** ($h[k, l] = h_1[k]h_2[l]$, np. Gauss) — dwa przebiegi 1D, $2K$ mnożeń. Duże maski — przez FFT. Na brzegach obrazu trzeba założyć wartości (odbicie, powielenie, zera).

### Wygładzanie i odszumianie

| Filtr | Działanie | Kiedy |
|---|---|---|
| Średnia $K \times K$ | Dolnoprzepustowy, prosty | Szybkie wygładzanie, słaba charakterystyka (listki) |
| Gauss ($\sigma$) | Dolnoprzepustowy, gładka charakterystyka, separowalny | Szum gaussowski, przed detekcją krawędzi i zmniejszaniem obrazu |
| Mediana | Nieliniowy, wybiera wartość środkową | Szum impulsowy („sól i pieprz”), zachowuje krawędzie |
| Dwustronny (bilateral), nieliniowe uśrednianie | Wygładza, ale nie przez krawędzie | Odszumianie zdjęć z zachowaniem szczegółów |

### Krawędzie

Krawędź to duży gradient jasności. **Operator Sobela** — pochodna w jednym kierunku połączona z wygładzaniem w drugim:

$$G_x = \begin{bmatrix}-1 & 0 & 1\\ -2 & 0 & 2\\ -1 & 0 & 1\end{bmatrix},\qquad \lvert\nabla f\rvert = \sqrt{G_x^2 + G_y^2},\quad \theta = \mathrm{atan2}(G_y, G_x).$$

Pochodna wzmacnia szum, więc przed nią wygładza się obraz. **Detektor Canny'ego**: Gauss → gradient → tłumienie niemaksymalnych wartości (cienkie krawędzie) → podwójny próg z histerezą. Laplasjan (druga pochodna) — przejścia przez zero. **Wyostrzanie** (unsharp mask): $f + \alpha(f - f_{rozmyte})$.

### Dziedzina częstotliwości

FFT 2D pokazuje widmo przestrzenne: niskie częstotliwości to łagodne zmiany, wysokie — krawędzie i szum; okresowe zakłócenia (np. z matrycy, siatki rastra) to wyraźne prążki, które usuwa się filtrem zaporowym.

## Przykład rozwiązany

Obraz z gradientem, kołem i prostokątem; dwa rodzaje szumu:

| Filtr | szum gaussowski ($\sigma = 0\text{,}05$) | sól i pieprz (10% pikseli) |
|---|---|---|
| bez filtracji | 26,1 dB | 15,5 dB |
| średnia 3 × 3 | 31,8 dB | 24,1 dB |
| Gauss $\sigma = 1$ | 32,6 dB | 25,2 dB |
| mediana 3 × 3 | 33,5 dB | 38,0 dB |

Przy szumie impulsowym mediana wygrywa o 13 dB — filtry liniowe „rozmazują” każdy impuls na sąsiednie piksele. (Przy szumie gaussowskim mediana też wypadła dobrze, bo obraz składa się z płaskich obszarów — na zdjęciach z drobną teksturą Gauss bywa lepszy.)

**Sobel:** na obrazie zaszumionym 2217 wykrytych pikseli krawędzi, z czego 990 fałszywych; po filtrze Gaussa 1741 wykrytych, 0 fałszywych (wzorcowe krawędzie: 1232 piksele; wygładzanie poszerza krawędź, ale usuwa fałszywe detekcje).

## Typowe pułapki

- **Detekcja krawędzi bez wygładzania** — szum daje tysiące fałszywych krawędzi.
- **Filtr średniej przy szumie impulsowym** — rozmazane plamy zamiast usunięcia zakłóceń.
- **Nieobsłużone brzegi obrazu** — ciemna ramka lub fałszywe krawędzie przy brzegach.
- **Przepełnienie przy liczbach całkowitych** (obraz 8-bitowy i ujemne wartości Sobela) — obcięte gradienty; licz w typie ze znakiem lub zmiennoprzecinkowym.
- **Zmniejszanie obrazu bez filtru dolnoprzepustowego** — aliasing (mora, schodki).

## Ćwiczenie komputerowe

Odszumianie filtrami liniowymi i medianą oraz detekcja krawędzi operatorem Sobela z wygładzaniem i bez:

```python
import numpy as np
from scipy import ndimage

rng = np.random.default_rng(2)
N = 256
y, x = np.mgrid[0:N, 0:N]
img = 0.3 + 0.3 * x / N                                   # gradient
img[(x - 90)**2 + (y - 100)**2 < 40**2] = 0.9             # jasne koło
img[150:210, 140:230] = 0.1                               # ciemny prostokąt

def psnr(a, b):
    return 10 * np.log10(1.0 / np.mean((a - b)**2))

gauss = np.clip(img + 0.05 * rng.standard_normal(img.shape), 0, 1)
sol = img.copy()
m = rng.random(img.shape)
sol[m < 0.05] = 0.0; sol[m > 0.95] = 1.0                  # szum „sól i pieprz” (10% pikseli)

filtry = {
    "bez filtracji": lambda a: a,
    "średnia 3x3": lambda a: ndimage.uniform_filter(a, 3),
    "Gauss sigma = 1": lambda a: ndimage.gaussian_filter(a, 1.0),
    "mediana 3x3": lambda a: ndimage.median_filter(a, 3),
}
print("PSNR [dB]               szum gaussowski   sól i pieprz")
for nazwa, f in filtry.items():
    print(f"{nazwa:22s} {psnr(img, f(gauss)):12.1f} {psnr(img, f(sol)):14.1f}")

# Wykrywanie krawędzi: operator Sobela, próg na module gradientu
def krawedzie(a, prog):
    gx = ndimage.sobel(a, axis=1); gy = ndimage.sobel(a, axis=0)
    return np.hypot(gx, gy) > prog

prawda = krawedzie(img, 0.5)                              # krawędzie obrazu bez szumu
for nazwa, a in (("obraz zaszumiony", gauss), ("po filtrze Gaussa", ndimage.gaussian_filter(gauss, 1.0))):
    k = krawedzie(a, 0.5)
    tp = np.sum(k & ndimage.binary_dilation(prawda))      # trafienia z tolerancją 1 piksela
    print(f"Sobel na: {nazwa:18s}: wykrytych pikseli {k.sum():5d}, w tym trafionych {tp:5d}, fałszywych {k.sum() - tp:5d}"
          f" (krawędzie wzorcowe: {prawda.sum()})")
```

Rozszerzenia: zaimplementuj splot 2D samodzielnie (pętle lub `numpy.lib.stride_tricks`) i porównaj z `ndimage.convolve`; dodaj do obrazu okresowe zakłócenie (sinusoidę) i usuń je filtrem zaporowym w dziedzinie FFT 2D; zaimplementuj tłumienie niemaksymalnych wartości z detektora Canny'ego.

## Zadania

1. Ile mnożeń na piksel wymaga filtr Gaussa 5 × 5 zrealizowany wprost, a ile jako separowalny?
2. Dlaczego mediana usuwa szum impulsowy, nie rozmywając krawędzi?
3. Co przybliża maska Sobela $G_x$ i dlaczego ma wagi 1, 2, 1?
4. Dlaczego w przykładzie po filtrze Gaussa wykryto więcej trafnych pikseli krawędzi niż wzorcowych?
5. Kiedy splot przez FFT jest szybszy od bezpośredniego?

<details>
<summary>Odpowiedzi</summary>

1. 25 wprost, 10 jako dwa przebiegi 1D (5 + 5)
2. Pojedynczy impuls jest wartością skrajną w oknie i nigdy nie zostaje wybrany jako środkowa; przy krawędzi większość okna leży po jednej stronie i mediana przyjmuje wartość tej strony — krawędź pozostaje ostra
3. Pochodną poziomą (różnica kolumn prawej i lewej) połączoną z wygładzaniem pionowym wagami dwumianowymi 1–2–1 (przybliżenie Gaussa), co zmniejsza wrażliwość na szum
4. Wygładzanie poszerza krawędź — moduł gradientu przekracza próg w pasie szerszym o piksel lub dwa; piksele te leżą jednak w tolerancji 1 piksela od krawędzi wzorcowej, więc są liczone jako trafne
5. Dla dużych masek: koszt bezpośredni rośnie jak $K^2$ na piksel, przez FFT jak $\log N$ — zwykle opłaca się od mask rzędu 10 × 10 – 15 × 15 wzwyż
</details>

## Źródła

- [R. Szeliski — Computer Vision: Algorithms and Applications, wyd. 2](https://szeliski.org/Book) — rozdz. 3 (przetwarzanie obrazu: filtry liniowe i nieliniowe, krawędzie)
- [MIT 6.801 Machine Vision (2020)](https://ocw.mit.edu/courses/6-801-machine-vision-fall-2020) — przetwarzanie obrazów binarnych i filtracja
- [Stanford EE368 Digital Image Processing — materiały wykładowe](https://web.stanford.edu/class/ee368/handouts.html)
- [07.04 Filtry FIR](../07-cps-dsp/04-filtry-fir.md)
