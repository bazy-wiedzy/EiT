# M08.04 — SDN, NFV, plastry sieci (slicing), MEC i Open RAN

> ścieżka magisterska (II stopień)

## Po co to jest

Sieć 5G jest w dużej mierze oprogramowaniem: funkcje rdzenia działają jako kontenery w chmurze operatora, sieć transportowa jest sterowana z centralnego kontrolera, a na jednej infrastrukturze fizycznej działa wiele logicznych sieci o różnych gwarancjach — dla smartfonów, dla fabryki, dla służb ratowniczych. Otwarte interfejsy RAN (Open RAN) pozwalają łączyć sprzęt i oprogramowanie różnych producentów i dokładać aplikacje sterujące siecią. Inżynier telekomunikacji coraz częściej projektuje więc algorytmy w kontrolerach i orkiestratorach, a nie tylko urządzenia.

## Teoria w pigułce

### SDN — sieci sterowane programowo

- **Rozdzielenie płaszczyzn:** przełączniki tylko przekazują pakiety według tablic przepływów (dopasowanie pól nagłówka → akcja); logicznie scentralizowany **kontroler** (ONOS, OpenDaylight) zna topologię i oblicza ścieżki.
- Interfejsy: południowy (OpenFlow, P4Runtime, NETCONF/YANG, gNMI), północny (API dla aplikacji: inżynieria ruchu, równoważenie obciążenia, zapory).
- **P4** — programowalna płaszczyzna danych: własne nagłówki i potoki przetwarzania w przełącznikach sprzętowych.
- Inżynieria ruchu: ścieżki z ograniczeniami (opóźnienie, przepustowość — algorytm Dijkstry z przycinaniem łączy), segment routing (SRv6), szybkie przełączanie zapasowe.

### NFV — wirtualizacja funkcji sieciowych

Funkcje sieciowe (UPF, AMF, zapory, BNG, a nawet CU/DU) jako oprogramowanie (VNF, CNF — kontenery) na serwerach ogólnego przeznaczenia; architektura ETSI NFV: infrastruktura (NFVI), menedżery VNF, orkiestrator (MANO); w praktyce Kubernetes. Przyspieszanie płaszczyzny danych: DPDK, SR-IOV, karty SmartNIC/DPU, akceleratory LDPC dla vRAN.

### Plastry sieci (network slicing)

Plaster = logiczna sieć end-to-end (RAN, transport, rdzeń) z własnymi parametrami: S-NSSAI = SST (typ: eMBB = 1, URLLC = 2, mMTC = 3, V2X = 4…) + SD (rozróżnik). Izolacja przez osobne instancje funkcji rdzenia (np. własny SMF/UPF), rezerwacje w transporcie (ścieżki, kolejki, kanały FlexE), udziały zasobów radiowych w szeregowaniu (RRM policy). Kontrola przyjęć: nowy plaster lub przepływ dopuszcza się, jeśli jego wymagania mieszczą się w wolnych zasobach.

### MEC — przetwarzanie na brzegu

Lokalny UPF (ULCL, wybór UPF przez SMF) kieruje ruch wybranych aplikacji do serwerów przy stacji bazowej: opóźnienie, odciążenie sieci szkieletowej, lokalne przetwarzanie danych (fabryka, stadion, pojazdy). Standaryzacja: ETSI MEC, 3GPP edge computing (EAS, EES).

### Open RAN

Specyfikacje O-RAN Alliance: otwarty fronthaul (podział 7.2x, płaszczyzny C/U/S/M), **RIC** (RAN Intelligent Controller) — near-RT RIC (pętle 10 ms–1 s, aplikacje xApps: sterowanie przełączeniami, szeregowaniem, energią) i non-RT RIC (powyżej 1 s, rApps, trenowanie modeli ML), interfejsy E2, A1, O1. Zalety: wielu dostawców, innowacje w oprogramowaniu; wyzwania: integracja, wydajność, bezpieczeństwo nowych interfejsów.

## Przykład rozwiązany

Kontroler SDN rozmieszcza przepływy dwóch plastrów w sieci transportowej (gNB1, gNB2 → R1 → … → EDGE lub CORE). URLLC — najkrótsza ścieżka pod względem opóźnienia z wymaganą przepustowością; eMBB — preferencja łączy o dużej przepustowości:

| Żądanie | Ścieżka | Opóźnienie | Przepustowość |
|---|---|---|---|
| URLLC sterowanie robotami, gNB1 → EDGE | gNB1-R1-R2-EDGE | 0,55 ms (limit 1 ms) | 0,5 Gb/s |
| eMBB wideo 8K, gNB1 → CORE | gNB1-R1-R3-R4-CORE | 2,25 ms | 20 Gb/s |
| eMBB wideo 8K, gNB2 → CORE | gNB2-R1-R3-R4-CORE | 2,25 ms | 20 Gb/s |
| URLLC AR, gNB2 → EDGE | gNB2-R1-R2-EDGE | 0,55 ms | 2 Gb/s |
| eMBB pobieranie, gNB2 → CORE | odrzucone | — | 20 Gb/s |

Ostatnie żądanie odrzuca kontrola przyjęć — na łączu gNB2–R1 (25 Gb/s) zostały tylko 3 Gb/s; gdyby je wpuścić, ucierpiałyby gwarancje URLLC. Tablica przepływów R1 zawiera wpisy kierujące ruch URLLC do R2 (krótka ścieżka do brzegu), a eMBB do R3 (szeroka ścieżka do rdzenia).

## Typowe pułapki

- **Plaster tylko w rdzeniu** — bez rezerwacji w RAN i transporcie gwarancje nie istnieją; przeciążona komórka zablokuje także „URLLC”.
- **Kontroler SDN jako pojedynczy punkt awarii** — potrzebna replikacja i działanie przełączników przy utracie łączności z kontrolerem.
- **Wirtualizacja bez przyspieszenia płaszczyzny danych** — UPF na zwykłym stosie jądra nie osiągnie przepływności i jittera wymaganych przez 5G.
- **Pętle sterowania RIC z opóźnieniem większym niż dynamika zjawiska** — xApp reaguje na stan, który już minął.
- **Zakładanie, że otwarte interfejsy są bezpieczne z definicji** — każdy nowy interfejs (E2, A1, fronthaul) to dodatkowa powierzchnia ataku ([28.08](../../modules/28-bezpieczenstwo-i-kryptografia/08-bezpieczenstwo-sieci-i-iot.md)).

## Ćwiczenie komputerowe

Kontroler SDN: wyznaczanie ścieżek z ograniczeniami (Dijkstra), rezerwacje przepustowości dla plastrów URLLC i eMBB, kontrola przyjęć i tablice przepływów:

```python
import heapq

# Sieć transportowa (SDN): łącza (węzeł A, węzeł B): (opóźnienie [ms], przepustowość [Gb/s])
LACZA = {("gNB1", "R1"): (0.05, 25), ("gNB2", "R1"): (0.05, 25), ("R1", "R2"): (0.4, 100), ("R1", "R3"): (1.5, 400),
         ("R2", "EDGE"): (0.1, 100), ("R2", "R4"): (2.0, 100), ("R3", "R4"): (0.6, 400), ("R4", "CORE"): (0.1, 400),
         ("R3", "EDGE"): (1.0, 40)}
graf = {}
for (a, b), (d, c) in LACZA.items():
    graf.setdefault(a, {})[b] = [d, c]; graf.setdefault(b, {})[a] = [d, c]
wolne = {frozenset(k): v[1] for k, v in LACZA.items()}   # wolna przepustowość

def dijkstra(zr, cel, waga, min_przep=0.0):
    kol, odw = [(0.0, zr, [zr])], set()
    while kol:
        koszt, u, sciezka = heapq.heappop(kol)
        if u == cel: return koszt, sciezka
        if u in odw: continue
        odw.add(u)
        for v, (d, c) in graf[u].items():
            if v not in odw and wolne[frozenset((u, v))] >= min_przep:
                heapq.heappush(kol, (koszt + waga(d, c), v, sciezka + [v]))
    return None, None

def opoznienie(s): return sum(graf[a][b][0] for a, b in zip(s, s[1:]))
def zarezerwuj(s, bw):
    for a, b in zip(s, s[1:]): wolne[frozenset((a, b))] -= bw

zadania = [("URLLC sterowanie robotami", "gNB1", "EDGE", 0.5, 1.0), ("eMBB wideo 8K", "gNB1", "CORE", 20, 10.0),
           ("eMBB wideo 8K", "gNB2", "CORE", 20, 10.0), ("URLLC AR", "gNB2", "EDGE", 2, 1.0),
           ("eMBB pobieranie", "gNB2", "CORE", 20, 10.0)]
tablice = {}
for nazwa, zr, cel, bw, maks_op in zadania:
    if nazwa.startswith("URLLC"):
        k, s = dijkstra(zr, cel, lambda d, c: d, bw)          # najmniejsze opóźnienie z wymaganą przepustowością
    else:
        k, s = dijkstra(zr, cel, lambda d, c: 1.0 / c, bw)    # preferuj łącza o dużej przepustowości
    if s is None or opoznienie(s) > maks_op:
        print(f"{nazwa:26s} {zr}->{cel}: ODRZUCONE (brak ścieżki spełniającej wymagania)"); continue
    zarezerwuj(s, bw)
    for a, b in zip(s, s[1:]):
        tablice.setdefault(a, []).append(f"{nazwa.split()[0]}:{zr}->{cel} => {b}")
    print(f"{nazwa:26s} {zr}->{cel}: ścieżka {'-'.join(s)}, opóźnienie {opoznienie(s):.2f} ms (limit {maks_op} ms), {bw} Gb/s")
print("wolna przepustowość łącza gNB2-R1:", wolne[frozenset(("gNB2", "R1"))], "Gb/s")
print("tablica przepływów przełącznika R1:", *tablice["R1"], sep="\n  ")
```

