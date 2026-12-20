# 25.07 — Pętla synchronizacji fazowej (PLL)

## Po co to jest

PLL wytwarza niemal każdy sygnał zegarowy i nośną w elektronice: zegar procesora i FPGA (mnożenie częstotliwości), oscylator lokalny odbiornika i nadajnika, zegar przetwornika A/C, odtwarzanie zegara z danych w łączach szeregowych, demodulację FM i synchronizację nośnej ([M05.05](../../masters/M05-sdr-w-praktyce/05-synchronizacja.md)). Projekt filtru pętli decyduje o czasie przestrajania, stabilności, tłumieniu prążków odniesienia i — przede wszystkim — o szumie fazowym, który ogranicza czułość odbiornika i SNR przetworników.

## Teoria w pigułce

### Budowa

Oscylator odniesienia (kwarc, $f_{ref}$) → **detektor fazy i częstotliwości** (PFD) → **pompa ładunku** (prąd $\pm I_{cp}$ przez czas proporcjonalny do różnicy faz) → **filtr pętli** (RC) → **VCO** ($K_{vco}$ Hz/V) → **dzielnik** $1/N$ z powrotem do PFD. W stanie zatrzaśnięcia $f_{out} = Nf_{ref}$.

### Model liniowy (fazy)

$$G(s) = \frac{K_{pd}K_vZ(s)}{Ns},\qquad K_{pd} = \frac{I_{cp}}{2\pi},\quad K_v = 2\pi K_{vco}.$$

Filtr 2. rzędu (kondensator $C_1$ szeregowo z $R$, równolegle $C_2$): $Z(s) = \dfrac{1 + sT_2}{sC_{tot}(1 + sT_1)}$, $T_2 = RC_1$, $T_1 = RC_1C_2/C_{tot}$. Pętla **typu II** (dwa integratory: VCO i kondensator) — zerowy uchyb fazy przy skoku częstotliwości.

**Projekt na pasmo $\omega_c$ i zapas fazy $\varphi$:** $T_1 = (\sec\varphi - \tan\varphi)/\omega_c$, $T_2 = 1/(\omega_c^2T_1)$, pojemność $C_{tot}$ z warunku $\lvert G(j\omega_c)\rvert = 1$. Zapas fazy 45–60° to kompromis między przeregulowaniem a szumem.

### Szum fazowy

- Szum odniesienia, PFD, pompy i dzielnika: na wyjściu **pomnożony przez $N$** (+20 log N dB) i przepuszczony dolnoprzepustowo (wewnątrz pasma pętli).
- Szum VCO: filtrowany **górnoprzepustowo** — poza pasmem pętli zostaje szum wolnego VCO.
- Optymalne pasmo pętli leży mniej więcej tam, gdzie szum odniesienia × N zrównuje się z szumem VCO.
- Jitter zegara to całka szumu fazowego: $\sigma_t = \dfrac{1}{2\pi f_0}\sqrt{2\int L(f)df}$.

### Zjawiska praktyczne

Prążki odniesienia (na $\pm f_{ref}$ od nośnej, od niezrównoważenia pompy), czas przestrajania (∝ 1/pasmo), poślizgi cykli przy dużych skokach, kalibracja pasm VCO, PLL całkowicie cyfrowe (ADPLL: TDC + cyfrowy filtr + DCO) w nowoczesnych procesach.

## Przykład rozwiązany

**Syntezator 2,4 GHz:** $f_{ref} = 10$ MHz, $N = 240$, $K_{vco} = 50$ MHz/V, $I_{cp} = 1$ mA, pasmo 100 kHz, zapas fazy 50°:

- filtr: $C_1 = 1\text{,}26$ nF, $C_2 = 192$ pF, $R = 3476$ Ω; sprawdzenie: $\lvert G\rvert = 1$ przy 100,0 kHz, zapas fazy 50,0°;
- przestrojenie o 1 MHz: błąd poniżej 1 kHz po 14,9 µs, przeregulowanie 28%;
- szum fazowy (odniesienie −150 dBc/Hz → −102,4 dBc/Hz po pomnożeniu przez 240; VCO −110 dBc/Hz przy 100 kHz):

