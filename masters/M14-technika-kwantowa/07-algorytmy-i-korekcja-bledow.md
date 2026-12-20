# M14.07 — Algorytmy i korekcja błędów

> ścieżka magisterska (II stopień)

## Po co to jest

Komputer kwantowy jest użyteczny tylko dla pewnych klas problemów i tylko wtedy, gdy jego błędy da się opanować. Inżynier musi rozumieć, co naprawdę dają algorytmy kwantowe (i czego nie dają), oraz ile kubitów fizycznych i jakiej jakości potrzeba na jeden niezawodny kubit logiczny. Ten temat pokazuje zasadę działania algorytmów, prosty symulator wektora stanu i rachunek korekcji błędów oparty na wynikach eksperymentalnych.

## Teoria w pigułce

### Algorytmy

- **Grover** — przeszukanie nieuporządkowanego zbioru $N$ elementów w ok. $\frac{\pi}{4}\sqrt{N}$ krokach zamiast $N/2$; kwadratowe przyspieszenie. Wyrocznia odwraca znak amplitudy szukanego elementu, operator dyfuzji „odbija względem średniej” — amplituda rośnie, a po przekroczeniu optimum znowu maleje.
- **Shor** — rozkład liczb na czynniki przez wyznaczanie okresu z kwantową transformatą Fouriera; wykładnicze przyspieszenie, zagrożenie dla RSA i kryptografii krzywych eliptycznych ([08](08-komunikacja-kwantowa-i-kryptografia.md)). Wymaga tysięcy kubitów logicznych, czyli milionów fizycznych przy dzisiejszych błędach.
- **Symulacja układów kwantowych** (chemia, materiały) — najbardziej naturalne zastosowanie; algorytmy estymacji fazy, metody wariacyjne (VQE) na urządzeniach bez korekcji błędów.
- Algorytmy wariacyjne i optymalizacyjne (QAOA) — przewaga na problemach praktycznych jest wciąż przedmiotem badań; przewaga w ogólnym uczeniu maszynowym nie jest wykazana.

### Korekcja błędów

- Kopiowanie stanu kwantowego jest niemożliwe (twierdzenie o zakazie klonowania), a pomiar niszczy superpozycję — więc korekcja mierzy tylko **syndromy** (parzystości grup kubitów) przez kubity pomocnicze, nie same dane.
- **Kod powtórzeniowy** chroni przed jednym typem błędu (bit-flip): błąd logiczny $p_L = \sum_{k > n/2}\binom{n}{k}p^k(1 - p)^{n - k}$ — maleje z $n$ tylko wtedy, gdy $p < 0\text{,}5$.
- **Kod powierzchniowy** — siatka kubitów danych i pomiarowych z lokalnymi pomiarami stabilizatorów X i Z; odległość kodu $d$, $2d^2 - 1$ kubitów; próg ok. 1% błędu na operację. Poniżej progu błąd logiczny maleje wykładniczo: $\varepsilon_d \propto (p/p_{thr})^{(d+1)/2}$, czyli o czynnik Λ przy każdym zwiększeniu $d$ o 2.
- Eksperyment Google (procesor Willow, 2024): kod o odległości 7 na 101 kubitach z błędem logicznym 0,143% na cykl i Λ = 2,14, z dekodowaniem w czasie rzeczywistym (cykl 1,1 µs).
- **Dekodowanie** — klasyczny algorytm (dopasowanie par o minimalnej wadze, dekodery sieci neuronowych) musi nadążać za cyklem; to zadanie dla FPGA lub ASIC przy kriostacie.
- Bramki uniwersalne: bramki Clifforda wykonuje się „łatwo” w kodzie, bramki T wymagają **destylacji stanów magicznych** — dodatkowy duży narzut kubitów („fabryki”).
- Nowsze kody (qLDPC, np. kody dwurowerowe) obiecują wielokrotnie mniejszy narzut kubitów przy nielokalnych połączeniach.

## Przykład rozwiązany

