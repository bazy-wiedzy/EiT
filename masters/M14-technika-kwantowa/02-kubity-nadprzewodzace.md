# M14.02 — Kubity nadprzewodzące

> ścieżka magisterska (II stopień)

## Po co to jest

Kubity nadprzewodzące to obwody elektryczne — kondensatory, indukcyjności i złącza Josephsona — wytwarzane technikami litograficznymi podobnymi do mikroelektroniki. Pracują w paśmie mikrofalowym (4–8 GHz), więc steruje się nimi i odczytuje je aparaturą radiową. To dlatego elektronicy RF i projektanci układów scalonych są w tej branży tak potrzebni. Ten temat pokazuje, jak z rezonatora LC powstaje kubit i jak dobiera się jego parametry.

## Teoria w pigułce

### Od oscylatora do kubitu

- Rezonator LC w stanie kwantowym ma równo odległe poziomy energii $E_n = \hbar\omega(n + \frac12)$ — impuls o częstotliwości $\omega$ wzbudza wszystkie przejścia naraz, więc nie można wydzielić dwóch poziomów.
- **Złącze Josephsona** (dwa nadprzewodniki przedzielone ok. 1–2 nm tlenku, zwykle Al/AlOx/Al) działa jak nieliniowa indukcyjność: prąd $I = I_c\sin\varphi$, energia $-E_J\cos\varphi$, gdzie $E_J = \hbar I_c/(2e)$. Nieliniowość sprawia, że poziomy nie są równo odległe — dwa najniższe tworzą kubit.
- Prąd krytyczny z rezystancji normalnej złącza (wzór Ambegaokara–Baratoffa): $I_cR_N = \pi\Delta/(2e)$; dla aluminium $\Delta \approx 180\,\mu\text{eV}$. Rezystancję mierzy się w temperaturze pokojowej — to sposób kontroli produkcji.

### Transmon

- Hamiltonian $H = 4E_C(\hat{n} - n_g)^2 - E_J\cos\hat{\varphi}$, gdzie $E_C = e^2/(2C)$ — energia ładowania, $\hat n$ — liczba par Coopera, $n_g$ — ładunek offsetowy (losowy, zależny od otoczenia).
- **Transmon** to złącze zbocznikowane dużą pojemnością: $E_J/E_C \approx 50$–100. Wtedy dyspersja ładunkowa (zależność częstotliwości od $n_g$) maleje wykładniczo, a anharmoniczność tylko potęgowo — kubit jest odporny na szum ładunkowy, a nadal da się go adresować.
- Przybliżenia: $f_{01} \approx \sqrt{8E_JE_C} - E_C$, anharmoniczność $\alpha = f_{12} - f_{01} \approx -E_C$ (typowo −200 do −300 MHz).
- Wariant **przestrajalny**: złącze zastąpione pętlą SQUID z dwoma złączami — $E_J$ zależy od strumienia magnetycznego (linia Z), kosztem wrażliwości na szum strumienia.
- Inne kubity: fluxonium (duża indukcyjność, mała częstotliwość, duża anharmoniczność i długie $T_1$), kubity z kotami bozonowymi w rezonatorach, kubity z ochroną topologiczną (badania).

### Elektrodynamika obwodów (cQED)

Kubit sprzężony pojemnościowo (stała $g$) z rezonatorem: w reżimie dyspersyjnym ($\lvert\Delta\rvert = \lvert\omega_q - \omega_r\rvert \gg g$) częstotliwość rezonatora zależy od stanu kubitu (przesunięcie $\pm\chi$) — podstawa odczytu ([06](06-odczyt-i-wzmacniacze-kwantowe.md)). Sprzężenia kubit–kubit: bezpośrednie pojemnościowe, przez rezonator (magistrala) lub przez przestrajalne sprzęgacze, które pozwalają włączać i wyłączać oddziaływanie.

### Wytwarzanie

Podłoże krzemowe lub szafirowe, warstwy Al, Nb, Ta (tantal — mniejsze straty dielektryczne w tlenkach powierzchniowych), złącza metodą naparowania pod kątem (Dolan, Manhattan), mostki powietrzne, połączenia 3D (flip-chip, przelotki w krzemie) dla większych procesorów. Projekt elektromagnetyczny układu (rezonatory, linie, pojemności) robi się symulatorami pola — patrz [M04](../M04-mikrofale-anteny-metody-pola/).

