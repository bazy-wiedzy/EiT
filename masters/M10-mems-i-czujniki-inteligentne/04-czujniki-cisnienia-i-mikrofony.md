# M10.04 — Czujniki ciśnienia i mikrofony MEMS

> ścieżka magisterska (II stopień)

## Po co to jest

Czujniki ciśnienia MEMS mierzą wysokość w telefonie i zegarku (barometr wykrywa zmianę piętra), ciśnienie w oponach, w kolektorze silnika, w respiratorze i w cewniku do inwazyjnego pomiaru ciśnienia krwi ([M09.06](../M09-aparatura-biomedyczna/06-pomiar-cisnienia-krwi.md)). Mikrofony MEMS zastąpiły mikrofony elektretowe w telefonach, słuchawkach i głośnikach inteligentnych — często w szykach kilku mikrofonów do kształtowania wiązki. Oba czujniki opierają się na cienkiej membranie i przetwarzaniu jej ugięcia na sygnał elektryczny.

## Teoria w pigułce

### Membrana

Membrana kwadratowa o boku $a$ i grubości $h$ pod ciśnieniem $P$: ugięcie środka $\sim Pa^4/(Eh^3)$, maksymalne naprężenie przy krawędzi (środek boku) $\sigma_{max} \approx 0\text{,}308P(a/h)^2$. Cieńsza i większa membrana jest czulsza, ale bardziej nieliniowa (duże ugięcia — efekt membranowy) i mniej odporna na przeciążenie. Czujniki: absolutne (próżnia pod membraną), względne (otwór do atmosfery), różnicowe.

### Przetwarzanie piezorezystancyjne

Rezystory dyfuzyjne w krzemie przy krawędzi membrany; zmiana rezystancji $\Delta R/R = \pi_l\sigma_l + \pi_t\sigma_t$ (dla p-Si w kierunku ⟨110⟩ $\pi_l \approx \pi_{44}/2$, $\pi_t \approx -\pi_{44}/2$, $\pi_{44} \approx 138\cdot 10^{-11}$ 1/Pa). Cztery rezystory w **pełnym mostku Wheatstone'a** (dwa rosną, dwa maleją) dają wyjście $V \approx V_b\Delta R/R$ i kompensację części wpływu temperatury. Wady: duży współczynnik temperaturowy rezystancji i czułości, offset — wymagana kalibracja wielopunktowa w ciśnieniu i temperaturze (wielomian w układzie ASIC czujnika).

### Przetwarzanie pojemnościowe

Membrana jako elektroda nad elektrodą stałą: mniejszy pobór mocy i dryf temperaturowy, ale nieliniowość i wrażliwość na pojemności pasożytnicze; barometry MEMS osiągają rozdzielczość kilku Pa (ok. 10–20 cm wysokości) przy poborze kilku µA.

### Mikrofon MEMS

Membrana (często polikrzemowa) i perforowana elektroda stała (backplate), polaryzacja napięciem z pompy ładunkowej w ASIC; zmiana pojemności przy ciśnieniu akustycznym → przedwzmacniacz o bardzo dużej impedancji wejściowej. Wersje piezoelektryczne (AlN) — odporne na pył i wodę.

- **Czułość:** w dBV/Pa (analogowe) lub dBFS przy 94 dB SPL = 1 Pa (cyfrowe, wyjście PDM lub I²S/TDM).
- **SNR** (zwykle 60–70 dB(A)) — w odniesieniu do 94 dB SPL; **szum własny** $94 - \mathrm{SNR}$ dB(A) SPL.
- **Punkt przesterowania (AOP)** — poziom, przy którym THD osiąga 10% (120–135 dB SPL).
- **PSRR**, charakterystyka częstotliwościowa (rezonans Helmholtza otworu akustycznego i komory), dopasowanie faz i czułości w szykach (beamforming, [24.03](../../modules/24-elektroakustyka/03-mikrofony.md)).

## Przykład rozwiązany

