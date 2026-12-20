# M14.03 — Dekoherencja i szum

> ścieżka magisterska (II stopień)

## Po co to jest

Kubit traci informację przez oddziaływanie z otoczeniem: oddaje energię (relaksacja) i traci fazę (rozfazowanie). Czasy koherencji wyznaczają, ile operacji zmieści się w obliczeniu i jak dokładne mogą być bramki. Dla elektronika to znajomy temat w nowym przebraniu: widmo mocy szumu, szum 1/f, szum termiczny, filtry. Ten temat pokazuje, jak mierzy się koherencję, skąd biorą się jej ograniczenia i jak przeliczyć ją na błąd bramki.

## Teoria w pigułce

### Parametry koherencji

- **$T_1$** — czas relaksacji energii ($\lvert 1\rangle \to \lvert 0\rangle$); mierzony jako zanik populacji po impulsie π. Zależy od gęstości widmowej szumu przy częstotliwości kubitu.
- **$T_2^*$** — czas rozfazowania w eksperymencie Ramseya (π/2 – czekanie – π/2): zawiera powolne fluktuacje częstotliwości (szum 1/f strumienia, ładunku, dwupoziomowe defekty).
- **$T_2$ (echo)** — z impulsem π w środku (echo Hahna) odwracającym kwazistatyczne przesunięcia fazy; sekwencje dynamicznego rozprzęgania (CPMG) filtrują szum o wyższych częstotliwościach.
- Związek: $\frac{1}{T_2} = \frac{1}{2T_1} + \frac{1}{T_\varphi}$ — górna granica $T_2 \le 2T_1$.
- Typowe wartości współczesnych transmonów: $T_1$ i $T_2$ od kilkudziesięciu do kilkuset µs.

### Źródła dekoherencji

- **Straty dielektryczne** w tlenkach na powierzchniach i granicach (dwupoziomowe defekty, TLS) — dominujące ograniczenie $T_1$; walczy się materiałami (tantal, szafir), czyszczeniem powierzchni, geometrią rozpraszającą pole.
- **Kwazicząstki** (rozbite pary Coopera) — od promieniowania podczerwonego, kosmicznego i radioaktywności; ekranowanie, pułapki kwazicząstek, filtry podczerwieni.
- **Promieniowanie przez linie** — sprzężenie z liniami sterującymi i rezonatorem odczytu (efekt Purcella: $T_1 \le (\Delta/g)^2/\kappa$); stosuje się filtry Purcella.
- **Fotony termiczne** w rezonatorze odczytu — rozfazowanie przez fluktuacje przesunięcia dyspersyjnego; stąd tłumiki i filtry ([05](05-kriogenika-i-elektronika-sterujaca.md)).
- **Szum strumienia 1/f** w kubitach przestrajalnych — praca w „punkcie słodkim” (pierwsza pochodna częstotliwości po strumieniu równa zeru).
- **Populacja termiczna** stanu $\lvert 1\rangle$: $P_1 = 1/(1 + e^{hf/kT})$ — przy efektywnej temperaturze kubitu 50 mK nawet ok. 1%; wymaga aktywnego resetu.

### Błąd bramki

Dla bramki o czasie $t_g$ przybliżony błąd z dekoherencji: $\varepsilon \approx \frac{t_g}{3}\left(\frac{1}{T_1} + \frac{1}{T_\varphi}\right)$. Szybsze bramki zmniejszają błąd koherencji, ale zwiększają wyciek ([04](04-bramki-i-sterowanie-mikrofalowe.md)) — trzeba znaleźć kompromis. Błędy mierzy się metodą losowych sekwencji (*randomized benchmarking*) lub tomografią.

## Przykład rozwiązany

Populacja termiczna kubitu 5 GHz w równowadze: przy 20 mK — 0,000616%, przy 50 mK — 0,817%, przy 100 mK — 8,32%.

