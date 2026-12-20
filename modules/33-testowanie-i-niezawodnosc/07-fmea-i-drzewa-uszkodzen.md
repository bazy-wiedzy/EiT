# 33.07 — FMEA i drzewa uszkodzeń

## Po co to jest

Obliczenia niezawodności odpowiadają na pytanie „jak często?”, ale najpierw trzeba wiedzieć „co może pójść źle i z jakim skutkiem?”. Dwie komplementarne metody porządkują to myślenie: **FMEA** (analiza rodzajów i skutków uszkodzeń) idzie od dołu — od każdego elementu do skutków w systemie, a **FTA** (analiza drzewa uszkodzeń) od góry — od niepożądanego zdarzenia do kombinacji przyczyn. Są obowiązkowe w motoryzacji, lotnictwie, medycynie i energetyce, a w każdym poważnym projekcie oszczędzają drogich niespodzianek.

## Teoria w pigułce

### FMEA (FMECA)

- Rodzaje: **projektowa** (DFMEA — elementy, funkcje, interfejsy) i **procesowa** (PFMEA — kroki produkcji); na poziomie systemu, płytki lub elementu.
- Dla każdego elementu i funkcji: **rodzaj uszkodzenia** (zwarcie, przerwa, dryf, zawieszenie, błędna wartość), **przyczyna**, **skutek** lokalny i końcowy, istniejące środki **zapobiegania** i **wykrywania**.
- Ocena (skale 1–10): **S** — waga skutku, **O** — częstość występowania, **D** — wykrywalność (10 = nie do wykrycia przed klientem). Klasycznie **RPN = S·O·D**, ale RPN myli: iloczyn traktuje skale jako równoważne i chowa skutki katastrofalne o rzadkim występowaniu. Nowsza metodyka (AIAG–VDA, 2019) zastępuje RPN **priorytetem działań** (AP: wysoki/średni/niski) z tablicy, w której waga skutku dominuje.
- Wynik: lista działań (zmiana projektu, dodanie diagnostyki, test, kontrola procesu) z odpowiedzialnymi i terminami, potem ponowna ocena.
- **FMEDA** — rozszerzenie ilościowe z intensywnościami uszkodzeń i pokryciem diagnostycznym dla bezpieczeństwa funkcjonalnego ([31.07](../31-elektronika-samochodowa/07-bezpieczenstwo-funkcjonalne-iso26262.md)).

### FTA

- **Zdarzenie szczytowe** (niepożądane, np. „brak hamowania awaryjnego na żądanie”) rozkłada się bramkami logicznymi na zdarzenia pośrednie aż do **zdarzeń podstawowych** (uszkodzenia elementów, błędy ludzkie, zdarzenia zewnętrzne) o znanych prawdopodobieństwach.
- Bramki: **OR** (wystarczy jedno zdarzenie), **AND** (wszystkie naraz), k z n, zakazu (warunek), priorytetowe AND (kolejność) w drzewach dynamicznych.
- **Minimalne zbiory przekrojów** (*minimal cut sets*) — najmniejsze kombinacje zdarzeń podstawowych powodujące zdarzenie szczytowe; zbiór jednoelementowy to **pojedynczy punkt awarii**.
- Prawdopodobieństwo: dokładnie — zasada włączeń i wyłączeń lub diagramy decyzyjne BDD; w przybliżeniu rzadkich zdarzeń — suma prawdopodobieństw przekrojów; Monte Carlo dla drzew złożonych.
- **Miary ważności**: Fussell–Vesely (udział przekrojów zawierających zdarzenie w prawdopodobieństwie szczytowym), Birnbaum (wrażliwość), RAW/RRW — wskazują, gdzie poprawa daje najwięcej.
- Przyczyny wspólne trzeba modelować jawnie (jako osobne zdarzenia podstawowe działające na kilka gałęzi) — inaczej drzewo przeszacowuje korzyść z redundancji ([03](03-niezawodnosc-systemow-i-redundancja.md)).

### Inne metody

**HAZOP** (przemysł procesowy, słowa przewodnie), **ETA** (drzewa zdarzeń — od zdarzenia inicjującego do skutków), **STPA** (analiza oparta na teorii sterowania, dla systemów złożonych i oprogramowania), **analiza przyczyn źródłowych** po awarii (5 × dlaczego, diagram Ishikawy, 8D).

## Przykład rozwiązany

