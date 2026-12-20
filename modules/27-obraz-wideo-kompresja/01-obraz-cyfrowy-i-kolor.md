# 27.01 — Obraz cyfrowy, kolor i przestrzenie barw

## Po co to jest

Kamera w telefonie, czujnik wizyjny na linii produkcyjnej, kamera samochodowa, telewizja i wideokonferencja zaczynają od tego samego: światło zamienione na macierz liczb. Od tego, jak próbkuje się przestrzeń i jasność, jak reprezentuje się kolor i jak koduje jasność (gamma), zależy jakość, ilość danych i to, ile da się bezkarnie odrzucić. Podpróbkowanie chrominancji 4:2:0 to pierwsza i najtańsza „kompresja” w niemal każdym systemie wideo.

## Teoria w pigułce

### Obraz jako sygnał 2D

- **Próbkowanie przestrzenne:** siatka pikseli; twierdzenie o próbkowaniu działa w dwóch wymiarach — drobne wzory powyżej częstotliwości Nyquista dają **mory** (aliasing przestrzenny). W aparatach zapobiega mu filtr optyczny lub ograniczona ostrość obiektywu.
- **Kwantyzacja jasności:** zwykle 8 bitów na kanał (256 poziomów), w HDR i obrazowaniu naukowym 10–16 bitów.
- **Matryca Bayera:** czujnik ma jeden filtr barwny na piksel (wzór RGGB); pełny kolor odtwarza się interpolacją (demozaikowanie).

### Przestrzenie barw

- **RGB** — trzy składowe odpowiadające czopkom; liniowe (proporcjonalne do światła) lub z korekcją gamma (sRGB).
- **YCbCr** — luminancja $Y$ i dwie różnice barw. Według ITU-R BT.601: $Y = 0\text{,}299R + 0\text{,}587G + 0\text{,}114B$; $C_b$ i $C_r$ to przeskalowane $B - Y$ i $R - Y$ (BT.709 i BT.2020 mają inne współczynniki).
- **HSV/HSL, Lab** — do segmentacji po kolorze i do pomiarów różnic barw.

Oko jest znacznie mniej czułe na szczegóły chrominancji niż luminancji — stąd **podpróbkowanie chrominancji**:

| Format | Chrominancja | Dane względem 4:4:4 |
|---|---|---|
| 4:4:4 | pełna | 100% |
| 4:2:2 | co druga kolumna | 67% |
| 4:2:0 | co druga kolumna i co drugi wiersz | 50% |

### Korekcja gamma

Wartości zapisuje się jako $V = L^{1/\gamma}$ ($\gamma \approx 2\text{,}2$; sRGB ma odcinek liniowy przy zerze). Wzrok jest wrażliwy na względne zmiany jasności, więc kodowanie nieliniowe przydziela więcej poziomów ciemnym tonom. Przetwarzanie fizyczne (mieszanie, skalowanie, filtracja) powinno się wykonywać na wartościach liniowych.

## Przykład rozwiązany

Syntetyczny obraz RGB 256 × 256 (gradient, czerwone koło, niebieski prostokąt, drobne paski):

| Wariant | Dane względem RGB | PSNR luminancji | PSNR w RGB |
|---|---|---|---|
| 4:2:0 | 50% | bez strat | 25,0 dB |
| chrominancja 4 × 4 | 38% | bez strat | 23,0 dB |
| luminancja 2 × 2 (porównanie) | 75% | 24,8 dB | 24,8 dB |

Podpróbkowanie chrominancji oszczędza połowę danych i w ogóle nie dotyka luminancji, czyli ostrości, na którą oko jest najbardziej czułe; błąd w RGB pochodzi z rozmycia barw na ostrych, nasyconych krawędziach. Podpróbkowanie luminancji przy mniejszej oszczędności niszczy ostrość.