Rozszerzenia: dodaj awarię łącza R1–R2 i przeliczenie ścieżek z zachowaniem priorytetu URLLC; zastąp kryterium eMBB rozkładem ruchu na kilka ścieżek (ECMP); zaimplementuj proste xApp: przy przeciążeniu komórki przenoś użytkowników eMBB do sąsiedniej, a URLLC zostawiaj. Do eksperymentów z prawdziwym przełączaniem służy emulator Mininet z kontrolerem ONOS lub Ryu.

## Zadania

1. Czym różni się płaszczyzna sterowania od płaszczyzny danych i co zmienia SDN?
2. Co oznacza S-NSSAI i z czego się składa?
3. Dlaczego do MEC potrzebny jest lokalny UPF?
4. Jakie zadania pełnią near-RT RIC i non-RT RIC?
5. Łącze 25 Gb/s obsługuje plaster URLLC z rezerwacją 2 Gb/s i dwa strumienie eMBB po 10 Gb/s. Czy można przyjąć trzeci strumień eMBB 5 Gb/s? Co należy zrobić z ruchem nadmiarowym?

<details>
<summary>Odpowiedzi</summary>

1. Płaszczyzna sterowania decyduje, którędy kierować ruch (protokoły routingu, obliczanie ścieżek), płaszczyzna danych przekazuje pakiety zgodnie z tablicami; SDN przenosi sterowanie z każdego urządzenia do logicznie scentralizowanego kontrolera programującego tablice przez standardowe interfejsy
2. Identyfikator plastra sieci: SST (typ usługi plastra, np. 1 — eMBB, 2 — URLLC) i opcjonalny SD (rozróżnik plastrów tego samego typu)
3. Ruch użytkownika opuszcza sieć 5G tylko przez UPF; aby trafić do serwera przy stacji bazowej bez wędrówki do centralnego rdzenia, UPF (lub jego gałąź ULCL) musi być lokalnie
4. Near-RT RIC — sterowanie RAN w pętlach 10 ms–1 s przez aplikacje xApps (szeregowanie, przełączenia, wiązki, energia) przez interfejs E2; non-RT RIC — polityki i optymalizacja powyżej 1 s, trenowanie modeli, przekazywanie polityk przez A1 (rApps)
5. Rezerwacje: $2 + 10 + 10 + 5 = 27 > 25$ Gb/s — nie można przyjąć z gwarancją; trzeba go odrzucić, skierować inną ścieżką albo przyjąć jako ruch bez gwarancji (best effort) o niższym priorytecie, który nie naruszy rezerwacji URLLC
</details>

## Źródła

- [L. Peterson, O. Sunay — 5G Mobile Networks: A Systems Approach](https://5g.systemsapproach.org) — dezagregacja RAN, chmura i plastry sieci
- [D. Kreutz i in. — Software-Defined Networking: A Comprehensive Survey (arXiv)](https://arxiv.org/abs/1406.0440)
- [srsRAN Project — dokumentacja (Open RAN CU/DU, testbed z RIC)](https://docs.srsran.com/projects/project)
- 3GPP TS 23.501 (slicing, wybór UPF), TS 28.530 (zarządzanie plastrami)
