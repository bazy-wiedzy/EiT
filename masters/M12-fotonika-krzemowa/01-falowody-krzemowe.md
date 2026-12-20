# M12.01 — Falowody krzemowe

> ścieżka magisterska (II stopień)

## Po co to jest

Fotonika krzemowa przenosi światło w falowodach wytrawionych w cienkiej warstwie krzemu na tlenku (SOI) — tymi samymi narzędziami, którymi produkuje się układy CMOS. Ogromny kontrast współczynników załamania krzemu (3,48) i dwutlenku krzemu (1,44) pozwala prowadzić światło w paskach o przekroju ułamka mikrometra i zginać je z promieniem kilku mikrometrów — tysiące elementów optycznych mieszczą się na milimetrze kwadratowym. Ten temat daje rachunek modów falowodu, od którego zależy projekt wszystkich dalszych elementów.

## Teoria w pigułce

### Platforma SOI

Warstwa krzemu 220 nm (standard dla 1550 nm; także 300–500 nm dla niektórych zastosowań i pasma 1310 nm) na 2–3 µm tlenku zakopanego (BOX), przykryta tlenkiem. Krzem jest przezroczysty dla $\lambda > 1\text{,}1\,\mu\text{m}$ — pracuje się w pasmach O (ok. 1310 nm) i C (ok. 1550 nm). Typy falowodów: **paskowy** (*strip*, wytrawiony do tlenku — najmniejsze zgięcia), **żeberkowy** (*rib*, częściowo wytrawiony — mniejsze straty, możliwość kontaktów elektrycznych do modulatorów), azotek krzemu (SiN — mniejszy kontrast, bardzo małe straty, szersze pasmo przezroczystości).

### Mody falowodu płaskiego

Dla symetrycznego falowodu o grubości $d$ i współczynnikach $n_1 > n_2$:

- parametr $V = \frac{\pi d}{\lambda}\sqrt{n_1^2 - n_2^2}$; liczba modów TE ok. $\lceil 2V/\pi\rceil$, falowód jest jednomodowy dla $V < \pi/2$;
- mody TE z równania $\tan\!\left(u - \frac{m\pi}{2}\right) = \frac{\sqrt{V^2 - u^2}}{u}$, gdzie $u = k_x d/2$; dla TM prawa strona mnożona przez $(n_1/n_2)^2$;
- **współczynnik efektywny** $n_{eff} = \beta/k_0$ (stała propagacji przez liczbę falową w próżni), $n_2 < n_{eff} < n_1$.

### Falowód paskowy

Mody falowodu dwuwymiarowego liczy się numerycznie (solvery modów FDE/FEM); szybkie przybliżenie daje **metoda indeksu efektywnego**: najpierw falowód płaski w pionie (grubość 220 nm → $n_{slab}$), potem w poziomie (szerokość $w$, rdzeń $n_{slab}$). Typowy falowód 500 × 220 nm przy 1550 nm jest jednomodowy dla polaryzacji TE, ma $n_{eff} \approx 2\text{,}4$ i $n_g \approx 4\text{,}2$ (wartości z dokładnych solverów; metoda indeksu efektywnego przeszacowuje $n_{eff}$, a zaniża $n_g$).

### Współczynnik grupowy i dyspersja

$n_g = n_{eff} - \lambda\,\frac{dn_{eff}}{d\lambda}$ — wyznacza prędkość grupową, FSR interferometrów i rezonatorów ($FSR = \lambda^2/(n_g L)$, [03](03-elementy-pasywne.md)). W falowodach krzemowych $n_g$ jest znacznie większy od $n_{eff}$, bo pole silnie zależy od długości fali (dyspersja falowodowa).

### Straty i zgięcia

