# M14.08 — Komunikacja kwantowa i kryptografia

> ścieżka magisterska (II stopień)

## Po co to jest

Technika kwantowa zmienia kryptografię z dwóch stron. Przyszłe komputery kwantowe złamią dzisiejszą kryptografię klucza publicznego (RSA, krzywe eliptyczne), więc systemy — także wbudowane i telekomunikacyjne, projektowane dziś na kilkanaście lat — muszą przejść na kryptografię postkwantową. Z drugiej strony fizyka kwantowa pozwala na dystrybucję klucza, której bezpieczeństwo wynika z praw fizyki (QKD). Ten temat porównuje oba podejścia i pokazuje rachunek QKD, a także zarys czujników kwantowych.

## Teoria w pigułce

### Dystrybucja klucza kwantowego (QKD)

- **BB84**: Alicja wysyła pojedyncze fotony z bitem zakodowanym w jednej z dwóch losowych baz (np. polaryzacje 0°/90° lub ±45°); Bob mierzy w losowej bazie; publicznie porównują bazy (nie bity) i zostawiają ok. 50% bitów. Ewa, mierząc fotony, musi zgadywać bazę i wprowadza błędy — w ataku „przechwyć i wyślij” QBER wynosi 25%.
- Po uzgodnieniu baz: estymacja QBER na części bitów, **korekcja błędów** (protokoły typu Cascade, LDPC) i **wzmocnienie prywatności** (funkcje skrótu). Dla BB84 z pojedynczymi fotonami bezpieczna część klucza $r = 1 - 2h(Q)$, gdzie $h$ to entropia binarna; próg ok. 11%.
- Praktyka: słabe impulsy laserowe zamiast pojedynczych fotonów (metoda stanów wabików przeciw atakom rozdzielania fotonów), detektory jednofotonowe (lawinowe InGaAs, nadprzewodzące nanodruty SNSPD), straty światłowodu 0,2 dB/km ograniczają zasięg do kilkuset km; dłuższe łącza wymagają zaufanych węzłów, satelitów lub (w przyszłości) przekaźników kwantowych z pamięciami.
- Ograniczenia: wymaga uwierzytelnionego kanału klasycznego (czyli i tak kryptografii klasycznej lub klucza wstępnego), dedykowanych łączy, a implementacje bywają podatne na ataki na sprzęt (oślepianie detektorów) — bezpieczeństwo teoretyczne ≠ bezpieczeństwo urządzenia.

### Kryptografia postkwantowa (PQC)

- Algorytmy klasyczne odporne na znane ataki kwantowe, działające na zwykłym sprzęcie: **ML-KEM** (FIPS 203, wymiana klucza, kraty modułowe — dawniej Kyber), **ML-DSA** (FIPS 204, podpisy, kraty — Dilithium), **SLH-DSA** (FIPS 205, podpisy oparte na funkcjach skrótu — SPHINCS+); NIST opublikował je w sierpniu 2024 r.
- Wymiana kluczy hybrydowa (klasyczna + PQC) jest już wdrażana w TLS; zagrożenie „zbierz teraz, odszyfruj później” uzasadnia szybką migrację dla danych długotrwale poufnych.
- Kryptografia symetryczna: algorytm Grovera skraca efektywną długość klucza o połowę — AES-256 zostaje bezpieczny.
- Dla systemów wbudowanych: większe klucze i podpisy (kilobajty), więcej pamięci i obliczeń, ochrona implementacji przed kanałami bocznymi ([28.07](../../modules/28-bezpieczenstwo-i-kryptografia/07-ataki-sprzetowe-i-kanaly-boczne.md)).

### Czujniki kwantowe (zarys)

Zegary atomowe (wzorce czasu dla GNSS i sieci telekomunikacyjnych), magnetometry na centrach NV w diamencie i optycznie pompowane magnetometry atomowe (magnetoencefalografia, nawigacja magnetyczna), grawimetry i żyroskopy interferometrii atomowej (nawigacja bez GNSS), detektory pojedynczych fotonów (lidar, łączność optyczna). Często to najbliższe zastosowania techniki kwantowej w elektronice użytkowej i obronnej.

## Przykład rozwiązany