Grover dla 3 kubitów ($N$ = 8, szukany $\lvert 101\rangle$): po 1 iteracji prawdopodobieństwo sukcesu 0,781, po 2 — 0,945, po 3 — 0,330, po 4 — 0,012, po 5 — 0,548. Optimum ok. $\frac{\pi}{4}\sqrt{8} = 2\text{,}22$ iteracji; więcej iteracji pogarsza wynik. Dla $N = 2^{40}$ potrzeba ok. $8\text{,}24\cdot 10^5$ iteracji wobec średnio $5\text{,}50\cdot 10^{11}$ prób klasycznych.

Kod powtórzeniowy (dekodowanie większościowe):

| $p$ | $n$ = 1 | $n$ = 3 | $n$ = 5 | $n$ = 7 |
|---|---|---|---|---|
| 0,01 | $1\text{,}00\cdot 10^{-2}$ | $2\text{,}98\cdot 10^{-4}$ | $9\text{,}85\cdot 10^{-6}$ | $3\text{,}42\cdot 10^{-7}$ |
| 0,05 | $5\text{,}00\cdot 10^{-2}$ | $7\text{,}25\cdot 10^{-3}$ | $1\text{,}16\cdot 10^{-3}$ | $1\text{,}94\cdot 10^{-4}$ |
| 0,10 | 0,100 | $2\text{,}80\cdot 10^{-2}$ | $8\text{,}56\cdot 10^{-3}$ | $2\text{,}73\cdot 10^{-3}$ |
| 0,30 | 0,300 | 0,216 | 0,163 | 0,126 |

Przy małym $p$ każde dwa dodatkowe kubity dają ok. 30-krotną poprawę, przy $p$ = 0,3 — niewielką.

Kod powierzchniowy ze skalowaniem zmierzonym przez Google ($\varepsilon_7$ = 0,143% na cykl, Λ = 2,14): błąd $10^{-6}$ na cykl wymaga $d$ = 27 (1457 kubitów fizycznych na kubit logiczny), $10^{-9}$ — $d$ = 45 (4049), $10^{-12}$ — $d$ = 63 (7937). Sto kubitów logicznych przy $10^{-9}$ to ok. 405 tysięcy kubitów fizycznych, tysiąc — ok. 4 miliony (bez fabryk stanów magicznych). Lepsze kubity (większe Λ) zmniejszają te liczby szybko — stąd nacisk na jakość, a nie tylko liczbę kubitów.

## Typowe pułapki

- **Liczenie kubitów fizycznych jako miary mocy** — bez jakości (błędów) i łączności liczba niewiele mówi.
- **Przekonanie o przyspieszeniu wykładniczym dla wszystkiego** — dla przeszukiwania tylko kwadratowe; dla wielu problemów brak dowodu przewagi.
- **Pomijanie czasu dekodowania** — jeśli dekoder nie nadąża za cyklem, zaległość rośnie bez ograniczeń.
- **Ignorowanie błędów skorelowanych** (promieniowanie kosmiczne, wyciek) — psują wykładnicze tłumienie.

## Ćwiczenie komputerowe

Symulator wektora stanu z algorytmem Grovera dla 3 kubitów, błąd logiczny kodu powtórzeniowego (wzór i sprawdzenie Monte Carlo) oraz liczba kubitów fizycznych w kodzie powierzchniowym na podstawie wyników eksperymentalnych:

```python
import numpy as np
rng = np.random.default_rng(7)

# 1) Prosty symulator wektora stanu i algorytm Grovera dla 3 kubitów (szukany element |101>)
n = 3; N = 2**n
Hn = np.ones((N, N))/np.sqrt(N)*np.array([[(-1)**bin(i & j).count("1") for j in range(N)] for i in range(N)])
cel = 0b101
wyrocznia = np.eye(N); wyrocznia[cel, cel] = -1
s = np.ones(N)/np.sqrt(N)
dyfuzja = 2*np.outer(s, s) - np.eye(N)
psi = Hn @ np.eye(N)[0]
for k in range(1, 6):
    psi = dyfuzja @ (wyrocznia @ psi)
    print(f"Grover, {k} iteracja(e): P(|101>) = {abs(psi[cel])**2:.3f}")
print(f"optymalna liczba iteracji ≈ π/4·√N = {np.pi/4*np.sqrt(N):.2f}; dla N = 2^40: {np.pi/4*np.sqrt(2**40):.2e} "
      f"(przeszukanie klasyczne średnio {2**40/2:.2e})")

# 2) Kod powtórzeniowy (bit-flip) n = 3, 5, 7: błąd logiczny przy dekodowaniu większościowym
from scipy.stats import binom
for p in (0.01, 0.05, 0.1, 0.3):
    wyn = [binom.sf(nn//2, nn, p) for nn in (1, 3, 5, 7)]          # P(więcej niż połowa bitów przekłamana)
    mc = np.mean((rng.random((200000, 5)) < p).sum(1) > 2)         # sprawdzenie Monte Carlo dla n = 5
    print(f"p = {p:4.2f}: błąd logiczny n=1: {wyn[0]:.2e}, n=3: {wyn[1]:.2e}, n=5: {wyn[2]:.2e} (MC {mc:.2e}), n=7: {wyn[3]:.2e}")

# 3) Kod powierzchniowy: skalowanie zmierzone przez Google (Willow): ε_7 = 0,143 % na cykl, Λ = 2,14 na każde d+2
eps7, Lam = 1.43e-3, 2.14
for cel_eps in (1e-6, 1e-9, 1e-12):
    d = 7
    while eps7/Lam**((d - 7)/2) > cel_eps: d += 2
    print(f"błąd logiczny {cel_eps:.0e} na cykl: odległość kodu d = {d}, {2*d*d - 1} kubitów fizycznych na kubit logiczny")
for nl in (100, 1000):
    d = 7
    while eps7/Lam**((d - 7)/2) > 1e-9: d += 2
    print(f"{nl} kubitów logicznych przy błędzie 1e-9: ok. {nl*(2*d*d - 1):,} kubitów fizycznych (bez fabryk stanów magicznych)".replace(",", " "))
```

Rozszerzenia: zaimplementuj kwantową transformatę Fouriera na 4 kubitach i sprawdź ją z FFT; uruchom kod powtórzeniowy z kubitami pomocniczymi i pomiarem syndromów w Qiskit lub Cirq (z modelem szumu); oszacuj liczbę kubitów do złamania RSA-2048 na podstawie publikacji Gidneya i Ekerå (cytowanej w pracy Google).

## Zadania

1. Ile iteracji Grovera potrzeba dla $N$ = 1024?
2. Kod powtórzeniowy $n$ = 3 przy $p$ = 0,02. Ile wynosi błąd logiczny?
3. Ile kubitów fizycznych ma kod powierzchniowy o odległości 11?
4. Przy Λ = 4 i $\varepsilon_7 = 10^{-3}$: jaka odległość daje błąd $10^{-9}$?
5. Dlaczego w korekcji błędów kwantowych mierzy się syndromy zamiast samych kubitów danych?

<details>
<summary>Odpowiedzi</summary>

1. $\frac{\pi}{4}\sqrt{1024} \approx 25$
2. $3p^2(1 - p) + p^3 = 3\cdot 0\text{,}0004\cdot 0\text{,}98 + 0\text{,}000008 \approx 1\text{,}18\cdot 10^{-3}$
3. $2\cdot 121 - 1 = 241$
4. $10^{-3}/4^{(d-7)/2} \le 10^{-9}$ → $(d - 7)/2 \ge \log_4 10^6 \approx 9\text{,}97$ → $d$ = 27
5. Pomiar kubitów danych zniszczyłby superpozycję (informację kwantową); syndromy (parzystości) mówią, czy i gdzie wystąpił błąd, nie ujawniając zakodowanego stanu
</details>

## Źródła

- [Google Quantum AI — Quantum error correction below the surface code threshold (arXiv)](https://arxiv.org/abs/2408.13687)
- [J. Preskill — Ph219/CS219 Quantum Computation (Caltech)](https://preskill.caltech.edu/ph219/) — notatki o algorytmach i korekcji błędów
- [MIT 18.435J Quantum Computation (2003)](https://ocw.mit.edu/courses/18-435j-quantum-computation-fall-2003/) — Grover, Shor, korekcja błędów
- [13.06 Kodowanie kanałowe](../../modules/13-telekomunikacja/06-kodowanie-kanalowe.md)
