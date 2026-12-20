# 33.03 — Niezawodność systemów: redundancja, dostępność, łańcuchy Markowa

## Po co to jest

Serwerownia, sterownik w elektrowni, system telekomunikacyjny czy układ hamulcowy nie mogą zależeć od jednego elementu. Redundancja — zdublowane zasilacze, kanały, łącza — podnosi niezawodność, ale nie zawsze tak, jak podpowiada intuicja: bez naprawy zysk bywa niewielki, układ „2 z 3” może być gorszy od pojedynczego, a przyczyny wspólne potrafią zniweczyć dublowanie. Ten temat uczy liczyć niezawodność i dostępność układów oraz rozumieć, kiedy redundancja naprawdę działa.

## Teoria w pigułce

### Schematy blokowe niezawodności

- **Szeregowy** (wszystkie potrzebne): $R = \prod R_i$, intensywności się sumują.
- **Równoległy** (wystarczy jeden, rezerwa gorąca — wszystkie pracują): $R = 1 - \prod(1 - R_i)$; dla dwóch jednakowych elementów wykładniczych MTTF $= 1\text{,}5/\lambda$ — tylko o 50% więcej niż pojedynczy.
- **Rezerwa zimna** (drugi włączany po awarii, idealny przełącznik): $R(t) = e^{-\lambda t}(1 + \lambda t)$, MTTF $= 2/\lambda$; w praktyce ograniczona niezawodnością przełącznika i wykrywania awarii.
- **k z n** (działa, gdy sprawnych jest co najmniej $k$ z $n$): $R = \sum_{i=k}^{n}\binom{n}{i}R^i(1 - R)^{n-i}$. Głosowanie „2 z 3” (TMR) zwiększa niezawodność tylko wtedy, gdy $R > 0\text{,}5$ — w długiej misji bez naprawy może być gorsze od pojedynczego elementu. Zasilacze **N+1** — jeden nadmiarowy.
- **Przyczyny wspólne** (model β): część $\beta$ intensywności uszkadza wszystkie kanały naraz (wspólne zasilanie, przepięcie, temperatura, błąd projektu, ten sam błąd w oprogramowaniu). Typowe $\beta$ 1–10%; ogranicza je różnorodność (inne elementy, inne oprogramowanie), separacja fizyczna i niezależne zasilanie.

### Naprawa i dostępność

- **Dostępność** $A = \text{MTBF}/(\text{MTBF} + \text{MTTR})$ — odsetek czasu sprawności; „pięć dziewiątek” (99,999%) to ok. 5,3 minuty niedostępności rocznie.
- Redundancja z naprawą działa zupełnie inaczej niż bez: system ulega awarii tylko wtedy, gdy drugi element uszkodzi się w czasie naprawy pierwszego; przy $\mu \gg \lambda$ MTTF układu dwóch elementów rośnie do ok. $\mu/(2\lambda^2)$.
- **Łańcuchy Markowa**: stany systemu (np. „2 sprawne”, „1 sprawny”, „0 sprawnych”) i intensywności przejść ($\lambda$ — uszkodzenia, $\mu$ — naprawy). Rozkład stacjonarny $\pi Q = 0$, $\sum\pi = 1$ daje dostępność; czas do stanu awarii — MTTF; $e^{Qt}$ — prawdopodobieństwa stanów w czasie. Pozwalają modelować wspólną ekipę naprawczą, rezerwy, pokrycie diagnostyczne i uszkodzenia ukryte (wykrywane dopiero testem okresowym).

### Uszkodzenia ukryte i testy okresowe

Element rezerwowy, którego awaria nie jest widoczna, przestaje chronić. Przy teście co $T$ średnia niedostępność rezerwy wynosi ok. $\lambda T/2$. Stąd w bezpieczeństwie funkcjonalnym metryki LFM i testy okresowe ([31.07](../31-elektronika-samochodowa/07-bezpieczenstwo-funkcjonalne-iso26262.md)), w automatyce — PFD i interwały testów (IEC 61508).

## Przykład rozwiązany

Zasilacz o MTTF 50 000 h, misja 5 lat bez naprawy:

| Układ | $R$(5 lat) | MTTF |
|---|---|---|
| jeden zasilacz | 0,4164 | 50 000 h |
| dwa w szeregu | 0,1734 | 25 000 h |
| dwa równolegle (rezerwa gorąca) | 0,6595 | 75 000 h |
| rezerwa zimna | 0,7813 | 100 000 h |
| 2 z 3 | 0,3758 | — |
| 3 z 4 (N+1) | 0,1987 | — |

Przy $R < 0\text{,}5$ głosowanie 2 z 3 jest gorsze od pojedynczego zasilacza. Przyczyny wspólne: przy $\beta$ = 2% niezawodność układu równoległego spada z 0,6595 do 0,6564, przy 10% do 0,6436.

Z naprawą (MTTR 24 h): pojedynczy zasilacz ma dostępność 0,999520 (252,2 minuty niedostępności rocznie), a dwa równoległe z jedną ekipą naprawczą — 0,999999540 (0,242 minuty rocznie). MTTF układu równoległego z naprawą rośnie do $5\text{,}216\cdot 10^7$ h (5954 lat) wobec 8,6 roku bez naprawy, a prawdopodobieństwo, że po 5 latach system jest niesprawny, wynosi $4\text{,}60\cdot 10^{-7}$. Redundancja bez naprawy daje mało — z szybką naprawą daje rzędy wielkości.

## Typowe pułapki

- **Redundancja bez wykrywania awarii** — drugi zasilacz zepsuł się rok temu i nikt nie wie; potrzebny monitoring i alarmy.
- **Wspólny element w „redundantnych” torach** — jedno złącze, jeden bezpiecznik, jedna listwa zasilająca.
- **TMR w długiej misji bez naprawy** — po czasie, gdy $R < 0\text{,}5$, głosowanie pogarsza niezawodność.
- **Dostępność bez czasu dojazdu i części zamiennych** — MTTR to nie tylko wymiana modułu, ale też wykrycie, diagnoza i logistyka.
- **Pomijanie niezawodności przełącznika** w rezerwie zimnej — często to on ogranicza całość.

## Ćwiczenie komputerowe

Niezawodność układów szeregowych, równoległych, k z n i z rezerwą zimną, przyczyny wspólne, dostępność i MTTF z łańcucha Markowa z naprawą:

```python
import numpy as np
from math import comb, exp
from scipy.linalg import expm

lam = 1/50000.0                                            # λ jednego zasilacza [1/h]
t = 8760.0*5                                               # 5 lat
R = exp(-lam*t)
print(f"jeden zasilacz: R(5 lat) = {R:.4f}, MTTF = {1/lam:.0f} h")
print(f"dwa w szeregu (oba potrzebne): R = {R**2:.4f}, MTTF = {1/(2*lam):.0f} h")
R_par = 1 - (1 - R)**2
print(f"dwa równolegle (wystarczy jeden, gorąca rezerwa): R = {R_par:.4f}, MTTF = {1.5/lam:.0f} h")
R_stb = exp(-lam*t)*(1 + lam*t)                            # rezerwa zimna, idealne przełączanie
print(f"rezerwa zimna (drugi włączany po awarii): R = {R_stb:.4f}, MTTF = {2/lam:.0f} h")
def k_z_n(k, n, R):
    return sum(comb(n, i)*R**i*(1 - R)**(n - i) for i in range(k, n + 1))
print(f"2 z 3 (np. głosowanie większościowe): R = {k_z_n(2, 3, R):.4f}")
print(f"N+1: 3 z 4 zasilaczy (każdy 1/3 mocy): R = {k_z_n(3, 4, R):.4f}")
# Uszkodzenia o wspólnej przyczynie (model β): część β intensywności uszkadza oba kanały naraz
for beta in (0.0, 0.02, 0.10):
    lam_n, lam_c = (1 - beta)*lam, beta*lam
    Rn = exp(-lam_n*t)
    print(f"β = {beta:.2f}: dwa równolegle z przyczyną wspólną: R = {(1 - (1 - Rn)**2)*exp(-lam_c*t):.4f}")

# Dostępność z naprawą: łańcuch Markowa dla dwóch zasilaczy równoległych, jedna ekipa naprawcza
mu = 1/24.0                                                # średni czas naprawy 24 h
Qm = np.array([[-2*lam, 2*lam, 0], [mu, -(mu + lam), lam], [0, mu, -mu]])   # stany: 2 sprawne, 1 sprawny, 0
A_sys = np.linalg.solve(np.vstack([Qm.T[:-1], np.ones(3)]), np.array([0, 0, 1.0]))
print(f"\njeden zasilacz z naprawą 24 h: dostępność A = {1/lam/(1/lam + 24):.6f} "
      f"(niedostępność {24/(1/lam + 24)*8760*60:.1f} min/rok)")
print(f"dwa równolegle z naprawą: dostępność A = {A_sys[0] + A_sys[1]:.9f} "
      f"(niedostępność {A_sys[2]*8760*60:.3f} min/rok)")
# MTTF układu równoległego z naprawą (czas do pierwszego stanu 0)
Qt = Qm[:2, :2]
mttf = np.linalg.solve(-Qt, np.ones(2))[0]
print(f"MTTF dwóch równoległych z naprawą: {mttf:.3e} h = {mttf/8760:.0f} lat (bez naprawy: {1.5/lam/8760:.1f} roku)")
P = expm(Qm*t)[0]
print(f"prawdopodobieństwo, że po 5 latach system jest niesprawny: {P[2]:.2e}")
```

