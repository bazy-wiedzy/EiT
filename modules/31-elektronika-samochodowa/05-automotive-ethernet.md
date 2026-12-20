# 31.05 — Automotive Ethernet: 100/1000BASE-T1, 10BASE-T1S, SOME/IP, TSN

## Po co to jest

Kamery, radary, komputery jazdy autonomicznej, wyświetlacze i aktualizacje oprogramowania potrzebują przepływności, której CAN nie da. Ethernet dał motoryzacji ogromny ekosystem (IP, narzędzia, przełączniki), ale wymagał nowych warstw fizycznych: lekkich, na jednej nieekranowanej parze, spełniających wymagania EMC pojazdu. Dziś Ethernet jest szkieletem architektur strefowych, a dzięki 10BASE-T1S schodzi aż do czujników i siłowników. Ten temat pokazuje warstwy fizyczne, wielopunktowy dostęp PLCA i komunikację usługową SOME/IP.

## Teoria w pigułce

### Warstwy fizyczne na jednej parze (SPE)

| Standard | Szybkość | Topologia | Zastosowanie |
|---|---|---|---|
| 10BASE-T1S (IEEE 802.3cg) | 10 Mb/s | punkt–punkt lub **magistrala wielopunktowa** (≥ 8 węzłów, ≥ 25 m) | czujniki, siłowniki, oświetlenie, audio — zastępuje CAN/LIN przy strefach |
| 100BASE-T1 (802.3bw, dawniej BroadR-Reach) | 100 Mb/s | punkt–punkt, do 15 m | kamery z kompresją, sterowniki, diagnostyka |
| 1000BASE-T1 (802.3bp) | 1 Gb/s | punkt–punkt | szkielet, ADAS |
| 2,5/5/10GBASE-T1 (802.3ch), 25GBASE-T1 | Multi-Gig | punkt–punkt | komputer centralny, szkielet |

- Pełny dupleks na jednej parze (100BASE-T1: PAM3 i kasowanie echa) — mniej miedzi i złączy niż w 100BASE-TX (dwie pary).
- 10BASE-T1S: kodowanie różnicowe Manchester (DME), półdupleks, nieekranowana skrętka.
- Zasilanie przez linię danych (PoDL, 802.3bu), budzenie i usypianie przez sieć (OPEN Alliance TC10).
- **OPEN Alliance** uzupełnia normy IEEE specyfikacjami testów zgodności, EMC i kanału (kable, złącza).

### PLCA — wielopunktowy dostęp bez kolizji

10BASE-T1S może działać jak klasyczny CSMA/CD, ale przy wielu węzłach kolizje i losowe oczekiwanie psują opóźnienia. **PLCA** (*PHY-Level Collision Avoidance*, IEEE 802.3 klauzula 148) to cykliczne przydzielanie okazji nadawania:

1. Koordynator (węzeł o identyfikatorze 0) nadaje sygnał BEACON — początek cyklu.
2. Każdy węzeł (ID 1…N−1) ma po kolei okazję nadawania (*transmit opportunity*). Jeśli ma ramkę — nadaje; jeśli nie — okazja wygasa po krótkim czasie (TO, domyślnie 32 bity = 3,2 µs).
3. Cykl wydłuża się tylko o rzeczywiście nadawane ramki; nie ma kolizji, a najgorsze opóźnienie dostępu jest ograniczone i obliczalne.

Przy małym obciążeniu PLCA działa prawie jak dostęp swobodny (krótki cykl), przy dużym — jak sprawiedliwy round-robin z pełnym wykorzystaniem pasma. Tryb burst pozwala węzłowi nadać kilka ramek w jednej okazji.

### Komunikacja usługowa

- **SOME/IP** (*Scalable service-Oriented MiddlewarE over IP*, AUTOSAR Foundation): nagłówek 16 B (identyfikator usługi i metody, długość, identyfikator klienta i sesji, wersje, typ komunikatu, kod zwrotny) na UDP lub TCP. Wzorce: żądanie–odpowiedź, wywołanie bez odpowiedzi, zdarzenia (powiadomienia) i pola (getter/setter/notifier). **SOME/IP-SD** — odkrywanie usług (oferowanie, subskrypcja) przez multicast.
- **DDS** (OMG) — alternatywa publikacji–subskrypcji z bogatym QoS, popularna w ADAS i ROS 2.
- **DoIP** (ISO 13400) — diagnostyka UDS przez IP ([06](06-autosar-i-diagnostyka-uds.md)).
- **AVB/TSN** — strumienie audio-wideo i sterowania z gwarantowanym opóźnieniem: synchronizacja gPTP (802.1AS), kształtowanie ruchu CBS (802.1Qav) i harmonogram bram czasowych TAS (802.1Qbv), wywłaszczanie ramek (802.1Qbu/802.3br) — szczegóły w [M08.06](../../masters/M08-sieci-5g-i-6g/06-tsn-i-sieci-deterministyczne.md).
- **MACsec** (802.1AE) — uwierzytelnianie i szyfrowanie na warstwie łącza między sterownikami.

