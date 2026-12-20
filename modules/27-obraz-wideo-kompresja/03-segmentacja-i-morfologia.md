# 27.03 — Segmentacja, morfologia i pomiary obiektów

## Po co to jest

Wizja maszynowa w przemyśle rzadko potrzebuje sieci neuronowych: policzyć elementy na taśmie, zmierzyć średnicę otworu, sprawdzić obecność kondensatora na płytce, odczytać poziom cieczy, znaleźć pęknięcie. Wystarcza dobrze zrobiona segmentacja (oddzielenie obiektów od tła), morfologia matematyczna (czyszczenie masek) i analiza składowych spójnych. Te same kroki stosuje się w mikroskopii, kontroli jakości druku i w przygotowaniu danych dla uczenia maszynowego.

## Teoria w pigułce

### Progowanie

- **Próg stały** — tylko przy kontrolowanym oświetleniu.
- **Metoda Otsu** — próg maksymalizujący wariancję międzyklasową histogramu $\sigma_B^2(t) = w_0(t)w_1(t)\,[\mu_0(t) - \mu_1(t)]^2$; działa dobrze dla histogramu dwumodalnego.
- **Progowanie lokalne/adaptacyjne** — próg zależny od otoczenia piksela; przy nierównym oświetleniu.
- **Korekcja tła** — odjęcie tła oszacowanego otwarciem morfologicznym dużym elementem (top-hat) lub silnym rozmyciem.

### Morfologia matematyczna (obraz binarny, element strukturalny $S$)

| Operacja | Działanie | Zastosowanie |
|---|---|---|
| Erozja | Piksel zostaje, jeśli $S$ mieści się w obiekcie | Usuwa drobne obiekty, rozdziela stykające się |
| Dylatacja | Piksel dodany, jeśli $S$ dotyka obiektu | Wypełnia dziury, łączy fragmenty |
| Otwarcie (erozja + dylatacja) | Usuwa elementy mniejsze od $S$, kształt reszty prawie bez zmian | Usuwanie szumu z maski |
| Zamknięcie (dylatacja + erozja) | Wypełnia dziury i szczeliny mniejsze od $S$ | Łatanie obiektów |
| Top-hat (obraz − otwarcie) | Wydobywa jasne detale mniejsze od $S$ | Korekcja nierównego tła |

Wersje dla obrazów w odcieniach szarości: minimum i maksimum w oknie.

### Składowe spójne i pomiary

Etykietowanie (sąsiedztwo 4- lub 8-spójne) nadaje każdemu obiektowi numer; dla każdego liczy się pole, środek ciężkości, prostokąt otaczający, obwód, momenty, orientację, średnicę równoważną $d = \sqrt{4A/\pi}$. Filtrowanie po polu usuwa pozostałości szumu. Obiekty stykające się rozdziela transformata odległości + segmentacja wododziałowa (watershed).

## Przykład rozwiązany

„Preparat” 400 × 400 z 40 okrągłymi obiektami (promień 6–12 px), oświetlenie rosnące od lewej do prawej, szum:

| Metoda | obiektów o polu ≥ 30 px | wszystkich składowych | IoU z maską wzorcową |
|---|---|---|---|
| próg Otsu na surowym obrazie | 51 z 40 | 4068 | 0,162 |
| korekcja tła (top-hat 41 × 41) + Otsu | 40 z 40 | 99 | 0,994 |
| + otwarcie 3 × 3 | 40 z 40 | 40 | 0,997 |

Bez korekcji tła jeden próg nie może jednocześnie oddzielić obiektów po ciemnej stronie i tła po jasnej (IoU 0,16 — maska to w dużej części tło). Korekcja tła rozwiązuje problem; otwarcie usuwa 59 drobnych składowych powstałych z szumu.

## Typowe pułapki

- **Stały próg przy zmiennym oświetleniu** — wynik zależy od pory dnia i zestarzenia lampy; najpierw popraw oświetlenie (to element systemu wizyjnego), potem algorytm.
- **Element strukturalny top-hat mniejszy niż obiekty** — obiekty są traktowane jako tło i znikają.
- **Zbyt duże otwarcie** — znikają małe obiekty i zmieniają się wymiary.
- **Pomiar w pikselach bez kalibracji** — trzeba znać skalę (mm/piksel) i zniekształcenia obiektywu.
- **Stykające się obiekty liczone jako jeden** — potrzebna transformata odległości i watershed.

## Ćwiczenie komputerowe

Progowanie Otsu, korekcja tła top-hat, otwarcie i liczenie obiektów:

```python
import numpy as np
from scipy import ndimage

rng = np.random.default_rng(3)
N = 400
y, x = np.mgrid[0:N, 0:N]

# „Preparat”: 40 okrągłych obiektów (komórki, ziarna, elementy na taśmie) o różnej wielkości
obiekty = []
while len(obiekty) < 40:
    cx, cy, r = rng.uniform(20, N - 20), rng.uniform(20, N - 20), rng.uniform(6, 12)
    if all((cx - a)**2 + (cy - b)**2 > (r + c + 4)**2 for a, b, c in obiekty):
        obiekty.append((cx, cy, r))
maska_prawdziwa = np.zeros((N, N), bool)
for cx, cy, r in obiekty:
    maska_prawdziwa |= (x - cx)**2 + (y - cy)**2 < r**2
oswietlenie = 0.25 + 0.35 * x / N                       # nierównomierne oświetlenie
img = oswietlenie + 0.35 * maska_prawdziwa + 0.05 * rng.standard_normal((N, N))

def otsu(a, bins=256):
    h, kraw = np.histogram(a, bins)
    p = h / h.sum(); srodki = (kraw[:-1] + kraw[1:]) / 2
    w0 = np.cumsum(p); m0 = np.cumsum(p * srodki); mt = m0[-1]
    sigma_b = (mt * w0 - m0)**2 / (w0 * (1 - w0) + 1e-12)   # wariancja międzyklasowa
    return srodki[np.argmax(sigma_b)]

def policz(maska, min_pole=30):
    etykiety, n = ndimage.label(maska)
    pola = ndimage.sum(maska, etykiety, range(1, n + 1))
    return int(np.sum(pola >= min_pole)), n

warianty = {}
t = otsu(img)
warianty["próg Otsu na surowym obrazie"] = img > t
tlo = ndimage.grey_opening(img, size=(41, 41))           # tło: otwarcie elementem większym niż obiekty (top-hat)
korekta = img - tlo
t2 = otsu(korekta)
warianty["korekcja tła (top-hat) + Otsu"] = korekta > t2
warianty["korekcja tła + Otsu + otwarcie 3x3"] = ndimage.binary_opening(korekta > t2, np.ones((3, 3)))
for nazwa, m in warianty.items():
    n_ok, n_wszystkie = policz(m)
    iou = np.sum(m & maska_prawdziwa) / np.sum(m | maska_prawdziwa)
    print(f"{nazwa:38s}: obiektów (pole >= 30 px) {n_ok:3d} z 40, wszystkich składowych {n_wszystkie:4d}, IoU {iou:.3f}")
```

Rozszerzenia: zmierz dla każdego obiektu pole i średnicę równoważną (`ndimage.sum`, `ndimage.center_of_mass`) i porównaj z prawdziwymi promieniami; dodaj stykające się obiekty i rozdziel je transformatą odległości (`ndimage.distance_transform_edt`) z wyszukiwaniem maksimów; sfotografuj monety na kartce i policz je tym samym programem.

## Zadania

1. Jakie kryterium optymalizuje metoda Otsu?
2. Czym różni się otwarcie od zamknięcia i do czego służy każde z nich?
3. Dlaczego element strukturalny do korekcji tła musi być większy od obiektów?
4. Dwa obiekty stykają się tylko narożnikami pikseli. Ile składowych da etykietowanie 4-spójne, a ile 8-spójne?
5. Obiekt ma pole 314 pikseli przy skali 0,05 mm/piksel. Jaka jest jego średnica równoważna w milimetrach?

<details>
<summary>Odpowiedzi</summary>

1. Maksymalizuje wariancję międzyklasową (co jest równoważne minimalizacji sumy wariancji wewnątrz klas tła i obiektów)
2. Otwarcie (erozja, potem dylatacja) usuwa drobne jasne elementy i cienkie połączenia; zamknięcie (dylatacja, potem erozja) wypełnia drobne dziury i szczeliny; oba zachowują w przybliżeniu kształt i rozmiar większych obiektów
3. Otwarcie usuwa wszystko, w czym element się nie mieści — jeśli jest większy od obiektów, wynik otwarcia zawiera tylko tło (wolnozmienne oświetlenie), które można odjąć; mniejszy element zostawiłby obiekty w „tle” i odjąłby je
4. 4-spójne: dwie składowe (styk narożnikami nie łączy); 8-spójne: jedną
5. $d = \sqrt{4\cdot 314/\pi} = 20$ pikseli → $20\cdot 0\text{,}05 = 1\text{,}0$ mm
</details>

## Źródła

- [R. Szeliski — Computer Vision: Algorithms and Applications, wyd. 2](https://szeliski.org/Book) — rozdz. 3 (progowanie, morfologia, składowe spójne)
- [MIT 6.801 Machine Vision (2020)](https://ocw.mit.edu/courses/6-801-machine-vision-fall-2020) — obrazy binarne, momenty, pomiary
- [Stanford EE368 Digital Image Processing — materiały wykładowe](https://web.stanford.edu/class/ee368/handouts.html)
