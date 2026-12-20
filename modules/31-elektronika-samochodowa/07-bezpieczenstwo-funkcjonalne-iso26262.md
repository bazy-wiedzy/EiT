# 31.07 — Bezpieczeństwo funkcjonalne ISO 26262

## Po co to jest

Gdy elektronika hamuje, skręca i przyspiesza samochód, jej awaria może kogoś zabić. **Bezpieczeństwo funkcjonalne** to dziedzina, która odpowiada na pytanie: jak bardzo system musi być niezawodny i jak to udowodnić? Norma **ISO 26262** (adaptacja IEC 61508 dla pojazdów drogowych) definiuje proces od analizy zagrożeń, przez wymagania i architekturę z mechanizmami wykrywania uszkodzeń, po ilościową ocenę sprzętu. Bez niej nie sprzeda się sterownika do żadnego producenta samochodów — a te same idee działają w medycynie (IEC 62304), kolejnictwie (EN 50128/50129), lotnictwie (DO-178C/DO-254) i automatyce (IEC 61508, ISO 13849).

## Teoria w pigułce

### Pojęcia

- **Bezpieczeństwo funkcjonalne** — brak nieakceptowalnego ryzyka wynikającego z wadliwego działania systemów E/E. Nie obejmuje zagrożeń przy poprawnym działaniu (to **SOTIF**, ISO 21448 — np. kamera nie rozpoznaje pieszego w oślepiającym słońcu) ani ataków (cyberbezpieczeństwo, ISO/SAE 21434).
- **Uszkodzenia losowe sprzętu** — statystyczne (intensywność w FIT: 1 FIT = 1 uszkodzenie na $10^9$ godzin); ogranicza się je diagnostyką i redundancją oraz ocenia ilościowo.
- **Błędy systematyczne** — w specyfikacji, projekcie, oprogramowaniu; ogranicza się je procesem (wymagania, przeglądy, standardy kodowania jak MISRA C, testy z pokryciem, niezależna weryfikacja).

### Cykl życia (V-model)

Definicja elementu (*item*) → **HARA** (analiza zagrożeń i ocena ryzyka) → cele bezpieczeństwa z ASIL → koncepcja bezpieczeństwa funkcjonalnego → techniczna koncepcja bezpieczeństwa → projekt sprzętu (część 5) i oprogramowania (część 6) → integracja i testy → walidacja → produkcja i eksploatacja. Do tego zarządzanie bezpieczeństwem, przypadek bezpieczeństwa (*safety case*) i ocena przez niezależnego audytora.

### HARA i ASIL

Każde zdarzenie niebezpieczne (wadliwe działanie w konkretnej sytuacji jazdy) ocenia się w trzech wymiarach:

- **S** (*severity*) — skutki: S0 brak obrażeń, S1 lekkie, S2 ciężkie, S3 zagrażające życiu lub śmiertelne.
- **E** (*exposure*) — jak często występuje sytuacja: E0 praktycznie nigdy … E4 wysokie prawdopodobieństwo (np. > 10% czasu jazdy).
- **C** (*controllability*) — czy kierowca lub inni uczestnicy mogą uniknąć szkody: C0 kontrolowalne ogólnie, C1 łatwo (≥ 99% kierowców), C2 zwykle (≥ 90%), C3 trudno lub wcale.

Tablica ASIL odpowiada regule sumy (gdy żadna z wartości nie jest zerem): $S + E + C = 10$ → ASIL D, 9 → C, 8 → B, 7 → A, mniej → QM (zarządzanie jakością, bez dodatkowych wymagań bezpieczeństwa). ASIL D oznacza najostrzejsze wymagania procesu i sprzętu.

**Dekompozycja ASIL**: wymaganie ASIL D można zrealizować dwoma **niezależnymi** kanałami, np. ASIL B(D) + ASIL B(D) albo C(D) + A(D) — pod warunkiem wykazania braku uszkodzeń o wspólnej przyczynie.

### Mechanizmy bezpieczeństwa

