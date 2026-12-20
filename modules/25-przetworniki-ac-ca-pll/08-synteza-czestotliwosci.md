# 25.08 — Synteza częstotliwości: DDS i syntezatory ułamkowe

## Po co to jest

Radio cyfrowe, generator funkcyjny, analizator widma i stacja bazowa potrzebują sygnałów o częstotliwości ustawianej z rozdzielczością herców lub mniejszą, szybko przestrajanych i czystych widmowo. Robią to dwie techniki: **bezpośrednia synteza cyfrowa** (DDS — akumulator fazy, tablica sinusa i przetwornik C/A) oraz **syntezator ułamkowy** (fractional-N PLL — dzielnik o średnim współczynniku ułamkowym sterowany modulatorem sigma-delta). Obie przenoszą problem z analogowej elektroniki do arytmetyki, ale każda ma własne prążki pasożytnicze.

## Teoria w pigułce

### DDS

- **Akumulator fazy** $N_{acc}$-bitowy dodaje co takt słowo strojenia $W$: $f_{out} = \dfrac{W f_{clk}}{2^{N_{acc}}}$, rozdzielczość $f_{clk}/2^{N_{acc}}$ (32 bity przy 100 MHz: 23 mHz). Zmiana częstotliwości jest natychmiastowa i z zachowaniem ciągłości fazy.
- **Obcięcie fazy** do $P$ bitów adresu tablicy daje prążki o poziomie ok. $-6\text{,}02P$ dBc; kwantyzacja amplitudy w przetworniku C/A — dalsze prążki i szum.
- **Wyjście:** przetwornik C/A z filtrem rekonstrukcyjnym; praktycznie do ok. $0\text{,}4f_{clk}$; obrazy przy $kf_{clk} \pm f_{out}$ i charakterystyka sinc ([02](02-przetworniki-ca.md)).
- Zastosowania: generatory, modulacje (FM/PSK przez zmianę słowa i offsetu fazy), odniesienie dla PLL (DDS + PLL łączy rozdzielczość DDS z wysoką częstotliwością PLL).

### Syntezator ułamkowy (fractional-N)

- Dzielnik przełączany między $N$ i $N + 1$ (lub w większym zakresie) tak, by średnio dzielił przez $N + \alpha$: $f_{out} = (N + \alpha)f_{ref}$ — duża częstotliwość odniesienia (mały szum pomnożony przez $N$, szerokie pasmo pętli), a rozdzielczość dowolnie mała.
- Prosty akumulator (modulator 1. rzędu) daje sekwencję okresową — **prążki ułamkowe**, szczególnie dokuczliwe, gdy $\alpha$ jest blisko prostego ułamka (wtedy dudnienie ma małą częstotliwość i leży w paśmie pętli).
- **Modulator MASH 1-1-1** (sigma-delta 3. rzędu) zamienia te prążki na szum wypchnięty ku wysokim częstotliwościom, który filtr pętli tłumi; kosztem jest większy chwilowy rozrzut fazy na PFD — wymaga liniowej pompy ładunku i filtru wyższego rzędu.

## Przykład rozwiązany

**DDS** 32-bitowy, $f_{clk} = 100$ MHz, cel 13,37 MHz: słowo 574 237 127, częstotliwość 13 369 999,989 Hz (rozdzielczość 23,3 mHz). Przetwornik C/A 14-bitowy:

| Bity fazy $P$ | SFDR | reguła 6,02P |
|---|---|---|
| 8 | 48,2 dBc | 48 dBc |
| 10 | 60,8 dBc | 60 dBc |
| 12 | 72,3 dBc | 72 dBc |
| 14 | 80,5 dBc | 84 dBc |

Przy 14 bitach fazy ograniczeniem staje się już 14-bitowa kwantyzacja amplitudy.

**Syntezator ułamkowy** $N + 0\text{,}2501$, $f_{ref} = 10$ MHz:

