# M12.05 — Fotodetektory i odbiorniki

> ścieżka magisterska (II stopień)

## Po co to jest

Krzem nie pochłania światła o długości fali 1310 i 1550 nm — to zaleta dla falowodów, ale problem dla detektorów. Rozwiązaniem jest german, osadzany epitaksjalnie na krzemie w tym samym procesie. Fotodioda germanowa z falowodem zasilającym ma pasmo ponad 50 GHz i czułość blisko 1 A/W, a razem ze wzmacniaczem transimpedancyjnym (TIA) wyznacza czułość odbiornika — drugi koniec budżetu łącza. Ten temat łączy fizykę detektora z rachunkiem BER i czułości dla NRZ, PAM4 i korekcji błędów.

## Teoria w pigułce

### Fotodioda germanowa

- German pochłania do ok. 1,6 µm (przerwa prosta 0,8 eV; naprężenie rozciągające z epitaksji na krzemie nieco przesuwa krawędź). Fotodiody p-i-n pionowe lub poziome, oświetlane z falowodu krzemowego (sprzężenie zanikające lub czołowe) — długość kilkanaście µm wystarcza do pełnej absorpcji.
- **Czułość** (*responsivity*) $R = \eta\,q\lambda/(hc) \approx \eta\,\lambda[\mu\text{m}]/1\text{,}24$ A/W.
- **Pasmo** ogranicza czas przelotu nośników przez obszar zubożony ($f_t \approx 0\text{,}45\,v_{sat}/W$) i stała RC ($f_{RC} = 1/(2\pi RC)$); łącznie w przybliżeniu $1/f^2 = 1/f_t^2 + 1/f_{RC}^2$. Pojemność kilku–kilkunastu fF dzięki małym wymiarom.
- **Prąd ciemny** — defekty na granicy Ge/Si: nA–µA, rośnie z temperaturą; ważny w czujnikach, mniej w łączach szybkich.
- Fotodiody lawinowe Ge/Si (APD) — wzmocnienie wewnętrzne, lepsza czułość kosztem napięcia i szumu.

### Odbiornik

Fotodioda → TIA ([22.05](../../modules/22-optoelektronika-fotonika/05-wzmacniacz-transimpedancyjny.md)) → ogranicznik lub przetwornik A/C z DSP. W łączach krótkich szum odbiornika jest zwykle zdominowany przez szum termiczny TIA, opisany gęstością prądu wejściowego $i_n$ [pA/√Hz]; szum całkowity $\sigma = i_n\sqrt{B}$.

### BER, Q i czułość

Dla NRZ z szumem gaussowskim niezależnym od sygnału:

$$BER = \frac12\text{erfc}\!\left(\frac{Q}{\sqrt2}\right),\qquad Q = \frac{I_1 - I_0}{\sigma_1 + \sigma_0} \approx \frac{R\cdot OMA}{2\sigma}$$

**OMA** (*optical modulation amplitude*) = $P_1 - P_0$ — miara sygnału niezależna od wygaszenia. $Q$ = 7 daje BER ok. $10^{-12}$.

- **PAM4** (4 poziomy, 2 bity na symbol) — przy tej samej mocy szczytowej odstęp między poziomami jest trzy razy mniejszy (kara ok. 4,8 dB) przy dwukrotnie większej przepływności dla tej samej szybkości symbolowej; wymaga liniowego toru i DSP.
- **FEC** (korekcja błędów, np. KP4 RS(544,514) w Ethernecie 100G/lane) pozwala pracować przy BER przed korekcją ok. $2\text{,}4\cdot 10^{-4}$ zamiast $10^{-12}$ — zysk kilku dB czułości kosztem opóźnienia i energii.
- Inne kary: skończone wygaszenie, przesłuch między kanałami WDM, szum względny lasera (RIN), dyspersja, interferencja wielodrożna.

## Przykład rozwiązany

Czułość fotodiody przy 1310 nm: przy sprawności kwantowej 0,6, 0,8 i 1,0 — 0,63, 0,85 i 1,06 A/W.

Pasmo fotodiody (obszar zubożony ok. 0,5 µm, pojemność 10 fF, obciążenie 50 Ω): przelot 54 GHz, RC 318 GHz, łącznie ok. 53 GHz — przy małych detektorach falowodowych dominuje czas przelotu.

BER w funkcji Q: Q = 6 → $9\text{,}9\cdot 10^{-10}$, Q = 7 → $1\text{,}3\cdot 10^{-12}$, Q = 7,03 → $1\text{,}0\cdot 10^{-12}$.

Odbiornik z TIA o szumie 20 pA/√Hz:

| Format | Warunek | Wymagane OMA |
|---|---|---|
| NRZ 53 Gb/s | BER $10^{-12}$ (szum 2,82 µA rms) | 0,044 mW = −13,6 dBm |
| PAM4 53 GBd (106 Gb/s) | BER $10^{-12}$ | ok. −8,8 dBm (kara 4,8 dB) |
| PAM4 53 GBd z FEC | BER przed korekcją $2\text{,}4\cdot 10^{-4}$ (Q = 3,49) | −11,8 dBm |

FEC odzyskuje 3 dB z kary PAM4 — dlatego współczesne łącza 100G/lane i szybsze zawsze go używają.

## Typowe pułapki

- **Mylenie mocy średniej z OMA** — przy słabym wygaszeniu duża moc średnia niesie mały sygnał.
- **Kara PAM4 liczona jako 3 dB** zamiast ok. 4,8 dB — poziomy są trzy razy bliżej, czyli ok. 9,5 dB w SNR elektrycznym i ok. 4,8 dB w mocy optycznej (prąd fotodiody jest proporcjonalny do mocy).
- **Pomijanie pasma odbiornika** w szumie — $\sigma$ rośnie z pierwiastkiem pasma; szersze pasmo nie jest za darmo.
- **BER docelowy bez FEC** w łączu, które ma FEC — niepotrzebnie zawyża wymagania.

