# M08.05 — Sieci transportowe: DWDM, OTN i fronthaul

> ścieżka magisterska (II stopień)

## Po co to jest

Każdy bit z anteny 5G wędruje dalej światłowodem: z jednostki radiowej do jednostki rozproszonej (fronthaul), dalej do jednostki centralnej (midhaul) i do rdzenia (backhaul), a między miastami — po systemach DWDM przenoszących dziesiątki terabitów na jednym włóknie. Bez zrozumienia, ile przepustowości wymaga fronthaul przy masywnym MIMO, jak daleko można przesłać kanał 400G i skąd biorą się ograniczenia opóźnienia, nie da się zaprojektować sieci 5G ani przewidzieć potrzeb 6G. Temat korzysta z fotoniki z modułu [22](../../modules/22-optoelektronika-fotonika/).

## Teoria w pigułce

### DWDM

- Wiele kanałów optycznych na jednym włóknie, każdy na innej częstotliwości siatki ITU-T G.694.1 (zakotwiczonej przy 193,1 THz; odstępy 100, 50 GHz, siatka elastyczna co 12,5 GHz). Pasmo C (ok. 1530–1565 nm, ok. 4,4 THz), rozszerzane o pasmo L (C+L ok. 9–12 THz).
- **Transceivery koherentne** (modulacja QAM w dwóch polaryzacjach, cyfrowe przetwarzanie sygnałów kompensujące dyspersję chromatyczną i polaryzacyjną): 100–200G w 50 GHz, 400G w 75 GHz, 800G w 112,5–150 GHz; moduły wtykowe 400ZR/ZR+ bezpośrednio w ruterach.
- **Wzmacniacze EDFA** co 60–120 km; każdy dodaje szum emisji spontanicznej (ASE). Miarą jakości jest **OSNR** (w paśmie odniesienia 0,1 nm):

$$\mathrm{OSNR} \approx 58 + P_{kan} - L_{przęsła} - NF - 10\lg N\ \text{[dB]}$$

  Podwojenie liczby przęseł kosztuje 3 dB, a 1 dB dłuższego przęsła — 1 dB OSNR. Wyższe formaty modulacji wymagają wyższego OSNR (krótszy zasięg). Moc kanału ogranicza z góry nieliniowość włókna (efekt Kerra) — istnieje optimum.
- **ROADM** — rekonfigurowalne multipleksery optyczne (przełączniki selektywne długości fali) kierują kanały bez konwersji na sygnał elektryczny.
- **OTN** (ITU-T G.709) — warstwa cyfrowa nad DWDM: ramki ODUk, korekcja błędów FEC, monitorowanie, multipleksacja usług (Ethernet, CPRI, SDH).

### Transport dla 5G

| Segment | Łączy | Wymagania |
|---|---|---|
| fronthaul | RU – DU | duża przepływność, opóźnienie rzędu 100 µs (HARQ), synchronizacja czasu ±1,5 µs, często czysty Ethernet/eCPRI |
| midhaul | DU – CU | umiarkowana przepływność, opóźnienie kilka ms |
| backhaul | CU – rdzeń | przepływność zagregowana, opóźnienie zależne od usług |

- **CPRI** — próbki I/Q w dziedzinie czasu dla każdej anteny: przepływność rośnie z liczbą anten i pasmem niezależnie od ruchu użytkowników (stała); przy masywnym MIMO setki Gb/s na komórkę.
- **Podział 7.2x (eCPRI, O-RAN)** — po stronie RU zostaje FFT/CP, ewentualnie kształtowanie wiązki; przesyła się próbki w dziedzinie częstotliwości tylko zajętych PRB (skaluje się z ruchem), skompresowane (blokowo zmiennoprzecinkowo do 8–9 bitów). Przy kształtowaniu wiązki w RU przepływność zależy od liczby warstw, nie anten.
- **Synchronizacja:** PTP (IEEE 1588, profil telekomunikacyjny G.8275.1) z zegarem GNSS w węźle nadrzędnym, SyncE; TDD wymaga ±1,5 µs między stacjami ([06](06-tsn-i-sieci-deterministyczne.md)).

