# M08.07 — Technologie radiowe 6G: nowe pasma, RIS, zintegrowana sensoryka

> ścieżka magisterska (II stopień)

## Po co to jest

Szósta generacja (w terminologii ITU — **IMT-2030**) ma być gotowa około 2030 roku. Oprócz dalszego wzrostu przepływności ma wnieść nowe funkcje: sieć, która jednocześnie komunikuje i „widzi” otoczenie jak radar, sztuczną inteligencję wbudowaną w interfejs radiowy, łączność satelitarną bezpośrednio do telefonu, ogromne szyki antenowe i nowe pasma częstotliwości. Ten temat pokazuje fizykę i rachunki stojące za tymi technologiami, a [08](08-architektura-i-zastosowania-6g.md) — architekturę i harmonogram standaryzacji. Korzysta z radarów z [M07](../M07-radiolokacja-i-radionawigacja/), szyków z [M02](../M02-mimo-i-kodowanie/) i mikrofal z [M04](../M04-mikrofale-anteny-metody-pola/).

## Teoria w pigułce

### Wymagania i scenariusze (ITU-R M.2160)

Zalecenie ITU-R M.2160 (listopad 2023) określa sześć scenariuszy: łączność immersyjna (rozszerzenie eMBB), łączność bardzo niezawodna o małym opóźnieniu (HRLLC), łączność masowa, łączność wszechobecna (zasięg na terenach słabo zaludnionych, satelity), **AI i łączność**, **zintegrowana sensoryka i łączność (ISAC)**. Nowe miary obejmują m.in. dokładność pozycjonowania (1–10 cm), sensorykę, zrównoważony rozwój (efektywność energetyczna) i zasięg.

### Pasma

- **Nowe pasmo średnie ok. 7–8 GHz** (FR3, „centimetric”) — główny kierunek pierwszego wydania 6G w 3GPP: pasma do 400 MHz, zasięg zbliżony do 3,5 GHz dzięki większym szykom antenowym na tej samej powierzchni.
- **Fale milimetrowe** (FR2) — kontynuacja 5G.
- **Sub-THz (100–300 GHz)** — kierunek badań: pasma kilku–kilkudziesięciu GHz dla krótkich łączy (centra danych, łącza punkt–punkt, kiosk). Wyzwania: tłumienie atmosferyczne i przeszkód, sprawność wzmacniaczy, szum fazowy, przetworniki A/C o paśmie GHz (pobór mocy).
- Kluczowa obserwacja: tłumienie w wolnej przestrzeni $(4\pi df/c)^2$ rośnie z $f^2$ tylko przy antenach o stałym **zysku**; przy stałej **powierzchni** anten (zysk $\sim f^2$ po obu stronach) bilans łącza poprawia się z $f^2$ — pod warunkiem precyzyjnego kierowania bardzo wąskich wiązek.

### Szyki i propagacja

- **Ultra-masywne MIMO** (tysiące elementów): w pobliżu szyku obowiązuje **pole bliskie** (odległość Fraunhofera $2D^2/\lambda$ sięga dziesiątek metrów) — wiązka skupia się w punkcie, nie tylko w kierunku (beam focusing), co daje dodatkowe rozróżnienie użytkowników odległością.
- **Pełny dupleks** w tym samym paśmie (wymaga tłumienia samozakłóceń > 100 dB: antenowo, analogowo i cyfrowo) — badany głównie dla stacji bazowych (subband full duplex już w 5G-Advanced).

### RIS — inteligentne powierzchnie odbijające

Pasywna powierzchnia z tysiącami elementów o regulowanej fazie odbicia (diody PIN, warikapy, ciekłe kryształy). Przy fazach dobranych tak, by wszystkie odbite składowe dodały się zgodnie w odbiorniku, moc rośnie jak $N^2$ (dla faz losowych — jak $N$). Przesuwniki 1-bitowe kosztują ok. $10\lg(4/\pi^2) = -3\text{,}9$ dB. Ograniczenia: odbicie podwójnie tłumione (iloczyn dwóch tłumień ścieżek — RIS musi być duża lub blisko jednego z końców), potrzeba estymacji kanału i sterowania, pasmowość.

