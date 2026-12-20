# 30.03 — CAN i CANopen

## Po co to jest

CAN (*Controller Area Network*) zaprojektowano w Boschu dla samochodów, ale jego cechy — arbitraż bez utraty ramek, priorytety, silne wykrywanie błędów, automatyczne wyłączanie uszkodzonych węzłów i tani sprzęt — sprawiły, że działa też w maszynach, windach, robotach, sprzęcie medycznym i rolniczym. **CANopen** (CiA 301) dodaje warstwę aplikacji: słownik obiektów, standardowe profile urządzeń (napędy, wejścia/wyjścia, enkodery) i mechanizmy konfiguracji. Ten temat daje rachunek, którego potrzeba do zaprojektowania sieci CAN: długość ramki, obciążenie, bit timing i długość magistrali.

## Teoria w pigułce

### Warstwa fizyczna (ISO 11898-2)

- Para skrętki CAN_H/CAN_L, terminatory 120 Ω na obu końcach (razem 60 Ω).
- Dwa stany: **dominujący** (logiczne 0, różnica ok. 2 V) i **recesywny** (logiczne 1, różnica ok. 0 V). Gdy jeden węzeł nadaje 0, a inny 1, na magistrali jest 0 — iloczyn przewodowy.
- Szybkość do 1 Mb/s (CAN klasyczny, CAN CC). Każdy węzeł musi „usłyszeć” bit wszystkich pozostałych przed punktem próbkowania (arbitraż, potwierdzenie ACK) — stąd zależność maksymalnej długości od szybkości. Praktyczne wartości: ok. 40 m przy 1 Mb/s, 100 m przy 500 kb/s, 250 m przy 250 kb/s, 500 m przy 125 kb/s.

### Ramka danych (format standardowy, identyfikator 11 bitów)

`SOF | identyfikator 11 | RTR | IDE | r0 | DLC 4 | dane 0–8 B | CRC 15 | ogranicznik | ACK | ogranicznik | EOF 7` + przerwa między ramkami 3 bity.

- **Identyfikator to priorytet** (mniejszy = ważniejszy), nie adres węzła. Każdy węzeł odbiera wszystko i filtruje sprzętowo.
- **Arbitraż bitowy**: węzły nadają identyfikator jednocześnie i porównują z magistralą; kto nadał 1, a widzi 0, przerywa i staje się odbiornikiem. Wygrywający kontynuuje bez straty czasu.
- **Bit stuffing**: po 5 jednakowych bitach nadajnik wstawia bit przeciwny (od SOF do CRC) — zapewnia zbocza do synchronizacji. Długość ramki zależy więc od danych; najgorszy przypadek dla $n$ bajtów (z przerwą 3 bity): $47 + 8n + \lfloor (34 + 8n - 1)/4 \rfloor$ bitów, czyli 135 bitów dla 8 B.
- **Wykrywanie błędów**: CRC-15, sprawdzanie bitu (nadajnik czyta, co nadał), stuffingu, formy i potwierdzenia. Węzeł, który wykryje błąd, nadaje ramkę błędu (6 bitów dominujących) — ramka jest odrzucana przez wszystkich i powtarzana.
- **Ograniczanie awarii**: liczniki błędów nadawania i odbioru; stany *error active* → *error passive* (licznik > 127) → *bus off* (licznik nadawania > 255) — uszkodzony węzeł sam się odłącza.

### Bit timing

Bit dzieli się na kwanty czasu $t_q$ (z preskalera zegara): segment synchronizacji (1 $t_q$), segment propagacji i fazy 1 (razem TSEG1) oraz faza 2 (TSEG2). **Punkt próbkowania** — zwykle 75–87,5% bitu (CiA zaleca ok. 87,5% dla CANopen). SJW (*synchronization jump width*) pozwala korygować odchyłki oscylatorów; wymagana dokładność zegara to ułamek procenta — rezonator ceramiczny bywa za słaby, kwarc wystarcza.