Ramsey z kwazistatycznym szumem częstotliwości (odchylenie 20 kHz) i $T_1$ = 100 µs: po 10 µs koherencja spada do 0,428; dopasowany gaussowski czas rozfazowania 11,1 µs (teoria $\sqrt2/\sigma$ = 11,3 µs). Echo Hahna usuwa całkowicie kwazistatyczną część: po 10 µs koherencja 0,951, po 60 µs 0,741 — zostaje tylko ograniczenie przez $2T_1$ (w rzeczywistości także szum o wyższych częstotliwościach).

Granica Purcella (sprzężenie 50 MHz, szerokość rezonatora 2 MHz, bez filtra): przy odstrojeniu 0,5 GHz $T_1 \le$ 8 µs, przy 1,0 GHz — 32 µs, przy 1,5 GHz — 72 µs. Bez filtra Purcella szybki odczyt (duże κ) zabija $T_1$.

Błąd bramki z koherencji:

| $T_1$ / $T_2$ | Bramka 25 ns | Bramka 60 ns |
|---|---|---|
| 50 / 40 µs | $2\text{,}9\cdot 10^{-4}$ | $7\text{,}0\cdot 10^{-4}$ |
| 100 / 100 µs | $1\text{,}3\cdot 10^{-4}$ | $3\text{,}0\cdot 10^{-4}$ |
| 300 / 300 µs | $4\text{,}2\cdot 10^{-5}$ | $1\text{,}0\cdot 10^{-4}$ |

Bramki jednokubitowe o czasie kilkudziesięciu ns mają błąd rzędu $10^{-4}$; dwukubitowe (dłuższe, bardziej złożone) — zwykle kilka razy więcej.

## Typowe pułapki

- **Utożsamianie $T_2^*$ z $T_2$** — Ramsey zawiera powolny dryf, który echo usuwa; dla obliczeń liczy się efektywna koherencja w trakcie sekwencji bramek.
- **Jedna liczba $T_1$** — $T_1$ fluktuuje w czasie (defekty TLS dryfują w częstotliwości); trzeba patrzeć na rozkład.
- **Ignorowanie temperatury efektywnej** — kubit bywa „gorętszy” niż mieszalnik kriostatu przez szum z linii.
- **Przecenianie dynamicznego rozprzęgania** — nie poprawia $T_1$, a każdy impuls ma błąd.

## Ćwiczenie komputerowe

Populacja termiczna, symulacja Ramseya i echa z kwazistatycznym szumem częstotliwości i dopasowanie $T_2^*$, granica Purcella oraz błąd bramki z koherencji:

```python
import numpy as np
from scipy.optimize import curve_fit
rng = np.random.default_rng(3)
h, kB = 6.62607e-34, 1.380649e-23

# 1) Populacja termiczna stanu |1> kubitu 5 GHz
for T in (0.02, 0.05, 0.1):
    x = h*5e9/(kB*T)
    print(f"T = {T*1e3:3.0f} mK: populacja |1> w równowadze {1/(1 + np.exp(x))*100:.3g} %")

# 2) Ramsey i echo z kwazistatycznym szumem częstotliwości (np. szum 1/f strumienia), T1 = 100 µs
T1, sigma = 100e-6, 2*np.pi*20e3         # rozrzut odstrojenia 20 kHz (odchylenie std.)
t = np.linspace(0, 60e-6, 61)
d = rng.normal(0, sigma, 4000)            # odstrojenie w każdym powtórzeniu
ramsey = np.mean(np.cos(np.outer(t, d)), axis=1)*np.exp(-t/(2*T1))
echo = np.exp(-t/(2*T1))*np.ones_like(t)  # impuls π w połowie odwraca kwazistatyczną fazę
f = lambda t, T2: np.exp(-t/(2*T1))*np.exp(-(t/T2)**2)
(T2g,), _ = curve_fit(f, t, ramsey, p0=(10e-6,))
print(f"Ramsey: koherencja po 10 µs {ramsey[10]:.3f}, dopasowany zanik gaussowski T2* (składnik szumu) = {T2g*1e6:.1f} µs "
      f"(teoria √2/σ = {np.sqrt(2)/sigma*1e6:.1f} µs)")
print(f"echo Hahna: koherencja po 10 µs {echo[10]:.3f}, po 60 µs {echo[-1]:.3f} — ograniczenie tylko przez 2T1")

# 3) Granica Purcella: relaksacja przez rezonator odczytu, T1 ≤ (Δ/g)²/κ
g, kap = 2*np.pi*50e6, 2*np.pi*2e6        # sprzężenie 50 MHz, szerokość rezonatora 2 MHz
for D_GHz in (0.5, 1.0, 1.5):
    D = 2*np.pi*D_GHz*1e9
    print(f"odstrojenie od rezonatora {D_GHz} GHz: granica Purcella T1 ≤ {(D/g)**2/kap*1e6:7.0f} µs (bez filtra Purcella)")

# 4) Błąd bramki z koherencji: ε ≈ (t_g/3)(1/T1 + 1/Tφ), gdzie 1/T2 = 1/(2T1) + 1/Tφ
for T1_, T2_ in [(50e-6, 40e-6), (100e-6, 100e-6), (300e-6, 300e-6)]:
    Tphi = 1/(1/T2_ - 1/(2*T1_))
    for tg in (25e-9, 60e-9):
        print(f"T1 = {T1_*1e6:3.0f} µs, T2 = {T2_*1e6:3.0f} µs, bramka {tg*1e9:2.0f} ns: błąd ≈ {tg/3*(1/T1_ + 1/Tphi):.1e}")
```