### ISAC — zintegrowana sensoryka i łączność

Ten sam sygnał (OFDM) służy do transmisji danych i jako przebieg radarowy: nadajnik zna wysłane symbole, więc dzieląc odebrane echo przez nie, usuwa modulację i otrzymuje odpowiedź kanału na każdej podnośnej; IFFT daje profil odległości (rozdzielczość $c/(2B)$, zasięg jednoznaczny $c/(2\Delta f)$), FFT po symbolach — prędkość ([M07.04](../M07-radiolokacja-i-radionawigacja/04-radar-fmcw.md)). Zastosowania: wykrywanie dronów, monitorowanie ruchu, mapowanie otoczenia, wspomaganie zarządzania wiązkami, wykrywanie obecności i gestów.

### AI w interfejsie radiowym

Kompresja raportów CSI autoenkoderem, predykcja wiązki z niewielu pomiarów, pozycjonowanie z odcisku kanału, odbiorniki uczone (estymacja kanału, detekcja) — w 5G-Advanced (Rel-18/19) jako badania i pierwsze specyfikacje, w 6G jako element projektowany od początku ([M06](../M06-sterowanie-zaawansowane-i-uczenie-maszynowe/)).

## Przykład rozwiązany

Łącze z antenami o powierzchni 1 cm² po obu stronach (sprawność 70%), odległość 10 m / 100 m:

| Częstotliwość | Zysk anteny | Tłumienie (100 m) | $P_{odb} - P_{nad}$ (100 m) | przy antenach izotropowych |
|---|---|---|---|---|
| 28 GHz | 8,8 dBi | 101,4 dB | −83,7 dB | −101,4 dB |
| 140 GHz | 22,8 dBi | 115,4 dB | −69,8 dB | −115,4 dB |
| 300 GHz | 29,4 dBi | 122,3 dB | −63,4 dB | −122,3 dB |

Przy stałej powierzchni anten bilans przy 300 GHz jest o ok. 20 dB lepszy niż przy 28 GHz, ale szum w paśmie 20 GHz (−61 dBm przy NF 10 dB) jest o 17 dB większy niż w 400 MHz (−78 dBm), a wiązki są bardzo wąskie.

RIS: przy fazach optymalnych 64 / 256 / 1024 elementy dają 34,1 / 46,1 / 58,1 dB (teoria $N^2\pi^2/16$: 34,0 / 46,1 / 58,1 dB), przy losowych 18,1 / 24,1 / 29,9 dB; przesuwniki 1-bitowe tracą ok. 3,9 dB.

ISAC: 1024 podnośne co 120 kHz (pasmo 122,9 MHz) dają rozdzielczość 1,22 m i zasięg jednoznaczny 1250 m; z symboli danych QPSK wykryto obiekty przy 40,3 m, 42,7 m i 95,2 m (prawdziwe: 40, 43, 95 m).

## Typowe pułapki

- **„Wyższa częstotliwość = większe tłumienie”** bez zastrzeżeń — prawdziwe dla stałego zysku anten, fałszywe dla stałej powierzchni; realnym ograniczeniem jest przesłanianie, absorpcja i sprawność sprzętu.
- **RIS jako „darmowe wzmocnienie”** — bez dużej liczby elementów i dobrego położenia odbicie jest słabsze niż ścieżka bezpośrednia; dochodzi koszt sterowania i estymacji kanału.
- **ISAC bez uwzględnienia sprzężenia nadajnik–odbiornik** — jednoczesne nadawanie i odbiór (monostatyczny) wymaga izolacji podobnej jak pełny dupleks.
- **Przenoszenie wyników z modeli pola dalekiego** na szyki rozmiaru metra w odległości kilku metrów — tam obowiązuje pole bliskie.
- **Mylenie wizji badawczej z treścią standardu** — sub-THz i RIS są dziś badane, a pierwsze wydanie 6G koncentruje się na pasmach do ok. 8 GHz i FR2.