| Modulator | najsilniejsza składowa błędu fazy w paśmie 1–100 kHz | maks. rozrzut fazy |
|---|---|---|
| akumulator 1. rzędu | −16,2 dB względem całego błędu | 1,00 okresu VCO |
| MASH 1-1-1 | −91,9 dB | 3,88 okresu VCO |

Ułamek 0,2501 leży tuż obok ¼: akumulator daje sekwencję prawie okresową z dudnieniem 1 kHz — prążek w środku pasma pętli, którego filtr nie usunie. MASH usuwa go kosztem prawie czterokrotnie większego chwilowego błędu fazy.

## Typowe pułapki

- **Obcięcie fazy bez dithera lub korekcji** w DDS — prążki przy częstotliwościach zależnych od słowa strojenia, trudne do przewidzenia.
- **Filtr rekonstrukcyjny DDS za słaby** — obraz $f_{clk} - f_{out}$ blisko sygnału przy $f_{out}$ zbliżonym do $f_{clk}/2$.
- **Ułamek blisko wartości całkowitej lub prostego ułamka** w syntezatorze ułamkowym — prążki w paśmie (tzw. prążki przy granicy całkowitej); stosuje się zmianę $f_{ref}$ lub planowanie częstotliwości.
- **Nieliniowa pompa ładunku** w syntezatorze ułamkowym — szum MASH z wysokich częstotliwości przenosi się (intermodulacja) do pasma.
- **Pasmo pętli zbyt szerokie** w syntezatorze z MASH — szum kształtowany nie jest wystarczająco tłumiony.

## Ćwiczenie komputerowe

DDS z obcięciem fazy oraz dzielnik ułamkowy sterowany akumulatorem i modulatorem MASH 1-1-1:

```python
import numpy as np

# 1) DDS: akumulator fazy 32 b, tablica sinusa adresowana P najstarszymi bitami fazy, przetwornik C/A 14 b
fclk, Nacc, L = 100e6, 32, 2**15
def dds(fword, P, bity_dac=14):
    faza = (fword * np.arange(L, dtype=np.uint64)) % 2**Nacc
    adres = faza >> (Nacc - P)                               # obcięcie fazy do P bitów
    s = np.sin(2 * np.pi * adres / 2**P)
    return np.round(s * (2**(bity_dac - 1) - 1)) / (2**(bity_dac - 1) - 1)

def sfdr(y):
    Y = np.abs(np.fft.rfft(y * np.blackman(len(y))))**2
    k = np.argmax(Y)
    Y2 = Y.copy(); Y2[max(k - 6, 0):k + 7] = 0
    return 10 * np.log10(Y[k] / Y2.max())

f_cel = 13.37e6
fword = int(round(f_cel / fclk * 2**Nacc))
print(f"słowo strojenia {fword}, częstotliwość {fword * fclk / 2**Nacc:.6f} Hz, rozdzielczość {fclk / 2**Nacc * 1e3:.1f} mHz")
for P in (8, 10, 12, 14):
    print(f"faza obcięta do {P:2d} b: SFDR {sfdr(dds(fword, P)):5.1f} dBc (reguła ok. 6,02 P = {6.02 * P:.0f} dBc)")

# 2) Syntezator ułamkowy N + 0,25: dzielnik przełączany sekwencją z modulatora
f_ref = 10e6
frac = 0.2501
K = 2**16
def akumulator_1(frac, n):                    # modulator 1. rzędu (zwykły akumulator ułamkowy)
    acc, out = 0.0, np.empty(n)
    for i in range(n):
        acc += frac; out[i] = np.floor(acc); acc -= out[i]
    return out
def mash111(frac, n):                         # MASH 1-1-1 (3. rząd), wyjście w zakresie -3..+4
    a1 = a2 = a3 = 0.0; c1p = c2p = c2pp = c3p = c3pp = 0.0
    out = np.empty(n)
    for i in range(n):
        a1 += frac; c1 = np.floor(a1); a1 -= c1
        a2 += a1;   c2 = np.floor(a2); a2 -= c2
        a3 += a2;   c3 = np.floor(a3); a3 -= c3
        out[i] = c1 + (c2 - c2p) + (c3 - 2 * c3p + c3pp)
        c2p = c2; c3pp, c3p = c3p, c3
    return out

for nazwa, gen in (("akumulator 1. rzędu", akumulator_1), ("MASH 1-1-1", mash111)):
    d = gen(frac, K)
    faza = np.cumsum(d - frac)                # błąd fazy na wyjściu dzielnika (w okresach VCO)
    S = np.abs(np.fft.rfft((faza - faza.mean()) * np.hanning(K)))**2
    f = np.fft.rfftfreq(K, 1 / f_ref)
    pasmo = (f > 1e3) & (f < 100e3)           # w paśmie pętli (np. 100 kHz) szum przechodzi na wyjście
    rel = 10 * np.log10(S[pasmo].max() / S[1:].sum())
    print(f"{nazwa:20s}: średni podział N + {d.mean():.4f}, najsilniejsza składowa 1–100 kHz {rel:6.1f} dB"
          f" względem całego błędu fazy, max odchyłka fazy {np.ptp(faza):.2f} okresu VCO")
```

