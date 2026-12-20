# 27.08 — Telewizja cyfrowa i strumieniowanie

## Po co to jest

Skompresowany obraz i dźwięk trzeba jeszcze dostarczyć: przez nadajnik naziemny, satelitę, kabel lub internet, do tysięcy odbiorników jednocześnie, z synchronizacją obrazu i dźwięku, z napisami i przewodnikiem programowym. Ten temat łączy kodeki ([06](06-kompresja-wideo.md), [07](07-kodeki-audio.md)) z telekomunikacją ([13](../13-telekomunikacja/)): strumień transportowy MPEG-TS, systemy DVB i strumieniowanie adaptacyjne. Inżynier pracujący przy nadajnikach, dekoderach, monitoringu wideo czy systemach IPTV używa tego codziennie.

## Teoria w pigułce

### Strumień transportowy MPEG-TS (ITU-T H.222.0)

- Pakiety po **188 bajtów**: bajt synchronizacji **0x47**, flagi, **13-bitowy PID** (identyfikator strumienia), 4-bitowy **licznik ciągłości**, opcjonalne pole adaptacyjne, 184 bajty danych.
- Strumienie elementarne (wideo, audio, napisy) pakowane w pakiety PES ze znacznikami czasu prezentacji i dekodowania (PTS/DTS).
- **Tablice PSI:** PAT (PID 0) wskazuje tablice PMT programów; PMT wymienia PID-y strumieni programu. W DVB dodatkowo SI: lista usług (SDT), przewodnik (EIT), czas (TDT).
- **PCR** — znaczniki zegara 27 MHz pozwalające odbiornikowi odtworzyć zegar nadawcy (PLL, [25.07](../25-przetworniki-ac-ca-pll/07-petla-pll.md)) — bez tego bufor dekodera się przepełnia lub opróżnia.
- **Pakiety puste** (PID 0x1FFF) wyrównują przepływność do stałej przepustowości kanału.
- Wiele programów w jednym strumieniu = **multipleks**.

### Transmisja: DVB

| System | Medium | Modulacja i kodowanie |
|---|---|---|
| DVB-T2 | naziemna | OFDM (1K–32K podnośnych), QPSK–256-QAM z obrotem konstelacji, LDPC + BCH, przeplot czasowy, sieci jednoczęstotliwościowe (SFN) |
| DVB-S2/S2X | satelitarna | APSK, LDPC + BCH, adaptacja modulacji |
| DVB-C2 | kablowa | OFDM, do 4096-QAM |

Kanał 8 MHz w DVB-T2 przenosi typowo 30–40 Mb/s zależnie od parametrów (modulacja, sprawność kodu, przedział ochronny). W Polsce naziemna telewizja nadaje w DVB-T2 z kodekiem HEVC.

### Strumieniowanie przez internet

- **Adaptacyjne (HLS, MPEG-DASH):** materiał zakodowany w kilku przepływnościach („drabinka”), pocięty na segmenty kilku sekund; odtwarzacz pobiera kolejne segmenty przez HTTP i wybiera przepływność według przepustowości i stanu bufora. Dystrybucja przez sieci CDN.
- **Opóźnienie:** telewizja naziemna — kilka sekund, klasyczne HLS/DASH — kilkanaście do kilkudziesięciu sekund (bufor kilku segmentów), tryby niskiego opóźnienia (segmenty częściowe, CMAF) — 2–5 s, WebRTC — poniżej sekundy (wideokonferencje).
- Transmisja na żywo do sieci: protokoły SRT, RTMP, RIST.

## Przykład rozwiązany

Syntetyczny multipleks 20 000 pakietów (PAT, PMT, wideo HEVC, audio, pakiety puste) z jednym utraconym pakietem wideo, przeliczony na multipleks 36 Mb/s:

| PID | Zawartość | Pakietów | Przepływność |
|---|---|---|---|
| 0x0000 | PAT | 35 | 0,06 Mb/s |
| 0x0100 | PMT | 33 | 0,06 Mb/s |
| 0x0101 | wideo (HEVC) | 16 031 | 28,86 Mb/s |
| 0x0102 | audio | 1194 | 2,15 Mb/s |
| 0x1FFF | pakiety puste | 2707 | 4,87 Mb/s |

Analiza liczników ciągłości wskazuje dokładnie pakiet nr 3702 na PID 0x101 — miejsce wstawionej straty. Narzut nagłówków TS to 2,1%; w multipleksie 36 Mb/s mieści się 8 programów HD w HEVC po 4 Mb/s (z 5% zapasem na tablice i dodatkowe ścieżki dźwięku) — 13,5% pakietów pustych w przykładzie to przepustowość, którą można by jeszcze wykorzystać.

## Typowe pułapki

- **Brak lub zły PCR** — odbiornik nie odtwarza zegara: zacinanie, przepełnienie bufora, dryf dźwięku względem obrazu.
- **Błędy licznika ciągłości ignorowane** w monitoringu — utracone pakiety objawiają się dopiero jako artefakty w obrazie.
- **Przepływność multipleksu bez zapasu** na sceny o dużym ruchu — rozpadający się obraz; multipleksowanie statystyczne dzieli przepustowość dynamicznie między programy.
- **Długie segmenty HLS/DASH dla transmisji na żywo** — kilkudziesięciosekundowe opóźnienie (wyniki sportowe szybciej w telefonie niż w telewizorze).
- **Synchronizacja dźwięku z obrazem** sprawdzana tylko na początku — dryf zegarów po godzinie.