Membrana krzemowa 1×1 mm, grubość 20 µm: przy 10 kPa naprężenie 7,7 MPa, $\Delta R/R$ = 0,53%, wyjście pełnego mostka przy 3,3 V — 17,5 mV; przy 100 kPa — 77 MPa, 5,31%, 175 mV (w praktyce przy tak dużym zakresie trzeba sprawdzić liniowość i wytrzymałość).

Kalibracja z kompensacją temperatury: czujnik ze współczynnikiem czułości −0,2%/°C, dryfem zera 0,05 mV/°C i nieliniowością. Kalibracja jednopunktowa w 25 °C daje błąd do 8,31 kPa w zakresie 0–60 °C; dopasowanie modelu z 9 punktów (3 ciśnienia × 3 temperatury) — do 0,248 kPa.

Mikrofon −38 dBV/Pa (12,6 mV/Pa), SNR 65 dB(A): szum własny 29 dB(A) SPL, zakres dynamiki do AOP 120 dB SPL — 91 dB; 40 dB SPL daje 25 µV RMS, 94 dB SPL — 12,6 mV, 120 dB SPL — 252 mV. Mikrofon PDM −26 dBFS osiąga pełną skalę przy 120 dB SPL.

## Typowe pułapki

- **Kalibracja tylko w jednej temperaturze** — dryf czułości i zera piezorezystorów dominuje błąd.
- **Naprężenia od lutowania i obudowy** — przesunięcie zera po montażu; kalibracja końcowa po zamontowaniu lub ponowna kompensacja.
- **Zatkanie otworu akustycznego lub portu ciśnienia** (pył, lakier ochronny, uszczelka) — zmiana charakterystyki; nie wolno lakierować otworów.
- **Mylenie dBV/Pa z dBFS** i SNR z zakresem dynamiki przy łączeniu mikrofonu z przetwornikiem.
- **Zbyt mały zapas AOP** w głośnych środowiskach (koncerty, wiatr na mikrofonie) — zniekształcenia przesterowania.

## Ćwiczenie komputerowe

Naprężenie membrany i wyjście mostka piezorezystancyjnego, kalibracja z kompensacją temperatury metodą najmniejszych kwadratów, parametry mikrofonu MEMS:

```python
import numpy as np

rng = np.random.default_rng(4)
# 1) Piezorezystancyjny czujnik ciśnienia: kwadratowa membrana krzemowa a×a, grubość h
a, h = 1e-3, 20e-6
pi44 = 138e-11                                 # współczynnik piezorezystancyjny p-Si [1/Pa]
def sigma_max(P): return 0.308 * P * (a/h)**2  # naprężenie przy krawędzi (środek boku)
for P_kPa in (10, 100):
    s = sigma_max(P_kPa*1e3)
    dR = 0.5 * pi44 * s                        # ΔR/R ≈ π44/2 · (σ_l - σ_t), przyjęto σ_t ≈ 0 dla uproszczenia
    print(f"P = {P_kPa:3d} kPa: naprężenie {s/1e6:6.1f} MPa, ΔR/R = {dR*100:5.2f}%, "
          f"wyjście pełnego mostka (4 aktywne rezystory, 3,3 V) {3.3*dR*1e3:6.1f} mV")
# 2) Kalibracja z kompensacją temperatury: model V = (S0(1 + αS ΔT)) P + O0 + αO ΔT + nieliniowość
def czujnik(P, Tc):
    dT = Tc - 25
    return (0.20*(1 - 2e-3*dT))*P + 5.0 + 0.05*dT + 1e-4*P**2 + 0.01*rng.standard_normal(np.shape(P))  # mV, P w kPa
Pk = np.array([0, 50, 100]*3, float); Tk = np.repeat([0.0, 25.0, 60.0], 3)
V = czujnik(Pk, Tk)
# dopasowanie P = c0 + c1 V + c2 V T + c3 T + c4 V^2 (najmniejsze kwadraty)
def cechy(V, T): return np.c_[np.ones_like(V), V, V*T, T, V**2, T**2]
c, *_ = np.linalg.lstsq(cechy(V, Tk), Pk, rcond=None)
Pt = rng.uniform(0, 100, 400); Tt = rng.uniform(0, 60, 400)
Vt = czujnik(Pt, Tt)
blad_bez = (Vt - 5.0)/0.20 - Pt
blad_z = cechy(Vt, Tt) @ c - Pt
print(f"błąd bez kompensacji (kalibracja w 25 °C): maks. {np.abs(blad_bez).max():.2f} kPa; "
      f"po kalibracji 9 punktów (3 ciśnienia × 3 temperatury): maks. {np.abs(blad_z).max():.3f} kPa")

# 3) Mikrofon MEMS: czułość, SNR, szum własny, maksymalny poziom
S_dBV, SNR_dB, AOP = -38.0, 65.0, 120.0       # czułość dBV/Pa przy 94 dB SPL, SNR (A), punkt przesterowania
print(f"czułość {S_dBV} dBV/Pa = {10**(S_dBV/20)*1e3:.2f} mV/Pa; szum własny {94 - SNR_dB:.0f} dB(A) SPL; "
      f"zakres dynamiki {AOP - (94 - SNR_dB):.0f} dB")
for L in (40, 60, 94, 120):
    print(f"poziom {L:3d} dB SPL ({20e-6*10**(L/20):.4f} Pa) -> wyjście {10**(S_dBV/20)*20e-6*10**(L/20)*1e3:8.4f} mV RMS")
# mikrofon cyfrowy PDM: wynik w dBFS
S_dBFS = -26.0
print(f"mikrofon PDM o czułości {S_dBFS} dBFS: 94 dB SPL -> {S_dBFS} dBFS, pełna skala przy {94 - S_dBFS:.0f} dB SPL")
```