### Obciążenie i czasy odpowiedzi

Obciążenie magistrali $U = \sum_i C_i / T_i$ (czas ramki przez okres). Utrzymuje się je poniżej 50–70%, by zostawić zapas na ramki błędów i zdarzenia. Najgorszy czas odpowiedzi komunikatu $i$ = najdłuższa ramka o niższym priorytecie, która właśnie się zaczęła (blokowanie), + wszystkie ramki o wyższym priorytecie, które mogą pojawić się w tym czasie, + własna ramka — analiza jak dla szeregowania stałopriorytetowego w RTOS ([26.01](../26-rtos-i-embedded-linux/01-systemy-czasu-rzeczywistego.md)).

### CANopen (CiA 301)

- **Słownik obiektów** (indeks 16-bit + podindeks 8-bit): parametry komunikacji (0x1000–0x1FFF), dane producenta (0x2000–0x5FFF), profil urządzenia (0x6000–0x9FFF). Opis w pliku EDS.
- **SDO** (*service data object*) — dostęp do dowolnego obiektu słownika (konfiguracja), klient–serwer, z potwierdzeniem.
- **PDO** (*process data object*) — dane procesowe do 8 B bez narzutu protokołu, wysyłane cyklicznie (po komunikacie SYNC) lub zdarzeniowo; mapowanie PDO określa, które obiekty są w ramce.
- **NMT** — zarządzanie stanem węzłów (pre-operational, operational, stopped), **heartbeat** — nadzór obecności, **EMCY** — komunikaty awaryjne.
- Identyfikator = kod funkcji + numer węzła (1–127), np. TPDO1 węzła 5 to 0x180 + 5 = 0x185.
- Profile: CiA 402 (napędy — maszyna stanów, tryby pozycja/prędkość/moment), CiA 401 (I/O), CiA 406 (enkodery). **J1939** to alternatywna warstwa wyższa dla pojazdów ciężarowych i maszyn rolniczych.

## Przykład rozwiązany

Ramka z identyfikatorem 0x123 i 8 bajtami zer: 98 bitów od SOF do CRC, 14 bitów wstawionych, razem ze stałymi polami 125 bitów (250 µs przy 500 kb/s). Te same dane 0x55 (naprzemienne bity): tylko 1 bit wstawiony, 112 bitów. Najgorszy przypadek wzoru: 135 bitów.

Arbitraż 0x65A, 0x659 i 0x6F0: na bicie 3 odpada 0x6F0 (nadał 1, magistrala 0), na bicie 9 odpada 0x65A; wygrywa 0x659 — najmniejszy identyfikator.

Zestaw komunikatów przy 500 kb/s (8 B co 1 ms, 8 B co 5 ms, 4 B co 10 ms, 8 B co 10 ms, 8 B co 20 ms, 2 B co 100 ms) obciąża magistralę w 38,5% w najgorszym przypadku stuffingu — bezpiecznie.

Bit timing przy zegarze 40 MHz i 500 kb/s: preskaler 4 daje 20 $t_q$ na bit; TSEG1 = 15, TSEG2 = 4, punkt próbkowania 80%. Szacunek długości z samego czasu propagacji (5 ns/m, 300 ns opóźnienia układów tam i z powrotem, próbkowanie w 80% bitu): ok. 50 m przy 1 Mb/s, 130 m przy 500 kb/s — więcej niż wartości praktyczne, bo te uwzględniają też tolerancję zegarów, odgałęzienia i zapas.

## Typowe pułapki