- Mikrokontroler: rdzenie **lockstep** (dwa rdzenie wykonują to samo, porównanie wyników co takt), ECC w pamięciach, testy BIST przy starcie, nadzór zegara i napięć, MPU z izolacją zadań o różnym ASIL.
- Układ: zewnętrzny **watchdog z oknem** lub nadzór Q&A (zadawanie pytań procesorowi), układ zasilania z niezależnym nadzorem (*system basis chip*), drugi kanał pomiaru (czujniki redundantne lub o przeciwnych charakterystykach), odczyt zwrotny wyjść.
- Oprogramowanie: kontrola przepływu programu, ochrona danych (CRC, kopie odwrócone), **E2E** (end-to-end protection w AUTOSAR: CRC, licznik, identyfikator danych w każdej ramce — wykrywa przekłamanie, utratę, powtórzenie i opóźnienie komunikatów).
- **Stan bezpieczny**: odłączenie (fail-safe, np. wyłączenie wspomagania) lub dalsze działanie w trybie ograniczonym (fail-operational — konieczne przy jeździe automatycznej, gdzie kierowca nie przejmie natychmiast). **FTTI** (*fault tolerant time interval*) — czas od uszkodzenia do zdarzenia niebezpiecznego; wykrycie i reakcja muszą się w nim zmieścić.

### Metryki sprzętowe (ISO 26262-5)

Z analizy FMEDA (rodzaje uszkodzeń każdego elementu, ich udział, pokrycie diagnostyczne DC mechanizmów):

- **SPFM** (*single-point fault metric*) — jaka część uszkodzeń istotnych dla bezpieczeństwa nie jest uszkodzeniem pojedynczym ani resztkowym (niewykrytym): $\text{SPFM} = 1 - \sum\lambda_{SPF,RF}/\sum\lambda$.
- **LFM** (*latent fault metric*) — jaka część pozostałych uszkodzeń nie jest ukryta (wykrywana przed wystąpieniem drugiego uszkodzenia): $\text{LFM} = 1 - \sum\lambda_{MPF,latent}/\sum(\lambda - \lambda_{SPF,RF})$.
- **PMHF** — prawdopodobieństwo naruszenia celu bezpieczeństwa przez uszkodzenia losowe na godzinę.

| | ASIL B | ASIL C | ASIL D |
|---|---|---|---|
| SPFM | ≥ 90% | ≥ 97% | ≥ 99% |
| LFM | ≥ 60% | ≥ 80% | ≥ 90% |
| PMHF | < 100 FIT | < 100 FIT | < 10 FIT |

## Przykład rozwiązany

HARA (wartości przykładowe — w praktyce uzasadnia się je statystykami i ekspertyzą):

| Zdarzenie niebezpieczne | S | E | C | ASIL |
|---|---|---|---|---|
| niezamierzone hamowanie awaryjne na autostradzie | 3 | 4 | 3 | D |
| brak wspomagania kierownicy przy parkowaniu | 1 | 4 | 1 | QM |
| niezamierzone przyspieszenie przy ruszaniu w korku | 2 | 4 | 2 | B |
| utrata świateł mijania nocą poza miastem | 3 | 3 | 2 | B |
| błędny odczyt prędkości na desce rozdzielczej | 1 | 4 | 1 | QM |
| niezamierzone otwarcie drzwi kierowcy podczas jazdy | 3 | 3 | 3 | C |

Uproszczona FMEDA sterownika (mikrokontroler lockstep z ECC 300 FIT, pamięć z ECC 50 FIT, redundantny czujnik prądu 40 FIT, sterownik bramek 30 FIT, zasilacz z nadzorem 60 FIT, elementy bierne i złącza 120 FIT, z udziałami istotnymi dla bezpieczeństwa i pokryciem diagnostycznym): $\lambda$ istotne = 331 FIT, SPFM = 95,70%, LFM = 85,19%, PMHF ≈ 14,27 FIT. Spełnia ASIL B, nie spełnia C (SPFM < 97%) ani D. Największy udział w uszkodzeniach resztkowych mają elementy bierne i złącza (9,60 FIT przy DC 60%) — poprawa ich diagnostyki (np. pomiar zwrotny, nadzór zwarć) daje więcej niż dalsze ulepszanie mikrokontrolera (1,80 FIT).