| Odstrojenie | odniesienie × N | VCO wolny | wyjście PLL |
|---|---|---|---|
| 1 kHz | −102,4 | −70,0 | −102,4 dBc/Hz |
| 10 kHz | −102,4 | −90,0 | −102,1 dBc/Hz |
| 100 kHz | −102,4 | −110,0 | −100,2 dBc/Hz |
| 1 MHz | −102,4 | −130,0 | −128,3 dBc/Hz |
| 10 MHz | −102,4 | −150,0 | −150,0 dBc/Hz |

Wewnątrz pasma pętla „naśladuje” odniesienie, na zewnątrz — VCO. Przy 100 kHz widać niewielkie podbicie (zapas fazy 50°) — typowy „garb” szumu PLL.

## Typowe pułapki

- **Pasmo pętli większe niż ok. $f_{ref}/10$** — model ciągły przestaje obowiązywać (pętla jest próbkowana przez PFD), możliwa niestabilność.
- **$K_{vco}$ przyjęte jako stałe** — zmienia się w zakresie przestrajania; pasmo i zapas fazy zmieniają się razem z nim.
- **Zbyt mały zapas fazy** — garb szumu przy częstotliwości odcięcia i długie przestrajanie.
- **Filtr pętli z ceramicznych kondensatorów o dużej zależności od napięcia** (X7R) i upływnością — dryft parametrów.
- **Mylenie szumu fazowego z jitterem** — trzeba podać pasmo całkowania.

## Ćwiczenie komputerowe

Projekt filtru pętli PLL z pompą ładunku, sprawdzenie zapasu fazy, czas przestrajania i szum fazowy:

```python
import numpy as np
from scipy import signal

# PLL z pompą ładunku (typ II, 3. rząd): projekt filtru pętli na zadane pasmo i zapas fazy
f_ref, N = 10e6, 240                     # wyjście 2,4 GHz
Kvco = 2 * np.pi * 50e6                  # rad/s/V (50 MHz/V)
Icp = 1e-3                               # A
Kpd = Icp / (2 * np.pi)                  # A/rad
fc, pm = 100e3, 50.0                     # pasmo pętli i zapas fazy
wc, phi = 2 * np.pi * fc, np.radians(pm)

T1 = (1 / np.cos(phi) - np.tan(phi)) / wc            # biegun filtru
T2 = 1 / (wc**2 * T1)                                # zero filtru
# |G(j wc)| = 1 wyznacza sumaryczną pojemność
C_tot = Kpd * Kvco / (N * wc**2) * np.sqrt((1 + (wc * T2)**2) / (1 + (wc * T1)**2))
C2 = C_tot * T1 / T2
C1 = C_tot - C2
R = T2 / C1
print(f"filtr pętli: C1 = {C1 * 1e9:.2f} nF, C2 = {C2 * 1e12:.0f} pF, R = {R:.0f} Ohm")

# Transmitancja otwartej pętli G(s) = Kpd Kvco Z(s) / (N s), Z(s) = (1 + s T2) / (s C_tot (1 + s T1))
num = Kpd * Kvco / N * np.array([T2, 1])
den = C_tot * np.array([T1, 1, 0, 0])
w = 2 * np.pi * np.logspace(3, 7, 20000)
_, G = signal.freqs(num, den, w)
i = np.argmin(np.abs(np.abs(G) - 1))
print(f"sprawdzenie: |G| = 1 przy {w[i] / 2 / np.pi / 1e3:.1f} kHz, zapas fazy {180 + np.degrees(np.angle(G[i])):.1f} st.")

# Czas ustalania: skok częstotliwości odniesienia (przestrojenie o 1 MHz na wyjściu)
cl = signal.TransferFunction(num, np.polyadd(den, np.r_[0, 0, num]))   # wyjście/(wejście*N) dla fazy
t = np.linspace(0, 100e-6, 20001)
_, y = signal.step(cl, T=t)                           # odpowiedź częstotliwości na skok częstotliwości (ta sama transmitancja)
blad = np.abs(1 - y) * 1e6                            # Hz przy skoku 1 MHz
t_ust = t[np.max(np.flatnonzero(blad > 1e3))]
print(f"przestrojenie o 1 MHz: błąd < 1 kHz po {t_ust * 1e6:.1f} us, przeregulowanie {100 * (y.max() - 1):.0f}%")

# Szum fazowy: odniesienie (x N, filtr dolnoprzepustowy) i VCO (filtr górnoprzepustowy)
f_off = np.array([1e3, 10e3, 100e3, 1e6, 10e6])
_, Gf = signal.freqs(num, den, 2 * np.pi * f_off)
L_ref = -150 + 20 * np.log10(N)                       # szum odniesienia -150 dBc/Hz przeniesiony na wyjście
L_vco = -110 - 20 * np.log10(f_off / 100e3)           # VCO: -110 dBc/Hz przy 100 kHz, spadek 20 dB/dek
L_out = 10 * np.log10(10**(L_ref / 10) * np.abs(Gf / (1 + Gf))**2 + 10**(L_vco / 10) * np.abs(1 / (1 + Gf))**2)
for f, a, b, c in zip(f_off, np.full(5, L_ref), L_vco, L_out):
    print(f"offset {f / 1e3:7.0f} kHz: odniesienie x N {a:6.1f}, VCO wolny {b:6.1f}, wyjście PLL {c:6.1f} dBc/Hz")
```

