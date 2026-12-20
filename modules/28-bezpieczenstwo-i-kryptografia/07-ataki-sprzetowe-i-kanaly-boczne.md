# 28.07 — Ataki sprzętowe i kanały boczne

## Po co to jest

Algorytm AES jest matematycznie bezpieczny, ale jego implementacja w mikrokontrolerze pobiera prąd, emituje pole elektromagnetyczne i potrzebuje czasu — a wszystkie te wielkości zależą od przetwarzanych danych. Atakujący z oscyloskopem za kilkaset złotych potrafi z tego odczytać klucz. To miejsce, w którym bezpieczeństwo spotyka się z miernictwem ([08](../08-miernictwo/README.md)), szumem ([21](../21-procesy-losowe-szum/README.md)) i konstrukcją PCB ([16](../16-pcb-emc-konstrukcja/README.md)) — i powód, dla którego karty płatnicze i bezpieczne elementy projektuje się zupełnie inaczej niż zwykłe mikrokontrolery.

## Teoria w pigułce

### Kanały boczne (pasywne)

- **Czasowy:** czas wykonania zależy od sekretu (porównanie z wczesnym wyjściem, rozgałęzienia zależne od bitów klucza w potęgowaniu RSA, dostęp do tablic przez pamięć podręczną). Działa nawet zdalnie przez sieć przy dostatecznej liczbie pomiarów.
- **Analiza poboru mocy:** prąd zasilania w chwili przetwarzania danych zależy od liczby przełączanych bitów. Modele wycieku: **waga Hamminga** wartości (liczba jedynek) lub **odległość Hamminga** między kolejnymi wartościami rejestru.
  - **SPA** (prosta analiza mocy) — bezpośrednie odczytanie operacji z jednego przebiegu (np. kwadrat vs. mnożenie w RSA).
  - **DPA/CPA** (różnicowa/korelacyjna) — statystyka z wielu przebiegów: dla każdej hipotezy bajtu klucza $k$ oblicza się model $h_i(k) = \mathrm{HW}(\mathrm{S}(p_i \oplus k))$ i jego korelację Pearsona z pomiarami; poprawna hipoteza daje największą korelację. AES-128 łamie się bajt po bajcie: $16 \cdot 256$ hipotez zamiast $2^{128}$.
- **Elektromagnetyczny** — sonda nad konkretnym blokiem układu, lepsza lokalizacja niż pomiar prądu.
- **Akustyczny, optyczny** (diody LED, emisja fotonów) — rzadsze, ale udokumentowane.

Liczba potrzebnych przebiegów rośnie jak $1/\rho^2$, gdzie $\rho$ — korelacja modelu z pomiarem (ok. $(\sigma_{\text{szum}}/\sigma_{\text{wyciek}})^2$): dwukrotnie większy szum to ok. czterokrotnie więcej pomiarów.

### Ataki aktywne — wstrzykiwanie błędów

- **Zakłócenia zasilania** (voltage glitch), **zakłócenia zegara**, impuls elektromagnetyczny (EMFI), laser — chwilowo zakłócają działanie procesora: pominięcie instrukcji, błędny wynik porównania, przekłamany bit.
- Cel: ominięcie weryfikacji podpisu lub blokady debugowania, wyłudzenie błędnego szyfrogramu (**DFA** — różnicowa analiza błędów odzyskuje klucz AES z kilku błędnych wyników; błędny podpis RSA-CRT ujawnia czynnik $n$).
- **Ataki inwazyjne:** zdjęcie obudowy, mikrosondy, modyfikacja układu wiązką jonów (FIB) — laboratoria za miliony, ale stosowane wobec cennych celów.

### Środki zaradcze

- **Stały czas wykonania**: brak rozgałęzień i indeksów tablic zależnych od sekretu; porównanie przez akumulowanie XOR (`hmac.compare_digest`, `CRYPTO_memcmp`).
- **Maskowanie**: dane dzielone na losowe udziały ($x = x_1 \oplus x_2$), przetwarzanie bez wartości pośrednich zależnych bezpośrednio od klucza.
- **Ukrywanie**: losowa kolejność operacji, losowe opóźnienia, szum, zasilanie z filtrem/regulatorem na krzemie, logika o stałym poborze mocy.
- **Przeciw błędom**: podwójne obliczenia i porównanie, sprawdzenie podpisu po jego wygenerowaniu, czujniki napięcia/zegara/światła, liczniki prób z trwałym zablokowaniem.
- Certyfikacja: Common Criteria (np. EAL5+ dla bezpiecznych elementów), FIPS 140-3, SESIP, PSA Certified.

