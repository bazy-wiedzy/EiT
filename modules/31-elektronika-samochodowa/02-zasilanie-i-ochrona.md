# 31.02 — Zasilanie i ochrona: impulsy zakłóceniowe, zrzut obciążenia, odwrotna polaryzacja

## Po co to jest

Instalacja elektryczna samochodu to jedno z najtrudniejszych środowisk dla elektroniki: napięcie spada do kilku woltów przy rozruchu zimnego silnika, rośnie do 24 V przy rozruchu „z kabli” z pojazdu ciężarowego, a przy odłączeniu akumulatora podczas ładowania alternator generuje impuls o amplitudzie ok. 100 V trwający setki milisekund. Do tego impulsy od przełączanych indukcyjności (cewki, silniki) i możliwość podłączenia akumulatora odwrotnie. Wejście zasilania każdego sterownika musi to wszystko przetrwać i dalej działać — to temat, który odróżnia projekt samochodowy od laboratoryjnego.

## Teoria w pigułce

### Normy i impulsy

- **ISO 16750-2** — obciążenia elektryczne: zakresy napięć pracy, spadki przy rozruchu (profil rozruchu: spadek do ok. 3–6 V na kilkadziesiąt ms i dłuższe obniżenie), przepięcie długotrwałe, odwrotna polaryzacja, przerwy w zasilaniu, nałożone tętnienia AC i **zrzut obciążenia** (test A — bez tłumienia, test B — z centralnym ograniczeniem w alternatorze; dawniej impulsy 5a i 5b z ISO 7637-2).
- **ISO 7637-2** — szybkie impulsy przewodzone: impuls 1 (odłączenie indukcyjności równoległej, ujemny, do ok. −150 V w instalacji 12 V), 2a (nagłe przerwanie prądu w wiązce, dodatni), 3a/3b (serie szybkich szpilek od przełączania), 2b (wybieg silnika po wyłączeniu zapłonu).
- Wymagania producentów (np. LV 124, LV 148 dla 48 V) uzupełniają normy o testy mikroprzerw, zwarć i spadków.
- Klasy funkcjonalne (stan A–E): czy urządzenie ma działać normalnie podczas impulsu, czy może się zresetować, byle wróciło do pracy.

### Zrzut obciążenia

Alternator ładuje akumulator dużym prądem; gdy połączenie z akumulatorem zostanie przerwane (luźny zacisk), regulator nie zdąży zmniejszyć wzbudzenia, a energia magnetyczna maszyny wytwarza przepięcie. Model testu A dla 12 V: napięcie szczytowe $U_s$ = 79–101 V, rezystancja wewnętrzna $R_i$ = 0,5–4 Ω, czas trwania $t_d$ = 40–400 ms. Energia możliwa do wydzielenia w ograniczniku sięga setek dżuli — pojedyncza dioda TVS jej nie pochłonie. Rozwiązania:

1. **Centralne ograniczenie** w alternatorze (test B) — napięcie ograniczone do ok. 35 V (12 V) lub 58 V (instalacje 24/28 V); sterowniki muszą wtedy znieść tylko to.
2. **Odłączenie lub ograniczenie** w sterowniku: kontroler idealnej diody lub ogranicznik przepięć (*surge stopper*) z tranzystorem MOSFET, który przy przepięciu wyłącza się lub pracuje liniowo, utrzymując napięcie za sobą; elementy za nim muszą mieć zapas napięciowy.
3. **TVS** dla krótkich impulsów ISO 7637 i resztek po ograniczeniu.

### Dobór TVS

- Napięcie pracy (*stand-off*) $V_{RWM}$ powyżej najwyższego napięcia ciągłego (w 12 V: przepięcie długotrwałe i rozruch z 24 V przez 60 s — więc ok. 24–26 V, inaczej TVS przegrzeje się w czasie „jump startu”).
- Napięcie ograniczania $V_C$ przy prądzie impulsu poniżej napięcia dopuszczalnego elementów za TVS.
- Moc/energia impulsowa dla kształtu impulsu (karty podają dla 10/1000 µs; dla długich impulsów dopuszczalna moc maleje).
- Dwukierunkowy TVS lub para — gdy trzeba też ograniczać impulsy ujemne (impuls 1) przy jednoczesnej ochronie przed odwrotną polaryzacją.

### Odwrotna polaryzacja

| Rozwiązanie | Straty przy 5 A | Uwagi |
|---|---|---|
| Dioda szeregowa krzemowa | ok. 4 W | proste, duży spadek napięcia, pogarsza pracę przy rozruchu |
| Dioda Schottky'ego | ok. 2,25 W | mniejszy spadek, większy prąd wsteczny w wysokiej temperaturze |
| P-MOSFET (bramka do masy) | ok. 0,25 W | tranzystor przewodzi przy właściwej polaryzacji |
| Idealna dioda: N-MOSFET + kontroler | ok. 0,075 W | najmniejsze straty, blokuje też prąd wsteczny przy zaniku zasilania, często z funkcją odłączania przy przepięciu |

