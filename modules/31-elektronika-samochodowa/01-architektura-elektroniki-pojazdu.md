# 31.01 — Architektura elektroniki pojazdu: sterowniki, domeny, strefy, 12 i 48 V

## Po co to jest

Współczesny samochód ma od kilkudziesięciu do ponad stu sterowników (ECU), kilka kilometrów przewodów ważących kilkadziesiąt kilogramów i oprogramowanie liczone w setkach milionów linii kodu. Elektronika i oprogramowanie stanowią coraz większą część kosztu i decydują o funkcjach pojazdu. Ten temat pokazuje, jak organizuje się tę złożoność: od pojedynczych sterowników, przez architekturę domenową, do strefowej z komputerem centralnym — oraz dlaczego pojawia się instalacja 48 V.

## Teoria w pigułce

### Sterownik (ECU)

Mikrokontroler (często wielordzeniowy, z rdzeniami lockstep do zastosowań bezpieczeństwa), zasilacz z nadzorem, wejścia czujników, sterowniki wyjść (klucze high-side z diagnostyką, mostki H, sterowniki bramek), nadajniki-odbiorniki magistral. Wymagania środowiskowe: temperatura od −40 °C do 85–150 °C (zależnie od miejsca montażu), wibracje, wilgoć, EMC, kwalifikacja komponentów AEC-Q100 (układy scalone), AEC-Q101 (półprzewodniki dyskretne), AEC-Q200 (elementy bierne), żywotność 15 lat i więcej.

### Ewolucja architektury

1. **Rozproszona** — jedna funkcja, jeden sterownik, magistrale CAN łączone bramą. Prosta organizacyjnie, ale liczba ECU i przewodów rosła lawinowo.
2. **Domenowa** — sterowniki domen (napęd, podwozie, nadwozie, informacja i rozrywka, ADAS) z szybszym szkieletem (Ethernet) między domenami. Przewody nadal biegną od czujników do sterownika „swojej” domeny, często przez cały pojazd.
3. **Strefowa** — sterowniki stref (np. przód-lewo, przód-prawo, tył) zbierają sygnały i zasilają odbiorniki z **najbliższego** otoczenia niezależnie od funkcji, a logikę wykonuje **komputer centralny** (lub kilka) połączony szkieletem Ethernet. Mniej przewodów, mniej rodzajów sterowników, a funkcje są oprogramowaniem.
4. **Pojazd definiowany programowo** (SDV) — oddzielenie oprogramowania od sprzętu, usługi (SOA, SOME/IP, DDS), aktualizacje zdalne funkcji przez cały cykl życia, hipernadzorcy i kontenery na komputerze centralnym ([06](06-autosar-i-diagnostyka-uds.md)).

### Sieci w pojeździe

| Sieć | Szybkość | Zastosowanie |
|---|---|---|
| LIN | do 20 kb/s | przełączniki, siłowniki, oświetlenie wnętrza |
| SENT, PSI5 | kilkadziesiąt–kilkaset kb/s | czujniki (ciśnienie, położenie, poduszki powietrzne) |
| CAN CC / CAN FD | 0,5–1 / 2–8 Mb/s | sterowanie, napęd, podwozie |
| CAN XL | 10–20 Mb/s | szkielet strefowy niższej klasy |
| FlexRay | 10 Mb/s | dawniej podwozie i układy redundantne (wypierany) |
| 10BASE-T1S | 10 Mb/s, wielopunktowy | czujniki i siłowniki przy strefach |
| 100/1000BASE-T1, Multi-Gig | 0,1–10 Gb/s | szkielet, kamery, ADAS, informacja i rozrywka |
| SerDes (GMSL, FPD-Link, ASA) | Gb/s | surowy obraz z kamer i do wyświetlaczy |

### Zasilanie 12 V i 48 V

