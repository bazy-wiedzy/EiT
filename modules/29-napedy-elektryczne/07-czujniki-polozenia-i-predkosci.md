# 29.07 — Czujniki położenia i prędkości: enkodery, resolwery, pomiar prędkości

## Po co to jest

Regulacja położenia i prędkości jest tak dobra, jak pomiar, na którym się opiera. Serwonapęd robota wymaga rozdzielczości setnych części stopnia, FOC — kąta elektrycznego z dokładnością kilku stopni, sterowanie wózka widłowego — pewnego pomiaru przy prędkości bliskiej zeru. Ten temat obejmuje czujniki stosowane w napędach, dekodowanie ich sygnałów w mikrokontrolerze lub FPGA i — co często sprawia najwięcej kłopotów — wyznaczanie prędkości z impulsów.

## Teoria w pigułce

### Enkodery inkrementalne

- Tarcza optyczna lub magnetyczna, dwa kanały **A i B przesunięte o 90°** (kwadratura) + impuls zerowy Z raz na obrót. Kierunek wynika z kolejności zboczy (A wyprzedza B — w przód).
- Dekodowanie ×1, ×2, ×4: zliczanie wszystkich zboczy obu kanałów daje 4·PPR zliczeń na obrót (PPR — impulsy na obrót na kanał). Dekoder jako automat stanów: dozwolone przejścia ±1, przeskok o dwa stany = błąd (za wolne próbkowanie, zakłócenia).
- Mikrokontrolery mają sprzętowe dekodery kwadraturowe (tryb enkodera timera, QEI) z filtrami cyfrowymi; w przemyśle sygnały różnicowe RS-422 (odporność na zakłócenia, długie kable).
- **Enkodery sinusoidalne** (sin/cos 1 Vpp) — interpolacja kąta $\arctan(\sin/\cos)$ daje rozdzielczość tysiąckrotnie większą od liczby okresów.

### Enkodery absolutne

Podają pozycję bez bazowania po włączeniu: kod Graya (zmienia się jeden bit — brak błędnych odczytów na granicach), enkodery magnetyczne na jednym układzie (magnes na osi + czujniki Halla, 12–14 bitów, interfejsy SPI, SSI, BiSS-C, EnDat), wieloobrotowe (licznik obrotów z podtrzymaniem bateryjnym lub mechanizmem przekładni/Wieganda).

### Resolwer

Transformator obrotowy: uzwojenie wzbudzane sinusem (np. 10 kHz), dwa uzwojenia wyjściowe dają amplitudy $\sim\sin\theta$ i $\cos\theta$. Bardzo odporny (temperatura, wibracje, brak elektroniki w silniku) — standard w samochodach elektrycznych i lotnictwie. Przetwornik R/D (resolver-to-digital) śledzi kąt pętlą typu PLL ([25.07](../25-przetworniki-ac-ca-pll/07-petla-pll.md)).

### Czujniki Halla

Trzy cyfrowe czujniki w BLDC dają położenie z rozdzielczością 60° elektrycznych ([04](04-silnik-bldc.md)); do FOC interpoluje się kąt między zboczami przy znanej prędkości.

### Pomiar prędkości

- **Metoda M** (częstotliwościowa): liczba zliczeń $N$ w stałym oknie $T_w$, $n = 60N/(N_{obr}T_w)$. Rozdzielczość stała w obr/min: $60/(N_{obr}T_w)$ — dobra przy dużych prędkościach, fatalna przy małych.
- **Metoda T** (okresowa): czas między kolejnymi zliczeniami mierzony zegarem $f_{zeg}$; błąd kwantowania ±1 takt, względnie $f_{imp}/f_{zeg}$ — dobra przy małych prędkościach, gorsza przy dużych (i opóźnienie rośnie, gdy impulsy rzadkie).
- **Metoda M/T** — łączy obie: liczy pełne zliczenia w oknie i dokładny czas między pierwszym i ostatnim.
- **Obserwator/pętla śledząca** (PLL na kącie, filtr Kalmana) — estymuje prędkość i kąt jednocześnie, filtrując szum kwantowania; standard w napędach serwo.