### Kamery: kompresja czy surowy obraz

Kamera 8 Mpx z 12-bitowym obrazem surowym i 30 klatkami/s generuje ok. 3 Gb/s — dlatego kamery ADAS łączy się przez dedykowane łącza SerDes (GMSL, FPD-Link, standaryzowane ASA Motion Link i MIPI A-PHY) przesyłające surowy obraz do komputera, a Ethernet niesie obraz skompresowany (kamery cofania, rejestratory) lub dane już przetworzone.

## Przykład rozwiązany

Przepływność kamer: kamera cofania 1280×800 YUV422 przy 30 klatkach/s — 0,49 Gb/s surowo, ok. 10 Mb/s po kompresji 1:50 (wystarczy 100BASE-T1); kamera ADAS 8 Mpx RAW12 — 2,99 Gb/s surowo, ok. 60 Mb/s po kompresji (ale ADAS zwykle potrzebuje obrazu bez strat kompresji — SerDes).

PLCA na 10BASE-T1S z 8 węzłami (ramki 64 B): gdy nikt nie nadaje, cykl trwa 27,6 µs (BEACON i 8 pustych okazji); gdy nadaje 1 węzeł — 91,6 µs; 4 węzły — 283,6 µs; wszystkie 8 — 539,6 µs. Najgorsze opóźnienie dostępu, gdy wszyscy nadają ramki maksymalne, to 9,87 ms — gwarantowane.

Dla porównania CSMA/CD z wykładniczym backoffem, gdy 8 węzłów chce naraz nadać po 64 B: średnio 2170 µs, a 99. percentyl 5965 µs — wolniej i bez gwarancji, choć PLCA zawsze kończy w 540 µs.

Narzut SOME/IP na UDP/IPv4 z VLAN: ładunek 8 B → ramka 74 B (sprawność 9% z preambułą i przerwą), 64 B → 130 B (43%), 1024 B → 1090 B (92%). Sygnały sterujące po kilka bajtów lepiej łączyć w większe komunikaty lub zostawić na CAN.

## Typowe pułapki

- **Traktowanie 100BASE-T1 jak zwykłego Ethernetu** — wymaga dedykowanego PHY (lub konwertera mediów) i odpowiednich złączy; z kartą biurową się nie połączy.
- **Brak konfiguracji master/slave PHY** — w 100/1000BASE-T1 jedna strona łącza musi być zegarem wzorcowym (ustawiane sprzętowo lub przez MDIO).
- **Za dużo węzłów lub zbyt długa magistrala 10BASE-T1S** — przekroczenie specyfikacji kanału pogarsza jakość sygnału; wartości minimalne to 8 węzłów i 25 m.
- **Różne identyfikatory PLCA lub zła liczba węzłów w koordynatorze** — węzeł bez przydzielonej okazji nigdy nie nada lub dochodzi do kolizji.
- **SOME/IP-SD bez ograniczeń** — przy starcie pojazdu fala ofert i subskrypcji multicast przeciąża sieć i sterowniki.

## Ćwiczenie komputerowe

Przepływność kamer, czas cyklu PLCA zależnie od liczby nadających, porównanie z CSMA/CD i narzut SOME/IP:

```python
import numpy as np

# Przepływność kamer: surowy obraz a kompresja
for nazwa, W, H, bpp, fps in [("kamera cofania 1280×800, YUV422", 1280, 800, 16, 30),
                              ("kamera ADAS 3840×2160 (8 Mpx), RAW12", 3840, 2160, 12, 30)]:
    R = W*H*bpp*fps
    print(f"{nazwa}: surowo {R/1e9:.2f} Gb/s, H.264/H.265 ~1:50 -> {R/50/1e6:.0f} Mb/s")

# 10BASE-T1S z PLCA: cykliczne okazje nadawania (round-robin), sygnał BEACON od koordynatora (węzeł 0)
R = 10e6
T_bit = 1/R
def plca_cykl(N, nadaja, ramka_B, to_bit=32, beacon_bit=20):
    """Czas cyklu PLCA: BEACON + dla każdego węzła pusta okazja (TO) albo ramka."""
    t = beacon_bit*T_bit
    for i in range(N):
        if nadaja[i]:
            t += (ramka_B + 8 + 12)*8*T_bit          # ramka z preambułą i przerwą
        else:
            t += to_bit*T_bit                         # niewykorzystana okazja nadawania
    return t
N = 8
for ile in (0, 1, 4, 8):
    nad = [i < ile for i in range(N)]
    print(f"PLCA, {N} węzłów, nadaje {ile}: cykl {plca_cykl(N, nad, 64)*1e6:6.1f} µs (ramki 64 B)")
t_max = plca_cykl(N, [True]*N, 1522)
print(f"najgorsze opóźnienie dostępu (wszyscy nadają ramki maksymalne): {t_max*1e3:.2f} ms")
# CSMA/CD dla porównania: symulacja z kolizjami (8 węzłów, każdy chce nadać 64 B naraz)
rng = np.random.default_rng(5)
def csma_cd(N, prob=2000):
    czasy = []
    for _ in range(prob):
        t, pozostali, k = 0.0, N, np.zeros(N, int)
        while pozostali:
            # każdy oczekujący losuje szczelinę 0..2^k-1 (szczelina 512 bitów)
            sz = np.array([rng.integers(0, 2**min(k[i], 10)) for i in range(pozostali)])
            m = sz.min()
            zw = np.where(sz == m)[0]
            t += m*512*T_bit
            if len(zw) == 1:
                t += (64 + 20)*8*T_bit; pozostali -= 1
                k = np.delete(k, zw[0])
            else:
                t += 512*T_bit; k[zw] += 1
        czasy.append(t)
    return np.mean(czasy), np.percentile(czasy, 99)
sr, p99 = csma_cd(8)
print(f"CSMA/CD, 8 węzłów nadaje naraz po 64 B: średnio {sr*1e6:.0f} µs, 99. percentyl {p99*1e6:.0f} µs "
      f"(PLCA: {plca_cykl(8, [True]*8, 64)*1e6:.0f} µs, zawsze)")

# SOME/IP: nagłówek 16 B na UDP/IPv4/Ethernet (VLAN)
nagl = 14 + 4 + 20 + 8 + 16 + 4                          # Eth + VLAN + IPv4 + UDP + SOME/IP + FCS
for lad in (8, 64, 1024):
    print(f"SOME/IP, ładunek {lad:4d} B: ramka {max(nagl + lad, 64 + 4)} B, sprawność {lad/(nagl + lad + 20)*100:.0f} %")
```

Rozszerzenia: dodaj tryb burst PLCA (do 3 ramek w okazji) i policz opóźnienie dla ruchu pilnego; zbuduj nagłówek SOME/IP (bajty) dla zdarzenia z identyfikatorem usługi 0x1234 i metody 0x8001; porównaj obciążenie przy przeniesieniu 20 sygnałów CAN (po 8 B co 10 ms) do 10BASE-T1S jako 20 osobnych ramek i jako jednej zbiorczej.

## Zadania

1. Dlaczego motoryzacja używa jednoparowych PHY zamiast 100BASE-TX?
2. Ile trwa cykl PLCA dla 6 węzłów, gdy nikt nie nadaje (BEACON 20 bitów, TO 32 bity, 10 Mb/s)?
3. Co gwarantuje PLCA, czego nie gwarantuje CSMA/CD?
4. Czym różni się zdarzenie (event) od metody w SOME/IP?
5. Dlaczego kamery ADAS często łączy się przez SerDes, a nie przez Ethernet?

<details>
<summary>Odpowiedzi</summary>

1. Jedna nieekranowana para jest lżejsza i tańsza, PHY projektowano pod EMC pojazdu (emisje i odporność), mniejsze złącza; 100BASE-TX wymaga dwóch par i nie spełnia wymagań EMC bez ekranowania
2. $(20 + 6\cdot 32)/10^7 = 21\text{,}2$ µs
3. Brak kolizji i ograniczone, obliczalne najgorsze opóźnienie dostępu (round-robin), stabilną przepustowość pod dużym obciążeniem
4. Metoda to wywołanie żądanie–odpowiedź inicjowane przez klienta; zdarzenie to powiadomienie wysyłane przez serwer do subskrybentów cyklicznie lub przy zmianie
5. Potrzebują nieskompresowanego obrazu (brak artefaktów i opóźnień kodeka) o przepływności rzędu Gb/s na kamerę z małym, stałym opóźnieniem; SerDes przenosi go jednym kablem koncentrycznym wraz z zasilaniem i kanałem sterującym
</details>

## Źródła

- [Analog Devices — How 10BASE-T1S simplifies zonal architectures](https://www.analog.com/en/resources/analog-dialogue/articles/how-10base-t1s-ethernet-simplifies-zonal-architectures.html)
- [Teledyne LeCroy — Physical-Layer Collision Avoidance in 10BASE-T1S](https://blog.teledynelecroy.com/2022/08/physical-layer-collision-avoidance-in.html)
- [UNH-IOL — 10BASE-T1S/L connects sensors in cars and buildings](https://www.iol.unh.edu/news/2024/06/27/10base-t1s-l-connects-sensors-cars-and-buildings)
- [AUTOSAR — standardy (SOME/IP w Foundation)](https://autosar.org/standards)
- [IEEE 802.1 TSN Task Group](https://1.ieee802.org/tsn/)
- [14.03 Ethernet i przełączanie](../14-sieci-telekomunikacyjne/03-ethernet-i-przelaczanie.md)
