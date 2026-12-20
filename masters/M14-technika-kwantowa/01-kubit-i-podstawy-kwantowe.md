# M14.01 — Kubit i podstawy kwantowe

> ścieżka magisterska (II stopień)

## Po co to jest

Inżynier pracujący przy komputerze kwantowym nie musi znać całej mechaniki kwantowej, ale musi swobodnie posługiwać się jej językiem: stanami jako wektorami zespolonymi, bramkami jako macierzami, pomiarem jako losowaniem z prawdopodobieństwami. Wbrew pozorom to głównie algebra liniowa — ta sama, której używa się w przetwarzaniu sygnałów. Ten temat daje minimum potrzebne do zrozumienia sterowania, odczytu i algorytmów w dalszych tematach.

## Teoria w pigułce

### Stan kubitu

- Stan $\lvert\psi\rangle = \alpha\lvert 0\rangle + \beta\lvert 1\rangle$, $\lvert\alpha\rvert^2 + \lvert\beta\rvert^2 = 1$ — wektor w dwuwymiarowej przestrzeni zespolonej.
- **Sfera Blocha**: $\lvert\psi\rangle = \cos\frac{\theta}{2}\lvert 0\rangle + e^{j\varphi}\sin\frac{\theta}{2}\lvert 1\rangle$ — punkt na sferze o współrzędnych $(\sin\theta\cos\varphi,\ \sin\theta\sin\varphi,\ \cos\theta)$; faza globalna nie ma znaczenia fizycznego.
- **Pomiar** w bazie obliczeniowej daje 0 z prawdopodobieństwem $\lvert\alpha\rvert^2$ i 1 z $\lvert\beta\rvert^2$ i niszczy superpozycję. Pojedynczy pomiar daje jeden bit — prawdopodobieństwa poznaje się z wielu powtórzeń (szum śrutowy pomiaru: odchylenie $\sqrt{Np(1 - p)}$).

### Bramki

- Ewolucja to macierz unitarna $U$ ($U^\dagger U = I$), wynikająca z hamiltonianu: $U = e^{-jHt/\hbar}$.
- Bramki jednokubitowe: Pauliego $X$, $Y$, $Z$ (obroty o π wokół osi), Hadamard $H$ (tworzy superpozycję $\lvert +\rangle$), fazowe $S$, $T$, obroty $R_x(\theta)$ itp.
- Dwukubitowe: CNOT, CZ, iSWAP. Zestaw {jednokubitowe + jedna splątująca} jest uniwersalny.
- **Oscylacje Rabiego**: pole sterujące o częstości Rabiego Ω i odstrojeniu Δ obraca stan; $P_1(t) = \frac{\Omega^2}{\Omega^2 + \Delta^2}\sin^2\!\left(\frac{\sqrt{\Omega^2 + \Delta^2}}{2}t\right)$. Impuls π (czas $\pi/\Omega$ przy Δ = 0) to bramka X.

### Wiele kubitów i splątanie

- Stan $n$ kubitów: wektor $2^n$ amplitud (iloczyn tensorowy) — dlatego symulacja klasyczna szybko staje się niemożliwa (50 kubitów to $2^{50}$ liczb zespolonych, petabajty).
- **Splątanie**: stan Bella $(\lvert 00\rangle + \lvert 11\rangle)/\sqrt2$ nie rozkłada się na iloczyn stanów pojedynczych kubitów; wyniki pomiarów są doskonale skorelowane, choć każdy z osobna jest losowy.
- **Macierz gęstości** $\rho$ opisuje także stany mieszane (szum, niepełna wiedza, część układu splątanego); czystość $\text{tr}(\rho^2)$ = 1 dla stanu czystego, 1/2 dla maksymalnie mieszanego kubitu.

### Platformy

Kubity nadprzewodzące (temat 02 i dalej), pułapki jonowe, atomy neutralne w pęsetach optycznych, fotony, spiny w krzemie i centra NV w diamencie, kubity topologiczne (badania). Każda platforma ma inne kompromisy szybkości bramek, koherencji, łączności i skalowalności.

## Przykład rozwiązany

