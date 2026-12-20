# M12.03 — Elementy pasywne: sprzęgacze, interferometry, pierścienie

> ścieżka magisterska (II stopień)

## Po co to jest

Obwód fotoniczny składa się z kilku podstawowych klocków: dzielników mocy, interferometrów i rezonatorów. Z nich buduje się filtry multipleksacji falowej (WDM), przełączniki, modulatory, czujniki i siatki obliczeniowe. Ten temat daje modele macierzowe tych elementów — te same, których używają symulatory obwodów fotonicznych z PDK — oraz parametry rezonatora pierścieniowego (FSR, Q, finesse, sprzężenie krytyczne), od których zależy większość nowoczesnych transceiverów.

## Teoria w pigułce

### Sprzęgacz kierunkowy

Dwa równoległe falowody w odległości ok. 200 nm wymieniają moc przez zanikające pola. Z teorii modów sprzężonych:

$$\begin{bmatrix} E_1 \\ E_2 \end{bmatrix}_{wy} = \begin{bmatrix} \cos\kappa L & -j\sin\kappa L \\ -j\sin\kappa L & \cos\kappa L \end{bmatrix}\begin{bmatrix} E_1 \\ E_2 \end{bmatrix}_{we}$$

— moc w falowodzie sprzężonym $\sin^2(\kappa L)$; pełne przeniesienie przy $L_c = \pi/(2\kappa)$, podział 50/50 przy $L_c/2$. Sprzęgacz jest wrażliwy na długość fali i szczelinę (wykładnicza zależność $\kappa$ od odstępu). Alternatywa: **MMI** (interferometr wielomodowy) — szeroki odcinek, w którym obrazy własne (*self-imaging*) dają podział 1×2 lub 2×2, mniej wrażliwy na technologię i szerszy pasmowo; **sprzęgacz Y**.

### Interferometr Macha-Zehndera (MZI)

Dzielnik → dwa ramiona z różnicą faz $\Delta\varphi$ → łącznik. Wyjścia: $\cos^2(\Delta\varphi/2)$ i $\sin^2(\Delta\varphi/2)$. Z ramionami o różnej długości $\Delta L$: $\Delta\varphi = 2\pi n_{eff}\Delta L/\lambda$ — filtr okresowy o $FSR = \lambda^2/(n_g\Delta L)$ (kaskady MZI to klasyczne multipleksery CWDM). Z przesuwnikiem fazy (grzejnik, złącze p-n) — przełącznik, modulator ([04](04-modulatory.md)), element siatki obliczeniowej ([08](08-projektowanie-i-obliczenia-fotoniczne.md)).

### Rezonator pierścieniowy

Pierścień o obwodzie $L$ sprzężony z falowodem magistrali (współczynnik przejścia $r$, transmisja obiegu $a$). Transmisja na wyjściu *through* (konfiguracja *all-pass*):

$$T = \frac{a^2 - 2ra\cos\varphi + r^2}{1 - 2ar\cos\varphi + (ra)^2},\qquad \varphi = \frac{2\pi n_{eff}L}{\lambda}$$

- **rezonanse** przy $n_{eff}L = m\lambda$; odstęp $FSR = \lambda^2/(n_gL)$;
- **sprzężenie krytyczne** $r = a$ — w rezonansie transmisja spada do zera (cała moc tracona w pierścieniu); $r > a$ — niedosprzężenie, $r < a$ — przesprzężenie (obie dają niepełne wygaszenie; przesprzężenie poszerza rezonans);
- **szerokość** (FWHM) $\approx \frac{(1 - ra)\lambda^2}{\pi n_gL\sqrt{ra}}$, dobroć $Q = \lambda/\text{FWHM}$, finesse $F = FSR/\text{FWHM}$;
- z drugim falowodem (*add-drop*) rezonans przekierowuje kanał na wyjście *drop* — filtr WDM.

Pierścienie są małe (promień 5–10 µm) i selektywne, ale bardzo czułe na temperaturę (krzem: $dn/dT \approx 1\text{,}8\cdot 10^{-4}$/K → przesunięcie rzędu 60–80 pm/K) i rozrzut produkcyjny — wymagają aktywnego strojenia ([06](06-lasery-integracja-i-budzet-lacza.md)).

