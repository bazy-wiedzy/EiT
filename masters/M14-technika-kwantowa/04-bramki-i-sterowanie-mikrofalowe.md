# M14.04 — Bramki i sterowanie mikrofalowe

> ścieżka magisterska (II stopień)

## Po co to jest

Bramka kwantowa na kubicie nadprzewodzącym to starannie ukształtowany impuls mikrofalowy o długości kilkudziesięciu nanosekund. Jego amplituda, faza, kształt obwiedni i częstotliwość decydują o tym, czy bramka ma błąd $10^{-2}$ czy $10^{-4}$. Generowanie takich impulsów to klasyczna technika radiowa: przetworniki C/A, mieszacze IQ, filtry, kalibracja. Ten temat pokazuje, jak projektuje się impulsy i dlaczego potrzebna jest korekcja DRAG.

## Teoria w pigułce

### Sterowanie XY

- Napęd o częstotliwości kubitu w układzie wirującym: $H = \frac{\Omega_x(t)}{2}\sigma_x + \frac{\Omega_y(t)}{2}\sigma_y$ — składowa w fazie obraca wokół osi X, kwadraturowa wokół Y. Pole pod obwiednią $\int\Omega\,dt$ to kąt obrotu.
- Generacja: przetworniki C/A (1–4 GS/s lub szybsze) tworzą obwiednie I i Q w paśmie podstawowym → mieszacz IQ z lokalnym oscylatorem → filtry, tłumiki → kubit. Coraz częściej synteza bezpośrednia w paśmie mikrofalowym (szybkie przetworniki RFSoC) — bez kalibracji mieszacza.
- Niedoskonałości mieszacza IQ: przeciek lokalnego oscylatora i niezrównoważenie amplitudy i fazy (wstęga lustrzana) — kalibruje się je, bo wstęga lustrzana może wzbudzać inne kubity.

### Bramki Z i dwukubitowe

- **Wirtualna bramka Z** — zamiast fizycznego impulsu przesuwa się fazę wszystkich kolejnych impulsów; bez błędu i bez czasu.
- **Bramki dwukubitowe**: CZ przez strojenie strumieniem (przejście $\lvert 11\rangle \leftrightarrow \lvert 20\rangle$), iSWAP, bramka *cross-resonance* (napęd kubitu sterującego z częstotliwością kubitu docelowego — kubity o stałej częstotliwości), bramki z przestrajalnymi sprzęgaczami. Typowo 20–200 ns i błędy rzędu $10^{-3}$.

### Wyciek i DRAG

- Transmon ma przejście 1–2 odległe tylko o anharmoniczność α (−200 do −300 MHz). Krótki impuls ma szerokie widmo i (a) wzbudza wyciek do $\lvert 2\rangle$, (b) przesuwa częstotliwość kubitu przez efekt AC Starka (błąd fazy).
- **DRAG** (*Derivative Removal by Adiabatic Gate*): do składowej kwadraturowej dodaje się pochodną obwiedni, $\Omega_y(t) = -\beta\,\dot{\Omega}_x(t)/\alpha$. Przy $\beta \approx 0\text{,}5$ usuwa się głównie błąd fazy, przy $\beta \approx 1$ — wyciek; w praktyce β kalibruje się doświadczalnie.

### Kalibracja

Spektroskopia (częstotliwość), oscylacje Rabiego (amplituda π), Ramsey (dokładna częstotliwość), kalibracja DRAG (sekwencje wrażliwe na błąd fazy), randomized benchmarking (błąd bramek). Przy setkach kubitów kalibracja musi być zautomatyzowana i powtarzana, bo parametry dryfują.

## Przykład rozwiązany

Transmon trójpoziomowy z anharmonicznością −220 MHz, impuls π o obwiedni gaussowskiej (σ = T/4), błąd liczony na podprzestrzeni kubitu z dopuszczoną korekcją fazy:

| Czas impulsu | Gauss: błąd | Gauss: wyciek | DRAG ($\beta$ = 0,5): błąd | DRAG: wyciek |
|---|---|---|---|---|
| 8 ns | $5\text{,}9\cdot 10^{-2}$ | $2\text{,}4\cdot 10^{-2}$ | $3\text{,}9\cdot 10^{-3}$ | $5\text{,}0\cdot 10^{-3}$ |
| 12 ns | $2\text{,}3\cdot 10^{-2}$ | $7\text{,}8\cdot 10^{-4}$ | $3\text{,}5\cdot 10^{-4}$ | $2\text{,}1\cdot 10^{-4}$ |
| 20 ns | $8\text{,}4\cdot 10^{-3}$ | $8\text{,}9\cdot 10^{-5}$ | $4\text{,}2\cdot 10^{-5}$ | $2\text{,}4\cdot 10^{-5}$ |
| 40 ns | $2\text{,}1\cdot 10^{-3}$ | $6\text{,}1\cdot 10^{-6}$ | $2\text{,}6\cdot 10^{-6}$ | $1\text{,}5\cdot 10^{-6}$ |

Dla impulsów dłuższych niż ok. 12 ns błąd zwykłego gaussa wynika głównie z błędu fazy (przesunięcie AC Starka od poziomu $\lvert 2\rangle$), a nie z wycieku — DRAG z $\beta$ = 0,5 zmniejsza go o 2–3 rzędy wielkości. Przy 20 ns z DRAG błąd sterowania ($4\cdot 10^{-5}$) jest mniejszy niż błąd z dekoherencji ([03](03-dekoherencja-i-szum.md)) — dalsze skracanie impulsu zaczyna się opłacać tylko do granicy, przy której rośnie wyciek.