Rozszerzenia: porównaj kalibrację 4-punktową (2 ciśnienia × 2 temperatury) z 9-punktową; oblicz rozdzielczość wysokości barometru przy szumie 1 Pa RMS (gradient ciśnienia ok. 12 Pa/m przy powierzchni Ziemi); policz SNR szyku dwóch mikrofonów po sumowaniu (szum nieskorelowany) i wpływ niedopasowania czułości ±1 dB na tłumienie wiązki.

## Zadania

1. Oblicz maksymalne naprężenie membrany 1×1 mm, grubości 20 µm przy ciśnieniu 50 kPa.
2. Mostek piezorezystancyjny zasilany 3,3 V, $\Delta R/R$ = 1%. Ile wynosi napięcie wyjściowe pełnego mostka?
3. Mikrofon ma czułość 6,3 mV/Pa. Ile to dBV/Pa?
4. Mikrofon ma SNR 61 dB(A). Jaki jest jego szum własny w dB(A) SPL?
5. Dlaczego czujniki piezorezystancyjne wymagają kalibracji w kilku temperaturach?

<details>
<summary>Odpowiedzi</summary>

1. $\sigma_{max} = 0\text{,}308\cdot 50\cdot 10^3\cdot (1000/20)^2 \approx 38\text{,}5$ MPa
2. $V \approx 3\text{,}3\cdot 0\text{,}01 = 33$ mV
3. $20\lg(0\text{,}0063) \approx -44$ dBV/Pa
4. $94 - 61 = 33$ dB(A) SPL
5. Rezystancja i współczynniki piezorezystancyjne krzemu silnie zależą od temperatury — zmieniają się zarówno zero (offset mostka), jak i czułość; kompensacja wymaga modelu dopasowanego w kilku temperaturach (często wielomian w ASIC)
</details>

## Źródła

- [MIT 6.777J Design and Fabrication of Microelectromechanical Devices](https://ocw.mit.edu/courses/6-777j-design-and-fabrication-of-microelectromechanical-devices-spring-2007/) — piezorezystancja, membrany, czujniki ciśnienia
- [TDK InvenSense AN-1112 — Microphone Specifications Explained](https://invensense.tdk.com/?p=6991) — parametry mikrofonów MEMS
- [24.03 Mikrofony](../../modules/24-elektroakustyka/03-mikrofony.md)
