# M13.03 — Projektowanie odporne na promieniowanie

> ścieżka magisterska (II stopień)

## Po co to jest

Elementy utwardzone radiacyjnie są drogie, wolne i o kilka generacji starsze od komercyjnych. Większość małych satelitów lata więc na elementach COTS, a odporność buduje się na poziomie układu i systemu: kodami korekcyjnymi w pamięciach, potrajaniem logiki, nadzorem prądu przeciw zatrzaśnięciom, watchdogami i odświeżaniem konfiguracji FPGA. Ten temat pokazuje te techniki ilościowo — ile dają i jakie mają koszty.

## Teoria w pigułce

### Dobór elementów

- **Rad-hard** (projektowane i kwalifikowane: klasy QML-V/Q, ESCC) — gwarantowana odporność TID i brak SEL do wysokiego LET; koszt, dostępność.
- **Rad-tolerant** i **COTS z testami** (*up-screened*) — dane z kompendiów testów (NASA NEPP, ESA), własne testy partii; elementy samochodowe (AEC-Q100) jako punkt wyjścia ze względu na kontrolę procesu.
- Zasady: unikać elementów z historią SEL, starzejących się bipolarnych wzmacniaczy referencyjnych przy ELDRS, pamięci flash o wrażliwych pompach ładunku; preferować procesy SOI (brak SEL) i mniejsze napięcia.

### Ochrona przed zatrzaśnięciem (SEL)

Wyłącznik prądowy na zasilaniu każdego wrażliwego układu: wykrycie przekroczenia (zwykle 1,5–3 × prąd nominalny) w ciągu mikrosekund–milisekund, odcięcie zasilania, odczekanie, ponowne włączenie, licznik zdarzeń w telemetrii. Ważne: rozróżnienie od normalnych skoków prądu (rozruch, tryby pracy) i odcięcie także zasileń pomocniczych i wejść (zasilanie przez diody ochronne wejść może podtrzymać zatrzaśnięcie).

### Pamięci: EDAC i odświeżanie

- **SECDED** (Hamming z bitem parzystości, np. 64 + 8 bitów) — poprawia pojedynczy błąd w słowie, wykrywa podwójny. Kody silniejsze: Reed-Solomon w pamięciach masowych, BCH i LDPC we flash.
- **Odświeżanie** (*scrubbing*) — okresowy odczyt, poprawa i zapis całej pamięci, aby pojedyncze błędy nie zdążyły się skumulować do podwójnych. Liczba błędów nienaprawialnych na dobę maleje proporcjonalnie do okresu odświeżania: $N_{nn} \approx W\frac{(\lambda_w T)^2}{2}\cdot\frac{1\,\text{doba}}{T}$, gdzie $W$ — liczba słów, $\lambda_w$ — częstość upsetów słowa.
- **Przeplot bitów** (*interleaving*) — fizycznie sąsiednie komórki należą do różnych słów, aby wielobitowe upsety (MCU) nie trafiały w jedno słowo.

### Logika: TMR i pokrewne

- **TMR** — trzy kopie i układ głosujący (2 z 3). Bez naprawy niezawodność $R_{TMR} = 3R^2 - 2R^3$ — lepsza od pojedynczego modułu tylko dla $R > 0\text{,}5$; z naprawą (odświeżaniem stanu) błędy pojedynczych kopii nie kumulują się.
- W FPGA SRAM: upsety w pamięci konfiguracji zmieniają samą logikę — odświeżanie konfiguracji (wewnętrzne SEM lub zewnętrzny kontroler), TMR z rozdzielonymi domenami, potrójne głosowanie także w sprzężeniach zwrotnych; FPGA flash i antifuse mają konfigurację odporną na SEU.
- **Filtrowanie SET** — opóźnienia czasowe i głosowanie w czasie, filtry na liniach asynchronicznych (reset, przerwania).
- **Redundancja systemowa** — zimna (zapasowy moduł wyłączony — mniejsza dawka i brak SEL, ale wolniejsze przełączanie), gorąca, para z porównaniem (*lockstep*) do wykrywania błędów.

### Oprogramowanie

Kontrola CRC obrazu programu, wielokrotne kopie krytycznych zmiennych z głosowaniem, sprawdzanie zakresów, watchdogi, ochrona stosu, okresowe odświeżanie konfiguracji peryferiów (rejestry też ulegają SEU), tryb bezpieczny ([07](07-komputer-pokladowy-i-oprogramowanie.md)).

## Przykład rozwiązany

TMR bez naprawy przy $\lambda = 10^{-5}$ 1/h: po 1000 h pojedynczy moduł ma $R$ = 0,9900, TMR — 0,9997; po 10 000 h — 0,9048 i 0,9746; po 50 000 h — 0,6065 i 0,6574; po 100 000 h — 0,3679 i już tylko 0,3064; po 200 000 h — 0,1353 i 0,0500. Krzywe przecinają się przy $R$ = 0,5 ($t$ ≈ 69 315 h): bez naprawy TMR pomaga tylko w początkowej części misji.

