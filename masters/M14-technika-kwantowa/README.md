# M14 — Technika kwantowa

> ścieżka magisterska (II stopień)

## Cel modułu

Rozumieć technikę kwantową od strony inżyniera elektronika: opis kubitu i bramek, fizykę i projekt kubitów nadprzewodzących (transmon), dekoherencję i jej źródła, sterowanie impulsami mikrofalowymi (DRAG), kriogenikę i okablowanie, odczyt dyspersyjny ze wzmacniaczami o szumie bliskim granicy kwantowej, algorytmy i korekcję błędów (kod powierzchniowy) oraz komunikację kwantową (BB84) wraz z kryptografią postkwantową. Nacisk jest na elektronikę, która otacza kubity — to tam pracuje większość inżynierów w tej branży.

## Wymagania wstępne

- [00 Matematyka](../../modules/00-matematyka/) — algebra liniowa, liczby zespolone, macierze.
- [02 Fizyka i materiały](../../modules/02-fizyka-i-materialy/) — drgania, fale, podstawy fizyki ciała stałego.
- [12 Technika w.cz. (RF)](../../modules/12-technika-wcz-rf/) — parametry S, szumy, wzmacniacze, mieszacze IQ.
- [21 Procesy losowe i szum](../../modules/21-procesy-losowe-szum/) — widmo mocy szumu, szum termiczny.
- [28 Bezpieczeństwo i kryptografia](../../modules/28-bezpieczenstwo-i-kryptografia/) — kryptografia klasyczna (temat 08).
- Pomocniczo: [M04 Technika mikrofalowa i metody pola](../M04-mikrofale-anteny-metody-pola/) (rezonatory, symulacje EM), [M12 Fotonika krzemowa](../M12-fotonika-krzemowa/) (fotonika kwantowa, siatki MZI), [17 FPGA i HDL](../../modules/17-fpga-hdl/) (elektronika sterująca).

## Tematy

| # | Temat | Czas |
|---|---|---|
| 01 | [Kubit i podstawy kwantowe](01-kubit-i-podstawy-kwantowe.md) | 8 h |
| 02 | [Kubity nadprzewodzące](02-kubity-nadprzewodzace.md) | 8 h |
| 03 | [Dekoherencja i szum](03-dekoherencja-i-szum.md) | 7 h |
| 04 | [Bramki i sterowanie mikrofalowe](04-bramki-i-sterowanie-mikrofalowe.md) | 7 h |
| 05 | [Kriogenika i elektronika sterująca](05-kriogenika-i-elektronika-sterujaca.md) | 7 h |
| 06 | [Odczyt i wzmacniacze kwantowe](06-odczyt-i-wzmacniacze-kwantowe.md) | 7 h |
| 07 | [Algorytmy i korekcja błędów](07-algorytmy-i-korekcja-bledow.md) | 8 h |
| 08 | [Komunikacja kwantowa i kryptografia](08-komunikacja-kwantowa-i-kryptografia.md) | 6 h |

## Test wejściowy (diagnoza)

Około 40 minut.

1. Pomnóż macierze $\begin{bmatrix} 0 & 1 \\ 1 & 0\end{bmatrix}$ i $\begin{bmatrix} 1 \\ 0\end{bmatrix}$. Co robi ta macierz z wektorem?
2. Ile wynosi $\lvert(1 + j)/2\rvert^2$?
3. Ile wynosi energia fotonu o częstotliwości 5 GHz (w J i w µeV)?
4. Czym jest rezonator LC i jaka jest jego częstotliwość rezonansowa?
5. Co mówi wzór Friisa dla temperatury szumowej toru wzmacniaczy?
6. Na czym opiera się bezpieczeństwo RSA?

<details>
<summary>Odpowiedzi</summary>

1. $\begin{bmatrix} 0 \\ 1\end{bmatrix}$ — zamienia składowe (kwantowa bramka NOT)
2. $(1 + 1)/4 = 0\text{,}5$
3. $E = hf = 6\text{,}63\cdot 10^{-34}\cdot 5\cdot 10^9 \approx 3\text{,}3\cdot 10^{-24}$ J ≈ 20,7 µeV
4. Obwód cewki i kondensatora wymieniający energię; $f_0 = 1/(2\pi\sqrt{LC})$
5. $T = T_1 + T_2/G_1 + T_3/(G_1G_2) + \dots$ — o szumie decyduje głównie pierwszy stopień
6. Na trudności rozkładu dużej liczby na czynniki pierwsze (dla komputerów klasycznych)

