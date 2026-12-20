# 30.01 — Architektura systemów przemysłowych i IoT

## Po co to jest

Fabryka, oczyszczalnia ścieków, budynek czy farma czujników to setki urządzeń, które muszą wymieniać dane w określonym czasie. Zanim wybierze się konkretny protokół, trzeba wiedzieć, **gdzie w systemie** dane powstają, jak szybko muszą dotrzeć i kto je konsumuje. Ten temat porządkuje pojęcia (piramida automatyki, OT/IT, czas cyklu, determinizm, topologie), na których opierają się kolejne tematy modułu.

## Teoria w pigułce

### Piramida automatyki (model ISA-95)

| Poziom | Co tu jest | Typowy czas reakcji | Typowe sieci |
|---|---|---|---|
| 0 — proces | czujniki, siłowniki, napędy | µs–ms | sygnały 4–20 mA, IO-Link, enkodery |
| 1 — sterowanie | sterowniki PLC, regulatory, sterowniki napędów | 0,1–100 ms | PROFINET, EtherCAT, Modbus, CAN |
| 2 — nadzór | SCADA, panele HMI | 0,1–1 s | OPC UA, Modbus TCP |
| 3 — zarządzanie produkcją (MES) | zlecenia, jakość, śledzenie partii | minuty | OPC UA, MQTT, bazy danych |
| 4 — przedsiębiorstwo (ERP) | planowanie, logistyka, finanse | godziny | sieci IT, chmura |

Niższe poziomy wymagają **determinizmu** (gwarantowanego najgorszego czasu dostarczenia), wyższe — przepustowości i elastyczności. Nowoczesny trend to spłaszczanie piramidy: urządzenia polowe publikują dane bezpośrednio do warstw wyższych (OPC UA, MQTT), a sieci deterministyczne (TSN, [M08.06](../../masters/M08-sieci-5g-i-6g/06-tsn-i-sieci-deterministyczne.md)) łączą ruch sterujący i informatyczny w jednym Ethernecie.

### OT a IT

**OT** (*operational technology*) to sprzęt i oprogramowanie sterujące procesem fizycznym; **IT** — przetwarzanie informacji. Priorytety są odwrotne: w OT najważniejsza jest dostępność i bezpieczeństwo ludzi (nie wolno zatrzymać linii dla aktualizacji), w IT poufność. Urządzenia OT żyją 15–30 lat, protokoły przemysłowe projektowano bez uwierzytelniania — dlatego sieci dzieli się na strefy z kontrolowanymi przejściami (model stref i kanałów z IEC 62443, [28.08](../28-bezpieczenstwo-i-kryptografia/08-bezpieczenstwo-sieci-i-iot.md)).

### Czas cyklu, opóźnienie, jitter

- **Czas cyklu** — okres, z jakim sterownik odczytuje wejścia i ustawia wyjścia. Zasada praktyczna: co najmniej 5–10 razy krótszy od dominującej stałej czasowej procesu (dla pętli regulacji jak przy doborze okresu próbkowania, [10.07](../10-automatyka/07-regulacja-cyfrowa.md)).
- **Jitter** — zmienność opóźnienia. Dla regulacji szkodzi bardziej niż stałe opóźnienie, bo nie da się go skompensować.
- **Determinizm** — gwarancja najgorszego przypadku. Ethernet z przełącznikami bez priorytetów nie jest deterministyczny (kolejki), CAN z arbitrażem jest deterministyczny dla komunikatu o najwyższym priorytecie, a dla pozostałych daje się policzyć najgorszy czas odpowiedzi.

### Modele komunikacji

- **Master–slave (odpytywanie)** — jeden zarządca pyta kolejno urządzenia (Modbus RTU). Proste, deterministyczne, ale czas cyklu rośnie liniowo z liczbą urządzeń i zawiera czasy reakcji urządzeń.
- **Producent–konsument (rozgłaszanie)** — urządzenie nadaje dane, a odbiera je każdy zainteresowany (CAN, PROFINET IO, EtherCAT w pewnym sensie). Bez narzutu zapytań.
- **Klient–serwer** — zapytania na żądanie (OPC UA odczyt, HTTP).
- **Publikacja–subskrypcja** — pośrednik (broker MQTT) lub multicast (OPC UA PubSub, DDS); nadawca nie zna odbiorców.