## Typowe pułapki

- **Zaniżanie S, E, C „żeby wyszedł niższy ASIL”** — audyt to wychwyci, a koszt ponownego projektu jest ogromny.
- **Dekompozycja bez niezależności** — dwa kanały z tego samego zasilania, zegara lub kodu to w praktyce jeden kanał.
- **Mechanizm bezpieczeństwa wolniejszy niż FTTI** — wykrycie uszkodzenia po zdarzeniu niebezpiecznym nic nie daje.
- **Pominięcie uszkodzeń ukrytych** — redundancja, w której jeden kanał po cichu przestał działać, daje fałszywe poczucie bezpieczeństwa (stąd LFM i testy okresowe).
- **Bezpieczeństwo jako dokument na końcu projektu** — wymagania bezpieczeństwa muszą kształtować architekturę od początku.

## Ćwiczenie komputerowe

Wyznaczanie ASIL z S, E, C oraz uproszczona FMEDA z metrykami SPFM, LFM i PMHF:

```python
# ASIL z oceny ryzyka: S (0–3), E (0–4), C (0–3); dowolne zero -> QM; suma 10 -> D, 9 -> C, 8 -> B, 7 -> A, mniej -> QM
def asil(S, E, C):
    if 0 in (S, E, C):
        return "QM"
    return {10: "D", 9: "C", 8: "B", 7: "A"}.get(S + E + C, "QM")
zdarzenia = [
    ("niezamierzone hamowanie awaryjne na autostradzie", 3, 4, 3),
    ("brak wspomagania kierownicy przy parkowaniu", 1, 4, 1),
    ("niezamierzone przyspieszenie przy ruszaniu w korku", 2, 4, 2),
    ("utrata świateł mijania nocą poza miastem", 3, 3, 2),
    ("błędny odczyt prędkości na desce rozdzielczej", 1, 4, 1),
    ("niezamierzone otwarcie drzwi kierowcy podczas jazdy", 3, 3, 3),
]
for opis, S, E, C in zdarzenia:
    print(f"S{S} E{E} C{C} -> ASIL {asil(S, E, C):2s}  {opis}")

# FMEDA (uproszczona): intensywności uszkodzeń [FIT], udział uszkodzeń naruszających cel bezpieczeństwa,
# pokrycie diagnostyczne mechanizmu bezpieczeństwa (DC) dla uszkodzeń pojedynczych i ukrytych
elementy = [  # nazwa, λ [FIT], udział istotny dla bezpieczeństwa, DC_SPF, DC_latent
    ("mikrokontroler (rdzenie lockstep, ECC)", 300, 0.6, 0.99, 0.90),
    ("pamięć zewnętrzna z ECC",                 50, 0.8, 0.99, 0.90),
    ("czujnik prądu (redundantny)",             40, 0.9, 0.97, 0.80),
    ("sterownik bramek mostka",                 30, 0.7, 0.95, 0.60),
    ("zasilacz z nadzorem napięć",              60, 0.5, 0.99, 0.90),
    ("rezystory, kondensatory, złącza",        120, 0.2, 0.60, 0.50),
]
lam = sum(e[1]*e[2] for e in elementy)                         # λ istotne dla bezpieczeństwa
lam_spf_rf = sum(e[1]*e[2]*(1 - e[3]) for e in elementy)        # resztkowe (niewykryte) uszkodzenia pojedyncze
lam_mpf = sum(e[1]*e[2]*e[3] for e in elementy)                 # wykryte -> potencjalne wielokrotne
lam_latent = sum(e[1]*e[2]*e[3]*(1 - e[4]) for e in elementy)   # ukryte (niewykryte w nadzorze uszkodzeń wielokrotnych)
SPFM = 1 - lam_spf_rf/lam
LFM = 1 - lam_latent/(lam - lam_spf_rf)
PMHF = lam_spf_rf + lam_latent*lam_mpf*1e-9*5000/2              # uproszczony udział uszkodzeń podwójnych, 5000 h życia
print(f"\nλ istotne = {lam:.0f} FIT, SPFM = {SPFM*100:.2f} %, LFM = {LFM*100:.2f} %, PMHF ≈ {PMHF:.2f} FIT")
cele = {"B": (0.90, 0.60, 100), "C": (0.97, 0.80, 100), "D": (0.99, 0.90, 10)}
for a, (s, l, p) in cele.items():
    ok = SPFM >= s and LFM >= l and PMHF < p
    print(f"ASIL {a}: wymaga SPFM ≥ {s*100:.0f} %, LFM ≥ {l*100:.0f} %, PMHF < {p} FIT -> {'spełnia' if ok else 'nie spełnia'}")
# Co najbardziej psuje wynik?
for e in sorted(elementy, key=lambda e: -e[1]*e[2]*(1 - e[3])):
    print(f"  udział w uszkodzeniach resztkowych: {e[0]:40s} {e[1]*e[2]*(1 - e[3]):6.2f} FIT")
```