- **Jeden węzeł na magistrali** — nikt nie potwierdza (ACK), nadajnik powtarza ramkę w nieskończoność i przechodzi w stan error passive.
- **Brak lub nadmiar terminatorów** — odbicia na zboczach, błędy przy wyższych szybkościach; pomiar omomierzem między CAN_H i CAN_L przy wyłączonym zasilaniu powinien dać ok. 60 Ω.
- **Różne punkty próbkowania w węzłach** — działa na krótkim kablu, zawodzi na długim.
- **Traktowanie identyfikatora jak adresu** — dwa węzły nadające ten sam identyfikator z różnymi danymi powodują błędy bitów.
- **Obciążenie bliskie 100%** — komunikaty o niskim priorytecie nigdy nie wygrywają arbitrażu.
- **Brak obsługi bus off** — węzeł po serii błędów milknie na zawsze, jeśli oprogramowanie go nie przywróci.

## Ćwiczenie komputerowe

Budowa ramki CAN z CRC-15 i bit stuffingiem, symulacja arbitrażu, obciążenie magistrali, bit timing i szacunek długości:

```python
import numpy as np

def bity_ramki_can(ident, dane: bytes):
    """Ramka standardowa CAN 2.0A: SOF..CRC (podlegające bit stuffingowi) + pola stałe."""
    bity = [0]                                            # SOF
    bity += [(ident >> (10-i)) & 1 for i in range(11)]    # identyfikator
    bity += [0, 0, 0]                                     # RTR, IDE, r0
    dlc = len(dane)
    bity += [(dlc >> (3-i)) & 1 for i in range(4)]
    for b in dane:
        bity += [(b >> (7-i)) & 1 for i in range(8)]
    # CRC-15 (wielomian 0x4599)
    crc = 0
    for b in bity:
        nast = b ^ ((crc >> 14) & 1)
        crc = (crc << 1) & 0x7FFF
        if nast:
            crc ^= 0x4599
    bity += [(crc >> (14-i)) & 1 for i in range(15)]
    return bity
def stuffing(bity):
    """Po 5 jednakowych bitach wstawiany jest bit przeciwny."""
    wyj, licz, ost = [], 0, None
    for b in bity:
        wyj.append(b)
        licz = licz + 1 if b == ost else 1
        ost = b
        if licz == 5:
            wyj.append(1 - b); ost = 1 - b; licz = 1
    return wyj
STALE = 1 + 1 + 1 + 7 + 3                                 # ogranicznik CRC, ACK, ogranicznik ACK, EOF, przerwa IFS
for ident, dane in [(0x123, bytes(8)), (0x123, bytes([0x55]*8)), (0x7FF, bytes([0xFF]*8)), (0x000, bytes(8)), (0x100, bytes(2))]:
    b = bity_ramki_can(ident, dane)
    s = stuffing(b)
    print(f"ID 0x{ident:03X}, dane {dane[:2].hex()}…({len(dane)} B): {len(b)} bitów przed stuffingiem, "
          f"{len(s)-len(b)} bitów wstawionych, ramka razem {len(s)+STALE} bitów")
# Najgorszy przypadek (wzór): 47 + 8n + floor((34 + 8n − 1)/4)
for n in (0, 2, 8):
    print(f"najgorszy przypadek dla {n} B: {47 + 8*n + (34 + 8*n - 1)//4} bitów")

# Arbitraż: wygrywa najmniejszy identyfikator (dominujące 0 nadpisuje recesywne 1)
uczestnicy = [0x65A, 0x659, 0x6F0]
aktywni = list(uczestnicy)
for i in range(11):
    bity = {u: (u >> (10-i)) & 1 for u in aktywni}
    magistrala = min(bity.values())                       # iloczyn przewodowy (AND)
    przegrani = [u for u in aktywni if bity[u] != magistrala]
    aktywni = [u for u in aktywni if bity[u] == magistrala]
    if przegrani:
        print(f"bit {i}: magistrala={magistrala}, odpadają {[hex(p) for p in przegrani]}")
print("wygrywa", hex(aktywni[0]))

# Obciążenie magistrali: zestaw komunikatów okresowych
R = 500e3
kom = [(0x080, 8, 0.001), (0x100, 8, 0.005), (0x200, 4, 0.010), (0x300, 8, 0.010), (0x400, 8, 0.020), (0x500, 2, 0.100)]
obc = sum((47 + 8*n + (34 + 8*n - 1)//4) / R / T for _, n, T in kom)
print(f"obciążenie magistrali (najgorszy przypadek stuffingu): {obc*100:.1f} %")

# Bit timing: zegar 40 MHz, 500 kb/s -> 80 kwantów; punkt próbkowania 80 %
f_clk, R = 40e6, 500e3
for presc in (1, 2, 4, 5, 8):
    N = f_clk / presc / R
    if N == int(N) and 8 <= N <= 25:
        N = int(N); tseg1 = round(0.8*N) - 1; tseg2 = N - 1 - tseg1
        print(f"preskaler {presc}: {N} tq na bit, Sync=1, TSEG1={tseg1}, TSEG2={tseg2}, próbkowanie {(1+tseg1)/N*100:.1f} %")
# Długość magistrali: bit musi dojść i wrócić (ACK, arbitraż) przed punktem próbkowania
v = 2e8                                     # ok. 5 ns/m w skrętce
t_ukl = 2 * 150e-9                          # opóźnienie nadajnik+odbiornik+kontroler w obu węzłach
for R in (1e6, 500e3, 250e3, 125e3):
    L = (0.8/R - t_ukl) / 2 * v                # sygnał tam i z powrotem przed punktem próbkowania
    print(f"{R/1e3:6.0f} kb/s: maks. długość ok. {L:5.0f} m")
```