### Topologie

Magistrala (RS-485, CAN — tanio, ale awaria przewodu dzieli sieć), gwiazda (Ethernet z przełącznikiem), linia/łańcuch (EtherCAT, PROFINET z przełącznikami w urządzeniach), pierścień z redundancją (MRP w PROFINET — przełączenie po przerwaniu w ok. 200 ms lub bez przerwy w wariantach bezprzerwowych), siatka (Thread, Zigbee). Dla IoT: gwiazda (LoRaWAN, NB-IoT — urządzenie mówi tylko do bramy lub stacji bazowej) i siatka (Thread, BLE Mesh).

### Architektura IoT

Urządzenie (czujnik + mikrokontroler + radio) → brama lub stacja bazowa → serwer sieci/broker → platforma (baza szeregów czasowych, reguły, analityka) → aplikacja. **Przetwarzanie brzegowe** (*edge*) przenosi filtrację i decyzje bliżej urządzeń, by zmniejszyć ruch, opóźnienie i zależność od łącza.

## Przykład rozwiązany

Linia produkcyjna: pętla temperatury pieca ($\tau = 300$ s), poziom w zbiorniku ($\tau = 30$ s), ciśnienie w rurociągu ($\tau = 2$ s), przenośnik ($\tau = 0\text{,}5$ s) i oś serwo ($\tau = 5$ ms). Reguła $T_c \le \tau/10$ daje czasy cyklu: 30 s, 3 s, 200 ms, 50 ms i 0,5 ms.

Ile urządzeń z 8 B danych w każdą stronę zmieści się w cyklu? Modbus RTU 19,2 kb/s (transakcja z przerwą 3,5 znaku i 1 ms reakcji urządzenia): przy 100 ms — 5 urządzeń, przy 10 ms — żadne. Modbus RTU 115,2 kb/s: 22 i 2. CAN 500 kb/s (dwie ramki na urządzenie, bez zapytań): 186, 18 i 1 przy 1 ms. Ethernet 100 Mb/s z osobną ramką do i od urządzenia: 64 przy 1 ms. EtherCAT (jedna ramka przechodzi przez wszystkie urządzenia, ok. 1 µs opóźnienia na urządzenie): 437 przy 1 ms. Wniosek: oś serwo wymaga Ethernetu przemysłowego, przenośnik i ciśnienie obsłuży CAN, piec i zbiornik — nawet wolny Modbus.

## Typowe pułapki

- **Dobór sieci „na zapas” albo „po znajomości”** — bez budżetu czasu cyklu i liczby urządzeń łatwo przepłacić lub nie zmieścić się w wymaganiach.
- **Liczenie tylko czasu transmisji** — w odpytywaniu dominują czasy reakcji urządzeń i przerwy między ramkami.
- **Ignorowanie jittera** — średnie opóźnienie 1 ms nic nie mówi, jeśli raz na minutę wynosi 50 ms.
- **Płaska sieć OT połączona z biurową** — jedno zainfekowane biurowe PC sięga sterowników.
- **Brak planu na 20 lat** — protokół lub chmura dostawcy mogą zniknąć szybciej niż maszyna.

## Ćwiczenie komputerowe

Dobór czasu cyklu do procesu i porównanie, ile urządzeń mieści się w cyklu w różnych sieciach:

