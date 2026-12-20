# M07.08 — Pozycjonowanie GNSS i radionawigacja

> ścieżka magisterska (II stopień)

## Po co to jest

Z pomiarów czasu przelotu sygnałów od kilku satelitów odbiornik wyznacza położenie i czas z dokładnością od metrów (pojedynczy odbiornik) po centymetry (RTK). Ten sam aparat — linearyzacja pomiarów odległości, najmniejsze kwadraty, geometria (DOP), poprawki różnicowe, fuzja z czujnikami inercjalnymi — działa w każdym systemie radionawigacji: lotniczych VOR/DME, pozycjonowaniu UWB w budynkach, lokalizacji w sieciach komórkowych 5G. Temat łączy estymację z [M01](../M01-estymacja-detekcja-filtracja/) z sygnałami z [07](07-sygnaly-gnss-i-akwizycja.md).

## Teoria w pigułce

### Pseudoodległość i rozwiązanie

Odbiornik mierzy czas odbioru sygnału swoim (niedokładnym) zegarem, więc mierzona odległość zawiera błąd zegara $b = c\,\delta t$:

$$\rho_i = \lVert \mathbf{s}_i - \mathbf{p}\rVert + b + \varepsilon_i$$

Cztery niewiadome ($x, y, z, b$) — potrzeba co najmniej 4 satelitów. Rozwiązanie iteracyjne (Gauss–Newton): linearyzacja wokół przybliżenia, macierz $H$ z wierszami $[-\mathbf{u}_i^T, 1]$ ($\mathbf{u}_i$ — wektor jednostkowy do satelity), poprawka $\Delta x = (H^TH)^{-1}H^T\Delta\rho$ (lub ważone najmniejsze kwadraty). Pozycje satelitów oblicza się z efemeryd w komunikacie nawigacyjnym; w obliczeniach uwzględnia się czas przelotu (ok. 70 ms) i obrót Ziemi w tym czasie (efekt Sagnaca).

### Geometria — DOP

Kowariancja błędu: $\mathrm{cov}(\hat x) = \sigma^2(H^TH)^{-1}$; współczynniki rozmycia precyzji: GDOP, PDOP (pozycja), HDOP (poziomo), VDOP (pionowo), TDOP (czas) — po przejściu do układu lokalnego ENU. Błąd ≈ DOP × błąd pomiaru (UERE). Satelity rozłożone po całym niebie → małe DOP; zgrupowane w jednym sektorze (kanion miejski) → duże. Pion jest zawsze gorszy (satelity tylko nad horyzontem).

### Budżet błędów

| Źródło | Typowo (1σ) | Ograniczanie |
|---|---|---|
| jonosfera | 2–10 m (więcej w maksimum aktywności Słońca) | dwie częstotliwości (L1/L5 — opóźnienie $\sim 1/f^2$), model Klobuchara/NeQuick, SBAS |
| troposfera | 0,1–1 m po modelu | model (Saastamoinen), mapowanie elewacji |
| orbita i zegar satelity | 0,3–1 m | efemerydy precyzyjne (PPP), poprawki |
| wielodrogowość | 0,5–5 m (miasto: więcej) | antena z płaszczyzną dławiącą, korelator wąski, odrzucanie satelitów niskich |
| szum odbiornika | 0,1–1 m (kod), mm (faza nośnej) | dłuższa integracja, wygładzanie fazą |

### Metody precyzyjne

- **DGNSS** — stacja referencyjna o znanej pozycji wysyła poprawki pseudoodległości; błędy wspólne (jonosfera, troposfera, orbity) znoszą się dla bliskich odbiorników (do kilkudziesięciu km). SBAS (EGNOS w Europie) — poprawki z satelitów geostacjonarnych.
- **RTK** — pomiary fazy nośnej (λ ≈ 19 cm dla L1) różnicowane ze stacją bazową; po rozwiązaniu niejednoznaczności całkowitej (LAMBDA) — dokładność centymetrowa. W Polsce sieć stacji ASG-EUPOS.
- **PPP** — precyzyjne orbity i zegary globalne, dokładność decymetrowa–centymetrowa po czasie zbieżności (Galileo HAS — bezpłatnie).
- **Fuzja GNSS/INS** — filtr Kalmana (rozszerzony) łączy szybkie, dryfujące pomiary inercjalne z wolnymi, absolutnymi pomiarami GNSS ([M01.08](../M01-estymacja-detekcja-filtracja/08-nieliniowe-filtry-i-fuzja.md)); przetrwanie tuneli i zagłuszania.