TMR z odświeżaniem (upsety $10^{-6}$ na moduł na sekundę): przy odświeżaniu co 1 s — $9\text{,}46\cdot 10^{-5}$ awarii systemu na rok, co 60 s — $5\text{,}68\cdot 10^{-3}$, co godzinę — 0,339 na rok.

Kod SECDED 64 + 8 bitów (2000 losowych słów na przypadek): pojedynczy błąd — zawsze poprawiony; podwójny — zawsze wykryty jako nienaprawialny; potrójny — w 1525 przypadkach błędnie „poprawiony” (cicha korupcja danych), w 475 wykryty. Stąd konieczność odświeżania, zanim błędy się skumulują.

Pamięć 1 Gbit ($2^{30}$ bitów, $10^{-7}$ upsetów na bit na dobę — ok. 107 upsetów na dobę) z SECDED:

| Okres odświeżania | Błędy nienaprawialne na dobę |
|---|---|
| 1 s | $5\text{,}03\cdot 10^{-9}$ |
| 60 s | $3\text{,}02\cdot 10^{-7}$ |
| 1 h | $1\text{,}81\cdot 10^{-5}$ |
| 1 doba | $4\text{,}35\cdot 10^{-4}$ |
| 30 dni | $1\text{,}30\cdot 10^{-2}$ |

Przy odświeżaniu raz na 30 dni błąd nienaprawialny pojawia się średnio co ok. 77 dni, a przy odświeżaniu co godzinę — raz na ok. 150 lat.

## Typowe pułapki

- **TMR z jednym układem głosującym, zegarem lub resetem** — wspólny punkt awarii; głosowanie też trzeba potroić.
- **Synteza „optymalizuje” TMR** — narzędzia usuwają nadmiarowe kopie; potrzebne atrybuty zachowania lub narzędzia TMR.
- **EDAC bez odświeżania** w długo przechowywanych danych — błędy się kumulują.
- **Wyłącznik SEL tylko na głównym zasilaniu** — układ zasilany przez wejścia z innych modułów pozostaje zatrzaśnięty.

## Ćwiczenie komputerowe

Niezawodność TMR z naprawą i bez, implementacja kodu SECDED (72, 64) z testem pojedynczych, podwójnych i potrójnych błędów oraz liczba błędów nienaprawialnych w funkcji okresu odświeżania:

```python
import numpy as np
rng = np.random.default_rng(3)

# 1) TMR: niezawodność układu 2 z 3 (z idealnym głosowaniem) vs pojedynczy moduł, λ = 1e-5 1/h
lam = 1e-5
for t_h in (1e3, 1e4, 5e4, 1e5, 2e5):
    R = np.exp(-lam*t_h)
    print(f"t = {t_h:8.0f} h: pojedynczy R = {R:.4f}, TMR R = {3*R**2 - 2*R**3:.4f}")
print(f"punkt przecięcia: R = 0,5 przy t = {np.log(2)/lam:.0f} h — dla długich misji TMR bez naprawy jest gorszy")
# Z naprawą (scrubbing konfiguracji co T): błąd systemu tylko, gdy w jednym okresie zawiodą 2 z 3 kopii
for T_s in (1, 60, 3600):
    lam_up = 1e-6                     # upsety na moduł na sekundę (przykładowo, duża liczba bitów konfiguracji)
    p = 1 - np.exp(-lam_up*T_s)
    p_fail = 3*p**2 - 2*p**3
    print(f"TMR z odświeżaniem co {T_s:4d} s: awarie systemu {p_fail/T_s*86400*365:.2e} na rok")

# 2) Kod SECDED (64 bity danych + 8 bitów kontrolnych): Hamming z bitem parzystości całości
def pozycje_danych(n_dan=64):
    poz, i = [], 1
    while len(poz) < n_dan:
        if i & (i - 1): poz.append(i)   # nie potęga dwójki -> bit danych
        i += 1
    return poz, i - 1
POZ, N = pozycje_danych()             # N = 71 pozycji Hamminga + bit parzystości ogólnej
def koduj(d):
    w = np.zeros(N + 1, dtype=np.uint8)
    w[POZ] = d
    for k in range(7):
        p = 1 << k
        w[p] = np.bitwise_xor.reduce(w[[i for i in range(1, N + 1) if i & p and i != p]])
    w[0] = np.bitwise_xor.reduce(w[1:])
    return w
def dekoduj(w):
    syndrom = 0
    for i in range(1, N + 1):
        if w[i]: syndrom ^= i
    parz = np.bitwise_xor.reduce(w)
    if syndrom == 0 and parz == 0: return "ok", w
    if parz == 1 and syndrom <= N:     # błąd pojedynczy (także w bicie parzystości)
        w = w.copy(); w[syndrom] ^= 1
        return "poprawiony", w
    return "wykryty", w                # parzystość zgodna przy niezerowym syndromie lub syndrom poza słowem
wyniki = {}
for liczba_bledow in (1, 2, 3):
    licz = {}
    for _ in range(2000):
        d = rng.integers(0, 2, 64, dtype=np.uint8)
        w = koduj(d)
        for j in rng.choice(N + 1, liczba_bledow, replace=False): w[j] ^= 1
        stan, w2 = dekoduj(w)
        if stan == "wykryty": klucz = "wykryty błąd nienaprawialny"
        elif np.array_equal(w2[POZ], d): klucz = "dane poprawne"
        else: klucz = "błędnie poprawione (cicha korupcja)"
        licz[klucz] = licz.get(klucz, 0) + 1
    print(f"{liczba_bledow} błąd(y) w słowie 72-bitowym: {licz}")

# 3) Pamięć 1 Gbit z SECDED: oczekiwane błędy nienaprawialne (2 upsety w jednym słowie między odświeżeniami)
lam_bit = 1e-7/86400                   # upsety na bit na sekundę (przykład: 1e-7 na bit na dobę)
slow = 2**30/64
lam_w = 72*lam_bit
print(f"pamięć 1 Gbit: ok. {2**30*lam_bit*86400:.0f} upsetów na dobę")
for T in (1, 60, 3600, 86400, 30*86400):
    na_dobe = slow*(lam_w*T)**2/2/T*86400
    print(f"odświeżanie (scrubbing) co {T:8d} s: {na_dobe:.2e} błędów nienaprawialnych na dobę")
```