```python
import numpy as np

# Dobór czasu cyklu do dynamiki procesu: reguła ok. 1/10 stałej czasowej (lub 1/20 dla regulacji szybkich)
procesy = {"temperatura pieca": 300.0, "poziom w zbiorniku": 30.0, "ciśnienie w rurociągu": 2.0,
           "prędkość przenośnika": 0.5, "pozycjonowanie osi serwo": 0.005}
for n, tau in procesy.items():
    print(f"{n:26s}: stała czasowa {tau:8.3f} s -> czas cyklu ≤ {tau/10*1e3:9.1f} ms")

# Ile urządzeń zmieści się w cyklu: urządzenia po 8 B danych procesowych w każdą stronę
def odpytywanie(R_bps, narzut_ramki_B, bit_na_bajt, czas_odp_s, dane_B=8):
    """Master–slave: zapytanie + odpowiedź dla każdego urządzenia, sekwencyjnie."""
    t_urz = 2*(narzut_ramki_B + dane_B)*bit_na_bajt/R_bps + czas_odp_s
    return t_urz
sieci = [("Modbus RTU 19,2 kb/s", 19200, 5, 11, 1.75e-3 + 1e-3),
         ("Modbus RTU 115,2 kb/s", 115200, 5, 11, 1.75e-3 + 0.2e-3),
         ("CAN 500 kb/s (ramka 8 B, bez odpytywania)", 500e3, 6, 9.6, 0.0),
         ("Ethernet 100 Mb/s, ramka na urządzenie", 100e6, 58, 8, 5e-6),
         ("EtherCAT 100 Mb/s (jedna ramka przez wszystkie)", None, None, None, None)]
for nazwa, R, narz, b, t_odp in sieci:
    for T in (100e-3, 10e-3, 1e-3) if R is not None else (10e-3, 1e-3):
        if R is None:
            # jedna ramka: nagłówki ok. 30 B + 2×8 B na urządzenie, + ok. 1 µs opóźnienia przejścia na urządzenie
            n = int((T - 30*8/100e6) / (16*8/100e6 + 1e-6))
        elif "CAN" in nazwa:
            n = int(T / (2*(narz + 8)*b/R))           # dwie ramki (wejścia, wyjścia) na urządzenie
        else:
            n = int(T / odpytywanie(R, narz, b, t_odp))
        print(f"{nazwa:48s} cykl {T*1e3:5.0f} ms: maks. {max(n, 0):6d} urządzeń")
```

Rozszerzenia: dodaj CAN FD 2 Mb/s w fazie danych ([31.03](../31-elektronika-samochodowa/03-can-fd-i-can-xl.md)); policz, jak zmienia się wynik Modbus, gdy urządzenia odpowiadają po 5 ms; dodaj jitter (losowy czas reakcji) i wyznacz najgorszy przypadek z 10 000 cykli.

## Zadania

1. Proces ma stałą czasową 4 s. Jaki czas cyklu sieci jest rozsądny?
2. Dlaczego odpytywanie master–slave źle się skaluje z liczbą urządzeń?
3. Wymień dwie różnice priorytetów między OT i IT.
4. Czym różni się determinizm od małego średniego opóźnienia?
5. Co daje przetwarzanie brzegowe w systemie IoT?

<details>
<summary>Odpowiedzi</summary>

1. Około 0,4 s lub krócej (reguła $\tau/10$; dla dobrej regulacji nawet $\tau/20$ = 200 ms)
2. Czas cyklu to suma czasów transakcji (zapytanie, odpowiedź, przerwy, czas reakcji) wszystkich urządzeń — rośnie liniowo, a narzut zapytań jest powtarzany dla każdego urządzenia
3. OT stawia dostępność i bezpieczeństwo procesu ponad poufność, IT odwrotnie; OT ma cykl życia 15–30 lat i rzadkie okna serwisowe, IT częste aktualizacje
4. Determinizm to gwarantowany najgorszy przypadek opóźnienia; sieć o małej średniej może mieć rzadkie, długie opóźnienia (kolejki, kolizje), które psują regulację
5. Mniejszy ruch do chmury (filtracja, agregacja), krótsze opóźnienie decyzji, praca przy utracie łącza, mniejsze koszty transmisji i przechowywania
</details>

## Źródła

- [PROFINET System Description (PI)](https://se.profibus.com/fileadmin/media/downloadsection/technical_description_%26_books/PROFINET_System_Description_engl_2018_Update.pdf) — model systemu, redundancja
- [EtherCAT Technology Group — technologia](https://www.ethercat.org/en/technology.html)
- [14.01 Architektura i modele sieci](../14-sieci-telekomunikacyjne/01-architektura-i-modele.md)
- [10.07 Regulacja cyfrowa](../10-automatyka/07-regulacja-cyfrowa.md)