Rozszerzenia: przelicz szum fazowy na jitter (całka od 10 kHz do 10 MHz); zmień pasmo na 30 kHz i 300 kHz i znajdź to, które minimalizuje jitter; dodaj trzeci biegun filtru (dodatkowe RC) dla tłumienia prążków odniesienia i zobacz koszt w zapasie fazy.

## Zadania

1. Syntezator całkowity (integer-N) z $f_{ref} = 10$ MHz ma kroki 10 MHz. Co trzeba zmienić, by mieć kroki 1 MHz, i jaka jest cena?
2. Szum fazowy odniesienia wynosi −150 dBc/Hz. Ile wyniesie na wyjściu PLL z $N = 240$ wewnątrz pasma pętli?
3. Dlaczego pętla typu II nie ma uchybu fazy po skoku częstotliwości?
4. Przy jakim odstrojeniu szum wolnego VCO (−110 dBc/Hz przy 100 kHz, spadek 20 dB/dekadę) zrównuje się z szumem odniesienia × N = −102,4 dBc/Hz? Co to mówi o wyborze pasma pętli?
5. Jak zmieni się czas przestrajania, gdy pasmo pętli zmniejszymy dwukrotnie?

<details>
<summary>Odpowiedzi</summary>

1. Zmniejszyć $f_{ref}$ do 1 MHz ($N = 2400$): szum odniesienia na wyjściu rośnie o $20\log_{10}10 = 20$ dB, a pasmo pętli musi być mniejsze (≤ ok. 100 kHz) — wolniejsze przestrajanie; rozwiązaniem jest syntezator ułamkowy ([08](08-synteza-czestotliwosci.md))
2. $-150 + 20\log_{10}240 = -102\text{,}4$ dBc/Hz
3. Pętla ma dwa integratory (VCO całkuje napięcie na fazę, kondensator filtru całkuje prąd pompy); do utrzymania stałej różnicy częstotliwości wystarcza stałe napięcie na kondensatorze, więc różnica faz w stanie ustalonym dąży do zera
4. $-110 - 20\log_{10}(f/100\ \text{kHz}) = -102\text{,}4$ → $f \approx 42$ kHz; pasmo pętli w okolicy 40 kHz minimalizuje sumaryczny szum (przy 100 kHz pętla przepuszcza więcej szumu odniesienia, niż oszczędza na VCO)
5. Wydłuży się mniej więcej dwukrotnie (czas ustalania ∝ 1/pasmo przy tym samym zapasie fazy)
</details>

## Źródła

- [D. Banerjee — PLL Performance, Simulation, and Design, wyd. 5 (Texas Instruments, darmowy PDF)](https://www.ti.com/lit/ml/snaa106c/snaa106c.pdf) — kompletny podręcznik projektowania PLL
- [Analog Devices — The Data Conversion Handbook (darmowe rozdziały PDF)](https://www.analog.com/en/resources/technical-books/data-conversion-handbook.html) — rozdz. 7 (zegary i PLL dla przetworników)
- [12.07 Mieszacze i oscylatory](../12-technika-wcz-rf/07-mieszacze-i-oscylatory.md) — szum fazowy oscylatorów
- [10.03 Stabilność](../10-automatyka/03-stabilnosc.md) — zapas fazy
