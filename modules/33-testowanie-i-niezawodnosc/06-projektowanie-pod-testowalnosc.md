# 33.06 — Projektowanie pod testowalność: usterki, boundary scan, BIST

## Po co to jest

Układ scalony z milionami bramek czy płytka z kulkami BGA pod obudowami nie dają się przetestować „z zewnątrz” w rozsądnym czasie — do węzłów wewnętrznych nie ma dostępu. Projektowanie pod testowalność (DFT, *design for testability*) dodaje do układu struktury, które pozwalają go wysterować i obserwować: łańcuchy skanujące, boundary scan, autotest wbudowany. Ten temat pokazuje, jak modeluje się usterki, jak mierzy się pokrycie testu i jak działają standardowe mechanizmy DFT — od płytki po wnętrze układu FPGA czy ASIC.

## Teoria w pigułce

### Modele usterek

- **Stuck-at** (linia na stałe 0 lub 1) — podstawowy model dla układów cyfrowych; zaskakująco dobrze koreluje z rzeczywistymi defektami. Dla układu z $L$ liniami jest $2L$ usterek, redukowanych przez równoważność (np. wejście NAND stuck-at-0 ≡ wyjście stuck-at-1).
- **Przejściowe** (*transition delay*, *path delay*) — sygnał zmienia się za wolno; wymagają par wektorów i testu przy pełnej szybkości (*at-speed*).
- **Mostki** (zwarcia między liniami), **przerwy**, usterki **IDDQ** (wzrost prądu spoczynkowego CMOS).
- **Pokrycie usterek** $FC$ = wykryte / wszystkie modelowane (po wykluczeniu niewykrywalnych, redundantnych); w produkcji układów scalonych wymaga się zwykle > 95–99% stuck-at.

### Generacja testów

- Wektor wykrywa usterkę, gdy wyjście układu z usterką różni się od wyjścia układu sprawnego — trzeba **pobudzić** usterkę (ustawić linię na wartość przeciwną) i **propagować** jej skutek do wyjścia.
- **ATPG** (automatyczna generacja wektorów: algorytmy D, PODEM, FAN, dziś SAT) i **symulacja usterek** (sprawdzenie, które usterki wykrywa zestaw wektorów).
- Wektory losowe szybko pokrywają większość usterek, ale „odporne na losowe” (np. wymagające wielu wejść o określonych wartościach) wymagają wektorów deterministycznych.

### Skanowanie (scan design)

Przerzutniki układu sekwencyjnego zastępuje się przerzutnikami z multiplekserem; w trybie testu łączą się w **łańcuch skanujący** (rejestr przesuwny). Pozwala to wpisać dowolny stan, wykonać jeden takt pracy i odczytać wynik — test układu sekwencyjnego sprowadza się do testu logiki kombinacyjnej. Kompresja wektorów i odpowiedzi skraca czas testu wielomilionowych układów.

### Boundary scan (IEEE 1149.1, JTAG)

- Komórka skanująca przy każdym wyprowadzeniu układu; łańcuch sterowany przez **TAP** (TCK, TMS, TDI, TDO, opcjonalnie TRST) z maszyną stanów i rejestrem instrukcji: **EXTEST** (sterowanie i odczyt wyprowadzeń — test połączeń między układami na płytce), **SAMPLE/PRELOAD**, **BYPASS**, **IDCODE**.
- Opis układu w pliku **BSDL**; oprogramowanie generuje wektory dla połączeń z listy sieci płytki — wykrywa zwarcia, przerwy i zwarcia do zasilania także pod BGA, bez łoża igłowego.
- Test połączeń: każda sieć dostaje unikalny kod binarny (test licznikowy — ok. $2\lceil\log_2(N + 2)\rceil$ wzorców dla $N$ sieci z wariantem zanegowanym), czas testu to długość łańcucha × liczba wzorców / częstotliwość TCK.
- Ten sam interfejs służy do programowania flash i FPGA oraz debugowania procesorów; rozszerzenia: IEEE 1149.6 (łącza AC), IEEE 1687 (dostęp do instrumentów wewnętrznych), IEEE 1149.7 (dwuprzewodowy).

### BIST (autotest wbudowany)