FMEA sterownika napędu, posortowane według RPN: pęknięcie lutu BGA (S7 O4 D8, RPN 224), wyschnięcie kondensatora elektrolitycznego (S5 O6 D7, 210), dryf czujnika temperatury (S8 O3 D6, 144), korozja złącza (S6 O5 D4, 120), przebicie tranzystora mostka (S9 O2 D3, 54), zwarcie kondensatora wejściowego (S6 O3 D2, 36). Przebicie tranzystora ma mały RPN, ale wagę skutku 9 — możliwy dym — więc wymaga działań niezależnie od RPN (w metodzie AP dostałoby wysoki priorytet).

FTA „utrata hamowania awaryjnego”: zdarzenie szczytowe = OR(utrata zasilania $10^{-5}$, błąd wspólnego oprogramowania $5\cdot 10^{-6}$, AND(kanał A, kanał B)), kanał = OR(czujnik $2\cdot 10^{-4}$, MCU $10^{-4}$). Minimalne zbiory przekrojów (6): {zasilanie}, {SW} i cztery pary czujnik/MCU z obu kanałów. Prawdopodobieństwo: przybliżenie rzadkich zdarzeń $1\text{,}5090\cdot 10^{-5}$, dokładnie $1\text{,}5090\cdot 10^{-5}$, Monte Carlo (20 mln prób, 293 zdarzenia) $1\text{,}47\cdot 10^{-5}$. Ważność Fussella–Vesely'ego: zasilanie 66,3%, oprogramowanie 33,1%, każdy element kanałów poniżej 0,5% — redundancja kanałów działa, a poprawiać trzeba wspólne zasilanie i oprogramowanie (pojedyncze punkty awarii).

## Typowe pułapki

- **FMEA robiona na końcu projektu „dla dokumentacji”** — nie wpływa na projekt; ma sens tylko wtedy, gdy wyniki zmieniają decyzje.
- **Ślepe zaufanie RPN** — skutki katastrofalne o małej częstości giną w rankingu.
- **Zbyt ogólne rodzaje uszkodzeń** („układ się psuje”) — nie da się ocenić skutków ani zaplanować wykrywania.
- **Drzewo bez przyczyn wspólnych** — redundancja wygląda na doskonałą, a jedno przepięcie uszkadza oba kanały.
- **Prawdopodobieństwa zdarzeń podstawowych bez okresu ekspozycji** — prawdopodobieństwo uszkodzenia zależy od czasu misji i od tego, czy uszkodzenia są wykrywane i naprawiane.

## Ćwiczenie komputerowe

FMEA posortowana według RPN oraz drzewo uszkodzeń: minimalne zbiory przekrojów, prawdopodobieństwo dokładne, przybliżone i z Monte Carlo, miary ważności:

```python
import itertools
import numpy as np
rng = np.random.default_rng(7)

# --- FMEA: priorytet ryzyka RPN = S × O × D (skale 1–10) ---
fmea = [  # rodzaj uszkodzenia, skutek, S, O, D
    ("zwarcie kondensatora wejściowego", "przepalenie bezpiecznika, brak zasilania", 6, 3, 2),
    ("wyschnięcie kondensatora elektrolitycznego", "tętnienia, restarty po latach", 5, 6, 7),
    ("pęknięcie lutu BGA (cykle termiczne)", "sporadyczne zawieszenia", 7, 4, 8),
    ("przebicie tranzystora mostka", "wyłączenie napędu, możliwy dym", 9, 2, 3),
    ("dryf czujnika temperatury", "przegrzewanie bez alarmu", 8, 3, 6),
    ("uszkodzenie złącza (korozja)", "utrata komunikacji", 6, 5, 4),
]
print("FMEA posortowane według RPN:")
for r in sorted(fmea, key=lambda r: -r[2]*r[3]*r[4]):
    print(f"  RPN {r[2]*r[3]*r[4]:4d} (S{r[2]} O{r[3]} D{r[4]})  {r[0]}: {r[1]}")
print("uwaga: przebicie tranzystora ma mały RPN, ale S = 9 — wysoka waga skutku wymaga działań niezależnie od RPN")

# --- FTA: zdarzenie szczytowe = utrata hamowania awaryjnego ---
# Szczyt = OR(utrata zasilania, AND(kanał A, kanał B), oprogramowanie wspólne)
p = {"zasilanie": 1e-5, "czujnik_A": 2e-4, "MCU_A": 1e-4, "czujnik_B": 2e-4, "MCU_B": 1e-4, "SW": 5e-6}
# kanał A = OR(czujnik_A, MCU_A); kanał B = OR(czujnik_B, MCU_B)
ciecia = [{"zasilanie"}, {"SW"}] + [{a, b} for a in ("czujnik_A", "MCU_A") for b in ("czujnik_B", "MCU_B")]
print(f"\nminimalne zbiory przekrojów ({len(ciecia)}): " + ", ".join("·".join(sorted(c)) for c in ciecia))
P_cut = [np.prod([p[e] for e in c]) for c in ciecia]
print(f"przybliżenie rzadkich zdarzeń: P(szczyt) ≈ Σ P(przekrojów) = {sum(P_cut):.4e}")
# Dokładnie: zasada włączeń i wyłączeń
dokl = 0.0
for k in range(1, len(ciecia) + 1):
    for komb in itertools.combinations(ciecia, k):
        zd = set().union(*komb)
        dokl += (-1)**(k + 1)*np.prod([p[e] for e in zd])
print(f"dokładnie (włączenia–wyłączenia): {dokl:.4e}")
# Monte Carlo
N, trafienia = 4_000_000, 0
for _ in range(5):                                         # 5 porcji po 4 mln prób
    st = {e: rng.random(N) < pe for e, pe in p.items()}
    kA = st["czujnik_A"] | st["MCU_A"]; kB = st["czujnik_B"] | st["MCU_B"]
    trafienia += np.sum(st["zasilanie"] | st["SW"] | (kA & kB))
print(f"Monte Carlo ({5*N} prób, {trafienia} zdarzeń): {trafienia/(5*N):.2e}")
# Znaczenie (Fussell–Vesely): udział przekrojów zawierających zdarzenie
for e in p:
    fv = sum(Pc for c, Pc in zip(ciecia, P_cut) if e in c)/sum(P_cut)
    print(f"  ważność Fussella–Vesely'ego {e:10s}: {fv*100:5.1f} %")
```