## Ćwiczenie komputerowe

Bilans łącza sub-THz przy stałej powierzchni anten, wzmocnienie RIS w funkcji liczby elementów i kwantyzacji faz oraz radar z symboli OFDM transmisji danych (ISAC):

```python
import numpy as np

rng = np.random.default_rng(7)
c = 3e8
# 1) Pasma sub-THz: budżet łącza przy STAŁEJ powierzchni anten (zysk rośnie jak f^2) vs stały zysk
def fspl_db(f, d): return 20*np.log10(4*np.pi*d*f/c)
pochl = {28e9: 0.1, 140e9: 0.4, 300e9: 3.0}   # tłumienie atmosferyczne dB/km (rząd wielkości, poza liniami absorpcji)
A = 0.01 * 0.01                                # antena 1 cm x 1 cm po obu stronach (sprawność apertury 70%)
for f in (28e9, 140e9, 300e9):
    lam = c / f
    G = 10*np.log10(0.7 * 4*np.pi*A / lam**2)
    for d in (10, 100):
        strata = fspl_db(f, d) + pochl[f]*d/1e3
        print(f"{f/1e9:5.0f} GHz, {d:3d} m: FSPL+atm. {strata:6.1f} dB, zysk każdej anteny 1 cm² {G:5.1f} dBi "
              f"-> bilans P_odb - P_nad = {2*G - strata:6.1f} dB (przy antenach izotropowych {-strata:6.1f} dB)")
B = {28e9: 400e6, 140e9: 10e9, 300e9: 20e9}
print("szum w paśmie: 400 MHz -> %.1f dBm, 10 GHz -> %.1f dBm, 20 GHz -> %.1f dBm (NF 10 dB)" %
      tuple(-174 + 10*np.log10(b) + 10 for b in B.values()))

# 2) Inteligentna powierzchnia odbijająca (RIS): N elementów, każdy przesuwa fazę
def moc_ris(N, faza_opt, bity=None):
    h = (rng.standard_normal(N) + 1j*rng.standard_normal(N)) / np.sqrt(2)   # nadajnik -> element
    g = (rng.standard_normal(N) + 1j*rng.standard_normal(N)) / np.sqrt(2)   # element -> odbiornik
    if faza_opt:
        fi = -np.angle(h * g)
        if bity: fi = np.round(fi / (2*np.pi/2**bity)) * (2*np.pi/2**bity)  # kwantyzacja przesuwników
    else:
        fi = 2*np.pi*rng.random(N)
    return np.abs(np.sum(h * g * np.exp(1j*fi)))**2
for N in (64, 256, 1024):
    los = np.mean([moc_ris(N, False) for _ in range(200)])
    opt = np.mean([moc_ris(N, True) for _ in range(200)])
    b1 = np.mean([moc_ris(N, True, 1) for _ in range(200)])
    print(f"RIS N = {N:4d}: fazy losowe {10*np.log10(los):5.1f} dB, optymalne {10*np.log10(opt):5.1f} dB "
          f"(teoria N²π²/16 = {10*np.log10(N**2*np.pi**2/16):5.1f} dB), przesuwniki 1-bitowe {10*np.log10(b1):5.1f} dB")

# 3) Zintegrowana sensoryka i łączność (ISAC): radar z symboli OFDM transmisji danych
Nsc, scs = 1024, 120e3
Bw = Nsc * scs
dane = (rng.choice([-1, 1], Nsc) + 1j*rng.choice([-1, 1], Nsc)) / np.sqrt(2)  # symbole QPSK znane nadajnikowi
k = np.arange(Nsc)
echo = np.zeros(Nsc, complex)
for R, a in ((40.0, 1.0), (43.0, 0.5), (95.0, 0.2)):
    echo += a * dane * np.exp(-2j*np.pi*k*scs*2*R/c)                     # opóźnienie = przesunięcie fazy podnośnych
echo += 0.05 * (rng.standard_normal(Nsc) + 1j*rng.standard_normal(Nsc))
profil = np.abs(np.fft.ifft(echo / dane * np.hanning(Nsc)))           # dzielenie przez dane usuwa modulację
r_os = np.arange(Nsc) * c / (2 * Bw)
p_db = 20*np.log10(profil / profil.max())
piki = [float(round(r_os[i], 1)) for i in range(1, Nsc//2) if p_db[i] > -25 and profil[i] >= profil[i-1] and profil[i] > profil[i+1]]
print(f"ISAC: pasmo {Bw/1e6:.1f} MHz -> rozdzielczość {c/(2*Bw):.2f} m, zasięg jednoznaczny {c/(2*scs):.0f} m; "
      f"wykryte odległości [m]: {piki}")
```

