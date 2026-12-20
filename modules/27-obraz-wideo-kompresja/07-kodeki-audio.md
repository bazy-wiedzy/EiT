# 27.07 — Kodeki audio: MDCT, przydział bitów i psychoakustyka

## Po co to jest

MP3, AAC, Opus, kodeki w Bluetooth (SBC, AAC, LC3) i w telefonii (AMR-WB, EVS) zmniejszają przepływność dźwięku 10–20 razy, a mimo to słuchacz nie słyszy różnicy. Robią to, łącząc transformatę bez nadmiarowości (MDCT), dynamiczny przydział bitów i model psychoakustyczny ([24.02](../24-elektroakustyka/02-sluch-i-psychoakustyka.md)): bity trafiają tam, gdzie błąd byłby słyszalny. Inżynier systemów audio i łączności wybiera kodek, przepływność i opóźnienie — i musi rozumieć, skąd biorą się artefakty.

## Teoria w pigułce

### MDCT

- Okno $2M$ próbek z nakładaniem 50%, ale tylko $M$ współczynników na ramkę — próbkowanie krytyczne (tyle współczynników, ile nowych próbek).
- **TDAC** (time-domain aliasing cancellation): aliasing powstały w każdej ramce znosi się z aliasingiem sąsiedniej przy nakładaniu z dodawaniem, jeśli okno spełnia warunek Princena–Bradleya $w^2[n] + w^2[n + M] = 1$ (np. okno sinusowe, okno KBD).
- Wynik: transformata o dobrej rozdzielczości częstotliwościowej, bez nadmiarowości i bez nieciągłości między ramkami.

### Przydział bitów

- Widmo dzieli się na pasma (zbliżone do pasm krytycznych słuchu).
- Optymalny przydział dla minimalnego MSE przy stałej liczbie bitów (reverse water-filling): $b_k = \bar b + \tfrac12\log_2\dfrac{\sigma_k^2}{\left(\prod_j\sigma_j^2\right)^{1/K}}$ — więcej bitów silnym pasmom.
- **Model psychoakustyczny** zastępuje MSE kryterium słyszalności: oblicza próg maskowania (dźwięki głośne maskują słabsze w pobliżu w częstotliwości i czasie) i przydziela bity tak, by szum kwantyzacji był w każdym paśmie poniżej progu (stosunek szumu do maski, NMR < 0 dB). SNR samego sygnału może być wtedy niewielki, a dźwięk — czysty.

### Problemy i narzędzia

- **Pre-echo:** szum kwantyzacji rozkłada się na całą ramkę; przy ostrym ataku (perkusja) słychać go przed uderzeniem — przełączanie na krótkie okna, kształtowanie szumu w czasie (TNS).
- **Ograniczenie pasma** przy niskich przepływnościach; **odtwarzanie pasma** (SBR) i kodowanie parametryczne stereo w HE-AAC.
- **Opóźnienie kodeka:** AAC — dziesiątki do ponad 100 ms, Opus — 5–60 ms (rozmowy), LC3 w Bluetooth LE Audio — ok. 10 ms ramki.

## Przykład rozwiązany

Sygnał 48 kHz (tony 440, 1320 i 5000 Hz + słaby szum), MDCT 256 współczynników z oknem sinusowym:

- odtworzenie bez kwantyzacji: maksymalny błąd $7\text{,}5\cdot 10^{-14}$ — MDCT jest odwracalna mimo krytycznego próbkowania;
- kwantyzacja w 16 pasmach:

| Przydział bitów | średnio b/współczynnik | przepływność | SNR |
|---|---|---|---|
| równy | 2,00 | 96 kb/s | 9,2 dB |
| wg energii pasm | 2,03 | 97 kb/s | 45,4 dB |
| równy | 3,00 | 144 kb/s | 15,0 dB |
| wg energii pasm | 3,03 | 145 kb/s | 50,0 dB |
| równy | 4,00 | 192 kb/s | 19,1 dB |
| wg energii pasm | 4,03 | 193 kb/s | 55,8 dB |

Przy tej samej przepływności przydział według energii daje o ok. 36 dB lepszy SNR: sygnał ma energię w kilku pasmach, a równy przydział marnuje bity na pasma prawie puste. Prawdziwy kodek idzie dalej — zamiast SNR minimalizuje słyszalność szumu.

## Typowe pułapki

- **Ocena jakości kodeka samym SNR** — decyduje słyszalność (testy odsłuchowe, miary percepcyjne).
- **Wielokrotne transkodowanie** (np. AAC → MP3 → AAC) — artefakty się kumulują.
- **Kodek o dużym opóźnieniu w rozmowie lub monitorowaniu na żywo** — echo, trudności w rozmowie; dla rozmów kodeki o niskim opóźnieniu (Opus, LC3).
- **Okno niespełniające warunku Princena–Bradleya** — brak doskonałej rekonstrukcji, modulacja amplitudy z okresem ramki.
- **Za niska przepływność dla sygnałów trudnych** (oklaski, klawesyn, szum deszczu) — „bulgotanie” i metaliczne artefakty.

## Ćwiczenie komputerowe

MDCT z doskonałą rekonstrukcją (TDAC) i porównanie równego przydziału bitów z przydziałem według energii pasm:

```python
import numpy as np

rng = np.random.default_rng(7)
fs, M = 48000, 256                              # MDCT: 256 współczynników na ramkę (okno 512 próbek)
n = np.arange(2 * M)
okno = np.sin(np.pi * (n + 0.5) / (2 * M))      # okno sinusowe (warunek Princena-Bradleya)
k = np.arange(M)
C = np.cos(np.pi / M * (n[None, :] + 0.5 + M / 2) * (k[:, None] + 0.5))   # macierz MDCT (M x 2M)

def mdct(x):
    ramki = [x[i:i + 2 * M] * okno for i in range(0, len(x) - 2 * M + 1, M)]
    return np.array([C @ r for r in ramki])

def imdct(X):
    y = np.zeros((len(X) + 1) * M)
    for i, Xi in enumerate(X):
        y[i * M:i * M + 2 * M] += (C.T @ Xi) * okno * 2 / M     # nakładanie z dodawaniem (TDAC)
    return y

t = np.arange(fs) / fs
x = (0.5 * np.sin(2 * np.pi * 440 * t) + 0.2 * np.sin(2 * np.pi * 1320 * t)
     + 0.05 * np.sin(2 * np.pi * 5000 * t) + 0.002 * rng.standard_normal(fs))
X = mdct(x)
y = imdct(X)
srodek = slice(2 * M, len(x) - 2 * M)
print(f"rekonstrukcja bez kwantyzacji: maks. błąd {np.max(np.abs(y[srodek] - x[srodek])):.1e} (MDCT jest odwracalna mimo krytycznego próbkowania)")

def koduj(X, bity_sr, adaptacyjnie):
    """Kwantyzacja współczynników w 16 pasmach; przydział bitów stały albo wg energii pasma (reverse water-filling)."""
    pasma = np.array_split(np.arange(M), 16)
    Xq = np.zeros_like(X)
    suma_bitow = 0
    for ramka in range(len(X)):
        sig2 = np.array([np.mean(X[ramka, p]**2) + 1e-12 for p in pasma])
        if adaptacyjnie:
            b = bity_sr + 0.5 * np.log2(sig2 / np.exp(np.mean(np.log(sig2))))   # więcej bitów dla silnych pasm
        else:
            b = np.full(16, float(bity_sr))
        b = np.clip(np.round(b), 0, 16)
        suma_bitow += sum(bi * len(p) for p, bi in zip(pasma, b))
        for p, bi, s2 in zip(pasma, b, sig2):
            if bi == 0:
                continue                                   # pasmo pominięte
            krok = 2 * 4 * np.sqrt(s2) / 2**bi             # zakres +-4 sigma
            Xq[ramka, p] = np.round(X[ramka, p] / krok) * krok
    return Xq, suma_bitow / X.size

for b in (2, 3, 4):
    for adapt in (False, True):
        Xq, b_sr = koduj(X, b, adapt)
        yq = imdct(Xq)
        snr = 10 * np.log10(np.sum(x[srodek]**2) / np.sum((yq[srodek] - x[srodek])**2))
        print(f"przydział {'wg energii pasm' if adapt else 'równy          '}, zadane {b} b: użyto średnio {b_sr:.2f} b/współczynnik"
              f" ({b_sr * fs / 1000:3.0f} kb/s), SNR {snr:5.1f} dB")
```

Rozszerzenia: dodaj uproszczony model maskowania (próg = energia pasma − 15 dB, rozlany na sąsiednie pasma) i przydzielaj bity, minimalizując szum ponad progiem; dodaj ostry atak (impuls) i zaobserwuj pre-echo przy długim oknie; zapisz wynik do pliku WAV i odsłuchaj różnice.

## Zadania

1. Jaka jest przepływność dźwięku CD (44,1 kHz, 16 bitów, stereo)? Ile razy mniej daje AAC 128 kb/s?
2. Dlaczego MDCT jest „krytycznie próbkowana”, choć ramki nakładają się w 50%?
3. Co to jest pre-echo i jak kodeki z nim walczą?
4. Pasmo ma 16 razy większą wariancję niż średnia geometryczna wszystkich pasm. O ile bitów więcej dostaje przy optymalnym przydziale?
5. Jaki kodek wybierzesz do komunikatora głosowego, a jaki do serwisu muzycznego? Dlaczego?

<details>
<summary>Odpowiedzi</summary>

1. $44\,100\cdot 16\cdot 2 = 1411\text{,}2$ kb/s; ok. 11 razy
2. Każda ramka przesuwa się o $M$ próbek i daje $M$ współczynników — liczba współczynników na sekundę równa się liczbie próbek; nakładanie służy do zniesienia aliasingu i płynnych przejść, nie zwiększa liczby danych
3. Szum kwantyzacji rozkłada się na całe okno; przed nagłym atakiem (cisza → uderzenie) staje się słyszalny jako szum poprzedzający dźwięk; zaradzają temu krótkie okna przełączane przy transjentach, kształtowanie szumu w czasie (TNS) i rezerwa bitów
4. $\tfrac12\log_2 16 = 2$ bity więcej niż średnia
5. Komunikator: Opus (małe opóźnienie, dobra jakość mowy od kilkunastu kb/s, odporność na straty pakietów); serwis muzyczny: AAC, Opus lub Vorbis przy wyższych przepływnościach — opóźnienie nie ma znaczenia, liczy się jakość muzyki
</details>

## Źródła

- [Stanford CCRMA — książki online J. O. Smitha](https://ccrma.stanford.edu/~jos/EE201/Related_Online_Books_CCRMA.html) — przetwarzanie sygnałów audio, transformaty
- [D. J. C. MacKay — Information Theory, Inference, and Learning Algorithms](http://www.inference.phy.cam.ac.uk/mackay/itila/) — podstawy kodowania
- [24.02 Słuch i psychoakustyka](../24-elektroakustyka/02-sluch-i-psychoakustyka.md) i [24.07 Audio cyfrowe](../24-elektroakustyka/07-audio-cyfrowe.md)