## Ćwiczenie komputerowe

Czułość i pasmo fotodiody germanowej, BER w funkcji Q oraz wymagane OMA dla NRZ, PAM4 i PAM4 z FEC:

```python
import numpy as np
from scipy.special import erfc

q, h, c, kB = 1.602e-19, 6.626e-34, 2.998e8, 1.381e-23
lam = 1.31e-6
for eta in (0.6, 0.8, 1.0):
    print(f"sprawność kwantowa {eta:.1f} przy {lam*1e9:.0f} nm: czułość R = {eta*q*lam/(h*c):.2f} A/W")
R = 0.9
# Pasmo fotodiody Ge: czas przelotu przez warstwę i stała RC
v_sat, d = 6e6*1e-2, 0.5e-6                               # prędkość nasycenia ok. 6·10⁶ cm/s, grubość 0,5 µm
f_tr = 0.45*v_sat/d
C_pd, R_L = 10e-15, 50.0
f_rc = 1/(2*np.pi*R_L*C_pd)
print(f"pasmo: przelot {f_tr/1e9:.0f} GHz, RC (10 fF, 50 Ω) {f_rc/1e9:.0f} GHz, łącznie ≈ {1/np.sqrt(1/f_tr**2 + 1/f_rc**2)/1e9:.0f} GHz")
# Czułość odbiornika NRZ: BER = ½ erfc(Q/√2); szum wejściowy TIA (gęstość prądu) i szum śrutowy
def ber(Q):
    return 0.5*erfc(Q/np.sqrt(2))
for Q in (6, 7, 7.03):
    print(f"Q = {Q}: BER = {ber(Q):.1e}")
B = 53.125e9/2*0.75                                         # pasmo szumowe ok. 0,75 × połowa szybkości symboli (53 GBd)
i_n = 20e-12*np.sqrt(B)                                     # TIA: 20 pA/√Hz
Q = 7.03                                                    # BER 1e-12
I_pp = 2*Q*i_n                                              # NRZ: wymagana różnica prądów poziomów (szum termiczny dominuje)
OMA = I_pp/R
print(f"NRZ 53 Gb/s: szum TIA {i_n*1e6:.2f} µA rms, wymagane OMA {OMA*1e3:.3f} mW = {10*np.log10(OMA*1e3):.1f} dBm (BER 1e-12)")
# PAM4: trzy oczy, każde z 1/3 amplitudy -> kara ok. 10·log10(3) ≈ 4,8 dB przy tym samym szumie i tej samej szybkości symboli
OMA_pam4 = 3*OMA*1.0
print(f"PAM4 53 GBd (106 Gb/s): wymagane OMA ok. {10*np.log10(OMA_pam4*1e3):.1f} dBm (kara {10*np.log10(3):.1f} dB), "
      f"typowo z FEC: BER przed korekcją ok. 2,4e-4 zamiast 1e-12")
Q_fec = 3.49
print(f"z FEC (BER 2,4e-4, Q = {Q_fec}): wymagane OMA PAM4 {10*np.log10(3*2*Q_fec*i_n/R*1e3):.1f} dBm")
```

Rozszerzenia: zasymuluj Monte Carlo odbiór PAM4 z szumem gaussowskim i porównaj stopę błędów z teorią; dodaj karę skończonego wygaszenia (ER = 3–6 dB); policz czułość fotodiody lawinowej ze wzmocnieniem M = 10 i współczynnikiem szumu nadmiarowego.

## Zadania

1. Ile wynosi czułość idealnej fotodiody ($\eta$ = 1) przy 1550 nm?
2. Fotodioda ma pasmo przelotu 60 GHz i RC 40 GHz. Ile wynosi pasmo łączne?
3. Szum TIA 15 pA/√Hz, pasmo 30 GHz, R = 0,9 A/W. Jakie OMA daje Q = 7 (NRZ)?
4. Dlaczego PAM4 wymaga FEC w praktycznych łączach?
5. Co to jest OMA i dlaczego nie wystarcza podać mocy średniej?

<details>
<summary>Odpowiedzi</summary>

1. $1\text{,}55/1\text{,}24 \approx 1\text{,}25$ A/W
2. $1/\sqrt{1/60^2 + 1/40^2} \approx 33$ GHz
3. $\sigma = 15\cdot 10^{-12}\cdot\sqrt{3\cdot 10^{10}} \approx 2\text{,}6\,\mu\text{A}$; $OMA = 2Q\sigma/R = 2\cdot 7\cdot 2\text{,}6/0\text{,}9 \approx 40\,\mu\text{W}$ ≈ −14 dBm
4. Kara ok. 4,8 dB względem NRZ (poziomy trzy razy bliżej) plus wrażliwość na nieliniowość i szum zjada budżet; FEC pozwala pracować przy BER ok. $10^{-4}$ i odzyskuje kilka dB
5. OMA to różnica mocy między poziomami 1 i 0 — to ona decyduje o rozróżnialności symboli; ta sama moc średnia przy słabym wygaszeniu daje mały sygnał
</details>

## Źródła

- [D. Thomson i in. — Roadmap on silicon photonics (J. Opt. 2016, PDF)](https://optoelectronics.ece.ucsb.edu/sites/default/files/2017-06/Thomson16jo.pdf) — sekcja o fotodetektorach germanowych
- [22.04 Fotodetektory](../../modules/22-optoelektronika-fotonika/04-fotodetektory.md)
- [13.05 Detekcja i BER](../../modules/13-telekomunikacja/05-detekcja-i-ber.md)