## Przykład rozwiązany

$E_C/h$ = 250 MHz odpowiada pojemności 77,5 fF. Widmo z pełnej diagonalizacji hamiltonianu w bazie ładunkowej:

| $E_J/E_C$ | $f_{01}$ | Anharmoniczność | Dyspersja ładunkowa | $\sqrt{8E_JE_C} - E_C$ |
|---|---|---|---|---|
| 1 (pudełko Coopera) | 1,025 GHz | −994,8 MHz | 776 MHz | 0,457 GHz |
| 5 | 1,411 GHz | −881,2 MHz | 268 MHz | 1,331 GHz |
| 20 | 2,889 GHz | −363,8 MHz | 4,35 MHz | 2,912 GHz |
| 50 | 4,735 GHz | −287,3 MHz | 9,91 kHz | 4,750 GHz |
| 100 | 6,811 GHz | −273,9 MHz | 6,3 Hz | 6,821 GHz |

Przy $E_J/E_C$ = 50 dyspersja ładunkowa spada do ok. 10 kHz (szum ładunkowy praktycznie przestaje rozfazowywać kubit), a anharmoniczność ok. −290 MHz nadal pozwala adresować przejście 0–1. Prosty wzór dobrze działa dla transmonu, a zawodzi dla małych $E_J/E_C$.

Złącze aluminiowe: $R_N$ = 8 kΩ daje $I_c$ = 35,3 nA, $E_J/h$ = 17,55 GHz, $E_J/E_C$ = 70,2 i $f_{01}$ ≈ 5,68 GHz; 10 kΩ — 28,3 nA, 14,04 GHz, 56,2, 5,05 GHz; 15 kΩ — 18,8 nA, 9,36 GHz, 37,4, 4,08 GHz. Rozrzut rezystancji złączy o kilka procent rozstraja kubity o dziesiątki MHz — dlatego stosuje się ich korektę (np. wyżarzanie laserowe) lub kubity przestrajalne.

Stosunek $hf/kT$ dla 5 GHz: przy 300 K — 0,001, przy 4 K — 0,060, przy 100 mK — 2,4, przy 20 mK — 12,0. Dopiero w kriostacie rozcieńczalnikowym kubit pozostaje w stanie podstawowym ([03](03-dekoherencja-i-szum.md), [05](05-kriogenika-i-elektronika-sterujaca.md)).

## Typowe pułapki

- **Liczenie częstotliwości tylko ze wzoru przybliżonego** przy małym $E_J/E_C$ — błąd setek MHz.
- **Za mała anharmoniczność** — szybkie impulsy wzbudzają przejście 1–2 (wyciek, [04](04-bramki-i-sterowanie-mikrofalowe.md)).
- **Pomijanie pasożytniczych modów** obudowy i podłoża — rezonanse pudełka w paśmie pracy sprzęgają się z kubitami.
- **Kolizje częstotliwości** w procesorze — sąsiednie kubity i ich przejścia 1–2 nie mogą się pokrywać.

## Ćwiczenie komputerowe

Widmo transmonu z diagonalizacji hamiltonianu w bazie ładunkowej dla różnych $E_J/E_C$, anharmoniczność i dyspersja ładunkowa, parametry złącza z rezystancji normalnej i stosunek $hf/kT$:

```python
import numpy as np
h, e, kB = 6.62607e-34, 1.602177e-19, 1.380649e-23

def transmon(EJ, EC, ng, N=25):
    """Hamiltonian H = 4EC(n − ng)² − EJ cos φ w bazie ładunkowej n = −N..N (energie w GHz)."""
    n = np.arange(-N, N + 1)
    Hm = np.diag(4*EC*(n - ng)**2) - EJ/2*(np.eye(2*N + 1, k=1) + np.eye(2*N + 1, k=-1))
    E = np.linalg.eigvalsh(Hm)
    return E - E[0]

EC = 0.25                                  # GHz (EC/h)
print(f"EC/h = {EC*1e3:.0f} MHz -> pojemność C = e²/(2EC) = {e**2/(2*EC*1e9*h)*1e15:.1f} fF")
for ratio in (1, 5, 20, 50, 100):
    EJ = ratio*EC
    f = [transmon(EJ, EC, ng) for ng in np.linspace(0, 0.5, 21)]
    f01 = np.array([x[1] for x in f]); f12 = np.array([x[2] - x[1] for x in f])
    disp = f01.max() - f01.min()
    print(f"EJ/EC = {ratio:3d}: f01 = {f01[0]:6.3f} GHz, anharmoniczność α = {(f12[0] - f01[0])*1e3:7.1f} MHz, "
          f"dyspersja ładunkowa {disp*1e3:.3g} MHz, przybliżenie √(8EJEC) − EC = {np.sqrt(8*EJ*EC) - EC:6.3f} GHz")

# Złącze Josephsona: EJ z rezystancji normalnej (Ambegaokar–Baratoff), aluminium Δ = 180 µeV
Delta = 180e-6*e
for RN in (8e3, 10e3, 15e3):
    Ic = np.pi*Delta/(2*e*RN)
    EJ = (h/(2*np.pi))*Ic/(2*e)/h/1e9
    print(f"R_N = {RN/1e3:4.0f} kΩ: Ic = {Ic*1e9:5.1f} nA, EJ/h = {EJ:5.2f} GHz, EJ/EC = {EJ/EC:5.1f}, "
          f"f01 ≈ {np.sqrt(8*EJ*EC) - EC:.2f} GHz")

# Dlaczego kriostat: energia fotonu 5 GHz w porównaniu z kT
for T in (300, 4, 0.1, 0.02):
    print(f"T = {T:6.2f} K: hf/kT = {h*5e9/(kB*T):8.3f} (dla 5 GHz)")
```

Rozszerzenia: narysuj pięć najniższych poziomów w funkcji $n_g$ dla $E_J/E_C$ = 1, 5, 50; dodaj pętlę SQUID ($E_J(\Phi) = E_{J,max}\lvert\cos(\pi\Phi/\Phi_0)\rvert$) i policz zakres przestrajania; porównaj wyniki z biblioteką scqubits.

## Zadania

1. Transmon ma $E_C/h$ = 220 MHz i $E_J/h$ = 15 GHz. Oszacuj $f_{01}$ i anharmoniczność.
2. Jakiej pojemności odpowiada $E_C/h$ = 300 MHz?
3. Dlaczego zwykły rezonator LC nie nadaje się na kubit?
4. Ile wynosi prąd krytyczny złącza aluminiowego o $R_N$ = 12 kΩ?
5. Jaki jest kompromis przy zwiększaniu $E_J/E_C$?

<details>
<summary>Odpowiedzi</summary>

1. $f_{01} \approx \sqrt{8\cdot 15\cdot 0\text{,}22} - 0\text{,}22 \approx 5\text{,}14 - 0\text{,}22 = 4\text{,}92$ GHz; $\alpha \approx -220$ MHz
2. $C = e^2/(2E_C) = (1\text{,}602\cdot 10^{-19})^2/(2\cdot 6\text{,}626\cdot 10^{-34}\cdot 3\cdot 10^8) \approx 64\text{,}6$ fF
3. Ma równo odległe poziomy — impuls dla przejścia 0–1 wzbudza też 1–2, 2–3 itd.; nie da się ograniczyć układu do dwóch stanów
4. $I_c = \pi\cdot 180\cdot 10^{-6}/(2\cdot 12\cdot 10^3) \approx 23\text{,}6$ nA
5. Większe $E_J/E_C$ wykładniczo zmniejsza wrażliwość na szum ładunkowy, ale zmniejsza względną anharmoniczność ($\alpha/f_{01}$), co wymusza dłuższe impulsy sterujące
</details>

## Źródła

- [J. Koch i in. — Charge insensitive qubit design derived from the Cooper pair box (arXiv)](https://arxiv.org/abs/cond-mat/0703002)
- [P. Krantz i in. — A Quantum Engineer's Guide to Superconducting Qubits (arXiv)](https://arxiv.org/abs/1904.06560) — projekt kubitów i sprzężeń
- [A. Blais i in. — Circuit Quantum Electrodynamics (arXiv)](https://arxiv.org/abs/2005.12667)
- [02.04 Drgania i fale](../../modules/02-fizyka-i-materialy/04-drgania-i-fale.md)
