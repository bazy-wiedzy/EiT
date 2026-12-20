# M07.07 — Sygnały GNSS, kody rozpraszające i akwizycja

> ścieżka magisterska (II stopień)

## Po co to jest

Sygnał GPS dociera do Ziemi z mocą ok. $10^{-16}$ W — kilkadziesiąt decybeli poniżej szumu termicznego w paśmie odbiornika. Mimo to tani układ w telefonie wykrywa kilkadziesiąt satelitów czterech systemów (GPS, Galileo, GLONASS, BeiDou) w ciągu sekund. Umożliwia to rozpraszanie widma kodami pseudolosowymi i zysk korelacji. Zrozumienie struktury sygnału i procedury akwizycji to fundament odbiorników programowych (SDR, [M05](../M05-sdr-w-praktyce/)), wykrywania zagłuszania i podszywania się (spoofingu) oraz projektowania własnych systemów radionawigacyjnych.

## Teoria w pigułce

### Systemy i sygnały

- **GPS** (USA): L1 = 1575,42 MHz ($154\cdot 10\text{,}23$ MHz), sygnał cywilny C/A: BPSK z kodem 1023 czipów o szybkości 1,023 Mczip/s (okres 1 ms), dane nawigacyjne 50 b/s; nowsze sygnały L1C, L2C, L5 (1176,45 MHz, 10,23 Mczip/s, z kanałem pilota bez danych).
- **Galileo** (UE): E1 (ta sama częstotliwość co L1, modulacja CBOC, kody 4092 czipy), E5a/E5b (wspólnie AltBOC), E6 z usługą wysokiej dokładności (HAS); uwierzytelnianie komunikatów nawigacyjnych OSNMA.
- **GLONASS** (FDMA w starszych sygnałach), **BeiDou** (B1C, B2a — współpraca z L1/L5).
- Minimalna moc C/A przy powierzchni Ziemi wg specyfikacji GPS: −158,5 dBW; typowy stosunek nośna/gęstość szumu $C/N_0$ = 35–50 dB-Hz na otwartym niebie.

### Kody Golda

Kod C/A to suma modulo 2 dwóch sekwencji LFSR o maksymalnej długości (G1, G2, wielomiany stopnia 10) z przesunięciem fazy G2 zależnym od numeru satelity (PRN). Właściwości korelacyjne: autokorelacja 1023 przy zerowym przesunięciu, poza nim tylko −1, −65 i 63 (−23,9 dB); korelacja wzajemna różnych PRN przyjmuje te same trzy wartości — satelity dzielą pasmo (CDMA).

### Zysk przetwarzania

Korelacja z repliką kodu przez czas $T$ daje SNR po korelacji $C/N_0\cdot T$: przy 45 dB-Hz i 1 ms — 15 dB. Dłuższa integracja koherentna jest ograniczona zmianami bitów danych (co 20 ms) i niepewnością Dopplera; dalej — sumowanie niekoherentne (straty kwadratowania).

### Akwizycja

Przeszukiwanie dwuwymiarowe: faza kodu (1023 czipy, krok ½ czipu) × przesunięcie dopplerowskie (ruch satelity do ok. ±4 kHz, plus ruch odbiornika i błąd oscylatora; krok ok. $2/(3T)$ — 500 Hz dla 1 ms).

- **Szeregowa** — komórka po komórce (dawne odbiorniki sprzętowe z wieloma korelatorami).
- **Równoległa w fazie kodu (FFT)** — dla każdej hipotezy Dopplera korelacja kołowa przez FFT: $\mathrm{IFFT}\{\mathrm{FFT}(x e^{-j2\pi f_dt})\cdot\mathrm{FFT}(c)^*\}$ — wszystkie fazy naraz.
- Detekcja: stosunek najwyższego szczytu do drugiego (lub do średniej) powyżej progu.

Po akwizycji odbiornik przechodzi do **śledzenia**: pętla DLL (wczesny–punktualny–późny korelator) dla kodu, PLL/FLL dla nośnej ([25.07](../../modules/25-przetworniki-ac-ca-pll/07-petla-pll.md)), synchronizacja bitów i ramek, dekodowanie efemeryd, pomiary pseudoodległości ([08](08-pozycjonowanie-gnss-i-radionawigacja.md)).

## Przykład rozwiązany

Wygenerowane kody: PRN 1 zaczyna się od 1440 (ósemkowo), PRN 2 od 1620, PRN 7 od 1131 — zgodnie z tabelą specyfikacji GPS. Autokorelacja PRN 1: 1023 i poza szczytem −65, −1, 63; korelacja wzajemna PRN 1 z PRN 7 — te same wartości (−23,9 dB).