Symulacja BB84 (200 000 fotonów, błąd sprzętu 1%): bez podsłuchu po uzgodnieniu baz zostaje 50,2% bitów, QBER 1,02%, bezpieczna część klucza 0,836. Z Ewą „przechwyć i wyślij”: QBER 25,48% — klucz nie powstaje (część 0). Próg bezpieczeństwa $1 - 2h(Q) = 0$ wypada przy Q = 11,00%.

Szybkość klucza w funkcji długości światłowodu (idealne źródło pojedynczych fotonów 1 GHz, detektor 25%, ciemne zliczenia $10^{-7}$ na impuls, 0,2 dB/km):

| Długość | Transmisja | QBER | Klucz |
|---|---|---|---|
| 10 km | $1\text{,}58\cdot 10^{-1}$ | 1,00% | $6\text{,}61\cdot 10^7$ b/s |
| 50 km | $2\text{,}50\cdot 10^{-2}$ | 1,00% | $1\text{,}05\cdot 10^7$ b/s |
| 100 km | $2\text{,}50\cdot 10^{-3}$ | 1,00% | $1\text{,}05\cdot 10^6$ b/s |
| 150 km | $2\text{,}50\cdot 10^{-4}$ | 1,04% | $1\text{,}04\cdot 10^5$ b/s |
| 200 km | $2\text{,}50\cdot 10^{-5}$ | 1,39% | 9940 b/s |
| 250 km | $2\text{,}50\cdot 10^{-6}$ | 4,63% | 620 b/s |
| 300 km | $2\text{,}50\cdot 10^{-7}$ | 22,78% | 0 |

Klucz maleje wykładniczo z odległością, a przy ok. 300 km ciemne zliczenia detektora zrównują się z sygnałem i QBER przekracza próg. Wartości przy krótkich odległościach są zawyżone — rzeczywiste systemy ograniczają czas martwy detektorów i źródła ze słabymi impulsami.

Atak Grovera na AES-128 wymaga ok. $2^{64}$ operacji, na AES-256 — ok. $2^{128}$.

## Typowe pułapki

- **„QKD jest absolutnie bezpieczne”** — bezpieczny jest protokół w modelu idealnym; urządzenia mają podatności, a kanał klasyczny musi być uwierzytelniony.
- **Odkładanie migracji do PQC** — dane przechwycone dziś mogą zostać odszyfrowane w przyszłości; systemy o długim cyklu życia (samochody, infrastruktura, satelity) trzeba projektować z PQC już teraz.
- **Implementacja PQC bez ochrony przed kanałami bocznymi** — algorytmy kratowe są wrażliwe na wycieki czasowe i energetyczne.
- **Mylenie liczby fotonów z mocą** — w QKD liczą się zdarzenia detekcji, a ciemne zliczenia ustalają zasięg.

## Ćwiczenie komputerowe

Symulacja BB84 z podsłuchem i bez, próg QBER, szybkość klucza w funkcji odległości i wpływ algorytmu Grovera na klucze symetryczne:

```python
import numpy as np
rng = np.random.default_rng(8)
h2 = lambda q: 0.0 if q <= 0 else -q*np.log2(q) - (1 - q)*np.log2(1 - q)

# 1) BB84: Alicja losuje bity i bazy, Bob losuje bazy; opcjonalnie Ewa przechwytuje i wysyła ponownie
def bb84(N, ewa=False, e_det=0.01):
    a_bit, a_baz, b_baz = (rng.integers(0, 2, N) for _ in range(3))
    bit, baz = a_bit.copy(), a_baz.copy()
    if ewa:
        e_baz = rng.integers(0, 2, N)
        bit = np.where(e_baz == baz, bit, rng.integers(0, 2, N))   # pomiar w złej bazie -> wynik losowy
        baz = e_baz
    b_bit = np.where(b_baz == baz, bit, rng.integers(0, 2, N))
    b_bit ^= (rng.random(N) < e_det)                               # błędy sprzętu
    zgodne = a_baz == b_baz
    qber = np.mean(a_bit[zgodne] != b_bit[zgodne])
    return zgodne.mean(), qber
for ewa in (False, True):
    frac, q = bb84(200000, ewa)
    r = max(0.0, 1 - 2*h2(q))
    print(f"{'z Ewą (przechwyć-wyślij)' if ewa else 'bez podsłuchu':26s}: po uzgodnieniu baz {frac*100:.1f} %, "
          f"QBER {q*100:5.2f} %, część klucza po korekcji i wzmocnieniu prywatności {r:.3f}")
print(f"próg bezpieczeństwa (1 − 2h(Q) = 0): Q = {next(q for q in np.linspace(0, 0.2, 20001) if 1 - 2*h2(q) <= 0)*100:.2f} %")

# 2) Szybkość klucza w funkcji długości światłowodu (idealne źródło pojedynczych fotonów, 1 GHz)
R, eta_det, p_dark, e_det = 1e9, 0.25, 1e-7, 0.01
for L in (10, 50, 100, 150, 200, 250, 300):
    t = 10**(-0.2*L/10)*eta_det
    p_det = t + 2*p_dark
    Q = (e_det*t + p_dark)/p_det
    r = max(0.0, 1 - 2*h2(Q))
    print(f"L = {L:3d} km: transmisja {t:.2e}, QBER {Q*100:5.2f} %, klucz {0.5*R*p_det*r:10.3g} b/s")

# 3) Kryptografia postkwantowa a algorytm Grovera: efektywna siła klucza symetrycznego
for k in (128, 256):
    print(f"AES-{k}: atak Grovera ok. 2^{k//2} operacji (klasycznie 2^{k})")
```