- **Rozpraszanie na chropowatości ścian** — dominuje w falowodach paskowych: 1–3 dB/cm; żeberkowe i szersze falowody — poniżej 1 dB/cm.
- **Zgięcia**: duży kontrast pozwala na promienie 2–5 µm z małymi stratami; przejście między odcinkami prostymi i zgiętymi zmniejsza straty niedopasowania modu.
- **Absorpcja** przez nośniki swobodne w domieszkowanych obszarach (modulatory) i metalach (elektrody), dwufotonowa przy dużych mocach.
- Duży kontrast ma też wady: silna wrażliwość na wymiary (rozrzut szerokości o 1 nm zmienia $n_{eff}$ i przesuwa rezonanse, [08](08-projektowanie-i-obliczenia-fotoniczne.md)) i silna dwójłomność — układy działają dla jednej polaryzacji.

## Przykład rozwiązany

Falowody płaskie Si/SiO₂ przy 1550 nm: 100 nm — $V$ = 0,64, jeden mod TE ($n_{eff}$ = 2,1891); 220 nm — $V$ = 1,41, jeden mod (2,8478); 300 nm — $V$ = 1,92, dwa mody (3,0492 i 1,6846); 500 nm — $V$ = 3,20, trzy mody.

Falowody paskowe 220 nm (metoda indeksu efektywnego):

| Szerokość | $n_{eff}$ | $n_g$ |
|---|---|---|
| 400 nm | 2,319 | 3,95 |
| 450 nm | 2,417 | 3,93 |
| 500 nm | 2,491 | 3,89 |
| 600 nm | 2,593 | 3,82 |
| 800 nm | 2,700 | 3,73 |

Szerszy falowód silniej trzyma mod ($n_{eff}$ rośnie, wrażliwość na chropowatość maleje), ale powyżej ok. 500 nm pojawia się drugi mod TE. Straty 0,5, 2 i 3 dB/cm to po centymetrze odpowiednio 89%, 63% i 50% mocy. Kontrast Δn = 2,03 wobec ok. 0,005 w światłowodzie jednomodowym — stąd zgięcia o promieniu mikrometrów zamiast centymetrów.

## Typowe pułapki

- **Falowód wielomodowy** w obwodzie interferencyjnym — wzbudzony wyższy mod niszczy kontrast interferometrów i dokładność filtrów.
- **Mylenie $n_{eff}$ z $n_g$** — do warunku rezonansu potrzebny $n_{eff}$, do odstępu rezonansów $n_g$.
- **Zbyt ciasne zgięcia** — mod wypływa na zewnątrz i jest tracony do podłoża; trzeba policzyć lub zasymulować.
- **Pomijanie polaryzacji** — mod TM w paskowym falowodzie 220 nm ma zupełnie inne $n_{eff}$; układ dla TE nie działa dla TM.

## Ćwiczenie komputerowe

Mody TE falowodów płaskich różnej grubości, współczynniki efektywny i grupowy falowodu paskowego metodą indeksu efektywnego oraz straty propagacyjne:

```python
import numpy as np
from scipy.optimize import brentq

n_si, n_ox = 3.476, 1.444
def mody_slab(d, n1, n2, lam, pol="TE"):
    """Symetryczny falowód płaski. Zmienna u = kx·d/2, V = k0·d/2·√(n1² − n2²).
    Mod m: TE  tan(u − mπ/2) = √(V² − u²)/u,  TM  tan(u − mπ/2) = (n1/n2)²·√(V² − u²)/u."""
    k0 = 2*np.pi/lam
    V = k0*d/2*np.sqrt(n1**2 - n2**2)
    c = 1.0 if pol == "TE" else (n1/n2)**2
    neff = []
    m = 0
    while m*np.pi/2 < V:
        lo, hi = m*np.pi/2 + 1e-9, min((m + 1)*np.pi/2, V) - 1e-9
        f = lambda u: np.tan(u - m*np.pi/2) - c*np.sqrt(max(V**2 - u**2, 0))/u
        if f(lo)*f(hi) < 0:
            u = brentq(f, lo, hi)
            neff.append(np.sqrt(n1**2 - (2*u/(k0*d))**2))
        m += 1
    return V, neff
lam = 1.55e-6
for d in (100e-9, 220e-9, 300e-9, 500e-9):
    V, ne = mody_slab(d, n_si, n_ox, lam)
    print(f"warstwa Si {d*1e9:3.0f} nm: V = {V:.2f}, mody TE: " + ", ".join(f"{n:.4f}" for n in ne))
# Metoda indeksu efektywnego: 1) pionowo warstwa 220 nm (TE), 2) poziomo pasek o szerokości w z n_slab (TM)
def neff_pasek(w, lam, h=220e-9):
    n_slab = mody_slab(h, n_si, n_ox, lam, "TE")[1][0]
    mody = mody_slab(w, n_slab, n_ox, lam, "TM")[1]
    return mody[0], len(mody)
for w in (400e-9, 450e-9, 500e-9, 600e-9, 800e-9):
    ne, nm = neff_pasek(w, lam)
    dl = 1e-9
    ng = ne - lam*(neff_pasek(w, lam + dl)[0] - neff_pasek(w, lam - dl)[0])/(2*dl)
    print(f"pasek 220 × {w*1e9:.0f} nm: n_eff ≈ {ne:.3f}, n_g ≈ {ng:.2f} (metoda indeksu efektywnego)")
# Straty propagacyjne
for dBcm in (0.5, 2.0, 3.0):
    print(f"straty {dBcm} dB/cm: po 1 cm zostaje {10**(-dBcm/10)*100:.0f} % mocy")
print(f"kontrast Δn: krzem/SiO2 {n_si - n_ox:.2f}, światłowód jednomodowy ok. 0,005")
```

Rozszerzenia: dodaj dyspersję materiałową krzemu (wzór Sellmeiera) i porównaj $n_g$; znajdź szerokość odcięcia drugiego modu TE; porównaj z wynikami otwartego solvera modów (np. biblioteki femwell lub EMpy) dla przekroju 500 × 220 nm.

## Zadania

1. Do jakiej grubości warstwa krzemu w tlenku jest jednomodowa przy 1550 nm (warunek $V < \pi/2$)?
2. Dlaczego falowód krzemowy można zgiąć z promieniem kilku mikrometrów, a światłowód nie?
3. Falowód ma $n_g = 4\text{,}2$. Ile wynosi opóźnienie grupowe na 1 mm?
4. Straty 2 dB/cm. Jaka część mocy dociera po przejściu 3 mm?
5. Czym różni się falowód paskowy od żeberkowego i kiedy stosuje się każdy z nich?

<details>
<summary>Odpowiedzi</summary>

1. $d < \frac{\lambda}{2\sqrt{n_1^2 - n_2^2}} = \frac{1\text{,}55}{2\cdot 3\text{,}16}\,\mu\text{m} \approx 245$ nm
2. Kontrast współczynników (ok. 2) jest ok. 400 razy większy niż w światłowodzie (ok. 0,005); mod jest silnie związany z rdzeniem i nie wycieka przy ostrym zgięciu
3. $\tau = n_g L/c = 4\text{,}2\cdot 10^{-3}/3\cdot 10^8 \approx 14$ ps
4. $10^{-0\text{,}6/10} \approx 87\%$
5. Paskowy jest wytrawiony do tlenku — najmniejsze promienie zgięcia i gęste upakowanie, ale większe straty od chropowatości; żeberkowy ma pozostawioną cienką warstwę krzemu po bokach — mniejsze straty i możliwość domieszkowania i kontaktów (modulatory, grzejniki), kosztem większych promieni zgięć
</details>

## Źródła

- [D. Thomson i in. — Roadmap on silicon photonics (J. Opt. 2016, PDF)](https://optoelectronics.ece.ucsb.edu/sites/default/files/2017-06/Thomson16jo.pdf) — sekcja o platformie falowodowej
- [SiEPIC EBeam PDK (GitHub)](https://github.com/siepic/SiEPIC_EBeam_PDK) — parametry falowodów standardowego procesu
- [11.06 Linie praktyczne i falowody](../../modules/11-pole-em-linie-anteny/06-linie-praktyczne-i-falowody.md)
- [22.06 Światłowody i łącze optyczne](../../modules/22-optoelektronika-fotonika/06-swiatlowody-i-lacze-optyczne.md)