Akwizycja: sygnał PRN 7 o $C/N_0 = 42$ dB-Hz próbkowany z 4,092 MHz (SNR na próbkę −21,1 dB), opóźnienie kodu 345,6 czipu, Doppler 2340 Hz; 10 ms (10 × 1 ms koherentnie, sumowanie niekoherentne), siatka Dopplera co 250 Hz. Wynik: szczyt przy +2250 Hz (najbliższy bin) i fazie 345,5 czipu, 10,7 razy większy od drugiego szczytu; dla nieobecnego PRN 3 — stosunek 1,1 (brak sygnału).

## Typowe pułapki

- **Za rzadka siatka Dopplera** — przy 1 ms i kroku 1 kHz strata korelacji przy najgorszym niedopasowaniu sięga kilku dB.
- **Integracja koherentna przez granicę bitu danych** — zmiana znaku zeruje korelację; potrzebna znajomość granic bitów lub kanał pilota.
- **Odwrócony kierunek korelacji** (replika vs sygnał) — faza kodu z FFT wychodzi jako $1023 - \tau$.
- **Błąd częstotliwości oscylatora odbiornika** (1 ppm przy 1,575 GHz = 1,6 kHz) — rozszerza zakres przeszukiwania Dopplera.
- **Zagłuszanie i spoofing** — sygnał jest tak słaby, że nadajnik o mocy miliwatów zagłusza go w promieniu kilometrów; podszywanie się wymaga wykrywania (anomalia mocy, kąta, spójności pomiarów, uwierzytelnianie OSNMA).

## Ćwiczenie komputerowe

Generator kodów C/A GPS, właściwości korelacyjne oraz akwizycja FFT w siatce faza kodu × Doppler:

```python
import numpy as np

rng = np.random.default_rng(7)
# Kody C/A GPS (kody Golda, 1023 czipy): G1 = 1 + x^3 + x^10, G2 = 1 + x^2 + x^3 + x^6 + x^8 + x^9 + x^10
G2_ODCZEPY = {1: (2, 6), 2: (3, 7), 3: (4, 8), 4: (5, 9), 5: (1, 9), 6: (2, 10), 7: (1, 8), 8: (2, 9),
              9: (3, 10), 10: (2, 3), 11: (3, 4), 12: (5, 6), 13: (6, 7), 14: (7, 8), 15: (8, 9), 16: (9, 10)}
def kod_ca(prn):
    g1, g2 = [1]*10, [1]*10
    a, b = G2_ODCZEPY[prn]
    kod = []
    for _ in range(1023):
        kod.append(g1[9] ^ g2[a-1] ^ g2[b-1])
        g1 = [g1[2] ^ g1[9]] + g1[:9]
        g2 = [g2[1] ^ g2[2] ^ g2[5] ^ g2[7] ^ g2[8] ^ g2[9]] + g2[:9]
    return np.array(kod)
for prn in (1, 2, 7):
    k = kod_ca(prn)
    print(f"PRN {prn:2d}: pierwsze 10 czipów (ósemkowo) {int(''.join(map(str, k[:10])), 2):o}")

def bip(prn): return 1 - 2*kod_ca(prn)        # 0/1 -> +1/-1
c1, c7 = bip(1), bip(7)
auto = np.array([np.dot(c1, np.roll(c1, s)) for s in range(1023)])
krzyz = np.array([np.dot(c1, np.roll(c7, s)) for s in range(1023)])
print(f"autokorelacja PRN 1: szczyt {auto[0]}, pozostałe wartości {sorted(int(v) for v in set(auto[1:]))}")
print(f"korelacja wzajemna PRN 1 i 7: wartości {sorted(int(v) for v in set(krzyz))} (maks. {20*np.log10(np.abs(krzyz).max()/1023):.1f} dB poniżej szczytu)")

# Akwizycja: sygnał zespolony w paśmie podstawowym, fs = 4,092 MHz, satelita PRN 7, C/N0 = 42 dB-Hz
fs, fc = 4.092e6, 1.023e6
Ns = int(fs * 1e-3)                            # 1 ms = jeden okres kodu
t = np.arange(Ns) / fs
def probki_kodu(prn, faza_czip=0.0):
    idx = (np.floor((t * fc + faza_czip)) % 1023).astype(int)
    return bip(prn)[idx]
faza_true, fd_true, CN0 = 345.6, 2340.0, 42.0
A = np.sqrt(2 * 10**(CN0/10) / fs)             # amplituda dla szumu o mocy 1 na próbkę zespoloną
def odbior(ms):
    x = []
    for m in range(ms):
        tt = t + m * 1e-3
        s = A * probki_kodu(7, faza_true) * np.exp(2j*np.pi*fd_true*tt)
        x.append(s + (rng.standard_normal(Ns) + 1j*rng.standard_normal(Ns))/np.sqrt(2))
    return x
print(f"SNR na próbkę {10*np.log10(A**2):.1f} dB — sygnał GPS jest głęboko pod szumem")
bloki = odbior(10)
dopplery = np.arange(-5000, 5001, 250)
for prn in (7, 3):
    lok = np.fft.fft(probki_kodu(prn)).conj()
    mapa = np.zeros((len(dopplery), Ns))
    for i, fd in enumerate(dopplery):
        for m, x in enumerate(bloki):           # 1 ms koherentnie, 10 ms niekoherentnie
            tt = t + m*1e-3
            mapa[i] += np.abs(np.fft.ifft(np.fft.fft(x * np.exp(-2j*np.pi*fd*tt)) * lok))**2
    i, j = np.unravel_index(np.argmax(mapa), mapa.shape)
    m2 = mapa.copy()
    m2[max(i-2, 0):i+3, :] = 0                   # usuwamy otoczenie szczytu (sąsiednie biny Dopplera)
    m2[:, [(j + d) % Ns for d in range(-8, 9)]] = 0   # i ±2 czipy fazy kodu
    faza = ((Ns - j) % Ns) * fc / fs            # opóźnienie kodu w sygnale względem repliki
    print(f"PRN {prn}: szczyt przy Dopplerze {dopplery[i]:+5d} Hz, fazie kodu {faza:6.1f} czipu, "
          f"stosunek do drugiego największego szczytu {mapa[i, j]/m2.max():5.2f}")
```