## Przykład rozwiązany

**CPA na S-boxie AES (symulacja):** wyciek = waga Hamminga wyjścia S-boxa + szum gaussowski o odchyleniu 8 (ośmiokrotnie większym niż wkład jednego bitu). Skuteczność odgadnięcia bajtu klucza w 50 powtórzeniach ataku:

| Liczba przebiegów | 20 | 50 | 100 | 200 | 500 | 1000 |
|---|---|---|---|---|---|---|
| skuteczność | 4% | 0% | 18% | 24% | 86% | 100% |

Cały klucz AES-128 to 16 takich niezależnych ataków na tych samych przebiegach — tysiąc pomiarów oscyloskopem zamiast $2^{127}$ prób.

**Atak czasowy na porównanie hasła:** funkcja kończy porównanie na pierwszym niezgodnym znaku (50 ns na znak, szum pomiaru 20 ns). Mierząc medianę z 30 prób dla każdego z 94 znaków na kolejnej pozycji, atakujący odczytuje hasło znak po znaku: 6-znakowe hasło po 14 100 pomiarach czasu i 94 próbach logowania na ostatni znak — zamiast do $6\text{,}9\cdot 10^{11}$ prób siłowych.

## Typowe pułapki

- **`memcmp`/`strcmp` do porównania haseł, znaczników MAC i skrótów**.
- **Tablicowa implementacja AES (T-tables)** na procesorze z pamięcią podręczną — wycieka przez czasy dostępu do pamięci (ataki cache-timing).
- **Zakładanie, że atakujący nie ma fizycznego dostępu** — liczniki, zamki, ładowarki samochodów, sterowniki w terenie są fizycznie dostępne.
- **Pojedyncze sprawdzenie warunku bezpieczeństwa** — jedno zakłócenie zasilania omija całą ochronę.
- **Debugowe wyjścia z danymi pośrednimi** (UART, diody, piny testowe) pozostawione w produkcji.

## Ćwiczenie komputerowe

Korelacyjna analiza mocy na S-boxie AES (wygenerowanym z definicji) oraz atak czasowy na porównanie hasła:

```python
import numpy as np

rng = np.random.default_rng(7)

# S-box AES generowany z definicji: odwrotność w GF(2^8) i przekształcenie afiniczne
def mnoz_gf(a, b):
    w = 0
    while b:
        if b & 1: w ^= a
        a = ((a << 1) ^ 0x11B) if a & 0x80 else a << 1
        b >>= 1
    return w
odwr = [0] + [next(y for y in range(1, 256) if mnoz_gf(x, y) == 1) for x in range(1, 256)]
def afin(x):
    w = x
    for k in range(1, 5):
        w ^= ((x << k) | (x >> (8 - k))) & 0xFF
    return w ^ 0x63
SBOX = np.array([afin(odwr[x]) for x in range(256)], dtype=np.uint8)
assert SBOX[0] == 0x63 and SBOX[1] == 0x7C          # wartości z normy FIPS 197
HW = np.array([bin(v).count("1") for v in range(256)])

# Model wycieku: pobór prądu w chwili zapisu wyniku S-boxa ~ liczba jedynek (waga Hamminga) + szum
klucz = 0x3C
def pomiary(n, szum=8.0):
    p = rng.integers(0, 256, n)
    slad = HW[SBOX[p ^ klucz]] + szum * rng.standard_normal(n)
    return p, slad

def cpa(p, slad):
    """Korelacyjna analiza mocy: korelacja pomiarów z modelem dla każdej z 256 hipotez klucza."""
    hip = HW[SBOX[p[:, None] ^ np.arange(256)[None, :]]]          # n x 256
    hc = hip - hip.mean(0); sc = slad - slad.mean()
    r = (hc * sc[:, None]).sum(0) / np.sqrt((hc**2).sum(0) * (sc**2).sum())
    return np.argsort(-np.abs(r)), r

for n in (20, 50, 100, 200, 500, 1000):
    trafienia = sum(cpa(*pomiary(n))[0][0] == klucz for _ in range(50))
    print(f"{n:5d} pomiarów (szum 8x większy niż wyciek 1 bitu): bajt klucza odgadnięty w {2 * trafienia:3d}% z 50 prób ataku")

# Atak czasowy na porównanie hasła znak po znaku z wczesnym wyjściem
haslo = "K7#pQ2"
znaki = [chr(c) for c in range(33, 127)]
def czas_porownania(proba):
    t = 0
    for a, b in zip(proba, haslo):
        t += 1
        if a != b: break
    return t * 50e-9 + rng.normal(0, 20e-9)           # 50 ns na znak + szum pomiaru
odgadniete = ""
for poz in range(len(haslo) - 1):
    czasy = {c: np.median([czas_porownania(odgadniete + c + "?" * (len(haslo) - poz - 1)) for _ in range(30)])
             for c in znaki}
    odgadniete += max(czasy, key=czasy.get)
# ostatni znak: czas nie zależy od jego poprawności (porównanie i tak kończy się na nim) — wystarczy 94 prób logowania
odgadniete += next(c for c in znaki if odgadniete + c == haslo)
print(f"atak czasowy odtworzył hasło: {odgadniete!r} po {(len(haslo) - 1) * len(znaki) * 30} pomiarach czasu i {len(znaki)} próbach logowania"
      f" (siłowo: do {len(znaki)**len(haslo):.1e} prób)")
```