**Gamma:** przy 8 bitach średni względny błąd jasności w cieniach (poniżej 5% bieli) wynosi 8,6% przy kodowaniu liniowym i tylko 1,4% z korekcją gamma — dlatego obrazy 8-bitowe zawsze przechowuje się po korekcji gamma.

## Typowe pułapki

- **Filtracja, skalowanie lub uśrednianie na wartościach z korekcją gamma** — ciemne krawędzie, zła jasność mieszanych kolorów.
- **Mylenie BT.601 z BT.709** przy konwersji — przesunięte barwy (szczególnie zieleń i czerwień).
- **Zakres ograniczony (16–235) i pełny (0–255)** pomylone — wyprane albo przepalone obrazy.
- **Podpróbkowanie chrominancji w grafice z cienkim kolorowym tekstem** (zrzuty ekranu) — rozmyte kolorowe litery; tam stosuje się 4:4:4.
- **Mora na drobnych wzorach** przy zmniejszaniu obrazu bez filtru dolnoprzepustowego.

## Ćwiczenie komputerowe

Konwersja RGB ↔ YCbCr, podpróbkowanie chrominancji i luminancji, wpływ korekcji gamma na kwantyzację:

```python
import numpy as np

# Syntetyczny obraz RGB 256x256: gradient tła, kolorowe figury i drobna tekstura
N = 256
y, x = np.mgrid[0:N, 0:N] / N
R = 0.2 + 0.6 * x
G = 0.3 + 0.4 * y
B = 0.5 + 0.3 * np.sin(2 * np.pi * 3 * x)
kolo = (x - 0.35)**2 + (y - 0.4)**2 < 0.15**2
R[kolo], G[kolo], B[kolo] = 0.9, 0.1, 0.1                   # czerwone koło
pros = (x > 0.55) & (x < 0.85) & (y > 0.55) & (y < 0.8)
R[pros], G[pros], B[pros] = 0.1, 0.2, 0.9                   # niebieski prostokąt
paski = (y > 0.85)
G[paski] = 0.5 + 0.4 * np.sign(np.sin(2 * np.pi * 32 * x[paski]))   # drobne pionowe paski (krawędzie)
rgb = np.clip(np.stack([R, G, B], -1), 0, 1)

# Konwersja RGB -> YCbCr (ITU-R BT.601, pełny zakres)
M = np.array([[0.299, 0.587, 0.114],
              [-0.168736, -0.331264, 0.5],
              [0.5, -0.418688, -0.081312]])
ycc = rgb @ M.T
ycc[..., 1:] += 0.5
odwr = np.linalg.inv(M)

def do_rgb(ycc):
    t = ycc.copy(); t[..., 1:] -= 0.5
    return np.clip(t @ odwr.T, 0, 1)

def psnr(a, b):
    return 10 * np.log10(1.0 / np.mean((a - b)**2))

# Podpróbkowanie chrominancji 4:2:0 (średnia z bloku 2x2) i odtworzenie przez powielenie
def podprobkuj(c, k):
    m = c.reshape(N // k, k, N // k, k).mean(axis=(1, 3))
    return np.repeat(np.repeat(m, k, 0), k, 1)

def ocen(t):
    """PSNR luminancji (ostrość, na którą oko jest czułe) i PSNR w RGB po odtworzeniu."""
    py = psnr(ycc[..., 0], t[..., 0]) if np.any(t[..., 0] != ycc[..., 0]) else np.inf
    return py, psnr(rgb, do_rgb(t))

for nazwa, k in (("4:2:0 (chrominancja 2x2)", 2), ("chrominancja 4x4", 4)):
    t = ycc.copy()
    t[..., 1] = podprobkuj(t[..., 1], k); t[..., 2] = podprobkuj(t[..., 2], k)
    dane = 1 + 2 / k**2
    py, prgb = ocen(t)
    print(f"{nazwa:28s}: {dane:.2f} kanału/piksel ({dane / 3 * 100:3.0f}% danych RGB), PSNR luminancji {py:5.1f} dB, PSNR RGB {prgb:5.1f} dB")

# Te same oszczędności, ale kosztem luminancji: Y podpróbkowane 2x2, chrominancja pełna
t = ycc.copy(); t[..., 0] = podprobkuj(t[..., 0], 2)
py, prgb = ocen(t)
print(f"{'luminancja 2x2 (porównanie)':28s}: 2.25 kanału/piksel ( 75% danych RGB), PSNR luminancji {py:5.1f} dB, PSNR RGB {prgb:5.1f} dB")

# Korekcja gamma: 8-bitowa kwantyzacja liniowa vs po gamma 2,2 — błąd względny w ciemnych tonach
L = np.linspace(0.001, 1, 100_000)
for nazwa, kod, dekod in (("liniowo", lambda v: v, lambda v: v),
                          ("z gamma 1/2,2", lambda v: v**(1 / 2.2), lambda v: v**2.2)):
    q = dekod(np.round(kod(L) * 255) / 255)
    ciemne = L < 0.05
    blad = np.abs(q[ciemne] - L[ciemne]) / L[ciemne]
    print(f"8 bitów {nazwa:14s}: średni błąd względny jasności w cieniach (L < 5%) {100 * blad.mean():5.1f}%")
```