Rozszerzenia: dodaj do modelu Markowa pokrycie diagnostyczne $c$ (część uszkodzeń wykrywanych natychmiast, reszta ukryta do testu okresowego); policz, przy jakim czasie misji TMR przestaje się opłacać; porównaj dostępność przy jednej i dwóch ekipach naprawczych.

## Zadania

1. Trzy elementy w szeregu mają $R$ = 0,99, 0,98, 0,95. Ile wynosi niezawodność układu?
2. Dwa jednakowe elementy o $\lambda$ = 10⁻⁴/h w rezerwie gorącej. Ile wynosi MTTF?
3. System o MTBF 8000 h i MTTR 4 h. Ile wynosi dostępność i niedostępność w godzinach na rok?
4. Dlaczego układ 2 z 3 może być gorszy od pojedynczego elementu?
5. Co to jest model β uszkodzeń o wspólnej przyczynie i jak się z nimi walczy?

<details>
<summary>Odpowiedzi</summary>

1. $0\text{,}99\cdot 0\text{,}98\cdot 0\text{,}95 \approx 0\text{,}922$
2. $1\text{,}5/\lambda = 15\,000$ h
3. $A = 8000/8004 \approx 0\text{,}9995$; niedostępność ok. $8760\cdot 4/8004 \approx 4\text{,}4$ h/rok
4. $R_{2z3} = 3R^2 - 2R^3$, co jest mniejsze od $R$ dla $R < 0\text{,}5$ — gdy elementy są już mocno zużyte, większa liczba elementów zwiększa szansę dwóch uszkodzeń
5. Zakłada, że ułamek $\beta$ intensywności uszkodzeń dotyka jednocześnie wszystkich kanałów (wspólna przyczyna); ogranicza się go różnorodnością sprzętu i oprogramowania, separacją fizyczną i elektryczną, niezależnym zasilaniem i ochroną przed wspólnymi narażeniami
</details>

## Źródła

- [NIST/SEMATECH e-Handbook — 8.1.8: Evaluate reliability bottom-up (modele szeregowe, równoległe, k z n)](https://itl.nist.gov/div898/handbook/apr/apr_d.htm)
- [NASA — Fault Tree Handbook with Aerospace Applications (PDF)](https://extapps.ksc.nasa.gov/reliability/Documents/Fault_Tree_Handbook_with_Aerospace_Applications_August_2002.pdf) — przyczyny wspólne, modele Markowa
- [21.08 Szum wąskopasmowy i procesy punktowe](../21-procesy-losowe-szum/08-szum-waskopasmowy-i-procesy-punktowe.md) — proces Poissona