## Ćwiczenie komputerowe

Budowa i analiza strumienia transportowego MPEG-TS: PID-y, przepływności, wykrywanie utraty pakietów:

```python
import numpy as np

rng = np.random.default_rng(8)

# Strumień transportowy MPEG-TS: pakiety 188 B, bajt synchronizacji 0x47, 13-bitowy PID, 4-bitowy licznik ciągłości
def pakiet(pid, cc, pusi=0):
    naglowek = bytes([0x47, (pusi << 6) | (pid >> 8), pid & 0xFF, 0x10 | (cc & 0x0F)])  # 0x10: tylko dane
    return naglowek + bytes(rng.integers(0, 256, 184, dtype=np.uint8))

udzialy = {0x0000: 0.002, 0x0100: 0.002, 0x0101: 0.80, 0x0102: 0.06, 0x1FFF: 0.136}   # PAT, PMT, wideo, audio, puste
nazwy = {0x0000: "PAT", 0x0100: "PMT", 0x0101: "wideo (HEVC)", 0x0102: "audio", 0x1FFF: "pakiety puste"}
pidy = rng.choice(list(udzialy), 20_000, p=list(udzialy.values()))
cc = {p: 0 for p in udzialy}
strata = int(np.flatnonzero(pidy == 0x0101)[3000])   # tu „zginie” jeden pakiet wideo
strumien = bytearray()
for i, pid in enumerate(pidy):
    if i == strata:
        cc[pid] += 1                      # licznik przeskakuje, jakby jeden pakiet nie dotarł
    strumien += pakiet(int(pid), cc[pid])
    cc[pid] = (cc[pid] + 1) % 16

# Analiza strumienia
licz, ostatni_cc, bledy = {}, {}, []
for off in range(0, len(strumien), 188):
    p = strumien[off:off + 188]
    assert p[0] == 0x47, "utrata synchronizacji"
    pid = ((p[1] & 0x1F) << 8) | p[2]
    c = p[3] & 0x0F
    licz[pid] = licz.get(pid, 0) + 1
    if pid != 0x1FFF and pid in ostatni_cc and c != (ostatni_cc[pid] + 1) % 16:
        bledy.append((off // 188, pid))
    ostatni_cc[pid] = c

przeplyw = 36e6                           # np. multipleks DVB-T2 o przepływności 36 Mb/s
for pid, n in sorted(licz.items()):
    print(f"PID 0x{pid:04X} {nazwy[pid]:14s}: {n:6d} pakietów, {n / len(pidy) * przeplyw / 1e6:6.2f} Mb/s")
print(f"błędy licznika ciągłości (nr pakietu, PID): {[(n, hex(p)) for n, p in bledy]} — strata wstawiona przed pakietem {strata}")
print(f"narzut nagłówków TS: {4 / 188 * 100:.1f}%; programów HD w HEVC po 4 Mb/s w multipleksie 36 Mb/s:"
      f" {int(przeplyw * (184 / 188) * 0.95 // 4e6)} (5% na tablice i dźwięk dodatkowy)")
```

Rozszerzenia: zapisz kilka sekund prawdziwego strumienia (z tunera DVB-T2 na USB, przez `ffmpeg` lub z RTL-SDR w trybie DVB-T) i przeanalizuj go tym samym kodem; odczytaj tablicę PAT (sekcja z numerami programów i PID-ami PMT); zmierz odstępy pakietów z PCR.

## Zadania

1. Jaki jest narzut nagłówków pakietu TS (bez pola adaptacyjnego)?
2. Ile różnych strumieni można rozróżnić 13-bitowym PID-em?
3. Ile kolejnych utraconych pakietów jednego PID-u wykryje 4-bitowy licznik ciągłości?
4. Ile programów HD po 4 Mb/s zmieści multipleks 36 Mb/s przy narzucie TS i 5% zapasie?
5. Odtwarzacz HLS buforuje 3 segmenty po 6 s. Jakiego opóźnienia transmisji na żywo można się spodziewać?

<details>
<summary>Odpowiedzi</summary>

1. $4/188 = 2\text{,}1\%$
2. $2^{13} = 8192$ (część zarezerwowana, np. 0x0000 dla PAT i 0x1FFF dla pakietów pustych)
3. Od 1 do 15; utrata dokładnie 16 (lub wielokrotności) pakietów nie zmieni wartości licznika i zostanie przeoczona
4. $36\cdot(184/188)\cdot 0\text{,}95/4 \approx 8\text{,}4$ → 8 programów
5. Co najmniej ok. 18 s bufora plus czas kodowania, pakowania segmentów i dystrybucji — w praktyce 20–30 s
</details>

## Źródła

- [ITU-T H.222.0 — systemy MPEG-2 (strumień transportowy, dokument darmowy)](https://www.itu.int/rec/T-REC-H.222.0/en)
- [ETSI — wyszukiwarka norm (DVB-T2: EN 302 755, darmowe PDF)](https://www.etsi.org/standards-search)
- [13.07 OFDM i wielodostęp](../13-telekomunikacja/07-ofdm-i-wielodostep.md) i [M05.07 OFDM w SDR](../../masters/M05-sdr-w-praktyce/07-ofdm-w-sdr.md)