Rozszerzenia: wczytaj zdjęcie (np. `matplotlib.image.imread`) i powtórz analizę; zasymuluj matrycę Bayera (zostaw jeden kanał na piksel) i najprostsze demozaikowanie interpolacją dwuliniową — znajdź miejsca, gdzie powstają kolorowe artefakty.

## Zadania

1. Ile danych zajmuje jedna nieskompresowana klatka 1920 × 1080 RGB 8 bitów, a ile strumień 30 klatek/s?
2. Ile danych oszczędza format 4:2:0 w porównaniu z 4:4:4?
3. Ile wynosi luminancja $Y$ (BT.601) czystej czerwieni (1, 0, 0) i czystej zieleni (0, 1, 0)? Co to mówi o wzroku?
4. Dlaczego obrazy 8-bitowe przechowuje się po korekcji gamma?
5. Na czym polega demozaikowanie i dlaczego jest potrzebne?

<details>
<summary>Odpowiedzi</summary>

1. $1920\cdot 1080\cdot 3 = 6\text{,}22$ MB na klatkę; $\cdot 8\cdot 30 \approx 1\text{,}49$ Gb/s (w 4:2:0 połowa: 0,75 Gb/s)
2. 50% (1,5 zamiast 3 próbek na piksel)
3. 0,299 i 0,587 — zieleń wydaje się prawie dwa razy jaśniejsza od czerwieni o tej samej mocy; współczynniki odpowiadają czułości wzroku na poszczególne barwy
4. Wzrok rozróżnia względne zmiany jasności; kodowanie liniowe marnuje poziomy w jasnych partiach i ma za mało poziomów w cieniach (widoczne pasma); po korekcji gamma poziomy są rozłożone równomierniej względem percepcji
5. Czujnik z matrycą Bayera mierzy tylko jedną barwę w każdym pikselu; brakujące dwie składowe interpoluje się z sąsiednich pikseli, by uzyskać pełny obraz RGB
</details>

## Źródła

- [R. Szeliski — Computer Vision: Algorithms and Applications, wyd. 2 (darmowy PDF do użytku osobistego)](https://szeliski.org/Book) — rozdz. 2 (powstawanie obrazu, kolor, gamma)
- [Stanford EE368 Digital Image Processing — materiały wykładowe](https://web.stanford.edu/class/ee368/handouts.html)
- [22.08 Czujniki optyczne i obrazowe](../22-optoelektronika-fotonika/08-czujniki-optyczne-i-obrazowe.md)
- [06.06 Próbkowanie](../06-sygnaly-i-systemy/06-probkowanie.md)