- Klasyczna instalacja 12 V (akumulator kwasowo-ołowiowy, alternator, nominalnie ok. 13,5–14,5 V przy pracy silnika) i 24 V w pojazdach ciężarowych.
- **48 V** (systemy łagodnej hybrydy, odbiorniki dużej mocy): ten sam odbiornik pobiera 4 razy mniejszy prąd, straty $I^2R$ w przewodach spadają 16 razy przy tym samym przekroju. Napięcie poniżej 60 V DC zostaje w zakresie bezpiecznego niskiego napięcia — bez kosztownej izolacji i ochrony jak w układach wysokiego napięcia (400/800 V w samochodach elektrycznych). Między 48 V i 12 V pracuje dwukierunkowa przetwornica DC/DC ([15.03](../15-energoelektronika-zasilanie/03-boost-buck-boost-pompy.md)).
- Pojazdy elektryczne: bateria trakcyjna 400 lub 800 V, przetwornica do instalacji niskonapięciowej, ładowarka pokładowa, system zarządzania baterią ([15.08](../15-energoelektronika-zasilanie/08-baterie-i-falowniki.md)).
- **Elektroniczne bezpieczniki** (eFuse, inteligentne klucze high-side) zastępują topikowe — mierzą prąd, odłączają w mikrosekundach, raportują stan i pozwalają zdalnie wyłączać obwody w sterownikach strefowych.

## Przykład rozwiązany

Odbiornik 3 kW zasilany przewodem 3 m (tam i z powrotem 6 m miedzi):

| Napięcie, przekrój | Prąd | Spadek napięcia | Straty |
|---|---|---|---|
| 12 V, 16 mm² | 250 A | 1,61 V (13,4%) | 403,1 W |
| 12 V, 35 mm² | 250 A | 0,74 V (6,1%) | 184,3 W |
| 48 V, 2,5 mm² | 62,5 A | 2,58 V (5,4%) | 161,3 W |
| 48 V, 6 mm² | 62,5 A | 1,07 V (2,2%) | 67,2 W |

Dla spadku napięcia nie większego niż 3% instalacja 12 V wymaga 71,7 mm² (3,85 kg miedzi na 6 m), a 48 V — 4,5 mm² (0,24 kg).

Model nadwozia 4,5 × 1,8 m z 200 punktami przyłączenia (czujniki, siłowniki) losowo przypisanymi do 5 domen: w architekturze domenowej przewody do sterowników domen mają łącznie 355 m, w strefowej (4 strefy + szkielet do komputera centralnego) 170 m — o 52% mniej.

## Typowe pułapki

- **Komponenty bez kwalifikacji samochodowej** — działają w laboratorium, zawodzą po cyklach termicznych i wibracjach.
- **Zakładanie stałych 12 V** — napięcie w pojeździe zmienia się od kilku woltów przy rozruchu do kilkudziesięciu przy zrzucie obciążenia ([02](02-zasilanie-i-ochrona.md)).
- **Prąd spoczynkowy** — każdy sterownik czuwający przy wyłączonym silniku rozładowuje akumulator; budżety rzędu dziesiątek–setek µA na sterownik.
- **Masa nadwozia jako przewód powrotny** — spadki napięcia na połączeniach masowych zakłócają pomiary analogowe; czujniki mają własne masy odniesienia.
- **Architektura strefowa bez przemyślenia bezpieczeństwa** — sterownik strefowy obsługuje funkcje różnych ASIL i musi zapewnić od nich izolację (*freedom from interference*).

## Ćwiczenie komputerowe

Straty w instalacji 12 V i 48 V, masa miedzi i porównanie długości przewodów w architekturze domenowej i strefowej:

```python
import numpy as np

# 12 V a 48 V: ten sam odbiornik 3 kW (np. wspomaganie kierownicy, ogrzewanie katalizatora, kompresor)
rho_cu = 1.72e-8
for U in (12.0, 48.0):
    P, L = 3000.0, 3.0                                        # moc, długość przewodu w jedną stronę [m]
    I = P / U
    for S_mm2 in (2.5, 6, 16, 35):
        R = rho_cu * 2*L / (S_mm2*1e-6)                       # przewód zasilający i powrotny (lub masa)
        dU = I*R
        print(f"{U:4.0f} V, {S_mm2:4.1f} mm²: I = {I:6.1f} A, spadek {dU:5.2f} V ({dU/U*100:5.1f} %), "
              f"straty {I**2*R:6.1f} W")
# Masa wiązki: przekrój dobrany do spadku napięcia ≤ 3 %
gestosc_cu = 8960.0
for U in (12.0, 48.0):
    I = 3000.0/U
    S = rho_cu * 2*3.0 * I / (0.03*U)                         # [m²]
    print(f"{U:4.0f} V: wymagany przekrój {S*1e6:5.1f} mm², masa miedzi {S*6.0*gestosc_cu:5.2f} kg na 6 m przewodu")

# Architektura domenowa a strefowa: długość przewodów od czujników/odbiorników do sterownika
rng = np.random.default_rng(1)
N = 200                                                        # punktów przyłączenia w nadwoziu 4,5 m × 1,8 m
xy = np.column_stack([rng.uniform(0, 4.5, N), rng.uniform(0, 1.8, N)])
domena = rng.integers(0, 5, N)                                 # 5 domen funkcjonalnych (napęd, nadwozie, ADAS, ...)
ster_dom = np.array([[1.0, 0.9], [2.2, 0.9], [3.5, 0.9], [1.5, 0.3], [3.0, 1.5]])   # sterowniki domen
strefy = np.array([[1.0, 0.45], [1.0, 1.35], [3.5, 0.45], [3.5, 1.35]])             # 4 sterowniki strefowe
manh = lambda a, b: np.abs(a - b).sum(axis=-1)                 # przewody biegną wzdłuż osi nadwozia
L_dom = manh(xy, ster_dom[domena]).sum()
najblizsza = np.argmin(manh(xy[:, None, :], strefy[None, :, :]), axis=1)
L_str = manh(xy, strefy[najblizsza]).sum() + 2*manh(strefy, np.array([2.25, 0.9])).sum()  # + szkielet Ethernet do komputera centralnego
print(f"długość przewodów sygnałowych: domenowo {L_dom:.0f} m, strefowo {L_str:.0f} m "
      f"({(1 - L_str/L_dom)*100:.0f} % mniej)")
```

Rozszerzenia: dodaj ograniczenie cieplne przewodu (dopuszczalny prąd dla przekroju i temperatury otoczenia); policz rozkład 8 stref zamiast 4; uwzględnij przewody zasilające (od rozdzielnicy do sterowników) obok sygnałowych.

## Zadania

1. Ile razy spadną straty w przewodzie o tym samym przekroju przy przejściu z 12 V na 48 V dla tej samej mocy odbiornika?
2. Dlaczego instalacji 48 V nie traktuje się jak wysokiego napięcia?
3. Czym różni się sterownik strefowy od domenowego?
4. Co oznacza kwalifikacja AEC-Q100?
5. Wymień dwie zalety elektronicznych bezpieczników w sterownikach strefowych.

<details>
<summary>Odpowiedzi</summary>

1. 16 razy (prąd 4 razy mniejszy, straty $\propto I^2$)
2. Pozostaje poniżej 60 V DC — granicy, powyżej której wymagana jest ochrona przed porażeniem jak dla wysokiego napięcia (izolacja, oznaczenia, procedury)
3. Domenowy obsługuje jedną grupę funkcji w całym pojeździe; strefowy obsługuje wszystkie czujniki i odbiorniki w swojej części pojazdu niezależnie od funkcji, a logika jest w komputerze centralnym
4. Zestaw testów niezawodnościowych (temperatura, wilgoć, cykle, ESD, żywotność) dla układów scalonych do pojazdów, z klasami temperaturowymi (np. Grade 1: −40…125 °C)
5. Szybkie i programowalne odłączanie z pomiarem prądu, diagnostyka i zdalne sterowanie obwodami, brak konieczności dostępu do skrzynki bezpieczników, możliwość ponownego załączenia
</details>

## Źródła

- [AUTOSAR — standardy](https://autosar.org/standards)
- [Analog Devices — 10BASE-T1S w architekturach strefowych](https://www.analog.com/en/resources/analog-dialogue/articles/how-10base-t1s-ethernet-simplifies-zonal-architectures.html)
- [15.08 Baterie i falowniki](../15-energoelektronika-zasilanie/08-baterie-i-falowniki.md)
- [16.06 EMC — mechanizmy i normy](../16-pcb-emc-konstrukcja/06-emc-mechanizmy-i-normy.md)