Rozszerzenia: zmniejsz $C/N_0$ do 35 dB-Hz i znajdź liczbę milisekund sumowania niekoherentnego potrzebną do pewnej akwizycji; dodaj bit danych zmieniający znak w połowie i porównaj integrację 10 ms koherentną i niekoherentną; zaimplementuj pętlę DLL (wczesny/późny korelator ±0,5 czipu) śledzącą powoli zmieniającą się fazę kodu. Z nagranym sygnałem z odbiornika RTL-SDR z aktywną anteną GPS ten sam kod wykrywa prawdziwe satelity.

## Zadania

1. Ile wynosi długość jednego czipu kodu C/A w metrach i jakiej niejednoznaczności odległości odpowiada okres kodu?
2. Ile wynosi SNR po korelacji 1 ms przy $C/N_0 = 45$ dB-Hz? Jaki jest SNR w paśmie 2 MHz przed korelacją?
3. Ile komórek ma siatka akwizycji: krok ½ czipu, Doppler ±5 kHz co 500 Hz?
4. Dlaczego integracja koherentna sygnału C/A jest ograniczona do 20 ms?
5. Dlaczego różne satelity GPS mogą nadawać na tej samej częstotliwości?

<details>
<summary>Odpowiedzi</summary>

1. $c/1\text{,}023\text{ MHz} \approx 293$ m; okres 1 ms → ok. 300 km (odbiornik rozstrzyga ją z danych nawigacyjnych lub przybliżonej pozycji)
2. $45 + 10\lg(10^{-3}) = 15$ dB; w paśmie 2 MHz: $45 - 63 = -18$ dB
3. $2046 \cdot 21 = 42\,966$ komórek
4. Bity danych nawigacyjnych (50 b/s) mogą zmieniać znak co 20 ms — sumowanie przez granicę bitu o przeciwnym znaku zeruje korelację; dłuższa integracja wymaga znajomości bitów (wspomaganie danymi) lub kanału pilota
5. Każdy satelita używa innego kodu Golda o niskiej korelacji wzajemnej (CDMA); korelacja z repliką kodu danego satelity wydobywa jego sygnał, a pozostałe pozostają na poziomie szumu (ok. −24 dB)
</details>

## Źródła

- [ESA — GNSS Data Processing, Vol. I: Fundamentals and Algorithms (TM-23/1, PDF)](https://gssc.esa.int/navipedia/GNSS_Book/ESA_GNSS-Book_TM-23_Vol_I.pdf) — darmowy podręcznik ESA
- [ESA Navipedia](https://gssc.esa.int/navipedia/index.php/Main_Page) — encyklopedia GNSS: sygnały, odbiorniki, systemy
- [GPS.gov — Interface Control Documents (IS-GPS-200: sygnały L1/L2, kody C/A)](https://www.gps.gov/technical/icwg/)
- [GNSS-SDR](https://gnss-sdr.org) — otwarty programowy odbiornik GNSS (GNU Radio)
- [M05 Radio programowalne (SDR) w praktyce](../M05-sdr-w-praktyce/)