## Przykład rozwiązany

Pasmo C 191,56–195,94 THz (4,38 THz):

| Odstęp | Kanały | Przepływność kanału | Razem |
|---|---|---|---|
| 100 GHz | 43 | 100 Gb/s | 4,3 Tb/s |
| 50 GHz | 87 | 100 Gb/s | 8,7 Tb/s |
| 75 GHz | 58 | 400 Gb/s | 23,2 Tb/s |
| 150 GHz | 29 | 800 Gb/s | 23,2 Tb/s |

OSNR (0 dBm na kanał, NF 5 dB, 0,21 dB/km): przęsła 80 km — 5 przęseł (400 km) 29,2 dB, wystarczy dla 400G z zapasem (wymagane ok. 24 + 3 dB); 20 przęseł (1600 km) — 23,2 dB, za mało. Przęsła 100 km dają tylko 25,0 dB już po 5 przęsłach.

Fronthaul 100 MHz (próbkowanie 122,88 MHz): CPRI dla 4 anten 19,7 Gb/s, dla 64 anten 314,6 Gb/s; podział 7.2x z kompresją do 9 bitów — 5,3 Gb/s przy kształtowaniu wiązki w RU (4 warstwy), 84,5 Gb/s przy 64 strumieniach do DU. Budżet 100 µs w jedną stronę to najwyżej 20 km światłowodu.

## Typowe pułapki

- **Sumowanie OSNR w dB zamiast mocy szumu liniowo** przy różnych przęsłach — szum z każdego wzmacniacza dodaje się liniowo.
- **Zwiększanie mocy kanału bez końca** — nieliniowości włókna pogarszają jakość powyżej optimum.
- **Fronthaul CPRI dla masywnego MIMO** — nierealna przepływność; konieczny podział 7.2x z kształtowaniem wiązki w RU.
- **Pomijanie asymetrii opóźnień światłowodu** (różne włókna w obu kierunkach) — błąd synchronizacji PTP równy połowie asymetrii.
- **Mylenie odstępu siatki z pasmem sygnału** — kanał 400G (ok. 60 GBd) potrzebuje 75 GHz, nie 50.

## Ćwiczenie komputerowe

Pojemność pasma C dla różnych siatek, OSNR łańcucha wzmacniaczy, przepływność fronthaulu CPRI i 7.2x, budżet odległości:

```python
import numpy as np

c = 299_792_458.0
# 1) Siatka DWDM (ITU-T G.694.1): f = 193,1 THz + n·Δf; pasmo C ok. 1530–1565 nm
f_lo, f_hi = c/1565e-9, c/1530e-9
print(f"pasmo C: {f_lo/1e12:.2f}–{f_hi/1e12:.2f} THz ({(f_hi-f_lo)/1e12:.2f} THz)")
for df, przep in ((100e9, 100), (50e9, 100), (75e9, 400), (150e9, 800)):
    n = int((f_hi - f_lo) // df)
    print(f"odstęp {df/1e9:4.0f} GHz: {n:3d} kanałów × {przep} Gb/s = {n*przep/1e3:5.1f} Tb/s na włókno "
          f"(wydajność {przep*1e9/df:.1f} b/s/Hz)")

# 2) OSNR łańcucha wzmacniaczy EDFA: OSNR ≈ 58 + P_kan - L_przęsła - NF - 10 lg N  [dB, pasmo odniesienia 0,1 nm]
P_kan, NF, alfa = 0.0, 5.0, 0.21              # dBm na kanał, dB, dB/km
for przeslo in (80, 100, 120):
    L = alfa * przeslo
    for N in (5, 20):
        osnr = 58 + P_kan - L - NF - 10*np.log10(N)
        print(f"przęsła {przeslo} km (strata {L:.1f} dB), {N:2d} przęseł ({N*przeslo} km): OSNR {osnr:5.1f} dB "
              f"-> 400G (wymagane ok. 24 dB + 3 dB zapasu) {'OK' if osnr >= 27 else 'za mało'}")

# 3) Fronthaul: CPRI (próbki I/Q w paśmie podstawowym) vs podział 7.2x (próbki w dziedzinie częstotliwości)
def cpri(fs, anteny, bity=15, nosniki=1):
    return fs * 2 * bity * anteny * nosniki * 16/15 * 10/8   # słowa sterujące 1/15 + kodowanie 8b/10b
def split72(prb, scs, anteny_warstwy, bity=9, wykorzystanie=0.8):
    sym_s = 14 * 1e3 * scs / 15e3              # symboli OFDM na sekundę
    return prb * 12 * sym_s * 2 * bity * anteny_warstwy * wykorzystanie
fs100 = 122.88e6                               # próbkowanie dla 100 MHz przy 30 kHz
for ant in (4, 64):
    print(f"100 MHz, {ant:2d} anten: CPRI {cpri(fs100, ant)/1e9:6.1f} Gb/s; "
          f"podział 7.2x (kompresja do 9 b): kształtowanie wiązki w RU, 4 warstwy {split72(273, 30e3, 4)/1e9:5.1f} Gb/s; "
          f"kształtowanie w DU, {ant} strumieni {split72(273, 30e3, ant)/1e9:6.1f} Gb/s")
# 4) Opóźnienie: budżet HARQ ogranicza odległość RU–DU
for budzet_us in (100, 250):
    print(f"budżet transportu {budzet_us} µs w jedną stronę -> maks. {budzet_us/5:.0f} km światłowodu (5 µs/km)")
```

