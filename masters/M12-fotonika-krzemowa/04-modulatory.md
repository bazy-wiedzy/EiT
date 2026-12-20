# M12.04 — Modulatory krzemowe

> ścieżka magisterska (II stopień)

## Po co to jest

Modulator zamienia sygnał elektryczny na optyczny — to serce każdego transceivera. Krzem nie ma liniowego efektu elektrooptycznego (efektu Pockelsa), więc modulatory krzemowe wykorzystują zmianę współczynnika załamania przez nośniki swobodne (dyspersję plazmową). Efekt jest słaby, co wymusza kompromisy: długie interferometry z elektrodami falowymi albo małe, ale czułe na temperaturę modulatory pierścieniowe. Ten temat daje rachunek, który pozwala ocenić długość, napięcie, pasmo i energię na bit modulatora.

## Teoria w pigułce

### Dyspersja plazmowa

Empiryczne wzory Sorefa–Bennetta (przy 1550 nm, koncentracje w cm⁻³):

$$\Delta n = -8\text{,}8\cdot 10^{-22}\Delta N - 8\text{,}5\cdot 10^{-18}(\Delta P)^{0\text{,}8}$$
$$\Delta\alpha = 8\text{,}5\cdot 10^{-18}\Delta N + 6\text{,}0\cdot 10^{-18}\Delta P\ \ [\text{cm}^{-1}]$$

Zmiana współczynnika rzędu $10^{-4}$–$10^{-3}$ zawsze idzie w parze z absorpcją — modulator fazy jest też (niechcianym) modulatorem amplitudy.

### Sposoby zmiany koncentracji nośników

- **Zubożenie złącza p-n** (*carrier depletion*) — polaryzacja zaporowa rozszerza warstwę zubożoną ($W \propto \sqrt{V_{bi} + V}$) w poprzek falowodu żeberkowego. Szybkie (pasmo ograniczone RC, dziesiątki GHz), ale słabe: $V_\pi L$ 1,5–3 V·cm.
- **Wstrzykiwanie nośników** (dioda p-i-n w kierunku przewodzenia) — silny efekt ($V_\pi L$ poniżej 0,1 V·cm), ale wolny (czas życia nośników — ns) i stratny; wymaga preemfazy.
- **Kondensator MOS** (SISCAP) — akumulacja nośników przy cienkim tlenku; silniejszy niż zubożenie, większa pojemność.
- **Materiały hybrydowe**: cienkowarstwowy niobian litu (TFLN) na krzemie i polimery elektrooptyczne (efekt Pockelsa, $V_\pi L$ ok. 2 V·cm z bardzo dużym pasmem i liniowością), modulatory elektroabsorpcyjne GeSi (efekt Franza-Kiełdysza), materiały plazmoniczne i BTO.

### Modulator Macha-Zehndera (MZM)

Przesuwniki fazy w obu ramionach (sterowanie przeciwsobne). Kluczowe parametry: $V_\pi$ i $V_\pi L$, strata wtrąceniowa (straty od domieszkowania, kilka dB), współczynnik wygaszenia, pasmo. Przy długości milimetrów pojemność złącza (rzędu pF) z rezystancją 50 Ω daje pasmo kilku GHz — stosuje się **elektrody z falą bieżącą** (*travelling wave*): linię transmisyjną dopasowaną impedancyjnie, w której fala elektryczna biegnie razem z optyczną; pasmo ograniczają niedopasowanie prędkości i straty linii. Alternatywa: segmentowane MZM sterowane bezpośrednio przez wiele sterowników CMOS.

### Modulator pierścieniowy

Złącze p-n w pierścieniu przesuwa rezonans; przy pracy na zboczu rezonansu mała zmiana $n_{eff}$ daje dużą zmianę transmisji. Zalety: kilka µm średnicy, pojemność kilku fF, energia rzędu fJ/bit, naturalne łączenie z WDM (każdy pierścień moduluje swoją długość fali). Wady: pasmo ograniczone też czasem życia fotonów w rezonatorze ($\tau = Q\lambda/(2\pi c)$ — kompromis między czułością a szybkością), wrażliwość na temperaturę i rozrzut (konieczne strojenie i sprzężenie zwrotne), nieliniowa charakterystyka (trudniej z PAM4), samonagrzewanie.

### Energia przełączania

Dla sterowania napięciowego pojemności $C$ amplitudą $V$ energia na bit przy losowych danych ok. $CV^2/4$. Modulatory pierścieniowe: jednostki fJ; MZM z elektrodą falową: dominuje moc w terminacji i sterowniku — pJ/bit.

## Przykład rozwiązany