Rozszerzenia: dodaj losowy dither do fazy przed obcięciem w DDS i porównaj SFDR i poziom szumu; przepuść błąd fazy MASH przez transmitancję zamkniętej pętli PLL z [07](07-petla-pll.md) i oblicz wkład do szumu fazowego wyjścia; zaimplementuj DDS w FPGA ([17](../17-fpga-hdl/)) z tablicą ćwiartki sinusa.

## Zadania

1. Jaka jest rozdzielczość częstotliwości DDS z 32-bitowym akumulatorem przy zegarze 100 MHz? Jakie słowo strojenia daje 13,37 MHz?
2. Dlaczego DDS praktycznie wytwarza częstotliwości tylko do ok. 40% częstotliwości zegara?
3. Jakiego poziomu prążków od obcięcia fazy należy się spodziewać przy 12-bitowym adresie tablicy?
4. Syntezator ułamkowy z $f_{ref} = 50$ MHz ma dawać 2401,25 MHz. Jakie są część całkowita i ułamkowa współczynnika podziału?
5. Dlaczego ułamek 0,2501 jest gorszy od 0,37 dla prostego akumulatora?

<details>
<summary>Odpowiedzi</summary>

1. $100\ \text{MHz}/2^{32} = 23\text{,}3$ mHz; $W = \mathrm{round}(13\text{,}37/100\cdot 2^{32}) = 574\,237\,127$
2. Filtr rekonstrukcyjny musi oddzielić sygnał od obrazu $f_{clk} - f_{out}$; przy $f_{out}$ blisko $f_{clk}/2$ są zbyt blisko siebie, a spadek sinc rośnie do prawie 4 dB
3. Ok. $-6\text{,}02\cdot 12 \approx -72$ dBc
4. $2401\text{,}25/50 = 48\text{,}025$: $N = 48$, $\alpha = 0\text{,}025$
5. Przy 0,2501 sekwencja akumulatora jest prawie okresowa z okresem 4, a odchyłka od ¼ powoduje powolne dudnienie (0,0001 · 10 MHz = 1 kHz) — prążek wewnątrz pasma pętli, którego filtr nie stłumi; przy 0,37 energia prążków leży wyżej w częstotliwości i jest tłumiona przez filtr
</details>

## Źródła

- [D. Banerjee — PLL Performance, Simulation, and Design, wyd. 5 (Texas Instruments, darmowy PDF)](https://www.ti.com/lit/ml/snaa106c/snaa106c.pdf) — syntezatory ułamkowe, modulatory sigma-delta, prążki ułamkowe
- [Analog Devices — The Data Conversion Handbook (darmowe rozdziały PDF)](https://www.analog.com/en/resources/technical-books/data-conversion-handbook.html) — rozdz. 8 (zastosowania przetworników, w tym DDS)
- [05 Przetworniki sigma-delta](05-przetworniki-sigma-delta.md)