Rozszerzenia: dodaj źródło słabych impulsów laserowych (rozkład Poissona liczby fotonów) i atak rozdzielania fotonów — pokaż, dlaczego potrzebne są stany wabiki; zaimplementuj prostą korekcję błędów (protokół Cascade) i policz ujawnione bity; zmierz czas generowania kluczy ML-KEM w bibliotece open source (np. liboqs) na komputerze i mikrokontrolerze.

## Zadania

1. Ile wynosi entropia binarna $h(0\text{,}05)$ i bezpieczna część klucza przy QBER 5%?
2. Dlaczego Ewa w ataku „przechwyć i wyślij” wprowadza QBER 25%?
3. Łącze 100 km, 0,2 dB/km, detektor 20%. Ile wynosi transmisja całkowita?
4. Co oznacza zagrożenie „zbierz teraz, odszyfruj później”?
5. Wymień trzy standardy NIST kryptografii postkwantowej i ich zastosowania.

<details>
<summary>Odpowiedzi</summary>

1. $h(0\text{,}05) = -0\text{,}05\log_2 0\text{,}05 - 0\text{,}95\log_2 0\text{,}95 \approx 0\text{,}286$; $r = 1 - 0\text{,}573 \approx 0\text{,}43$
2. W połowie przypadków Ewa wybiera złą bazę; wtedy foton wysłany dalej jest w złej bazie i Bob (mierząc w bazie Alicji) dostaje wynik losowy — błędny z prawdopodobieństwem 1/2; łącznie 1/2 × 1/2 = 25%
3. $10^{-2}\cdot 0\text{,}2 = 2\cdot 10^{-3}$
4. Przeciwnik zapisuje dziś zaszyfrowany ruch (z wymianą kluczy RSA lub ECDH) i odszyfruje go, gdy będzie miał komputer kwantowy — zagrożone są dane, które muszą pozostać poufne przez wiele lat
5. FIPS 203 ML-KEM — ustalanie klucza (szyfrowanie); FIPS 204 ML-DSA — podpisy cyfrowe; FIPS 205 SLH-DSA — podpisy oparte na funkcjach skrótu (zapasowe, konserwatywne założenia)
</details>

## Źródła

- [NIST FIPS 203 — Module-Lattice-Based Key-Encapsulation Mechanism Standard (PDF)](https://nvlpubs.nist.gov/nistpubs/fips/nist.fips.203.pdf)
- [NIST — Releases First 3 Finalized Post-Quantum Encryption Standards (2024)](https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards)
- [MIT 18.435J Quantum Computation (2003)](https://ocw.mit.edu/courses/18-435j-quantum-computation-fall-2003/) — kryptografia kwantowa
- [J. Preskill — Ph219/CS219 Quantum Computation (Caltech)](https://preskill.caltech.edu/ph219/)
- [28.04 Kryptografia asymetryczna](../../modules/28-bezpieczenstwo-i-kryptografia/04-kryptografia-asymetryczna.md)
- [22.04 Fotodetektory](../../modules/22-optoelektronika-fotonika/04-fotodetektory.md)