Rozszerzenia: dodaj przeplot i wielobitowe upsety (MCU) w sąsiednich komórkach i porównaj skuteczność SECDED z przeplotem i bez; zasymuluj TMR na poziomie bitowym rejestru 32-bitowego z głosowaniem i upsetami Poissona; zaimplementuj w VHDL lub Verilogu potrojony licznik z głosowaniem i wstrzykiwaniem błędów w symulacji.

## Zadania

1. Moduł ma $R$ = 0,95 po roku. Ile wynosi niezawodność TMR bez naprawy?
2. Ile bitów kontrolnych potrzebuje kod Hamminga SEC dla 32 bitów danych, a ile SECDED?
3. Pamięć ma $10^6$ słów, częstość upsetów słowa $10^{-9}$ 1/s. Ile błędów nienaprawialnych na dobę przy odświeżaniu co 10 s?
4. Dlaczego w zimnej redundancji zapasowy moduł jest mniej narażony na SEL i TID?
5. Wymień trzy sposoby ochrony FPGA SRAM przed skutkami SEU w konfiguracji.

<details>
<summary>Odpowiedzi</summary>

1. $3\cdot 0\text{,}9025 - 2\cdot 0\text{,}857 = 0\text{,}9928$
2. SEC: $2^r \ge 32 + r + 1$ → $r$ = 6; SECDED: 7
3. $10^6\cdot(10^{-8})^2/2\cdot 8640 = 4\text{,}3\cdot 10^{-7}$ na dobę
4. Wyłączony układ nie może się zatrzasnąć (brak zasilania tyrystora pasożytniczego), a degradacja TID jest zwykle mniejsza bez polaryzacji (choć nie zerowa)
5. Np. odświeżanie konfiguracji (porównanie z wzorcem lub korekcja ECC ramek), TMR projektu z głosowaniem w sprzężeniach zwrotnych, zewnętrzny nadzorca rekonfigurujący układ po SEFI, wybór FPGA flash lub antifuse dla krytycznych funkcji
</details>

## Źródła

- [K. LaBel — Space Radiation Effects on Electronics (NASA, PDF)](https://radhome.gsfc.nasa.gov/radhome/papers/mrs04_label.pdf) — techniki ograniczania skutków
- [E. Wyrwas — Radiation Effects Testing Primer (NASA NEPP, PDF)](https://ntrs.nasa.gov/api/citations/20220002512/downloads/Wyrwas-Rad-Effects-Testing-Primer_7f.pdf) — ocena COTS
- [NASA — State-of-the-Art of Small Spacecraft Technology](https://www.nasa.gov/smallsat-institute/sst-soa) — rozdział o awionice i odporności radiacyjnej
- [33.03 Niezawodność systemów i redundancja](../../modules/33-testowanie-i-niezawodnosc/03-niezawodnosc-systemow-i-redundancja.md)
- [13.06 Kodowanie kanałowe](../../modules/13-telekomunikacja/06-kodowanie-kanalowe.md)
