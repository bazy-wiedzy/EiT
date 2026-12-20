# M08.02 — Warstwa fizyczna 5G NR: numerologia, ramka i przepływność

> ścieżka magisterska (II stopień)

## Po co to jest

5G NR ma działać od pasm poniżej 1 GHz po fale milimetrowe, od dużych komórek wiejskich po fabryki z opóźnieniem poniżej milisekundy. Jedna stała struktura (jak w LTE z podnośnymi 15 kHz) by tego nie udźwignęła — dlatego NR ma **skalowalną numerologię**: odstęp podnośnych, długość symbolu i slotu zmieniają się o potęgi dwójki. Znajomość tej struktury pozwala liczyć przepływność, dobierać konfigurację do kanału i rozumieć dokumentację 3GPP, odczyty z narzędzi pomiarowych i parametry modemów. Temat opiera się na OFDM z [13](../../modules/13-telekomunikacja/) i kodowaniu z [M02](../M02-mimo-i-kodowanie/).

## Teoria w pigułce

### Numerologia

Odstęp podnośnych $\Delta f = 15\cdot 2^\mu$ kHz, $\mu = 0\ldots 4$ (do 6 w paśmie 52,6–71 GHz). Slot ma 14 symboli OFDM (prefiks normalny), czyli $1/2^\mu$ ms; podramka 1 ms, ramka 10 ms. Prefiks cykliczny skraca się proporcjonalnie (4,69 µs przy 15 kHz, 0,59 µs przy 120 kHz) — musi przekraczać rozrzut opóźnień kanału. Szerszy odstęp: krótsze sloty (mniejsze opóźnienie), większa odporność na Doppler i szum fazowy (wysokie częstotliwości), ale krótszy CP (mniejsze komórki).

### Zakresy i zasoby

- **FR1**: 410 MHz–7,125 GHz (pasma do 100 MHz; w Polsce m.in. 700 MHz, 2,1 GHz, 3,4–3,8 GHz), **FR2**: 24,25–71 GHz (do 400 MHz, w 52,6–71 GHz do 2 GHz).
- **Blok zasobów (PRB)** = 12 podnośnych; liczba PRB zależy od pasma i numerologii (np. 100 MHz przy 30 kHz → 273 PRB, wykorzystanie widma ok. 98%; 20 MHz przy 15 kHz → 106 PRB).
- **BWP** (bandwidth part) — UE pracuje w części pasma nośnej (oszczędność energii, różne numerologie).
- Duplex: głównie TDD w pasmach średnich i milimetrowych (wzorce slotów DL/UL, sloty elastyczne).

### Kanały i sygnały

- Dane: PDSCH/PUSCH (LDPC, modulacje QPSK–256QAM, w łączu w dół 1024QAM), sterowanie: PDCCH/PUCCH (kody polarne), PBCH; blok synchronizacji SSB (PSS, SSS, PBCH) nadawany w wiązkach (beam sweeping).
- Sygnały referencyjne: DMRS (estymacja kanału do demodulacji), CSI-RS (pomiar stanu kanału, zarządzanie wiązkami), SRS (sondowanie łącza w górę — wzajemność kanału w TDD), PTRS (śledzenie szumu fazowego w FR2).
- Brak stale nadawanych sygnałów odniesienia komórki (jak CRS w LTE) — „lean carrier”: mniej interferencji i niższy pobór energii.

### Przepływność szczytowa (TS 38.306)

$$R = 10^{-6}\sum_j v^{(j)} Q_m^{(j)} f^{(j)} R_{max}\frac{12\,N_{PRB}^{(j)}}{T_s^\mu}\big(1 - OH^{(j)}\big)\ \text{[Mb/s]}$$

$v$ — liczba warstw MIMO, $Q_m$ — bity na symbol, $f$ — współczynnik skalowania, $R_{max} = 948/1024$, $T_s^\mu = 10^{-3}/(14\cdot 2^\mu)$ s, $OH$ — narzut (0,14 w dół w FR1, 0,18 w FR2), suma po nośnych (agregacja).

## Przykład rozwiązany

| µ | SCS | Slot | Symbol z CP | CP | Sloty na ms |
|---|---|---|---|---|---|
| 0 | 15 kHz | 1 ms | 71,35 µs | 4,69 µs | 1 |
| 1 | 30 kHz | 0,5 ms | 35,68 µs | 2,34 µs | 2 |
| 2 | 60 kHz | 0,25 ms | 17,84 µs | 1,17 µs | 4 |
| 3 | 120 kHz | 0,125 ms | 8,92 µs | 0,59 µs | 8 |
| 4 | 240 kHz | 0,0625 ms | 4,46 µs | 0,29 µs | 16 |