## Przykład rozwiązany

Enkoder 1024 PPR (4096 zliczeń/obr), ruch 0,75 obrotu w przód i 0,25 wstecz: dekoder ×4 zlicza dokładnie 2048, bez błędów. Z 300 krótkimi zakłóceniami na kanale A: 2046 zliczeń i 1 błąd przejścia — pojedyncza szpilka jest kompensowana (+1 −1), chyba że wypadnie dokładnie na zboczu kanału B (przeskok o dwa stany).

| Prędkość | Metoda M (okno 1 ms): rozdzielczość | Metoda T (10 MHz): błąd kwantowania | Okres zliczeń |
|---|---|---|---|
| 1 obr/min | 14,65 obr/min (1465%) | 0,0007% | 14,6 ms |
| 100 obr/min | 14,65 obr/min (14,6%) | 0,068% | 0,146 ms |
| 1000 obr/min | 14,65 obr/min (1,46%) | 0,68% | 15 µs |
| 6000 obr/min | 14,65 obr/min (0,24%) | 4,1% | 2,4 µs |

Przy 1 obr/min metoda T jest dokładna, ale pomiar pojawia się co 14,6 ms — dla pętli prędkości z okresem 1 ms to zbyt rzadko; metoda M w oknie 1 ms zwraca zera i pojedyncze zliczenia.

## Typowe pułapki

- **Pomiar prędkości metodą M przy małych prędkościach** — prędkość „skacze” między 0 a 14,6 obr/min, pętla prędkości drga.
- **Programowe zliczanie zboczy w przerwaniach** przy dużych prędkościach — gubienie zliczeń; używa się sprzętowego dekodera.
- **Kable enkodera bez ekranu i sygnałów różnicowych** obok przewodów silnikowych z PWM — fałszywe zliczenia.
- **Brak bazowania** enkodera inkrementalnego — FOC z nieznanym kątem początkowym.
- **Odczyt enkodera absolutnego w chwili innej niż pomiar prądów** — opóźnienie kąta przy dużej prędkości daje błąd orientacji (kompensuje się ekstrapolacją $\theta + \omega\Delta t$).

## Ćwiczenie komputerowe

Dekoder kwadraturowy jako automat stanów (z zakłóceniami) oraz porównanie metod pomiaru prędkości M i T:

```python
import numpy as np

rng = np.random.default_rng(7)

# Dekoder kwadraturowy (x4): tablica przejść stanów (A,B) -> +1 / -1 / 0 / błąd
PRZEJSCIA = {(0, 2): +1, (2, 3): +1, (3, 1): +1, (1, 0): +1,     # A wyprzedza B o 90° = obrót w przód
             (2, 0): -1, (3, 2): -1, (1, 3): -1, (0, 1): -1}
def dekoduj(A, B):
    licznik, bledy = 0, 0
    poprz = A[0] * 2 + B[0]
    for a, b in zip(A[1:], B[1:]):
        s = a * 2 + b
        if s != poprz:
            if (poprz, s) in PRZEJSCIA: licznik += PRZEJSCIA[(poprz, s)]
            else: bledy += 1                   # przeskok o dwa stany: zbyt wolne próbkowanie lub zakłócenie
        poprz = s
    return licznik, bledy

PPR = 1024                                     # impulsy na obrót na kanał -> 4096 zliczeń na obrót
def sygnaly(kat_obr):
    faza = kat_obr * PPR * 2 * np.pi
    return (np.sin(faza) > 0).astype(int), (np.sin(faza - np.pi/2) > 0).astype(int)
# ruch: 0,75 obrotu w przód, potem 0,25 obrotu wstecz
kat = np.concatenate([np.linspace(0, 0.75, 200_000), np.linspace(0.75, 0.5, 70_000)])
A, B = sygnaly(kat)
c, e = dekoduj(A, B)
print(f"zliczenia {c} (oczekiwane {0.5 * 4 * PPR:.0f}), błędy przejść {e}")
# zakłócenia: krótkie szpilki na kanale A — dekoder x4 je kompensuje (+1 -1), o ile nie przeskoczy stanów
A2 = A.copy(); idx = rng.choice(len(A2) - 2, 300, replace=False); A2[idx] ^= 1
print(f"z 300 jednopróbkowymi szpilkami na A: zliczenia {dekoduj(A2, B)[0]}, błędy {dekoduj(A2, B)[1]}")

# Pomiar prędkości: metoda M (liczba impulsów w oknie T) i metoda T (czas między impulsami, zegar 10 MHz)
Tw, f_zeg, N = 1e-3, 10e6, 4 * PPR
print("prędkość [obr/min] | metoda M (okno 1 ms): rozdzielczość | metoda T (zegar 10 MHz): błąd kwantowania")
for obr in (1, 10, 100, 1000, 6000):
    f_imp = obr / 60 * N                       # zliczenia na sekundę
    rozdz_M = 60 / (N * Tw)                    # jedno zliczenie w oknie odpowiada tylu obr/min
    tik = f_zeg / f_imp                        # takty zegara między zliczeniami
    blad_T = 1 / tik * 100                     # ±1 takt
    print(f"{obr:17d} | {rozdz_M:6.2f} obr/min = {rozdz_M / obr * 100:8.2f}% | "
          f"{blad_T:8.4f}% (okres {1e3 / f_imp:8.3f} ms)")
```