Rozszerzenia: dodaj przyczynę wspólną (przepięcie $10^{-5}$ uszkadzające oba MCU) i sprawdź, jak zmienia się ranking ważności; zaimplementuj tablicę priorytetu działań (AP) zamiast RPN; zbuduj drzewo dla zasilacza redundantnego 1 z 2 z przełącznikiem i porównaj z obliczeniami z [03](03-niezawodnosc-systemow-i-redundancja.md).

## Zadania

1. Oblicz RPN dla S = 8, O = 2, D = 9. Czy sam RPN jest dobrą podstawą decyzji?
2. Zdarzenie szczytowe = OR(A, AND(B, C)), $P(A) = 10^{-4}$, $P(B) = P(C) = 10^{-2}$. Oblicz prawdopodobieństwo (przybliżenie rzadkich zdarzeń).
3. Co to jest minimalny zbiór przekrojów i co oznacza zbiór jednoelementowy?
4. Czym różni się FMEA od FTA?
5. Dlaczego w drzewie z redundancją trzeba jawnie modelować przyczyny wspólne?

<details>
<summary>Odpowiedzi</summary>

1. RPN = 144 — średni; ale S = 8 (poważny skutek) i D = 9 (praktycznie niewykrywalne) wskazują na pilną potrzebę lepszego wykrywania, czego sam iloczyn nie pokazuje
2. $10^{-4} + 10^{-2}\cdot 10^{-2} = 2\cdot 10^{-4}$
3. Najmniejsza kombinacja zdarzeń podstawowych, której jednoczesne wystąpienie wywołuje zdarzenie szczytowe (usunięcie dowolnego elementu zbioru sprawia, że przestaje wystarczać); zbiór jednoelementowy to pojedynczy punkt awarii
4. FMEA jest indukcyjna (od dołu): dla każdego elementu i rodzaju uszkodzenia ustala skutki; FTA jest dedukcyjna (od góry): od jednego niepożądanego zdarzenia szuka kombinacji przyczyn i liczy jego prawdopodobieństwo
5. Bo bramka AND mnoży prawdopodobieństwa przy założeniu niezależności; wspólna przyczyna uszkadza oba kanały naraz i tworzy przekrój jednoelementowy, który zwykle dominuje wynik
</details>

## Źródła

- [NASA — Fault Tree Handbook with Aerospace Applications (PDF)](https://extapps.ksc.nasa.gov/reliability/Documents/Fault_Tree_Handbook_with_Aerospace_Applications_August_2002.pdf)
- [NIST/SEMATECH e-Handbook — 8.1.8 (modele „od dołu”, konkurujące ryzyka)](https://itl.nist.gov/div898/handbook/apr/apr_d.htm)
- [31.07 Bezpieczeństwo funkcjonalne ISO 26262](../31-elektronika-samochodowa/07-bezpieczenstwo-funkcjonalne-iso26262.md) — FMEDA i metryki sprzętowe