Przepływność szczytowa w dół: 20 MHz, 15 kHz, 2 warstwy, 64QAM — 0,17 Gb/s; 100 MHz, 30 kHz, 4 warstwy, 256QAM — 2,34 Gb/s; FR2 400 MHz, 120 kHz, 2 warstwy, 64QAM — 3,23 Gb/s.

OFDM w kanale z rozrzutem opóźnień ok. 1 µs (SNR 30 dB, korekcja jednym współczynnikiem na podnośną): EVM −25,1 dB przy µ=0, −24,6 dB przy µ=1, −21,7 dB przy µ=2 (CP 1,17 µs ledwie wystarcza) i −9,6 dB przy µ=3 — CP 0,59 µs jest krótszy niż rozrzut, interferencja międzysymbolowa niszczy transmisję. Dlatego µ=3 stosuje się w małych komórkach FR2 z wiązkami (mały rozrzut opóźnień). EVM gorszy niż −30 dB przy µ=0 wynika ze wzmacniania szumu na podnośnych w zanikach.

## Typowe pułapki

- **Liczenie przepływności z pasma bez narzutu i części TDD dla łącza w górę** — rzeczywiste szczytowe wartości w dół są niższe o udział slotów UL (np. wzorzec DDDSU to ok. 75% w dół).
- **Numerologia dobrana do opóźnienia bez sprawdzenia CP** — duża komórka z dużym rozrzutem opóźnień przy 60/120 kHz.
- **Mylenie PRB z podnośną lub z całym pasmem** — 273 PRB to $273\cdot 12$ podnośnych.
- **Zapominanie o szumie fazowym w FR2** — bez PTRS konstelacje wysokiego rzędu się obracają.
- **Oczekiwanie 256QAM na krawędzi komórki** — przepływność zależy od SINR (adaptacja MCS), szczytowa jest osiągalna tylko blisko stacji.

## Ćwiczenie komputerowe

Numerologie NR, przepływność szczytowa wg TS 38.306 i wpływ prefiksu cyklicznego na OFDM w kanale wielodrogowym:

```python
import numpy as np

rng = np.random.default_rng(2)
# Numerologia NR: SCS = 15·2^µ kHz, slot = 14 symboli, CP normalny
print(" µ   SCS     slot     symbol(+CP)   CP      sloty/ms")
for mu in range(5):
    scs = 15e3 * 2**mu
    T_u = 1 / scs
    cp = 144 / 2048 * T_u                       # CP normalny (pomijając dłuższy pierwszy symbol co 0,5 ms)
    print(f" {mu}  {scs/1e3:4.0f} kHz  {1/2**mu:6.4f} ms  {(T_u + cp)*1e6:7.2f} µs  {cp*1e6:5.2f} µs   {2**mu}")

# Maksymalna przepływność wg TS 38.306 (wzór dla pojedynczej nośnej)
def przeplywnosc(warstwy, Qm, N_prb, mu, OH, f=1.0, R=948/1024):
    T_s = 1e-3 / (14 * 2**mu)
    return warstwy * Qm * f * R * N_prb * 12 / T_s * (1 - OH)
konf = [("FR1 20 MHz, 15 kHz (106 PRB), 2 warstwy, 64QAM", 2, 6, 106, 0, 0.14),
        ("FR1 100 MHz, 30 kHz (273 PRB), 4 warstwy, 256QAM", 4, 8, 273, 1, 0.14),
        ("FR2 400 MHz, 120 kHz (264 PRB), 2 warstwy, 64QAM", 2, 6, 264, 3, 0.18)]
for opis, v, q, n, mu, oh in konf:
    print(f"{opis}: {przeplywnosc(v, q, n, mu, oh)/1e9:.2f} Gb/s w łączu w dół (narzut {oh:.0%})")
print(f"wykorzystanie pasma 100 MHz przy 273 PRB: {273*12*30e3/100e6:.1%}")

# OFDM z prefiksem cyklicznym w kanale wielodrogowym: rozrzut opóźnień 1 µs
def evm_ofdm(mu, opoznienia_us=(0.0, 0.5, 1.0), moce_db=(0, -3, -6), N=256):
    scs = 15e3 * 2**mu
    fs = N * scs
    Ncp = int(round(144/2048 * N))
    h = np.zeros(int(round(max(opoznienia_us)*1e-6*fs)) + 1, complex)
    for d, p in zip(opoznienia_us, moce_db):
        h[int(round(d*1e-6*fs))] += 10**(p/20) * np.exp(2j*np.pi*rng.random())
    h /= np.linalg.norm(h)
    sym = (rng.choice([-1, 1], (40, N)) + 1j*rng.choice([-1, 1], (40, N))) / np.sqrt(2)   # QPSK
    tx = np.concatenate([np.r_[s[-Ncp:], s] for s in np.fft.ifft(sym, axis=1) * np.sqrt(N)])
    rx = np.convolve(tx, h)[:len(tx)]
    rx += 10**(-30/20) * (rng.standard_normal(len(rx)) + 1j*rng.standard_normal(len(rx))) / np.sqrt(2)   # SNR 30 dB
    H = np.fft.fft(h, N)
    bl = []
    for k in range(1, 40):
        seg = rx[k*(N+Ncp)+Ncp : k*(N+Ncp)+Ncp+N]
        Y = np.fft.fft(seg) / np.sqrt(N) / H
        bl.append(np.mean(np.abs(Y - sym[k])**2))
    return 10*np.log10(np.mean(bl)), Ncp / fs * 1e6, (len(h)-1) / fs * 1e6
for mu in (0, 1, 2, 3):
    e, cp, tau = evm_ofdm(mu)
    print(f"µ={mu}: CP {cp:5.2f} µs, rozrzut opóźnień {tau:4.2f} µs -> EVM po korekcji jednym współczynnikiem na podnośną {e:6.1f} dB (SNR 30 dB)")
```