Stan $\lvert 0\rangle$ ma wektor Blocha (0; 0; 1) i zawsze daje 0. Stan $\lvert +\rangle = H\lvert 0\rangle$ — (1; 0; 0), $P(1)$ = 0,5; w symulacji 1000 pomiarów wypadło 493 jedynek (odchylenie standardowe 16). Stan $\cos(\pi/8)\lvert 0\rangle + e^{j\pi/4}\sin(\pi/8)\lvert 1\rangle$ — wektor (0,500; 0,500; 0,707), $P(1)$ = 0,146; w 1000 pomiarach 132 jedynki (odchylenie 11).

Oscylacje Rabiego przy częstości Rabiego 10 MHz: impuls π trwa 50 ns. Odstrojenie 5 MHz ogranicza maksymalne $P_1$ do 0,800 (okres 89,4 ns), 10 MHz — do 0,500 (70,7 ns), 20 MHz — do 0,200 (44,7 ns). Ewolucja numeryczna $e^{-jHt}$ dla odstrojenia 5 MHz po 50 ns daje $P_1$ = 0,7728, zgodnie ze wzorem.

Stan Bella z bramek H i CNOT: amplitudy 0,707 dla $\lvert 00\rangle$ i $\lvert 11\rangle$; w 1000 pomiarach 506 razy 00, 494 razy 11, nigdy 01 ani 10. Stan zredukowany jednego kubitu jest maksymalnie mieszany (czystość 0,50).

## Typowe pułapki

- **Myślenie o kubicie jako o „0 i 1 jednocześnie”** w sensie dwóch bitów — pomiar daje zawsze jeden bit; przewaga obliczeń kwantowych wynika z interferencji amplitud, nie z równoległego czytania wyników.
- **Mylenie fazy globalnej ze względną** — $-\lvert\psi\rangle$ to ten sam stan, ale $\lvert 0\rangle - \lvert 1\rangle$ i $\lvert 0\rangle + \lvert 1\rangle$ to różne stany.
- **Ignorowanie szumu śrutowego pomiaru** — przy 1000 powtórzeń prawdopodobieństwo zna się z dokładnością ok. ±1,5%.
- **Splątanie jako komunikacja** — skorelowane wyniki nie przenoszą informacji szybciej niż światło.

## Ćwiczenie komputerowe

Wektory Blocha i statystyka pomiaru, oscylacje Rabiego z odstrojeniem (wzór i ewolucja numeryczna), stan Bella i stan zredukowany:

```python
import numpy as np
rng = np.random.default_rng(1)
ket0, ket1 = np.array([1, 0], complex), np.array([0, 1], complex)
X = np.array([[0, 1], [1, 0]], complex); Y = np.array([[0, -1j], [1j, 0]]); Z = np.diag([1, -1]).astype(complex)
H = np.array([[1, 1], [1, -1]], complex)/np.sqrt(2)

def bloch(psi):
    rho = np.outer(psi, psi.conj())
    return np.real([np.trace(rho @ P) for P in (X, Y, Z)])

# 1) Stany, wektor Blocha i statystyka pomiaru (1000 powtórzeń)
for nazwa, psi in [("|0>", ket0), ("|+> = H|0>", H @ ket0),
                   ("cos(π/8)|0> + e^{iπ/4} sin(π/8)|1>", np.cos(np.pi/8)*ket0 + np.exp(1j*np.pi/4)*np.sin(np.pi/8)*ket1)]:
    p1 = abs(psi[1])**2
    n1 = rng.binomial(1000, p1)
    b = bloch(psi)
    print(f"{nazwa:36s}: Bloch ({b[0]:+.3f}, {b[1]:+.3f}, {b[2]:+.3f}), P(1) = {p1:.3f}, "
          f"w 1000 pomiarach: {n1} razy 1 (odch. std. {np.sqrt(1000*p1*(1 - p1)):.0f})")

# 2) Oscylacje Rabiego z odstrojeniem: P1(t) = Ω²/(Ω²+Δ²)·sin²(√(Ω²+Δ²)·t/2)
Om = 2*np.pi*10e6                      # częstość Rabiego 10 MHz
for D_MHz in (0, 5, 10, 20):
    D = 2*np.pi*D_MHz*1e6
    Oe = np.hypot(Om, D)
    print(f"odstrojenie {D_MHz:2d} MHz: maks. P1 = {Om**2/Oe**2:.3f}, okres oscylacji {2*np.pi/Oe*1e9:5.1f} ns, "
          f"impuls π (dla Δ = 0) trwa {np.pi/Om*1e9:.0f} ns")

# Sprawdzenie numeryczne: ewolucja U = exp(-iHt) dla Δ = 5 MHz, t = 50 ns
from scipy.linalg import expm
D = 2*np.pi*5e6; t = 50e-9
Hq = 0.5*(Om*X + D*Z)
psi = expm(-1j*Hq*t) @ ket0
Oe = np.hypot(Om, D)
print(f"numerycznie P1(50 ns) = {abs(psi[1])**2:.4f}, wzór: {Om**2/Oe**2*np.sin(Oe*t/2)**2:.4f}")

# 3) Splątanie: stan Bella (|00> + |11>)/√2 z H i CNOT, korelacje pomiarów
CNOT = np.array([[1, 0, 0, 0], [0, 1, 0, 0], [0, 0, 0, 1], [0, 0, 1, 0]], complex)
bell = CNOT @ np.kron(H @ ket0, ket0)
p = np.abs(bell)**2
wyniki = rng.choice(4, 1000, p=p)
print("stan Bella:", np.round(bell, 3), "— wyniki 1000 pomiarów (00, 01, 10, 11):", np.bincount(wyniki, minlength=4))
rhoA = np.einsum('ijkj->ik', np.outer(bell, bell.conj()).reshape(2, 2, 2, 2))
print(f"stan zredukowany kubitu A: diag {np.real(np.diag(rhoA))}, czystość tr(ρ²) = {np.real(np.trace(rhoA @ rhoA)):.2f}")
```

Rozszerzenia: dodaj bramki $R_x(\theta)$, $R_z(\varphi)$ i narysuj trajektorię stanu na sferze Blocha podczas impulsu z odstrojeniem; zbuduj obwód teleportacji kwantowej i sprawdź, że stan dociera do trzeciego kubitu; powtórz obliczenia w Qiskit lub Cirq.

## Zadania

1. Jaki stan powstaje z $\lvert 1\rangle$ po bramce Hadamarda? Jakie są prawdopodobieństwa wyników pomiaru?
2. Wektor Blocha (0; 1; 0) — zapisz stan.
3. Ile pamięci zajmuje wektor stanu 30 kubitów przy liczbach zespolonych po 16 bajtów?
4. Częstość Rabiego 25 MHz. Ile trwa impuls π/2?
5. Dlaczego stan Bella nie daje się zapisać jako iloczyn stanów dwóch kubitów?

<details>
<summary>Odpowiedzi</summary>

1. $(\lvert 0\rangle - \lvert 1\rangle)/\sqrt2$; po 50%
2. $(\lvert 0\rangle + j\lvert 1\rangle)/\sqrt2$ ($\theta = \pi/2$, $\varphi = \pi/2$)
3. $2^{30}\cdot 16$ B = 16 GiB
4. $t = (\pi/2)/(2\pi\cdot 25\cdot 10^6) = 10$ ns
5. Iloczyn $(a\lvert 0\rangle + b\lvert 1\rangle)(c\lvert 0\rangle + d\lvert 1\rangle)$ wymagałby $ac \ne 0$, $bd \ne 0$ i jednocześnie $ad = bc = 0$ — sprzeczność
</details>

## Źródła

- [J. Preskill — Ph219/CS219 Quantum Computation (Caltech)](https://preskill.caltech.edu/ph219/) — rozdziały 2–4 notatek (stany, pomiar, splątanie)
- [MIT 18.435J Quantum Computation (2003)](https://ocw.mit.edu/courses/18-435j-quantum-computation-fall-2003/) — podstawy mechaniki kwantowej i obwody
- [P. Krantz i in. — A Quantum Engineer's Guide to Superconducting Qubits (arXiv)](https://arxiv.org/abs/1904.06560) — rozdział o bramkach
- [00.04 Algebra liniowa](../../modules/00-matematyka/04-algebra-liniowa.md)
