# M12.08 — Projektowanie i obliczenia fotoniczne

> ścieżka magisterska (II stopień)

## Po co to jest

Projektowanie układu fotonicznego przypomina projektowanie układu scalonego: biblioteka elementów z PDK, schemat, symulacja obwodu, topografia (layout), sprawdzenie reguł i wysłanie do fabryki — z tą różnicą, że elementy są bardzo wrażliwe na wymiary i temperaturę. Ten temat pokazuje przepływ projektowy z otwartymi narzędziami i wpływ tolerancji produkcyjnych, a na przykładzie siatek interferometrów (programowalnych układów do mnożenia macierzy przez wektor) — jak fotonika wchodzi w obliczenia dla sieci neuronowych ([M11.07](../M11-akceleratory-ai-w-sprzecie/07-obliczenia-w-pamieci-i-analogowe.md)).

## Teoria w pigułce

### Przepływ projektowy

1. **PDK** (*process design kit*) — warstwy, reguły projektowe, biblioteka sprawdzonych elementów (falowody, sprzęgacze siatkowe, Y-branch, sprzęgacze kierunkowe, modulatory, detektory, grzejniki) z modelami kompaktowymi (macierze S w funkcji długości fali).
2. **Symulacja elementów** — solvery modów (FDE/FEM), FDTD i EME dla nowych struktur; wynik: macierze S.
3. **Symulacja obwodu** — łączenie macierzy S elementów (jak w symulatorach mikrofalowych, [M04](../M04-mikrofale-anteny-metody-pola/)); dodatkowo symulacje elektryczno-optyczne nadajnika i odbiornika.
4. **Topografia i weryfikacja** — KLayout z SiEPIC-Tools lub biblioteka gdsfactory (komponenty parametryczne w Pythonie), DRC, sprawdzenie zgodności połączeń (LVS fotoniczny: porty, falowody bez przerw i przecięć).
5. **Wytwarzanie** — usługi MPW (*multi-project wafer*) i fabryki z PDK (część otwartych, np. litografia elektronowa w kursie SiEPIC); pomiar automatyczny i dopasowanie modeli do wyników.

### Tolerancje i strojenie

Zmiana szerokości falowodu o 1 nm lub grubości warstwy krzemu o 1 nm przesuwa rezonanse pierścieni i charakterystyki filtrów o ok. 1 nm (pierścień o FSR 10 nm może być „rozstrojony” o 10–50% FSR). Dlatego układy mają grzejniki i pętle kalibracji, a projekty dąży się do odporności (szersze falowody w obszarach wrażliwych na fazę, konstrukcje atermiczne z materiałami o ujemnym $dn/dT$, analiza Monte Carlo z modelami rozrzutu w PDK).

### Siatki interferometrów

- Każdą macierz unitarną $N\times N$ można zrealizować siatką MZI z przesuwnikami fazy: **Reck** (trójkątna) lub **Clements** (prostokątna, o równej długości dróg optycznych i mniejszej wrażliwości na straty) — obie z $N(N-1)/2$ interferometrami.
- Dowolną macierz $W$ rozkłada się przez SVD: $W = U\Sigma V^\dagger$ — dwie siatki unitarne i kolumna modulatorów amplitudy.
- **Obliczenia fotoniczne**: wektor wejściowy zakodowany w amplitudach światła, mnożenie macierzy przez wektor „w locie” podczas propagacji (opóźnienie ps), energia na operację potencjalnie bardzo mała. Ograniczenia: konwersje elektryczno-optyczne i A/C, precyzja (błędy faz, straty, szum detektorów — kilka bitów efektywnej dokładności), duży rozmiar MZI (setki µm), brak taniej optycznej nieliniowości i pamięci, kalibracja. Rozwijane także: przetwarzanie WDM z pierścieniami, siatki do przełączania i układy dla fotonicznych obliczeń kwantowych.

### Błędy faz i stabilność

Wierność realizacji macierzy $F = \left\lvert\text{tr}(U_0^\dagger U)/N\right\rvert^2$ spada z wariancją błędów faz; przesuwnik termiczny o długości $L$ zmienia fazę o $2\pi L\,(dn/dT)/\lambda$ na kelwin — miliradiany wymagają stabilizacji temperatury na poziomie dziesiątych części kelwina i kalibracji.