Rozszerzenia: dodaj tłumienie przez ludzkie ciało (20–30 dB) i porównaj z wiązką odbitą od RIS; w ISAC dodaj ruch celów i wyznacz mapę odległość–prędkość z 64 kolejnych symboli OFDM; policz odległość Fraunhofera dla szyku 1 m przy 7, 28 i 140 GHz i sprawdź, przy jakiej odległości skupianie wiązki w punkcie daje zysk względem kierowania kątowego.

## Zadania

1. Wymień sześć scenariuszy IMT-2030.
2. Dlaczego przy stałej powierzchni anten po obu stronach bilans łącza w wolnej przestrzeni poprawia się z kwadratem częstotliwości?
3. RIS ma 10 000 elementów. O ile decybeli zwiększy się moc w odbiorniku przy fazach optymalnych względem faz losowych?
4. Sygnał OFDM ma pasmo 400 MHz i odstęp podnośnych 120 kHz. Jaka jest rozdzielczość i zasięg jednoznaczny pomiaru odległości w ISAC?
5. Ile wynosi odległość Fraunhofera dla szyku o rozmiarze 1 m przy 140 GHz i co z tego wynika?

<details>
<summary>Odpowiedzi</summary>

1. Łączność immersyjna; łączność bardzo niezawodna o małym opóźnieniu (HRLLC); łączność masowa; łączność wszechobecna; AI i łączność; zintegrowana sensoryka i łączność (ISAC)
2. Zysk anteny o powierzchni $A$ to $4\pi A/\lambda^2 \sim f^2$; po obu stronach daje $f^4$, a tłumienie wolnej przestrzeni rośnie jak $f^2$ — wypadkowo bilans poprawia się jak $f^2$ (kosztem coraz węższych wiązek)
3. Optymalnie $\sim N^2\pi^2/16$, losowo $\sim N$: stosunek $N\pi^2/16$, czyli $10\lg(10\,000\cdot 0\text{,}617) \approx 37\text{,}9$ dB
4. $c/(2B) = 0\text{,}375$ m; $c/(2\Delta f) = 1250$ m
5. $2D^2/\lambda = 2\cdot 1/(0\text{,}00214) \approx 933$ m — praktycznie cała komórka jest w polu bliskim; wiązkę można skupiać w punkcie (rozróżnianie użytkowników także odległością), a modele zakładające falę płaską są niedokładne
</details>

## Źródła

- [ITU-R M.2160 — Framework and overall objectives of the future development of IMT for 2030 and beyond](https://www.itu.int/rec/R-REC-M.2160-0-202311-I/en)
- [ITU-R WP 5D — IMT-2030 (strona prac, wymagania i ocena)](https://www.itu.int/en/ITU-R/study-groups/rsg5/rwp5d/imt-2030/pages/default.aspx)
- [6G as It Is Actually Being Built: Insights from Early 3GPP Standardization (arXiv, 2026)](https://arxiv.org/abs/2610.05694)
- [M07.04 Radar FMCW](../M07-radiolokacja-i-radionawigacja/04-radar-fmcw.md) i [M02.05 Massive MIMO](../M02-mimo-i-kodowanie/05-massive-mimo.md)