### Inne elementy

Siatki Bragga w falowodzie (filtry odbiciowe), multipleksery AWG (*arrayed waveguide grating*) i echelle, rotatory i rozdzielacze polaryzacji (dwuwymiarowe sprzęgacze siatkowe lub falowody asymetryczne), linie opóźniające, przejścia między warstwami (Si–SiN).

## Przykład rozwiązany

Sprzęgacz kierunkowy o długości pełnego przeniesienia 20 µm: przy długości 5 µm do falowodu sprzężonego przechodzi 14,6% mocy, przy 10 µm — 50%, przy 20 µm — 100%, przy 30 µm — znowu 50% (moc wraca). MZI z różnicą faz 0, π/2 i π — na wyjściu „bar” 100%, 50% i 0%.

Pierścień o promieniu 10 µm (obwód 62,8 µm, $n_g$ = 4,2, straty 3 dB/cm): FSR = 9,10 nm, strata na obieg 0,43%.

| Sprzężenie | Tłumienie w rezonansie | FWHM | Q | Finesse |
|---|---|---|---|---|
| niedosprzężony ($r$ = 0,999) | 8,7 dB | 9,2 pm | 168 912 | 993,0 |
| krytyczny ($r = a$) | > 40 dB | 12,6 pm | 123 373 | 725,3 |
| przesprzężony ($r$ = 0,99) | 3,8 dB | 35,3 pm | 43 812 | 257,6 |

Przy udziale pola w krzemie ok. 90% rezonans przesuwa się o ok. 60 pm/K — zmiana temperatury o 0,2 K przesuwa go o całą szerokość rezonansu przy sprzężeniu krytycznym.

## Typowe pułapki

- **Mylenie niedosprzężenia z przesprzężeniem** — samo widmo transmisji wygląda podobnie; rozróżnia je faza lub pomiar w funkcji zmiany sprzężenia.
- **FSR liczony z $n_{eff}$** zamiast z $n_g$ — błąd o ok. 40% w falowodach krzemowych.
- **Pomijanie odbić wstecznych** — chropowatość w pierścieniach o wysokim Q rozszczepia rezonanse (sprzężenie modów przeciwbieżnych).
- **Brak zapasu strojenia** — rozrzut produkcyjny przesuwa rezonanse o nanometry, a grzejnik ma ograniczony zakres i pobiera moc.

## Ćwiczenie komputerowe

Sprzęgacz kierunkowy, MZI i widmo pierścienia w trzech reżimach sprzężenia z wyznaczeniem FSR, FWHM, Q i finesse:

```python
import numpy as np

lam0 = 1.55e-6
# Sprzęgacz kierunkowy: moc przechodzi do drugiego falowodu jak sin²(κL)
kappa = np.pi/(2*20e-6)                                    # pełne przejście po 20 µm
for L in (5e-6, 10e-6, 20e-6, 30e-6):
    print(f"sprzęgacz kierunkowy L = {L*1e6:4.0f} µm: do falowodu sprzężonego {np.sin(kappa*L)**2*100:5.1f} %")
# Interferometr Macha–Zehndera: wyjście ∝ cos²(Δφ/2)
for dphi in (0, np.pi/2, np.pi):
    print(f"MZI Δφ = {dphi/np.pi:.1f}π: wyjście „bar” {np.cos(dphi/2)**2*100:5.1f} %")
# Rezonator pierścieniowy (wszechprzepustowy): T = (a² − 2ra·cosφ + r²)/(1 − 2ar·cosφ + (ra)²)
R, ng, neff = 10e-6, 4.2, 2.44
L = 2*np.pi*R
alpha_dBcm = 3.0
a = 10**(-alpha_dBcm*100*L/20)                             # amplituda po jednym obiegu
FSR = lam0**2/(ng*L)
print(f"\npierścień R = {R*1e6:.0f} µm: obwód {L*1e6:.1f} µm, FSR = {FSR*1e9:.2f} nm, straty obiegu {(1 - a**2)*100:.2f} %")
m = round(neff*L/lam0)
lam_res = neff*L/m                                          # najbliższy rezonans (rząd m)
lam = np.linspace(lam_res - 0.3e-9, lam_res + 0.3e-9, 200001)
for nazwa, r in [("niedosprzężony (r = 0,999)", 0.999), ("krytycznie (r = a)", a), ("przesprzężony (r = 0,99)", 0.99)]:
    phi = 2*np.pi*ng*L*(1/lam - 1/lam_res)                           # faza względem rezonansu (dyspersja przez n_g)
    T = (a**2 - 2*r*a*np.cos(phi) + r**2)/(1 - 2*a*r*np.cos(phi) + (r*a)**2)
    Tmin = T.min()
    pol = lam[T < (1 + Tmin)/2]
    FWHM = pol.max() - pol.min()
    Q = lam_res/FWHM
    ext = -10*np.log10(max(Tmin, 1e-12))
    ext_s = f"{ext:5.1f} dB" if ext < 40 else "> 40 dB"
    print(f"{nazwa:28s}: tłumienie w rezonansie {ext_s}, FWHM {FWHM*1e12:6.1f} pm, Q = {Q:7.0f}, "
          f"finesse {FSR/FWHM:5.1f}")
# Wrażliwość na temperaturę: dn/dT krzemu ≈ 1,8·10⁻⁴ /K
dndT = 1.8e-4
print(f"przesunięcie rezonansu z temperaturą: ok. {lam0*dndT/ng*1e12*0.9:.0f} pm/K (przy udziale pola w krzemie ok. 90 %)")
```

Rozszerzenia: dodaj pierścień *add-drop* i policz transmisję na wyjściu *drop*; zbuduj filtr CWDM z kaskady niezrównoważonych MZI (kanały co 20 nm); dopasuj model pierścienia do zaszumionego, „zmierzonego” widma (scipy.optimize.curve_fit) i odzyskaj $r$, $a$ i $n_g$.

## Zadania

1. Sprzęgacz kierunkowy ma $L_c$ = 16 µm. Jak długi powinien być dla podziału 50/50?
2. Niezrównoważony MZI ma $\Delta L$ = 100 µm, $n_g$ = 4,2. Ile wynosi FSR przy 1550 nm?
3. Pierścień ma FSR 10 nm i Q = 20 000 przy 1550 nm. Ile wynosi FWHM i finesse?
4. Dlaczego przy sprzężeniu krytycznym transmisja w rezonansie spada do zera?
5. O ile przesunie się rezonans pierścienia przy zmianie temperatury o 5 K (60 pm/K) i ile to szerokości rezonansu o FWHM 50 pm?

<details>
<summary>Odpowiedzi</summary>

1. 8 µm (połowa $L_c$, gdzie $\sin^2(\pi/4)$ = 0,5)
2. $FSR = 1\text{,}55^2/(4\text{,}2\cdot 100)\,\mu\text{m} \approx 5\text{,}7$ nm
3. FWHM = 1550/20 000 nm = 77,5 pm; finesse = 10 nm/77,5 pm ≈ 129
4. Fala przechodząca bezpośrednio i fala wychodząca z pierścienia mają w rezonansie równe amplitudy i przeciwne fazy — interferują destrukcyjnie; cała moc jest pochłaniana w pierścieniu
5. 300 pm — 6 szerokości rezonansu; bez stabilizacji modulator lub filtr przestaje działać
</details>

## Źródła

- [D. Thomson i in. — Roadmap on silicon photonics (J. Opt. 2016, PDF)](https://optoelectronics.ece.ucsb.edu/sites/default/files/2017-06/Thomson16jo.pdf) — elementy pasywne i WDM
- [SiEPIC EBeam PDK (GitHub)](https://github.com/siepic/SiEPIC_EBeam_PDK) — sprzęgacze, Y-branch, pierścienie z modelami kompaktowymi
- [22.06 Światłowody i łącze optyczne](../../modules/22-optoelektronika-fotonika/06-swiatlowody-i-lacze-optyczne.md)