## Przykład rozwiązany

Siatka Clementsa 8×8 ma 28 MZI ($N(N-1)/2$), a zrealizowana macierz jest unitarna (sprawdzone numerycznie). Dowolna rzeczywista macierz 8×8 wymaga dwóch takich siatek (po 28 MZI) i 8 modulatorów amplitudy.

Wpływ losowych błędów faz na wierność macierzy unitarnej 8×8:

| σ błędu faz | Wierność |
|---|---|
| 0,005 rad | 0,9999 |
| 0,02 rad | 0,9975 |
| 0,05 rad | 0,9854 |
| 0,1 rad | 0,9423 |

Przesuwnik termiczny o długości 100 µm zmienia fazę o 0,073 rad/K — błąd 0,02 rad odpowiada zmianie temperatury o 274 mK. Rozrzut szerokości falowodów σ = 1, 3 i 5 nm daje rozrzut rezonansów ok. 1, 3 i 5 nm — przy FSR ok. 10 nm konieczne jest strojenie każdego pierścienia.

## Typowe pułapki

- **Projekt bez analizy rozrzutu** — układ działa w symulacji nominalnej, a w krzemie rezonanse są przesunięte o pół FSR.
- **Pomijanie przesłuchu termicznego** — grzejnik jednego przesuwnika ogrzewa sąsiednie; kalibracja macierzy musi to uwzględniać.
- **Przecenianie obliczeń fotonicznych** — energia samego przejścia światła jest mała, ale konwersje, lasery, A/C i strojenie zwykle dominują.
- **Straty zależne od drogi** w siatce trójkątnej — różne kolumny tłumione różnie, co zniekształca macierz (zaleta układu Clementsa).

## Ćwiczenie komputerowe

Siatka Clementsa z macierzy MZI, sprawdzenie unitarności, dekompozycja SVD, wierność przy błędach faz, wymagana stabilność temperatury i rozrzut rezonansów:

```python
import numpy as np
rng = np.random.default_rng(8)

def mzi(theta, phi):
    """MZI z przesuwnikiem wewnętrznym θ i zewnętrznym φ (dwa sprzęgacze 50/50)."""
    bs = np.array([[1, 1j], [1j, 1]])/np.sqrt(2)
    return bs @ np.diag([np.exp(1j*theta), 1]) @ bs @ np.diag([np.exp(1j*phi), 1])
def siatka_clements(N, fazy):
    """Prostokątna siatka Clementsa: N warstw MZI na przemian na parach (0,1),(2,3)... i (1,2),(3,4)..."""
    U = np.eye(N, dtype=complex)
    i = 0
    for warstwa in range(N):
        for m in range(warstwa % 2, N - 1, 2):
            T = np.eye(N, dtype=complex)
            T[m:m+2, m:m+2] = mzi(*fazy[i]); i += 1
            U = T @ U
    return U, i
N = 8
_, n_mzi = siatka_clements(N, [(0, 0)]*1000)
fazy = rng.uniform(0, 2*np.pi, (n_mzi, 2))
U, _ = siatka_clements(N, fazy)
print(f"siatka Clementsa {N}×{N}: {n_mzi} MZI (= N(N−1)/2), unitarność: {np.allclose(U.conj().T @ U, np.eye(N))}")
# Mnożenie wektora przez macierz W = U Σ V† (dekompozycja SVD -> dwie siatki i tłumiki)
W = rng.normal(0, 1, (N, N))
Uw, S, Vh = np.linalg.svd(W)
print(f"macierz rzeczywista {N}×{N} = U·Σ·V†: dwie siatki po {n_mzi} MZI i {N} modulatorów amplitudy")
# Wpływ błędów faz (dryf termiczny, rozrzut kalibracji) na wierność realizowanej unitarnej macierzy
def wiernosc(U1, U2):
    return np.abs(np.trace(U1.conj().T @ U2)/N)**2
for sig in (0.005, 0.02, 0.05, 0.1):
    f = [wiernosc(U, siatka_clements(N, fazy + rng.normal(0, sig, fazy.shape))[0]) for _ in range(200)]
    print(f"błąd faz σ = {sig:5.3f} rad: wierność {np.mean(f):.4f}")
# Wymagana stabilność temperatury: przesuwnik termiczny o długości 100 µm, dn/dT = 1,8e-4/K
lam, Lps = 1.55e-6, 100e-6
dphi_dT = 2*np.pi*1.8e-4*Lps/lam
print(f"przesuwnik {Lps*1e6:.0f} µm: {dphi_dT:.3f} rad/K -> błąd 0,02 rad to zmiana temperatury o {0.02/dphi_dT*1e3:.0f} mK")
# Rozrzut produkcyjny: zmiana szerokości falowodu o 1 nm przesuwa rezonans pierścienia o ok. 1 nm
dlam_dw = 1.0
for sw in (1, 3, 5):
    print(f"rozrzut szerokości σ = {sw} nm -> rozrzut rezonansów ok. {sw*dlam_dw:.0f} nm (przy FSR ok. 10 nm konieczne strojenie)")
```