- **Generator wektorów** — rejestr LFSR (pseudolosowy), **kompresor odpowiedzi** — rejestr MISR tworzący sygnaturę; porównanie sygnatury z wzorcową daje wynik „sprawny/niesprawny”. Ryzyko maskowania (*aliasing*) dla $k$-bitowej sygnatury ok. $2^{-k}$.
- **MBIST** — testy pamięci algorytmami March (np. March C−) wykrywającymi usterki komórek, adresowania i sprzężeń.
- **LBIST** — logika, **BIST analogowy** (pętle zwrotne przetworników, testy PLL).
- W układach bezpieczeństwa (motoryzacja) BIST uruchamia się przy starcie i okresowo w czasie pracy ([31.07](../31-elektronika-samochodowa/07-bezpieczenstwo-funkcjonalne-iso26262.md)).

## Przykład rozwiązany

Układ wzorcowy ISCAS-85 c17 (5 wejść, 2 wyjścia, 6 bramek NAND): 22 usterki stuck-at na liniach (bez rozgałęzień), wszystkie wykrywalne. Pokrycie wektorami losowymi (średnia z 200 prób): 1 wektor — 33,0%, 2 — 52,6%, 4 — 73,5%, 8 — 91,0%, 16 — 98,3%. Zachłanny dobór (pokrycie zbioru) daje pełne pokrycie już 4 wektorami: 00101, 10111, 01010, 00000 — wobec 32 wektorów testu wyczerpującego.

BIST: 200 wektorów z 16-bitowego LFSR i prosty kompresor odpowiedzi; poprawna sygnatura 0xA0E2, każda z 22 usterek zmienia sygnaturę.

Boundary scan płytki: łańcuch 1200 komórek, test licznikowy 400 sieci — 18 wzorców; przy TCK 10 MHz test połączeń trwa ok. 2,17 ms.

## Typowe pułapki

- **Łańcuch JTAG bez wyprowadzenia lub z zablokowanym TAP** (zabezpieczenie odczytu ustawione przed testem) — płytki nie da się przetestować ani zaprogramować.
- **Brak rezystorów podciągających TMS/TRST** i zbyt długie ścieżki TCK bez dopasowania — niestabilny łańcuch.
- **Logika asynchroniczna i wewnętrzne generatory zegara** bez trybu testowego — przerzutniki nie dają się objąć skanowaniem.
- **Liczenie pokrycia bez usterek niewykrywalnych** lub z modelem zbyt prostym — wysoki procent, a defekty opóźnień przechodzą.
- **Bezpieczeństwo**: otwarty JTAG w produkcie to dostęp do pamięci i kluczy — blokuje się go lub zabezpiecza uwierzytelnianiem po teście ([28.07](../28-bezpieczenstwo-i-kryptografia/07-ataki-sprzetowe-i-kanaly-boczne.md)).

## Ćwiczenie komputerowe

Symulacja usterek stuck-at w układzie c17, pokrycie wektorami losowymi, zachłanny dobór zestawu testów, BIST z LFSR i sygnaturą oraz czas testu boundary scan:

```python
import itertools
import numpy as np
rng = np.random.default_rng(6)

# Układ ISCAS-85 c17: 5 wejść, 2 wyjścia, 6 bramek NAND
bramki = [("n10", "n1", "n3"), ("n11", "n3", "n6"), ("n16", "n2", "n11"),
          ("n19", "n11", "n7"), ("n22", "n10", "n16"), ("n23", "n16", "n19")]
wejscia, wyjscia = ["n1", "n2", "n3", "n6", "n7"], ["n22", "n23"]
linie = wejscia + [g[0] for g in bramki]
def symuluj(wektor, usterka=None):
    """usterka: (linia, wartość) — linia na stałe 0 lub 1 (stuck-at)."""
    v = dict(zip(wejscia, wektor))
    if usterka and usterka[0] in v:
        v[usterka[0]] = usterka[1]
    for wy, a, b in bramki:
        v[wy] = 1 - (v[a] & v[b])
        if usterka and usterka[0] == wy:
            v[wy] = usterka[1]
    return tuple(v[o] for o in wyjscia)
usterki = [(l, s) for l in linie for s in (0, 1)]
wektory = list(itertools.product([0, 1], repeat=5))
wykrywa = {w: {u for u in usterki if symuluj(w, u) != symuluj(w)} for w in wektory}
wykrywalne = set().union(*wykrywa.values())
print(f"{len(usterki)} usterek typu stuck-at na liniach (bez rozgałęzień), wykrywalnych {len(wykrywalne)}")
# Pokrycie losowymi wektorami
for n in (1, 2, 4, 8, 16):
    cov = []
    for _ in range(200):
        wyb = [wektory[i] for i in rng.integers(0, 32, n)]
        cov.append(len(set().union(*(wykrywa[w] for w in wyb)))/len(usterki))
    print(f"{n:2d} losowych wektorów: średnie pokrycie {np.mean(cov)*100:5.1f} %")
# Zachłanny dobór minimalnego zestawu testów (problem pokrycia zbioru)
pozostale, zestaw = set(wykrywalne), []
while pozostale:
    w = max(wektory, key=lambda w: len(wykrywa[w] & pozostale))
    zestaw.append(w); pozostale -= wykrywa[w]
print(f"zestaw zachłanny: {len(zestaw)} wektorów daje 100 % pokrycia: " + " ".join("".join(map(str, w)) for w in zestaw))

# BIST: generator LFSR (x^16 + x^14 + x^13 + x^11 + 1) i kompresja odpowiedzi do sygnatury
def lfsr(stan, n):
    out = []
    for _ in range(n):
        bit = ((stan >> 0) ^ (stan >> 2) ^ (stan >> 3) ^ (stan >> 5)) & 1
        stan = (stan >> 1) | (bit << 15)
        out.append(stan)
    return out
def sygnatura(usterka=None, n=200):
    sig = 0
    for x in lfsr(0xACE1, n):
        w = tuple((x >> i) & 1 for i in range(5))
        y = symuluj(w, usterka)
        sig = ((sig << 1) | (sig >> 15)) & 0xFFFF       # rotacja + XOR odpowiedzi (prosty MISR)
        sig ^= (y[0] << 0) | (y[1] << 7)
    return sig
s_ok = sygnatura()
wykryte = sum(sygnatura(u) != s_ok for u in usterki)
print(f"BIST: sygnatura poprawna 0x{s_ok:04X}; {wykryte} z {len(usterki)} usterek zmienia sygnaturę")
# Boundary scan: czas testu połączeń płytki
L, wzorce, f_tck = 1200, 2*int(np.ceil(np.log2(400 + 2))), 10e6
print(f"łańcuch {L} komórek, {wzorce} wzorców (licznikowy test 400 sieci), TCK 10 MHz: "
      f"{(L + 5)*wzorce/f_tck*1e3:.2f} ms")
```

Rozszerzenia: dodaj usterki na rozgałęzieniach (n3, n11, n16 mają po dwa odbiorniki) i redukcję równoważnych; zaimplementuj algorytm March C− dla modelu pamięci 64 słów z wstrzykiwanymi usterkami; zmierz prawdopodobieństwo maskowania dla 4-bitowej sygnatury na losowych błędach.

## Zadania

1. Ile usterek stuck-at (bez redukcji) ma układ z 50 liniami?
2. Jakim wektorem wykryjesz usterkę „wyjście bramki AND dwuwejściowej stuck-at-0”?
3. Do czego służy instrukcja EXTEST w boundary scan?
4. Łańcuch 3000 komórek, 24 wzorce, TCK 5 MHz. Ile trwa test połączeń?
5. Co to jest maskowanie w BIST i jak mu przeciwdziałać?

<details>
<summary>Odpowiedzi</summary>

1. 100
2. Oba wejścia równe 1 (oczekiwane wyjście 1, z usterką 0) — i propagacja tego wyjścia do obserwowalnego wyjścia układu
3. Do sterowania wyprowadzeniami układu z komórek boundary scan i odczytu stanów na wejściach — test połączeń między układami na płytce bez udziału ich logiki wewnętrznej
4. Ok. $3000\cdot 24/5\cdot 10^6 = 14\text{,}4$ ms (plus kilka taktów na przejścia stanów TAP)
5. Sytuacja, w której odpowiedź układu z usterką daje tę samą sygnaturę co układ sprawny; prawdopodobieństwo maleje wykładniczo z długością rejestru sygnatury (ok. $2^{-k}$), więc stosuje się dłuższe MISR, kilka sygnatur pośrednich lub odczyt częściowych wyników
</details>

## Źródła

- [TI SCTA028 — wprowadzenie do IEEE 1149.1 (PDF)](https://ti.com/lit/an/scta028/scta028.pdf)
- [05 Technika cyfrowa](../05-technika-cyfrowa/) i [17 FPGA i HDL](../17-fpga-hdl/)
- [M03 Projektowanie układów scalonych](../../masters/M03-projektowanie-ukladow-scalonych/) — miejsce DFT w przepływie projektowym