Wzory Sorefa–Bennetta przy $\Delta N = \Delta P$: przy $10^{17}$ cm⁻³ — $\Delta n = -4\text{,}26\cdot 10^{-4}$, $\Delta\alpha$ = 1,4 cm⁻¹ (6 dB/cm); przy $10^{18}$ — $-3\text{,}02\cdot 10^{-3}$ i 14,5 cm⁻¹ (63 dB/cm); przy $10^{19}$ — $-2\text{,}23\cdot 10^{-2}$ i 145 cm⁻¹ (630 dB/cm). Silniejsze domieszkowanie daje większą zmianę współczynnika, ale i ogromne straty — dlatego domieszkuje się umiarkowanie i tylko w pobliżu złącza.

Złącze p-n w falowodzie ($N_a = N_d = 5\cdot 10^{17}$ cm⁻³): szerokość zubożenia przy 0, 1, 2 i 4 V wynosi 68, 99, 122 i 159 nm. Zmiana efektywnego współczynnika i wydajność:

| Napięcie | $\Delta n_{eff}$ | Długość dla π | $V_\pi L$ |
|---|---|---|---|
| 1 V | $4\text{,}12\cdot 10^{-5}$ | 18,8 mm | 1,88 V·cm |
| 2 V | $7\text{,}23\cdot 10^{-5}$ | 10,7 mm | 2,14 V·cm |
| 4 V | $1\text{,}21\cdot 10^{-4}$ | 6,4 mm | 2,56 V·cm |

$V_\pi L$ rośnie z napięciem, bo zubożenie rośnie z pierwiastkiem napięcia. MZM o długości 3 mm ma pojemność ok. 0,78 pF — z elektrodą skupioną i źródłem 50 Ω pasmo wynosiłoby tylko 4,1 GHz, stąd elektrody z falą bieżącą.

Modulator pierścieniowy o promieniu 5 µm: przy 1 V rezonans przesuwa się o 16 pm (pojemność 4,9 fF, energia 1,2 fJ/bit), przy 2 V — o 28 pm (4,0 fF, 4,0 fJ/bit). Przesunięcie porównywalne z szerokością rezonansu wystarcza do modulacji przy energii tysiąc razy mniejszej niż w MZM.

## Typowe pułapki

- **Zapominanie o absorpcji nośników** — strata wtrąceniowa modulatora często dominuje w budżecie łącza.
- **Pasmo liczone tylko z RC** dla pierścieni o wysokim Q — czas życia fotonów może być ważniejszy.
- **Ignorowanie chirpu** (modulacja fazy towarzysząca amplitudowej) w łączach z dyspersją.
- **Energia „fJ/bit” bez sterownika, strojenia i lasera** — pełna energia łącza to pJ/bit ([06](06-lasery-integracja-i-budzet-lacza.md)).

## Ćwiczenie komputerowe

Wzory Sorefa–Bennetta, szerokość zubożenia złącza p-n, $V_\pi L$ modulatora MZ, pasmo z elektrodą skupioną i energia modulatora pierścieniowego:

```python
import numpy as np

q, eps0 = 1.602e-19, 8.854e-12
eps_si = 11.7*eps0
# Efekt dyspersji plazmowej (Soref–Bennett, 1550 nm): Δn = −8,8·10⁻²² ΔNe − 8,5·10⁻¹⁸ ΔNh^0,8 [cm⁻³]
def dn(dNe, dNh):
    return -(8.8e-22*dNe + 8.5e-18*dNh**0.8)
def dalpha(dNe, dNh):
    return 8.5e-18*dNe + 6.0e-18*dNh                       # [1/cm]
for N in (1e17, 1e18, 1e19):
    print(f"ΔN = ΔP = {N:.0e} cm⁻³: Δn = {dn(N, N):.2e}, Δα = {dalpha(N, N):.1f} 1/cm ({dalpha(N, N)*4.343:.0f} dB/cm)")
# Złącze PN w falowodzie (zubożanie): szerokość warstwy zubożonej W(V) = √(2ε(Vbi + V)(Na + Nd)/(q Na Nd))
Na = Nd = 5e17*1e6                                         # m⁻³
Vbi = 0.9
def W(V):
    return np.sqrt(2*eps_si*(Vbi + V)*(Na + Nd)/(q*Na*Nd))
lam, w_wg, ng = 1.55e-6, 0.5e-6, 4.0
Gamma = 0.8                                                 # udział mocy modu w krzemie
for V in (0, 1, 2, 4):
    print(f"polaryzacja zaporowa {V} V: szerokość zubożenia {W(V)*1e9:.0f} nm")
def dneff(V):
    dW = W(V) - W(0)                                        # dodatkowo zubożony obszar (po połowie w p i n)
    frac = dW/w_wg                                          # część przekroju modu objęta zmianą
    return -Gamma*frac*0.5*(dn(Nd/1e6, 0) + dn(0, Na/1e6)) # zubożenie usuwa nośniki -> n rośnie
for V in (1, 2, 4):
    d = dneff(V)
    L_pi = lam/(2*d)
    print(f"{V} V: Δn_eff = {d:.2e}, długość dla przesunięcia π: {L_pi*1e3:.1f} mm -> VπL ≈ {V*L_pi*100:.2f} V·cm")
# Modulator MZ: transmisja cos² i współczynnik ekstynkcji; pojemność złącza i pasmo RC
L = 3e-3
C_j = eps_si/W(1)*0.25e-6*L                                 # pojemność złącza (wysokość ok. 250 nm na całej długości)
print(f"MZM {L*1e3:.0f} mm: pojemność złącza ok. {C_j*1e12:.2f} pF -> elektroda skupiona z 50 Ω: pasmo {1/(2*np.pi*50*C_j)/1e9:.1f} GHz "
      f"(stąd elektrody z falą bieżącą)")
# Modulator pierścieniowy: przesunięcie rezonansu Δλ = λ·Δn_eff/n_g
R = 5e-6
for V in (1, 2):
    dl = lam*dneff(V)/ng
    C_r = eps_si/W(V)*0.25e-6*2*np.pi*R*0.6
    print(f"pierścień R = 5 µm, {V} V: przesunięcie rezonansu {dl*1e12:.0f} pm, pojemność {C_r*1e15:.1f} fF, "
          f"energia przełączania CV²/4 = {C_r*V**2/4*1e15:.1f} fJ/bit")
```