Rozszerzenia: zamiast szumu kwazistatycznego wygeneruj szum o widmie 1/f (filtrowanie szumu białego) i porównaj zanik dla Ramseya, echa i CPMG z 4 i 16 impulsami; zasymuluj równanie Lindblada dla kubitu z $T_1$ i $T_\varphi$; dopasuj $T_1$ do zaszumionych danych i oszacuj niepewność.

## Zadania

1. $T_1$ = 80 µs, $T_2$ = 60 µs. Ile wynosi $T_\varphi$?
2. Kubit 4 GHz ma temperaturę efektywną 60 mK. Ile wynosi populacja termiczna stanu $\lvert 1\rangle$?
3. Dlaczego echo Hahna wydłuża czas koherencji w porównaniu z Ramseyem?
4. Bramka 40 ns, $T_1$ = 150 µs, $T_\varphi$ = 300 µs. Ile wynosi błąd?
5. Wymień trzy fizyczne źródła ograniczające $T_1$ transmonu.

<details>
<summary>Odpowiedzi</summary>

1. $1/T_\varphi = 1/60 - 1/160 = 0\text{,}01042$ 1/µs → $T_\varphi \approx 96$ µs
2. $hf/kT = 6\text{,}626\cdot 10^{-34}\cdot 4\cdot 10^9/(1\text{,}381\cdot 10^{-23}\cdot 0\text{,}06) \approx 3\text{,}2$ → $P_1 = 1/(1 + e^{3\text{,}2}) \approx 3\text{,}9\%$
3. Impuls π w połowie odwraca stan, więc faza nabyta przez stałe (powolne) odstrojenie w drugiej połowie znosi fazę z pierwszej; zostaje tylko wpływ szumu zmieniającego się w czasie sekwencji
4. $40\cdot 10^{-9}/3\cdot(1/150 + 1/300)\cdot 10^6 \approx 1\text{,}3\cdot 10^{-4}$
5. Np. straty dielektryczne w tlenkach powierzchniowych (TLS), kwazicząstki, promieniowanie przez rezonator odczytu (Purcell) i linie sterujące, straty w podłożu, pasożytnicze mody obudowy
</details>

## Źródła

- [P. Krantz i in. — A Quantum Engineer's Guide to Superconducting Qubits (arXiv)](https://arxiv.org/abs/1904.06560) — rozdział o szumie i dekoherencji
- [A. Blais i in. — Circuit Quantum Electrodynamics (arXiv)](https://arxiv.org/abs/2005.12667) — efekt Purcella i rozfazowanie fotonami
- [21.06 Szum w układach elektronicznych](../../modules/21-procesy-losowe-szum/06-szum-w-ukladach-elektronicznych.md)