Rozszerzenia: zastąp model wagi Hamminga modelem odległości Hamminga (rejestr przed i po zapisie) i sprawdź, co się dzieje, gdy atakujący użyje złego modelu; dodaj maskowanie pierwszego rzędu (losowa maska XOR na wejściu i wyjściu S-boxa) i pokaż, że CPA pierwszego rzędu przestaje działać; przepisz porównanie hasła na wersję o stałym czasie i powtórz atak. Do eksperymentów sprzętowych służy otwarta platforma ChipWhisperer z gotowymi samouczkami w notatnikach Jupyter.

## Zadania

1. Ile hipotez trzeba sprawdzić w ataku CPA na pierwszą rundę AES-128, a ile w ataku siłowym?
2. Atak CPA wymaga 1000 przebiegów. Ile w przybliżeniu przebiegów będzie potrzebnych, jeśli szum pomiaru wzrośnie trzykrotnie?
3. Dlaczego porównanie znacznika MAC przez `memcmp` jest podatne na atak czasowy i jak je poprawić?
4. Na czym polega maskowanie jako ochrona przed analizą mocy?
5. Jak napastnik może użyć zakłócenia zasilania przeciw bezpiecznemu rozruchowi i jak się przed tym bronić?

<details>
<summary>Odpowiedzi</summary>

1. $16 \cdot 256 = 4096$ hipotez (każdy bajt klucza osobno) wobec $2^{128}$
2. Ok. $3^2 \cdot 1000 = 9000$ przebiegów (liczba przebiegów rośnie z kwadratem stosunku szumu do sygnału)
3. `memcmp` kończy się na pierwszym różnym bajcie, więc czas zdradza długość zgodnego prefiksu — atakujący zgaduje znacznik bajt po bajcie; poprawka: porównanie w stałym czasie, np. `diff |= a[i] ^ b[i]` po wszystkich bajtach i sprawdzenie `diff == 0`
4. Każdą wartość pośrednią zależną od klucza dzieli się na losowe udziały (np. $x \oplus m$ i $m$ z nową losową maską w każdym wykonaniu); pobór mocy pojedynczego udziału nie koreluje z wartością, więc atak pierwszego rzędu nie działa (wymaga to łączenia kilku punktów pomiarowych i dużo większej liczby przebiegów)
5. Krótki spadek napięcia w chwili sprawdzania wyniku weryfikacji podpisu może pominąć skok warunkowy i uruchomić niepodpisany kod; obrona: podwójne i odwrócone sprawdzenia, wartości wyniku o dużej odległości Hamminga, losowe opóźnienia, czujniki napięcia i zegara, blokada po wykryciu anomalii
</details>

## Źródła

- [ChipWhisperer — otwarta platforma do analizy mocy i wstrzykiwania błędów](https://github.com/newaetech/chipwhisperer) oraz [samouczki w notatnikach Jupyter](https://github.com/newaetech/chipwhisperer-jupyter)
- [R. Anderson — Security Engineering, wyd. 3](https://www.cl.cam.ac.uk/~rja14/book.html) — rozdziały o emisji (emission security) i ochronie fizycznej
- [MIT 6.858 Computer Systems Security](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014) — ataki kanałami bocznymi
- S. Mangard, E. Oswald, T. Popp — *Power Analysis Attacks: Revealing the Secrets of Smart Cards* (książka płatna)