**Ocena:** 1–2 — temat 01; 3–4 — 02; 5 — 05 i 06; 6 — 07 i 08.
</details>

## Projekt modułowy: od kubitu do pomiaru

- [ ] **Projekt kubitu (02):** dobierz $E_J$, $E_C$ i rezystancję złącza dla transmonu 5 GHz o anharmoniczności ok. −200 MHz; oblicz dyspersję ładunkową.
- [ ] **Bramki (03–04):** zasymuluj impulsy π gaussowskie i DRAG dla transmonu trójpoziomowego z dekoherencją; wyznacz najkrótszy impuls przy błędzie poniżej $10^{-3}$.
- [ ] **Tor sterowania i odczytu (05–06):** zaprojektuj łańcuch tłumików, policz liczbę fotonów termicznych, temperaturę szumową toru odczytu i wierność odczytu w funkcji czasu całkowania.
- [ ] **Obwody (07):** uruchom algorytmy (Grover, kod powtórzeniowy) we własnym symulatorze i w Qiskit lub Cirq; jeśli masz dostęp do darmowego sprzętu w chmurze, porównaj wyniki z symulacją.
- [ ] **Komunikacja (08):** zasymuluj BB84 z podsłuchem i policz zasięg QKD; porównaj z kryptografią postkwantową.

## Sprawdzian końcowy modułu

- [ ] Opisuję stan kubitu na sferze Blocha, bramki jako macierze unitarne, pomiar i splątanie.
- [ ] Liczę widmo transmonu, anharmoniczność i dyspersję ładunkową; dobieram parametry złącza Josephsona.
- [ ] Rozróżniam $T_1$, $T_2^*$, $T_2$ (echo); znam źródła dekoherencji i granicę Purcella; szacuję błąd bramki z koherencji.
- [ ] Projektuję impulsy sterujące (gauss, DRAG), rozumiem wyciek do stanu $\lvert 2\rangle$ i wirtualne bramki Z.
- [ ] Projektuję okablowanie kriostatu: tłumiki, filtry, budżet cieplny, elektronika w temperaturze pokojowej i kriogenicznej.
- [ ] Liczę wierność odczytu dyspersyjnego i temperaturę szumową toru ze wzmacniaczem parametrycznym.
- [ ] Rozumiem algorytmy Grovera i Shora na poziomie zasady, kody korekcyjne i skalowanie kodu powierzchniowego.
- [ ] Opisuję BB84, QBER i szybkość klucza; rozumiem, dlaczego potrzebna jest kryptografia postkwantowa.

## Główne źródła modułu

| Źródło | Najlepsze do |
|---|---|
| [P. Krantz i in. — A Quantum Engineer's Guide to Superconducting Qubits (arXiv)](https://arxiv.org/abs/1904.06560) | Projekt, szum, sterowanie i odczyt kubitów nadprzewodzących |
| [A. Blais i in. — Circuit Quantum Electrodynamics (arXiv)](https://arxiv.org/abs/2005.12667) | Teoria obwodów kwantowych, odczyt dyspersyjny |
| [J. Koch i in. — Charge insensitive qubit design derived from the Cooper pair box (arXiv)](https://arxiv.org/abs/cond-mat/0703002) | Transmon |
| [J. Preskill — Ph219/CS219 Quantum Computation (Caltech)](https://preskill.caltech.edu/ph219/) | Notatki wykładowe z informacji kwantowej i korekcji błędów |
| [MIT 18.435J Quantum Computation (2003)](https://ocw.mit.edu/courses/18-435j-quantum-computation-fall-2003/) | Algorytmy, korekcja błędów, kryptografia kwantowa |
| [Google Quantum AI — Quantum error correction below the surface code threshold (arXiv)](https://arxiv.org/abs/2408.13687) | Stan techniki korekcji błędów |
| [NIST FIPS 203 — ML-KEM (PDF)](https://nvlpubs.nist.gov/nistpubs/fips/nist.fips.203.pdf) | Kryptografia postkwantowa |
| M. Nielsen, I. Chuang — *Quantum Computation and Quantum Information* (płatna) | Podstawowy podręcznik informacji kwantowej |