Rozszerzenia: policz pasmo elektrody z falą bieżącą przy niedopasowaniu prędkości ($n_{RF}$ = 3,5, $n_g$ = 4,2) dla długości 3 mm; dodaj ograniczenie czasem życia fotonów pierścienia dla Q = 5000 i 20 000; zasymuluj diagram oka pierścienia na zboczu rezonansu.

## Zadania

1. Ile wynosi $\Delta n$ według wzorów Sorefa–Bennetta dla $\Delta N = \Delta P = 5\cdot 10^{17}$ cm⁻³?
2. MZM ma $V_\pi L$ = 2 V·cm i długość 4 mm. Ile wynosi $V_\pi$?
3. Dlaczego modulator wstrzykiwania nośników jest wolny?
4. Pierścień ma Q = 10 000 przy 1550 nm. Ile wynosi czas życia fotonów i odpowiadające mu pasmo $1/(2\pi\tau)$?
5. Modulator pierścieniowy ma pojemność 10 fF i amplitudę 1,5 V. Ile wynosi energia na bit?

<details>
<summary>Odpowiedzi</summary>

1. $-8\text{,}8\cdot 10^{-22}\cdot 5\cdot 10^{17} - 8\text{,}5\cdot 10^{-18}\cdot(5\cdot 10^{17})^{0\text{,}8} \approx -4\text{,}4\cdot 10^{-4} - 1\text{,}2\cdot 10^{-3} \approx -1\text{,}7\cdot 10^{-3}$
2. $V_\pi = 2/0\text{,}4 = 5$ V
3. Zmiana koncentracji nośników zależy od ich rekombinacji — czas życia nośników w krzemie to ok. ns, co ogranicza pasmo do setek MHz bez preemfazy
4. $\tau = 10^4\cdot 1\text{,}55\cdot 10^{-6}/(2\pi\cdot 3\cdot 10^8) \approx 8\text{,}2$ ps; pasmo ok. 19 GHz
5. $CV^2/4 = 10\cdot 10^{-15}\cdot 2\text{,}25/4 \approx 5\text{,}6$ fJ/bit
</details>

## Źródła

- [D. Thomson i in. — Roadmap on silicon photonics (J. Opt. 2016, PDF)](https://optoelectronics.ece.ucsb.edu/sites/default/files/2017-06/Thomson16jo.pdf) — sekcja o modulatorach
- [G. Reed i in. — Recent breakthroughs in carrier depletion based silicon optical modulators (Nanophotonics 2014, PDF)](https://eprints.soton.ac.uk/367536/1/Modulator_20review_20-_20submitted.pdf) — przegląd modulatorów zubożeniowych
- [C. Galland i in. — Broadband on-chip optical non-reciprocity using phase modulators (arXiv)](https://arxiv.org/abs/1405.1169) — dodatek z wzorami Sorefa–Bennetta
- [22.03 Lasery półprzewodnikowe](../../modules/22-optoelektronika-fotonika/03-lasery-polprzewodnikowe.md)