## Typowe pułapki

- **Brak kalibracji mieszacza IQ** — wstęga lustrzana trafia w sąsiedni kubit i wywołuje przesłuch.
- **Zniekształcenia impulsów Z** przez linie i filtry (długie ogony odpowiedzi) — wymagają korekcji predystorsją.
- **Fazy niespójne między kanałami** — sterowanie wieloma kubitami wymaga wspólnego zegara i stałej fazy lokalnych oscylatorów.
- **Optymalizacja tylko błędu bramki** bez wycieku — wyciek do $\lvert 2\rangle$ jest szczególnie groźny dla korekcji błędów.

## Ćwiczenie komputerowe

Symulacja impulsu π na transmonie trójpoziomowym (gauss i DRAG, dobór współczynnika β, wyciek do $\lvert 2\rangle$):

```python
import numpy as np
from scipy.linalg import expm

# Transmon trójpoziomowy w układzie wirującym z częstością kubitu (RWA): H = α|2><2| + Ωx/2 (a + a†) + Ωy/2 · i(a† − a)
alpha = 2*np.pi*(-0.220)                  # anharmoniczność −220 MHz w rad/ns
a = np.diag([1, np.sqrt(2)], k=1).astype(complex)
P2 = np.diag([0, 0, 1]).astype(complex)

def impuls(T, beta, sig_frac=0.25, n=400):
    """Impuls π o obwiedni gaussowskiej (z odjętym cokołem) i korekcją DRAG Ωy = −β·dΩx/dt/α."""
    t = np.linspace(0, T, n + 1); dt = T/n
    s = sig_frac*T
    g = np.exp(-(t - T/2)**2/(2*s**2)) - np.exp(-(T/2)**2/(2*s**2))
    g *= np.pi/(np.sum(g[:-1])*dt)         # pole pod obwiednią = π
    dg = np.gradient(g, dt)
    U = np.eye(3, dtype=complex)
    for k in range(n):
        Ox, Oy = g[k], -beta*dg[k]/alpha
        Hm = alpha*P2 + Ox/2*(a + a.conj().T) + Oy/2*1j*(a.conj().T - a)
        U = expm(-1j*Hm*dt) @ U
    return U

def ocena(U):
    # odległość od bramki X na podprzestrzeni kubitu, z dopuszczoną korektą fazy (wirtualna bramka Z) i wyciekiem
    Uq = U[:2, :2]
    best = 0
    for ph in np.linspace(-np.pi, np.pi, 721):
        Zc = np.diag([1, np.exp(1j*ph)])
        best = max(best, abs(np.trace(np.array([[0, 1], [1, 0]]).conj().T @ Zc @ Uq))**2/4)
    wyciek = abs(U[2, 1])**2 + abs(U[2, 0])**2
    return 1 - best, wyciek

for T in (8, 12, 20, 40):
    e0, l0 = ocena(impuls(T, 0.0))
    # dobór współczynnika DRAG
    wyniki = [(ocena(impuls(T, b))[0], b) for b in np.linspace(0, 1.5, 16)]
    eb, bb = min(wyniki)
    eD, lD = ocena(impuls(T, bb))
    print(f"impuls π {T:2d} ns: gauss — błąd {e0:.1e}, wyciek do |2> {l0:.1e}; "
          f"DRAG (β = {bb:.1f}) — błąd {eD:.1e}, wyciek {lD:.1e}")
```

Rozszerzenia: dodaj sąsiedni kubit odstrojony o 100 MHz i policz przesłuch od impulsu; zasymuluj niezrównoważenie mieszacza IQ (1 dB, 3°) i jego wpływ; dodaj dekoherencję (równanie Lindblada) i znajdź czas impulsu minimalizujący całkowity błąd.

## Zadania

1. Impuls gaussowski ma pole pod obwiednią π i czas trwania 20 ns. Jakie jest pole dla bramki $\sqrt{X}$?
2. Dlaczego bramka Z może być „wirtualna”?
3. Co to jest wstęga lustrzana w mieszaczu IQ i dlaczego szkodzi?
4. Anharmoniczność −200 MHz. Jaki jest rząd wielkości najkrótszego sensownego impulsu bez DRAG?
5. Jakie dwa błędy redukuje DRAG?

<details>
<summary>Odpowiedzi</summary>

1. π/2 (kąt obrotu proporcjonalny do pola)
2. Obrót wokół Z zmienia tylko fazę względną; zamiast go wykonywać, można przesunąć fazę wszystkich następnych impulsów XY o ten kąt — efekt dla pomiaru w bazie Z jest identyczny
3. Niedoskonałe zrównoważenie torów I i Q tworzy niechcianą składową po drugiej stronie lokalnego oscylatora; może trafić w częstotliwość innego kubitu lub przejścia i wywołać błędy
4. Widmo impulsu musi być wąskie w porównaniu z $\lvert\alpha\rvert$ — kilka okresów $1/\lvert\alpha\rvert$ = 5 ns, czyli kilkadziesiąt ns
5. Wyciek do stanu $\lvert 2\rangle$ i błąd fazy wywołany przesunięciem AC Starka
</details>

## Źródła

- [P. Krantz i in. — A Quantum Engineer's Guide to Superconducting Qubits (arXiv)](https://arxiv.org/abs/1904.06560) — rozdziały o bramkach jednokubitowych, DRAG i bramkach dwukubitowych
- [A. Blais i in. — Circuit Quantum Electrodynamics (arXiv)](https://arxiv.org/abs/2005.12667)
- [12.07 Mieszacze i oscylatory](../../modules/12-technika-wcz-rf/07-mieszacze-i-oscylatory.md)