Rozszerzenia: popraw DC elementów biernych do 90% i sprawdź, czy osiągniesz ASIL C; dodaj drugi, niezależny kanał (dekompozycja) i policz PMHF uwzględniając uszkodzenia podwójne; zbuduj prosty generator ramek E2E (CRC-8, licznik 4-bitowy) i sprawdź, które błędy komunikacji wykrywa.

## Zadania

1. Zdarzenie ma S3, E2, C3. Jaki ASIL?
2. Czym różni się ISO 26262 od ISO 21448 (SOTIF)?
3. Element o intensywności 200 FIT ma 70% uszkodzeń istotnych dla bezpieczeństwa i mechanizm z DC 95%. Ile FIT uszkodzeń resztkowych wnosi?
4. Co oznacza zapis ASIL B(D)?
5. Dlaczego rdzenie lockstep nie chronią przed błędem w oprogramowaniu?

<details>
<summary>Odpowiedzi</summary>

1. Suma 8 → ASIL B
2. ISO 26262 dotyczy zagrożeń od wadliwego działania (uszkodzeń i błędów) systemów E/E; SOTIF dotyczy zagrożeń przy działaniu zgodnym ze specyfikacją, ale niewystarczającym (ograniczenia czujników, algorytmów, przewidywalne niewłaściwe użycie)
3. $200\cdot 0\text{,}7\cdot 0\text{,}05 = 7$ FIT
4. Wymaganie pierwotnie ASIL D zrealizowane po dekompozycji przez element rozwijany według wymagań ASIL B; litera w nawiasie przypomina o pierwotnym celu (m.in. dla wymagań integracji i niezależności)
5. Oba rdzenie wykonują ten sam kod na tych samych danych — błąd systematyczny daje identyczny (błędny) wynik w obu i porównanie go nie wykryje; lockstep wykrywa uszkodzenia losowe sprzętu
</details>

## Źródła

- [arXiv 1804.04349 — On the application of ISO 26262 in control design for automated vehicles](https://arxiv.org/pdf/1804.04349)
- [Renesas — Functional safety support: hardware architectural metrics](https://www.renesas.com/en/blogs/renesas-functional-safety-support-automotive-2-customizable-option-precise-safety-analysis)
- [Battery Design — BMS hardware architectural metrics (SPFM, LFM, PMHF)](https://www.batterydesign.net/battery-management-system/functional-safety/bms-hardware-architectural-metrics-spfm-lfm-pmhf/)
- [Infineon — AURIX MCU FMEDA (baza wiedzy)](https://community.infineon.com/t5/Knowledge-Base-Articles/AURIX-MCU-FMEDA-KBA236341/ta-p/372906)
- [26.08 Aktualizacje i niezawodność](../26-rtos-i-embedded-linux/08-aktualizacje-i-niezawodnosc.md)