Rozszerzenia: zaimplementuj algorytm dekompozycji Clementsa (wyznaczanie faz dla zadanej macierzy unitarnej) i sprawdź rekonstrukcję; dodaj straty 0,2 dB na MZI i porównaj wierność siatek trójkątnej i prostokątnej; zbuduj dwuwarstwową „fotoniczną sieć neuronową” klasyfikującą zbiór Iris z nieliniowością w elektronice i oceń wpływ błędów faz na dokładność.

## Zadania

1. Ile MZI potrzeba w siatce Clementsa 16×16?
2. Ile MZI i modulatorów amplitudy wymaga realizacja dowolnej macierzy 16×16 przez SVD?
3. Przesuwnik termiczny 200 µm przy 1550 nm — jaka zmiana temperatury daje błąd fazy 0,01 rad ($dn/dT = 1\text{,}8\cdot 10^{-4}$/K)?
4. Dlaczego siatka Clementsa jest mniej wrażliwa na straty niż siatka Recka?
5. Wymień trzy czynniki ograniczające praktyczną przewagę energetyczną obliczeń fotonicznych.

<details>
<summary>Odpowiedzi</summary>

1. $16\cdot 15/2 = 120$
2. Dwie siatki po 120 MZI (240) i 16 modulatorów amplitudy
3. $d\varphi/dT = 2\pi\cdot 1\text{,}8\cdot 10^{-4}\cdot 200\cdot 10^{-6}/1\text{,}55\cdot 10^{-6} \approx 0\text{,}146$ rad/K → ok. 68 mK
4. Wszystkie drogi optyczne przechodzą przez tę samą liczbę MZI, więc straty są równomierne i nie zniekształcają względnych amplitud — tylko skalują macierz
5. Np. konwersje elektryczno-optyczne i A/C–C/A, moc lasera i strojenia, ograniczona precyzja (błędy faz, szum), duży rozmiar MZI, brak optycznej nieliniowości i pamięci
</details>

## Źródła

- [W. Clements i in. — Optimal design for universal multiport interferometers (arXiv)](https://arxiv.org/pdf/1603.08788) — siatka prostokątna
- [Y. Shen i in. — Deep learning with coherent nanophotonic circuits (arXiv)](https://arxiv.org/abs/1610.02365v1) — sieć neuronowa na siatce MZI
- [SiEPIC EBeam PDK (GitHub)](https://github.com/siepic/SiEPIC_EBeam_PDK) i [SiEPIC-Tools (GitHub)](https://github.com/SiEPIC/SiEPIC-Tools) — otwarty PDK i narzędzia w KLayout
- [gdsfactory (GitHub)](https://github.com/gdsfactory/gdsfactory) — projektowanie układów fotonicznych w Pythonie
- [M11.07 Obliczenia w pamięci i analogowe](../M11-akceleratory-ai-w-sprzecie/07-obliczenia-w-pamieci-i-analogowe.md)