### Inne systemy radionawigacji

- **Lotnicze:** VOR (kierunek z różnicy faz dwóch sygnałów 30 Hz), DME (odległość z czasu odpowiedzi transpondera), ILS (ścieżka podejścia z różnicy głębokości modulacji 90/150 Hz), radar wtórny i ADS-B ([M05.08](../M05-sdr-w-praktyce/08-praktyka-ads-b-i-przepisy.md)).
- **UWB** (IEEE 802.15.4z) — pomiar czasu przelotu impulsów o paśmie 500 MHz: dokładność 10 cm w budynkach, bezpieczny pomiar odległości (kluczyki samochodowe).
- **Sieci komórkowe** — pomiary różnicy czasu przybycia (OTDOA), kąta i czasu w 5G NR; w 6G zintegrowana sensoryka ([M08.07](../M08-sieci-5g-i-6g/07-technologie-radiowe-6g.md)).

## Przykład rozwiązany

Odbiornik w Warszawie, błąd zegara 0,3 ms (ok. 90 km w pseudoodległościach), szum pomiaru 3 m, 300 powtórzeń:

| Geometria | GDOP | PDOP | HDOP | VDOP | RMS poziomo | RMS pionowo |
|---|---|---|---|---|---|---|
| 8 satelitów na całym niebie | 2,0 | 1,8 | 0,9 | 1,5 | 2,9 m (teoria 2,8) | 4,7 m (teoria 4,5) |
| 5 satelitów w sektorze 100–140° | 35,8 | 25,9 | 18,8 | 17,7 | 56,7 m (teoria 56,5) | 53,6 m (teoria 53,2) |

Zegar odbiornika odtworzony z błędem RMS 10 ns (dobra geometria) i 248 ns (zła). Błędy wspólne (jonosfera $5/\sin(\text{elewacja})$ m) przesuwają pozycję systematycznie: średni błąd [E, N, U] = [0,70; −1,04; 17,37] m, RMS 3D 17,44 m. Poprawki różnicowe ze stacji odległej o ok. 10 km usuwają je: średni błąd ok. 0,02 m, RMS 3D 1,21 m (zostaje szum pomiarów obu odbiorników).

## Typowe pułapki

- **Ignorowanie błędu zegara** — bez czwartej niewiadomej rozwiązanie jest błędne o dziesiątki kilometrów.
- **Pozycje satelitów obliczone w chwili odbioru zamiast nadania** i bez korekty obrotu Ziemi — błędy rzędu dziesiątek metrów.
- **Wysokość elipsoidalna mylona z wysokością nad poziomem morza** — w Polsce różnica (undulacja geoidy) ok. 30–40 m.
- **Uśrednianie pomiarów z wielodrogowością** — błąd systematyczny nie maleje przy uśrednianiu.
- **Ufanie pozycji bez kontroli integralności** — RAIM (sprawdzenie spójności nadmiarowych pomiarów) wykrywa uszkodzony satelitę lub spoofing.

## Ćwiczenie komputerowe

Rozwiązanie pozycji i zegara metodą Gaussa–Newtona, DOP dla dobrej i złej geometrii oraz poprawki różnicowe:

```python
import numpy as np

rng = np.random.default_rng(8)
c = 299_792_458.0
a_z = 6_378_137.0                              # promień równikowy Ziemi (uproszczenie: kula)

def ecef(lat, lon, h):
    la, lo = np.radians(lat), np.radians(lon)
    r = a_z + h
    return r * np.array([np.cos(la)*np.cos(lo), np.cos(la)*np.sin(lo), np.sin(la)])
def enu_macierz(lat, lon):
    la, lo = np.radians(lat), np.radians(lon)
    return np.array([[-np.sin(lo), np.cos(lo), 0],
                     [-np.sin(la)*np.cos(lo), -np.sin(la)*np.sin(lo), np.cos(la)],
                     [np.cos(la)*np.cos(lo), np.cos(la)*np.sin(lo), np.sin(la)]])

odb_lat, odb_lon = 52.23, 21.01                # Warszawa
p_true = ecef(odb_lat, odb_lon, 100.0)
E = enu_macierz(odb_lat, odb_lon)
def satelity(azymuty, elewacje):
    """Satelity na orbicie ~20 200 km nad Ziemią w zadanych kierunkach (azymut, elewacja) od odbiornika."""
    R_orb = a_z + 20_200e3
    sats = []
    for az, el in zip(azymuty, elewacje):
        u = E.T @ np.array([np.sin(np.radians(az))*np.cos(np.radians(el)),
                            np.cos(np.radians(az))*np.cos(np.radians(el)), np.sin(np.radians(el))])
        b = 2 * p_true @ u; cc = p_true @ p_true - R_orb**2
        d = (-b + np.sqrt(b*b - 4*cc)) / 2      # odległość do przecięcia z orbitą
        sats.append(p_true + d*u)
    return np.array(sats)

def rozwiaz(sats, rho, iter=8):
    x = np.zeros(4)                             # start w środku Ziemi, zerowy błąd zegara
    for _ in range(iter):
        r = np.linalg.norm(sats - x[:3], axis=1)
        H = np.c_[(x[:3] - sats) / r[:, None], np.ones(len(r))]
        dx = np.linalg.lstsq(H, rho - (r + x[3]), rcond=None)[0]
        x += dx
    return x, H

def dop(H):
    Q = np.linalg.inv(H.T @ H)
    Qenu = E @ Q[:3, :3] @ E.T
    return np.sqrt(np.trace(Q)), np.sqrt(np.trace(Q[:3,:3])), np.sqrt(Qenu[0,0]+Qenu[1,1]), np.sqrt(Qenu[2,2])

geometrie = {"dobra (8 satelitów, pełne niebo)": ([0, 45, 90, 135, 180, 225, 270, 315], [80, 30, 45, 20, 60, 25, 40, 15]),
             "zła (5 satelitów w wąskim sektorze)": ([100, 110, 120, 130, 140], [30, 45, 60, 35, 50])}
b_zeg = 3e-4 * c                                # błąd zegara odbiornika 0,3 ms = ok. 90 km
for nazwa, (az, el) in geometrie.items():
    sats = satelity(az, el)
    bl, bz = [], []
    for _ in range(300):
        rho = np.linalg.norm(sats - p_true, axis=1) + b_zeg + 3.0*rng.standard_normal(len(sats))
        x, H = rozwiaz(sats, rho)
        bl.append(E @ (x[:3] - p_true)); bz.append((x[3] - b_zeg) / c)
    bl = np.array(bl)
    G, P, Hd, V = dop(H)
    print(f"{nazwa}: GDOP {G:.1f}, PDOP {P:.1f}, HDOP {Hd:.1f}, VDOP {V:.1f}; "
          f"RMS błędu poziomego {np.sqrt(np.mean(bl[:,0]**2 + bl[:,1]**2)):.1f} m, pionowego {np.sqrt(np.mean(bl[:,2]**2)):.1f} m "
          f"(teoria σ·HDOP = {3*Hd:.1f} m, σ·VDOP = {3*V:.1f} m); "
          f"zegar odbiornika (przesunięty o 0,3 ms) odtworzony z błędem RMS {np.sqrt(np.mean(np.square(bz)))*1e9:.0f} ns")

# Błędy wspólne (jonosfera, troposfera, orbita): kilka metrów, wolnozmienne i podobne dla bliskich odbiorników
az, el = geometrie["dobra (8 satelitów, pełne niebo)"]
sats = satelity(az, el)
wspolne = 5.0 / np.sin(np.radians(np.array(el)))  # błąd jonosfery rośnie przy niskiej elewacji
stacja = ecef(52.30, 21.10, 120.0)                # stacja referencyjna ok. 10 km dalej o znanej pozycji
r_st = np.linalg.norm(sats - stacja, axis=1)
bl_s, bl_d = [], []
for _ in range(300):
    szum_o, szum_s = 0.5*rng.standard_normal(len(sats)), 0.5*rng.standard_normal(len(sats))
    rho_o = np.linalg.norm(sats - p_true, axis=1) + wspolne + b_zeg + szum_o
    rho_s = r_st + wspolne + 2e-4*c + szum_s
    popr = rho_s - r_st                          # poprawka różnicowa (zawiera też zegar stacji — przejdzie do błędu zegara)
    x1, _ = rozwiaz(sats, rho_o); x2, _ = rozwiaz(sats, rho_o - popr)
    bl_s.append(E @ (x1[:3] - p_true)); bl_d.append(E @ (x2[:3] - p_true))
for nazwa, b in (("bez poprawek", np.array(bl_s)), ("z poprawkami różnicowymi (DGNSS)", np.array(bl_d))):
    print(f"{nazwa:33s}: średni błąd [E, N, U] = {np.round(b.mean(0), 2)} m, RMS 3D {np.sqrt(np.mean(np.sum(b**2, 1))):.2f} m")
```