Rozszerzenia: zaimplementuj metodę M/T i porównaj błąd w całym zakresie prędkości; zbuduj pętlę śledzącą (PLL) kąta z sygnałów sin/cos resolwera z szumem i wyznacz jej pasmo; dodaj filtr cyfrowy (głosowanie z 3 próbek) przed dekoderem i sprawdź odporność na zakłócenia.

## Zadania

1. Enkoder ma 2500 PPR. Ile zliczeń na obrót daje dekodowanie ×4 i jaka jest rozdzielczość kątowa?
2. Ten enkoder na wale obracającym się z prędkością 3000 obr/min — z jaką częstotliwością przychodzą zliczenia ×4? Czy programowe zliczanie w przerwaniach to dobry pomysł?
3. Dlaczego enkodery absolutne używają kodu Graya?
4. W jakim zakresie prędkości lepsza jest metoda M, a w jakim metoda T? Dlaczego?
5. Do czego służy impuls Z enkodera inkrementalnego?

<details>
<summary>Odpowiedzi</summary>

1. 10 000 zliczeń/obr, $0\text{,}036°$
2. $3000/60\cdot 10\,000 = 500\,000$ zliczeń/s (500 kHz) — przerwanie co 2 µs obciążyłoby lub zablokowało procesor; trzeba użyć sprzętowego dekodera kwadraturowego
3. Sąsiednie pozycje różnią się jednym bitem, więc odczyt na granicy dwóch pozycji daje jedną z nich, a nie przypadkową wartość (jak przy kodzie binarnym, gdy kilka bitów zmienia się niejednocześnie)
4. Metoda M — przy dużych prędkościach (dużo zliczeń w oknie, stała rozdzielczość w obr/min staje się względnie mała); metoda T — przy małych prędkościach (długi okres mierzony wieloma taktami zegara, mały błąd względny)
5. Do bazowania: wyznacza raz na obrót znaną pozycję odniesienia (zerowanie licznika, wykrywanie zgubionych zliczeń)
</details>

## Źródła

- [MIT 6.685 Electric Machines](https://ocw.mit.edu/courses/6-685-electric-machines-fall-2013) — resolwery i czujniki w maszynach
- [SimpleFOC — dokumentacja czujników położenia](https://docs.simplefoc.com/) — enkodery, czujniki magnetyczne, czujniki Halla w praktyce
- [Analog Devices — Data Conversion Handbook](https://www.analog.com/en/resources/technical-books/data-conversion-handbook.html) — przetworniki położenia, w tym resolver-to-digital
- [09.03 Timery i PWM](../09-mikrokontrolery-embedded/03-timery-i-pwm.md) — tryb enkodera timera