Rozszerzenia: policz najgorszy czas odpowiedzi każdego komunikatu z zestawu (iteracja jak w analizie RTA); dodaj ramkę z identyfikatorem 29-bitowym (format rozszerzony); podłącz dwa mikrokontrolery z nadajnikami-odbiornikami CAN i zmierz ramkę oscyloskopem lub analizatorem z dekoderem CAN; na Linuksie użyj SocketCAN (`vcan0`, `candump`, `cansend`) i biblioteki python-can.

## Zadania

1. Ile trwa najdłuższa ramka z 8 B danych przy 250 kb/s?
2. Dlaczego bit stuffing jest konieczny w CAN?
3. Komunikat 8 B wysyłany co 2 ms przy 500 kb/s — jakie obciążenie wnosi w najgorszym przypadku?
4. Jaki identyfikator ma TPDO1 węzła CANopen nr 10?
5. Węzeł przeszedł w stan bus off. Co to oznacza i co powinno zrobić oprogramowanie?

<details>
<summary>Odpowiedzi</summary>

1. 135 bitów × 4 µs = 540 µs
2. CAN koduje NRZ bez osobnego zegara; odbiorniki synchronizują się na zboczach recesywny→dominujący, a stuffing gwarantuje zbocze co najwyżej co 6 bitów (i odróżnia dane od ramki błędu)
3. $135\cdot 2\,\mu\text{s}/2\,\text{ms} = 13\text{,}5\%$
4. 0x180 + 10 = 0x18A
5. Licznik błędów nadawania przekroczył 255 — węzeł odłączył się od magistrali; oprogramowanie powinno zarejestrować zdarzenie, odczekać (wymagane 128 × 11 bitów recesywnych) i ostrożnie spróbować powrotu, ograniczając liczbę prób
</details>

## Źródła

- [TI SLOA101 — Introduction to the Controller Area Network (PDF)](https://www.ti.com/lit/pdf/sloa101)
- [CAN in Automation — CANdictionary (PDF, 2026)](https://can-cia.org/fileadmin/cia/documents/brochures/can_dictionary_v13_2026.pdf) — pojęcia CAN CC, FD, XL i CANopen
- [CAN in Automation — CAN FD: the basic idea](https://www.can-cia.org/can-knowledge/can-fd-the-basic-idea)
- [09.06 CAN, RS-485, USB, radio](../09-mikrokontrolery-embedded/06-can-rs485-usb-radio.md)
- [31.03 CAN FD i CAN XL](../31-elektronika-samochodowa/03-can-fd-i-can-xl.md)