Rozszerzenia: dodaj RAIM — wprowadź błąd 50 m w jednym satelicie i wykryj go testem $\chi^2$ residuów, a potem wyklucz; zasymuluj ruch odbiornika i zastosuj filtr Kalmana (stan: położenie, prędkość, zegar, dryf zegara) z pomiarami pseudoodległości; porównaj błąd jonosfery jednoczęstotliwościowy z kombinacją wolną od jonosfery L1/L5.

## Zadania

1. Dlaczego do wyznaczenia położenia potrzeba co najmniej czterech satelitów?
2. HDOP wynosi 1,5, a błąd pomiaru pseudoodległości (UERE) 5 m. Jaki jest oczekiwany błąd poziomy (1σ)?
3. Błąd zegara odbiornika wynosi 1 µs. Ilu metrom pseudoodległości to odpowiada?
4. Dlaczego pomiar dwuczęstotliwościowy (L1/L5) eliminuje większość błędu jonosferycznego?
5. Na czym polega RTK i skąd bierze się jego dokładność centymetrowa?

<details>
<summary>Odpowiedzi</summary>

1. Niewiadome to trzy współrzędne i błąd zegara odbiornika (zegar odbiornika nie jest zsynchronizowany z czasem systemu); każdy satelita daje jedno równanie pseudoodległości
2. Ok. $1\text{,}5 \cdot 5 = 7\text{,}5$ m
3. Ok. 300 m ($c\cdot 1$ µs)
4. Opóźnienie jonosferyczne jest w przybliżeniu proporcjonalne do $1/f^2$ (zależy od całkowitej zawartości elektronów); z pomiarów na dwóch częstotliwościach można wyznaczyć i usunąć ten składnik (kombinacja wolna od jonosfery)
5. Różnicowanie pomiarów fazy nośnej odbiornika ruchomego i stacji bazowej usuwa błędy wspólne; po rozwiązaniu całkowitej liczby długości fali (niejednoznaczności) faza nośnej mierzy odległość z dokładnością milimetrowo-centymetrową (λ ≈ 19 cm), a nie z dokładnością kodu (metry)
</details>

## Źródła

- [ESA — GNSS Data Processing, Vol. I: Fundamentals and Algorithms (TM-23/1, PDF)](https://gssc.esa.int/navipedia/GNSS_Book/ESA_GNSS-Book_TM-23_Vol_I.pdf) — pseudoodległości, modele błędów, rozwiązanie pozycji, metody różnicowe
- [ESA — GNSS Data Processing, Vol. II: Laboratory Exercises (TM-23/2, PDF)](https://gssc.esa.int/navipedia/GNSS_Book/ESA_GNSS-Book_TM-23_Vol_II.pdf) — ćwiczenia na rzeczywistych danych
- [ESA Navipedia](https://gssc.esa.int/navipedia/index.php/Main_Page)
- [M01.03 Estymatory ML i najmniejsze kwadraty](../M01-estymacja-detekcja-filtracja/03-ml-i-najmniejsze-kwadraty.md)
- P. D. Groves — *Principles of GNSS, Inertial, and Multisensor Integrated Navigation Systems* (książka płatna)