Ochrona musi wytrzymać odwrotne napięcie (np. −14 V przez minutę) bez uszkodzenia, a za nią elementy nie mogą „zobaczyć” ujemnego napięcia.

### Spadki przy rozruchu i przerwy

Systemy start-stop powodują spadki napięcia przy każdym ponownym uruchomieniu silnika. Rozwiązania: przetwornica podwyższająco-obniżająca na wejściu (pracuje od 3–4 V), kondensator podtrzymujący za idealną diodą (blokuje oddawanie energii do instalacji), wyłączanie nieistotnych odbiorników na czas spadku.

### EMC

Pojazd wymaga emisji poniżej granic CISPR 25 (ochrona odbiorników radiowych w samym pojeździe) i odporności (ISO 11452 — pola promieniowane, prądy wstrzykiwane BCI), ESD według ISO 10605 ([16.07](../16-pcb-emc-konstrukcja/07-filtracja-ekranowanie-esd.md)). Na wejściu zasilania stosuje się filtr π z dławikiem i kondensatorami, a przetwornice z rozpraszaniem widma.

## Przykład rozwiązany

Zrzut obciążenia bez tłumienia, TVS o napięciu przebicia 26 V i rezystancji dynamicznej 0,05 Ω (model odcinkowo-liniowy):

| $U_s$, $R_i$, $t_d$ | Napięcie na TVS | Prąd szczytowy | Energia w TVS |
|---|---|---|---|
| 101 V, 0,5 Ω, 400 ms | 34,0 V | 160,9 A | 602,4 J |
| 87 V, 1 Ω, 200 ms | 29,5 V | 71,0 A | 116,5 J |
| 79 V, 4 Ω, 40 ms | 26,8 V | 16,4 A | 4,9 J |

Nawet łagodny przypadek to energia porównywalna z możliwościami dużych diod TVS do zastosowań samochodowych, a najostrzejszy jest dla pojedynczego elementu nierealny — stąd centralne ograniczenie lub odłączanie wejścia tranzystorem.

Ochrona przed odwrotną polaryzacją przy 5 A: dioda krzemowa 4,000 W strat, Schottky 2,250 W, P-MOSFET 10 mΩ 0,250 W, idealna dioda z N-MOSFET 3 mΩ 0,075 W.

Podtrzymanie przez spadek przy rozruchu: odbiór 1 A przez 50 ms przy dopuszczalnym spadku z 12 V do 6 V wymaga $C = I t/\Delta U = 8\text{,}3$ mF — w praktyce taniej jest użyć przetwornicy pracującej od niskiego napięcia.

## Typowe pułapki

- **TVS dobrany tylko do zrzutu obciążenia, z napięciem pracy poniżej 24 V** — ginie przy rozruchu z pojazdu ciężarowego.
- **Kondensator podtrzymujący bez blokady prądu wstecznego** — oddaje energię do instalacji podczas spadku zamiast do sterownika.
- **Zapominanie o impulsach ujemnych** — elementy za ochroną przed odwrotną polaryzacją dostają −150 V z impulsu 1, jeśli nie ma ograniczenia.
- **Testy tylko przy 25 °C** — prąd wsteczny diod Schottky'ego i rezystancja MOSFET-ów rosną w 125 °C.
- **Mierzenie impulsów bez sond o odpowiednim pasmie i zakresie** — szpilki impulsów 3a/3b trwają nanosekundy.

## Ćwiczenie komputerowe

Symulacja zrzutu obciążenia ograniczanego diodą TVS, straty różnych zabezpieczeń przed odwrotną polaryzacją i pojemność podtrzymująca:

```python
import numpy as np

# Zrzut obciążenia (load dump) wg ISO 16750-2, test A, instalacja 12 V: Us = 79–101 V, Ri = 0,5–4 Ω, td = 40–400 ms
UA = 13.5
def zrzut(Us, Ri, td, Vbr=26.0, Rd=0.05, dt=1e-5):
    """Źródło: UA + Us·exp(−t/τ) za rezystancją Ri; TVS: V = Vbr + Rd·I powyżej Vbr (model odcinkowo-liniowy)."""
    tau = td / np.log(10)                               # spadek do 10 % Us po czasie td
    t = np.arange(0, 3*td, dt)
    Uoc = UA + Us*np.exp(-t/tau)
    I = np.where(Uoc > Vbr, (Uoc - Vbr)/(Ri + Rd), 0.0)
    V = np.where(Uoc > Vbr, Vbr + Rd*I, Uoc)
    E = np.sum(V*I)*dt
    return V.max(), I.max(), E
print("bez tłumika: Us [V], Ri [Ω], td [ms] -> napięcie na TVS, prąd szczytowy, energia w TVS")
for Us, Ri, td in [(101, 0.5, 400), (87, 1.0, 200), (79, 4.0, 40)]:
    V, I, E = zrzut(Us, Ri, td*1e-3)
    print(f"  {Us:3d} V, {Ri:3.1f} Ω, {td:3d} ms: {V:5.1f} V, {I:6.1f} A, {E:7.1f} J")
# z centralnym tłumikiem alternatora (test B): napięcie ograniczone do ok. 35 V
print("napięcie robocze TVS musi być > 24 V (rozruch z pomocą, 'jump start' 24 V przez 60 s), "
      "a napięcie ograniczania < napięcia dopuszczalnego układów za nim")

# Ochrona przed odwrotną polaryzacją: straty przy 5 A
I = 5.0
for nazwa, P in [("dioda krzemowa (0,8 V)", 0.8*I), ("dioda Schottky'ego (0,45 V)", 0.45*I),
                 ("P-MOSFET, R_DS(on) = 10 mΩ", I**2*0.010), ("idealna dioda: N-MOSFET 3 mΩ + sterownik", I**2*0.003)]:
    print(f"{nazwa:42s}: {P:6.3f} W")

# Spadek napięcia przy rozruchu zimnego silnika: kondensator podtrzymujący dla 1 A przez 50 ms, z 12 V do 6 V
I, t, dU = 1.0, 0.050, 12.0 - 6.0
print(f"pojemność podtrzymująca: {I*t/dU*1e3:.1f} mF (lub przetwornica podwyższająca na wejściu)")
```

Rozszerzenia: dodaj idealną diodę z funkcją odłączania przy 35 V i policz energię w tranzystorze; zamodeluj impuls 1 z ISO 7637-2 (−150 V, 10 Ω, 2 ms) i dobierz TVS dwukierunkowy; zasymuluj profil rozruchu z ISO 16750-2 i sprawdź, czy przetwornica z minimalnym napięciem wejściowym 4 V utrzyma wyjście 5 V.

## Zadania

1. Dlaczego napięcie pracy TVS na wejściu sterownika 12 V wybiera się powyżej 24 V?
2. Zrzut obciążenia ograniczony centralnie do 35 V. Jakie napięcie znamionowe powinny mieć kondensatory wejściowe sterownika?
3. Policz straty diody Schottky'ego o spadku 0,5 V i idealnej diody 5 mΩ przy 10 A.
4. Co oznacza klasa funkcjonalna „C” w testach impulsowych (w uproszczeniu)?
5. Dlaczego idealna dioda jest lepsza od P-MOSFET-a przy zaniku zasilania?

<details>
<summary>Odpowiedzi</summary>

1. Instalacja musi znieść rozruch z pojazdu z instalacją 24 V (ok. 24 V przez 60 s) oraz przepięcie długotrwałe; TVS przewodzący przy takim napięciu przegrzałby się i uszkodził
2. Co najmniej 50 V (zapas ponad 35 V i szpilki impulsów)
3. Schottky: 5 W; idealna dioda: $10^2\cdot 0\text{,}005 = 0\text{,}5$ W
4. Urządzenie może przestać działać podczas impulsu, ale po jego ustąpieniu samo wraca do normalnej pracy (bez interwencji)
5. Kontroler idealnej diody wykrywa prąd wsteczny i szybko wyłącza tranzystor, więc kondensatory za nim nie rozładowują się do instalacji (podtrzymanie zasilania); P-MOSFET przewodzi w obu kierunkach, dopóki napięcie bramki go włącza
</details>

## Źródła

- [TI SNOAAA1 — Protection against unsuppressed load dump using LM74930-Q1 (PDF)](https://ti.com/lit/pdf/snoaaa1)
- [TI TIDUC41 — Automotive 12- and 24-V battery input protection reference design (PDF)](https://ti.com/lit/pdf/tiduc41)
- [MCC — Quick guide on automotive load dump protection, ISO 16750-2 (PDF)](https://solutions.mccsemi.com/hubfs/AN0005%20Load%20Dump%20Part%201%20PDF%20June%202026_v002.pdf)
- [15.01 Zasilacze liniowe i LDO](../15-energoelektronika-zasilanie/01-zasilacze-liniowe-i-ldo.md)
- [16.07 Filtracja, ekranowanie, ESD](../16-pcb-emc-konstrukcja/07-filtracja-ekranowanie-esd.md)
