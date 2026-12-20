# M13.06 — Łączność satelitarna

> ścieżka magisterska (II stopień)

## Po co to jest

Satelita, z którym nie da się połączyć, jest stracony — a utrata łączności to jedna z najczęstszych przyczyn niepowodzeń małych misji. Łącze satelitarne ma ogromne straty propagacji (150–180 dB), zmienną odległość i duży Doppler, a przy tym ograniczone okna kontaktu. Ten temat pokazuje budżet łącza dla typowych pasm, kompensację Dopplera, ilość danych możliwą do pobrania i strukturę protokołów CCSDS, w których przesyła się telemetrię i telekomendy.

## Teoria w pigułce

### Pasma i zastosowania

- **VHF/UHF** (145, 437 MHz; amatorskie i satelitarne) — proste anteny, niskie przepływności (1,2–9,6 kb/s, czasem więcej), telemetria i telekomendy małych satelitów.
- **Pasmo S** (2,0–2,3 GHz) — TT&C i dane do kilku Mb/s.
- **Pasmo X** (8,0–8,4 GHz) — transmisja danych z obserwacji Ziemi, dziesiątki–setki Mb/s.
- **Ka** (26 GHz) i **łącza optyczne** — Gb/s, wąskie wiązki, wymagają precyzyjnego wycelowania.
- Przydział częstotliwości wymaga koordynacji przez ITU i krajowego regulatora — zaplanować trzeba to z dużym wyprzedzeniem.

### Budżet łącza

$$\frac{C}{N_0} = P_{tx} + G_{tx} - L_{fs} - L_{atm} - L_{inne} + \frac{G}{T} - 10\log_{10}k\quad[\text{dB}],\qquad \frac{E_b}{N_0} = \frac{C}{N_0} - 10\log_{10}R_b$$

$L_{fs} = 20\log_{10}(4\pi d f/c)$. Zapas = $E_b/N_0$ − wymagane $E_b/N_0$ (dla danej modulacji i kodowania, np. ok. 10 dB dla GMSK bez kodowania przy BER $10^{-5}$, 2–3 dB dla QPSK z LDPC). Zmiana odległości od elewacji 5° do zenitu daje w LEO różnicę ok. 12 dB — stąd modulacja i kodowanie adaptacyjne (ACM) albo zmiana przepływności w czasie przelotu.

### Doppler

$f_D = -\frac{v_r}{c}f$; w LEO maksymalnie ok. ±10 kHz przy 437 MHz i ±190 kHz przy 8 GHz, a szybkość zmian w zenicie — setki Hz/s do kilku kHz/s. Stacja naziemna przestraja odbiornik według przewidywanej orbity (elementy TLE lub efemerydy), satelita często też kompensuje częstotliwość nadawania odbiorczą.

### Protokoły CCSDS

- **Pakiet przestrzenny** (*Space Packet*, CCSDS 133.0) — nagłówek 6 bajtów: wersja, typ (TM/TC), APID (identyfikator aplikacji), licznik sekwencji, długość.
- **Ramki TM i TC** (CCSDS 132.0, 232.0) — kanały wirtualne, liczniki ramek, pole kontroli błędów CRC-16; dla dużych przepływności ramki AOS (732.0).
- **Synchronizacja i kodowanie kanałowe** (CCSDS 131.0) — znacznik synchronizacji, randomizacja, kody splotowe, Reed-Solomon, turbo i LDPC.
- **Usługi PUS** (ECSS-E-ST-70-41) — standardowe usługi telemetrii i telekomend (raporty housekeeping, harmonogram poleceń, zarządzanie zdarzeniami), szeroko stosowane w Europie.
- **Bezpieczeństwo**: uwierzytelnianie telekomend (SDLS, CCSDS 355.0) — satelita bez niego może zostać przejęty przez dowolnego nadawcę.

### Stacje naziemne i sieci

Stacje własne (antena Yagi z obrotnicą, SDR), sieci amatorskie (SatNOGS), komercyjne sieci stacji (stacje jako usługa), przekaźniki międzysatelitarne.

## Przykład rozwiązany

Budżety łącza w dół z orbity 550 km:

| Łącze | Elewacja 5° | 10° | 30° | 90° |
|---|---|---|---|---|
| UHF 437 MHz, 1 W, 9,6 kb/s GMSK (wym. 10 dB) | zapas 8,5 dB | 10,2 dB | 15,5 dB | 20,6 dB |
| S 2,2 GHz, 2 W, 1 Mb/s QPSK+LDPC (wym. 2,5 dB) | 14,8 dB | 16,5 dB | 21,8 dB | 26,9 dB |
| X 8,2 GHz, 2 W, 50 Mb/s 8PSK+LDPC (wym. 5,5 dB) | 2,3 dB | 5,7 dB | 12,1 dB | 17,5 dB |

Strata wolnej przestrzeni przy elewacji 5° (2205 km): 152,1 dB w UHF, 166,2 dB w paśmie S, 177,6 dB w X. Duży zapas w paśmie S pozwala zwiększyć przepływność; łącze X przy niskich elewacjach jest na granicy — tam przydaje się ACM.

Doppler przy przelocie w zenicie: przy 437 MHz od +10,2 do −10,2 kHz (maks. szybkość zmian 140 Hz/s), przy 2200 MHz — ±51,3 kHz (707 Hz/s), przy 8200 MHz — ±191,1 kHz (2636 Hz/s).

Ilość danych na dobę (26 minut kontaktu powyżej 10°, 80% czasu użytecznego): UHF 9,6 kb/s — 1,5 MB, S 1 Mb/s — 156 MB, X 50 Mb/s — 7800 MB. Kamera generująca kilka GB dziennie wymaga pasma X i wielu stacji.

## Typowe pułapki

- **Budżet tylko dla zenitu** — większość czasu kontaktu przypada na niskie elewacje.
- **Zapominanie o polaryzacji** — satelita się obraca; anteny liniowe dają zaniki, stąd polaryzacja kołowa na Ziemi.
- **Brak uwierzytelniania telekomend** — każdy z nadajnikiem może wysłać polecenie.
- **Nadawanie przed wyrzuceniem i rozłożeniem anten** — zakazane; nadajnik musi odczekać po wyrzuceniu z wyrzutni czas określony w specyfikacji CubeSat i wymaganiach dostawcy startu.

## Ćwiczenie komputerowe

Budżety łącza dla UHF, S i X w funkcji elewacji, przebieg Dopplera podczas przelotu i ilość danych na dobę:

```python
import numpy as np
c, k = 2.998e8, 1.380649e-23
Re, h = 6371e3, 550e3
r = Re + h
mu = 3.986004e14
v = np.sqrt(mu/r)

def odleglosc(el_deg):
    e = np.radians(el_deg)
    return np.sqrt(r**2 - (Re*np.cos(e))**2) - Re*np.sin(e)

# Budżet łącza w dół (satelita -> stacja) dla trzech pasm
lacza = [
    # nazwa, f [Hz], P_tx [W], G_tx [dBi], G_rx [dBi], T_sys [K], straty [dB], przepływność [b/s], wymagane Eb/N0 [dB]
    ("UHF 437 MHz, 9k6 GMSK", 437e6, 1.0, 0.0, 14.0, 800.0, 3.0, 9600, 10.0),
    ("pasmo S 2,2 GHz, 1 Mb/s QPSK+LDPC", 2.2e9, 2.0, 6.0, 33.0, 200.0, 4.0, 1e6, 2.5),
    ("pasmo X 8,2 GHz, 50 Mb/s 8PSK+LDPC", 8.2e9, 2.0, 15.0, 46.0, 150.0, 5.0, 50e6, 5.5),
]
for nazwa, f, P, Gt, Gr, Ts, L, Rb, EbN0_req in lacza:
    print(nazwa)
    for el in (5, 10, 30, 90):
        d = odleglosc(el)
        FSPL = 20*np.log10(4*np.pi*d*f/c)
        atm = 0.3/np.sin(np.radians(max(el, 5))) if f > 5e9 else 0.1   # tłumienie atmosfery (orientacyjne)
        C_N0 = 10*np.log10(P) + Gt - FSPL - atm - L + Gr - 10*np.log10(k*Ts)
        EbN0 = C_N0 - 10*np.log10(Rb)
        print(f"  elewacja {el:2d}°: d = {d/1e3:5.0f} km, FSPL {FSPL:6.1f} dB, Eb/N0 {EbN0:5.1f} dB, zapas {EbN0 - EbN0_req:5.1f} dB")

# Przesunięcie Dopplera podczas przelotu nad stacją (przelot w zenicie, Ziemia nieruchoma — przybliżenie)
T = 2*np.pi*np.sqrt(r**3/mu)
t = np.linspace(-400, 400, 801)
th = 2*np.pi*t/T
sat = np.vstack([r*np.sin(th), r*np.cos(th)])
gs = np.array([[0.0], [Re]])
rel = sat - gs
d = np.linalg.norm(rel, axis=0)
el = np.degrees(np.arcsin((rel[1])/d))
vr = np.gradient(d, t)
for f in (437e6, 2.2e9, 8.2e9):
    fd = -vr/c*f
    widoczny = el > 0
    print(f"{f/1e6:6.0f} MHz: Doppler od {fd[widoczny].max()/1e3:+.1f} do {fd[widoczny].min()/1e3:+.1f} kHz, "
          f"maks. szybkość zmian {np.abs(np.gradient(fd, t)).max():.0f} Hz/s")

# Ilość danych na dobę: 5 przelotów, łącznie 26 min powyżej 10° (z tematu 01), 80 % czasu użytecznego
for nazwa, Rb in [("UHF 9k6", 9600), ("S 1 Mb/s", 1e6), ("X 50 Mb/s", 50e6)]:
    print(f"{nazwa:10s}: {Rb*26*60*0.8/8/1e6:9.1f} MB na dobę")
```