Rozszerzenia: dodaj agregację dwóch nośnych i wzorzec TDD DDDSU do obliczeń przepływności; w symulacji OFDM dodaj przesunięcie Dopplera (np. 1 kHz) i porównaj interferencję między podnośnymi dla 15 i 120 kHz; zbuduj siatkę zasobów jednego slotu z DMRS w symbolach 2 i 11 i estymuj kanał interpolacją. Do pełnych symulacji łącza NR służy biblioteka NVIDIA Sionna ([M02](../M02-mimo-i-kodowanie/)).

## Zadania

1. Ile trwa slot i symbol OFDM (bez CP) przy odstępie podnośnych 60 kHz?
2. Oblicz przepływność szczytową dla 20 MHz przy 30 kHz (51 PRB), 2 warstwach i 256QAM (narzut 14%).
3. Dlaczego w FR2 stosuje się większy odstęp podnośnych?
4. Ile podnośnych zajmuje 273 PRB i jaką część pasma 100 MHz?
5. Do czego służą DMRS, CSI-RS i SRS?

<details>
<summary>Odpowiedzi</summary>

1. Slot 0,25 ms; symbol $1/60\text{ kHz} \approx 16\text{,}67$ µs (z CP ok. 17,84 µs)
2. $2\cdot 8\cdot 0\text{,}926\cdot 51\cdot 12/(35\text{,}7\,\mu\text{s})\cdot 0\text{,}86 \approx 0\text{,}22$ Gb/s
3. Szum fazowy oscylatorów i przesunięcia dopplerowskie rosną z częstotliwością nośnej — większy odstęp zmniejsza interferencję między podnośnymi; pasma są szersze (mniej podnośnych do obsłużenia przy danym rozmiarze FFT); komórki są małe, więc krótki CP wystarcza
4. 3276 podnośnych, przy 30 kHz to 98,28 MHz, czyli ok. 98% pasma
5. DMRS — estymacja kanału do demodulacji danych i sterowania; CSI-RS — pomiar stanu kanału przez UE (wybór wiązki, rangi, prekodera, MCS); SRS — sondowanie kanału w łączu w górę przez gNB (w TDD z wzajemności także dla łącza w dół)
</details>

## Źródła

- [L. Peterson, O. Sunay — 5G Mobile Networks: A Systems Approach](https://5g.systemsapproach.org) — rozdział o łączu radiowym
- 3GPP TS 38.211 (kanały fizyczne i modulacja), TS 38.101 (pasma i liczby PRB), TS 38.306 (zdolności UE, wzór na przepływność)
- [M02 MIMO, kształtowanie wiązki i nowoczesne kodowanie](../M02-mimo-i-kodowanie/) — LDPC i kody polarne w NR
- [M05.07 OFDM w SDR](../M05-sdr-w-praktyce/07-ofdm-w-sdr.md)