Rozszerzenia: dodaj model szumu nieliniowego (GN-model: $P_{NLI} \sim P^3$) i znajdź optymalną moc kanału; policz zasięg dla 100G, 400G i 800G przy wymaganych OSNR 12, 24 i 30 dB; porównaj przepływność fronthaulu dla 4, 16, 32 i 64 anten przy różnych podziałach (opcja 8, 7.2x kat. A, 7.2x kat. B).

## Zadania

1. Ile kanałów o odstępie 75 GHz mieści pasmo C o szerokości ok. 4,4 THz?
2. Oblicz OSNR dla 10 przęseł po 80 km (0,21 dB/km), mocy kanału 0 dBm i NF 5 dB.
3. Ile wynosi przepływność CPRI dla nośnej LTE 20 MHz (próbkowanie 30,72 MHz, 15 bitów) przy 2 antenach?
4. Dlaczego podział 7.2x zmniejsza przepływność fronthaulu względem CPRI?
5. Jak daleko może być RU od DU, jeśli budżet opóźnienia transportu wynosi 75 µs?

<details>
<summary>Odpowiedzi</summary>

1. Ok. 58
2. $58 + 0 - 16\text{,}8 - 5 - 10 = 26\text{,}2$ dB
3. $30\text{,}72\cdot 10^6\cdot 2\cdot 15\cdot 2\cdot 16/15\cdot 10/8 \approx 2\text{,}46$ Gb/s (opcja CPRI 3)
4. RU wykonuje FFT i usuwa CP, więc przesyła się tylko próbki zajętych podnośnych w dziedzinie częstotliwości (bez nadmiaru próbkowania i pasm ochronnych), skompresowane; przy kształtowaniu wiązki w RU — dla warstw, a nie dla każdej anteny; przepływność skaluje się z ruchem
5. $75/5 = 15$ km (bez opóźnień urządzeń po drodze)
</details>

## Źródła

- [ITU-T G.694.1 — Spectral grids for WDM applications: DWDM frequency grid](https://handle.itu.int/11.1002/1000/14498)
- [L. Peterson, O. Sunay — 5G Mobile Networks: A Systems Approach](https://5g.systemsapproach.org) — podziały RAN i transport
- [22 Optoelektronika i fotonika](../../modules/22-optoelektronika-fotonika/) — światłowody, wzmacniacze, modulacja
- [IEEE 802.1CM — Time-Sensitive Networking for Fronthaul (strona grupy TSN)](https://1.ieee802.org/tsn/)