Rozszerzenia: dodaj ACM — w każdym punkcie przelotu wybierz najszybszy schemat modulacji i kodowania z listy (np. z DVB-S2) przy zapasie 3 dB i policz ilość danych; nagraj sygnał satelity amatorskiego w paśmie UHF tanim SDR i zmierz krzywą Dopplera; zdekoduj ramki AX.25 lub CCSDS z nagrań SatNOGS.

## Zadania

1. Ile wynosi FSPL przy 437 MHz na odległości 1500 km?
2. Nadajnik 0,5 W, anteny 0 dBi i 12 dBi, $T$ = 1000 K, straty 3 dB, $d$ = 2000 km, 437 MHz. Ile wynosi $E_b/N_0$ przy 4,8 kb/s?
3. Satelita zbliża się z prędkością radialną 6 km/s. Ile wynosi Doppler przy 2,25 GHz?
4. Do czego służy APID w pakiecie CCSDS?
5. Dlaczego łącze satelitarne potrzebuje uwierzytelniania telekomend, skoro dane i tak są przesyłane w specjalnym formacie?

<details>
<summary>Odpowiedzi</summary>

1. $20\log_{10}(4\pi\cdot 1\text{,}5\cdot 10^6\cdot 4\text{,}37\cdot 10^8/3\cdot 10^8) \approx 148\text{,}8$ dB
2. FSPL ≈ 151,3 dB; $C/N_0 = -3 + 0 - 151\text{,}3 - 3 + 12 - 30 + 228\text{,}6 \approx 53\text{,}3$ dB·Hz; $E_b/N_0 = 53\text{,}3 - 36\text{,}8 \approx 16\text{,}5$ dB
3. $6\cdot 10^3/3\cdot 10^8\cdot 2\text{,}25\cdot 10^9 = 45$ kHz (w górę)
4. Identyfikuje aplikację (proces) nadającą lub odbierającą pakiet — po nim oprogramowanie kieruje pakiet do właściwego podsystemu lub zapisuje w odpowiednim strumieniu telemetrii
5. Format i częstotliwości są publicznie znane (standardy CCSDS, zgłoszenia ITU); bez kryptograficznego uwierzytelniania każdy, kto zbuduje nadajnik, może wysłać polecenia — łącznie z wyłączeniem lub zmianą orbity
</details>

## Źródła

- [CCSDS 132.0-B-3 — TM Space Data Link Protocol (PDF)](https://public.ccsds.org/Pubs/132x0b3.pdf)
- [CCSDS 131.0-B-5 — TM Synchronization and Channel Coding (PDF)](https://public.ccsds.org/Pubs/131x0b5.pdf)
- [MIT 16.851 Satellite Engineering (2003)](https://ocw.mit.edu/courses/16-851-satellite-engineering-fall-2003) — wykład o łączności satelitarnej
- [NASA — State-of-the-Art of Small Spacecraft Technology](https://www.nasa.gov/smallsat-institute/sst-soa) — rozdział o łączności
- [11.08 Propagacja i budżet łącza](../../modules/11-pole-em-linie-anteny/08-propagacja-i-budzet-lacza.md)
- [M05 Radio programowalne (SDR) w praktyce](../M05-sdr-w-praktyce/)
