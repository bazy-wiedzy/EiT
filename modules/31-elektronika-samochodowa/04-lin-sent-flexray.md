# 31.04 — LIN, SENT i inne magistrale czujnikowe

## Po co to jest

Nie każdy przełącznik w drzwiach czy czujnik ciśnienia potrzebuje CAN. Do tanich, wolnych węzłów — lusterek, foteli, oświetlenia wnętrza, wycieraczek, czujników deszczu — stosuje się **LIN**, jednoprzewodową magistralę opartą na zwykłym UART. Czujniki położenia, ciśnienia i przepustnicy wysyłają pomiary do sterownika przez **SENT** — jednokierunkowy, cyfrowy następca wyjścia analogowego. Te protokoły są proste, ale mają swoje pułapki czasowe; znajomość ich szczegółów przydaje się przy każdym projekcie z czujnikami samochodowymi.

## Teoria w pigułce

### LIN (LIN 2.2A, dziś ISO 17987)

- Jeden przewód sygnałowy (plus masa i zasilanie), poziomy względem napięcia akumulatora: recesywny ≈ $U_{bat}$ (rezystor podciągający 1 kΩ w węźle nadrzędnym, 30 kΩ w podrzędnych), dominujący ≈ 0 V. Szybkość do 20 kb/s (typowo 19,2 lub 9,6 kb/s), długość do 40 m, do 16 węzłów.
- **Nadrzędny–podrzędne**: węzeł nadrzędny (*commander*, zwykle sterownik nadwozia) nadaje nagłówek, a odpowiedź nadaje węzeł, do którego przypisany jest identyfikator (lub nadrzędny sam).
- **Nagłówek**: przerwa (*break*, co najmniej 13 bitów dominujących — dłużej niż jakikolwiek znak UART, więc jednoznacznie oznacza początek ramki), ogranicznik (1 bit recesywny), bajt synchronizacji 0x55 (naprzemienne zbocza, z których węzły podrzędne z tanim oscylatorem RC mierzą szybkość transmisji — tolerancja do ±14% przed synchronizacją), **chroniony identyfikator** PID: 6 bitów ID + 2 bity parzystości ($P_0 = ID_0 \oplus ID_1 \oplus ID_2 \oplus ID_4$, $P_1 = \neg(ID_1 \oplus ID_3 \oplus ID_4 \oplus ID_5)$).
- **Odpowiedź**: 1–8 B danych + suma kontrolna: odwrócona suma 8-bitowa z przeniesieniem (*carry* dodawane z powrotem); **klasyczna** — tylko dane (LIN 1.x i ramki diagnostyczne 0x3C/0x3D), **rozszerzona** — dane i PID (LIN 2.x).
- **Harmonogram** (*schedule table*): węzeł nadrzędny wysyła nagłówki w stałych szczelinach — determinizm bez arbitrażu. Czas nominalny ramki: $T_{nom} = (34 + 10(n+1))\,T_{bit}$; szczelina musi pomieścić $1\text{,}4\,T_{nom}$ (dopuszczalne przerwy między bajtami).
- Typy ramek: bezwarunkowe, wyzwalane zdarzeniem (kilka węzłów może odpowiedzieć na jeden nagłówek — przy kolizji nadrzędny przełącza się na odpytywanie), sporadyczne, diagnostyczne (0x3C żądanie, 0x3D odpowiedź — transport UDS przez LIN).
- **Plik LDF** opisuje sygnały, ramki i harmonogram; **NCF** — możliwości węzła. Usypianie (ramka 0x3C z pierwszym bajtem 0x00) i budzenie (impuls dominujący 250 µs–5 ms).

### SENT (SAE J2716)

- Jednokierunkowo: czujnik → sterownik, jeden przewód sygnałowy, otwarty kolektor z podciąganiem.
- Podstawowa jednostka czasu — **tick** (3–90 µs, typowo 3 µs); czujnik może mieć tani oscylator z odchyłką do ±20%, bo każda ramka zaczyna się **impulsem synchronizacji i kalibracji** o długości 56 ticków (od zbocza opadającego do opadającego), z którego odbiornik mierzy rzeczywisty tick.
- Każdy półbajt (*nibble*) to okres 12–27 ticków (wartość 0–15 + 12), z czego pierwsze 4–5 ticków stan niski.
- Ramka: synchronizacja, półbajt statusu (może nieść wolny kanał szeregowy — dane diagnostyczne bit po bicie w kolejnych ramkach), do 6 półbajtów danych (np. dwa kanały 12-bitowe — główny i odwrócony lub drugi czujnik), półbajt **CRC-4** danych, opcjonalny impuls pauzy (stała długość ramki).
- Rozdzielczość 12 bitów, ramka ok. 0,5–1 ms, ilość przewodów jak dla czujnika analogowego, ale odporność cyfrowa i diagnostyka.

### Inne

- **PSI5** — czujniki poduszek powietrznych: dwuprzewodowo, zasilanie i dane prądowe (modulacja prądu), Manchester, synchronizacja ze sterownika, 125–189 kb/s.
- **FlexRay** — 10 Mb/s, harmonogram czasowy (TDMA) w części statycznej cyklu i część dynamiczna, dwa kanały dla redundancji, synchronizacja zegarów; stosowany w podwoziu i układach X-by-wire, dziś zastępowany przez CAN FD/XL i Ethernet z TSN.
- **MOST** (światłowód, multimedia) — historyczny.

## Przykład rozwiązany

Chronione identyfikatory: 0x10 → PID 0x50, 0x3C → 0x3C, 0x3D → 0x7D. Dane 0x4A, 0x55, 0x93, 0xE5: suma klasyczna 0xE6, rozszerzona (z PID 0x50) 0x96.

Czasy ramek LIN przy 19,2 kb/s: 2 B — nominalnie 3,33 ms (szczelina ≥ 4,67 ms), 4 B — 4,38 ms (≥ 6,12 ms), 8 B — 6,46 ms (≥ 9,04 ms). Harmonogram z kilkunastoma ramkami ma więc cykl rzędu 100 ms — wystarczy dla przełączników i siłowników komfortu, nie dla regulacji.

SENT: czujnik z dwoma kanałami 12-bitowymi (2731 i 1050), tick 3 µs, ale oscylator czujnika szybszy o 12% (rzeczywisty tick 3,36 µs) i jitter pomiaru zboczy 0,15 µs. Odbiornik z impulsu kalibracyjnego zmierzył tick 3,358 µs, poprawnie odczytał oba kanały i sprawdził CRC; ramka trwała 709 µs. Najdłuższa ramka (same 0xF) przy ticku 3 µs to 816 µs, najkrótsza 456 µs — bez impulsu pauzy długość zależy od danych.

## Typowe pułapki

- **Brak odpowiedzi węzła LIN mylony z błędem sumy** — po nagłówku z nieprzypisanym ID cisza jest poprawna.
- **Zła wersja sumy kontrolnej** — LIN 2.x używa rozszerzonej poza ramkami diagnostycznymi.
- **Za krótka szczelina harmonogramu** — węzły z wolnym oprogramowaniem odpowiadają z przerwami między bajtami i ramka nie mieści się w szczelinie.
- **Wykrywanie przerwy LIN zwykłym UART** — przerwa wygląda jak błąd ramki z bajtem 0x00; trzeba sprzętowej detekcji przerwy (LIN break detect) lub obsługi błędu ramki.
- **SENT dekodowany ze stałym tickiem** — przy odchyłce ±20% oscylatora czujnika wartości półbajtów się przesuwają; zawsze skalować impulsem kalibracyjnym i sprawdzać jego zgodność z poprzednim (±1,5625%).

## Ćwiczenie komputerowe

Obliczanie PID i sum kontrolnych LIN, czasy ramek i szczelin harmonogramu, koder i dekoder SENT z kalibracją ticku i CRC-4:

```python
import numpy as np
rng = np.random.default_rng(4)

# --- LIN ---
def pid(ident):
    """Chroniony identyfikator: 6 bitów ID + parzystości P0 = ID0^ID1^ID2^ID4, P1 = ¬(ID1^ID3^ID4^ID5)."""
    b = [(ident >> i) & 1 for i in range(6)]
    p0 = b[0] ^ b[1] ^ b[2] ^ b[4]
    p1 = 1 - (b[1] ^ b[3] ^ b[4] ^ b[5])
    return ident | (p0 << 6) | (p1 << 7)
def suma_kontrolna(dane, pid_bajt=None):
    """Odwrócona suma 8-bitowa z przeniesieniem; rozszerzona (LIN 2.x) obejmuje też PID."""
    s = pid_bajt if pid_bajt is not None else 0
    for d in dane:
        s += d
        if s > 255:
            s -= 255
    return (~s) & 0xFF
for i in (0x10, 0x3C, 0x3D):
    print(f"ID 0x{i:02X} -> PID 0x{pid(i):02X}")
dane = [0x4A, 0x55, 0x93, 0xE5]
print(f"dane {[hex(d) for d in dane]}: suma klasyczna 0x{suma_kontrolna(dane):02X}, "
      f"rozszerzona (PID 0x{pid(0x10):02X}) 0x{suma_kontrolna(dane, pid(0x10)):02X}")
# Czas ramki: nominalnie 34 bity nagłówka + 10·(n+1) bitów odpowiedzi; dopuszczalnie 1,4 × nominał
for n in (2, 4, 8):
    T_nom = (34 + 10*(n + 1)) / 19200
    print(f"LIN 19,2 kb/s, {n} B: ramka nominalnie {T_nom*1e3:.2f} ms, slot w harmonogramie ≥ {1.4*T_nom*1e3:.2f} ms")

# --- SENT (SAE J2716): sygnał z czujnika do sterownika ---
def crc4_sent(nibble):
    """CRC-4 (wielomian x^4+x^3+x^2+1), ziarno 5, zalecana wersja z dodatkowym zerowym półbajtem."""
    tab = [0, 13, 7, 10, 14, 3, 9, 4, 1, 12, 6, 11, 15, 2, 8, 5]
    c = 5
    for n in list(nibble) + [0]:
        c = tab[c] ^ n
    return c
def koduj(status, dane, tick, odchylka=0.0):
    t_tick = tick*(1 + odchylka)                            # oscylator RC czujnika może odbiegać o ±20 %
    pol = [status] + dane + [crc4_sent(dane)]
    okresy = [56] + [12 + n for n in pol]
    return np.array(okresy) * t_tick
def dekoduj(okresy_s):
    t_tick = okresy_s[0] / 56                               # impuls kalibracyjny mierzy rzeczywisty tick
    nib = [int(round(p / t_tick)) - 12 for p in okresy_s[1:]]
    status, dane, crc = nib[0], nib[1:-1], nib[-1]
    return t_tick, status, dane, crc == crc4_sent(dane)
# czujnik ciśnienia: dwa kanały 12-bitowe (3 + 3 półbajty), tick 3 µs, oscylator +12 % odchyłki
k1, k2 = 2731, 1050
dane = [(k1 >> 8) & 0xF, (k1 >> 4) & 0xF, k1 & 0xF, (k2 >> 8) & 0xF, (k2 >> 4) & 0xF, k2 & 0xF]
okr = koduj(0b0000, dane, 3e-6, 0.12)
okr_zm = okr + rng.normal(0, 0.15e-6, len(okr))           # jitter pomiaru zboczy
tt, st, d, ok = dekoduj(okr_zm)
odczyt = ((d[0] << 8) | (d[1] << 4) | d[2], (d[3] << 8) | (d[4] << 4) | d[5])
print(f"SENT: zmierzony tick {tt*1e6:.3f} µs, kanały {odczyt}, CRC {'OK' if ok else 'BŁĄD'}, "
      f"ramka {okr.sum()*1e6:.0f} µs")
print(f"najdłuższa ramka (6 półbajtów 0xF) przy ticku 3 µs: {(56 + 8*27)*3:.0f} µs, najkrótsza: {(56 + 8*12)*3:.0f} µs")
```

Rozszerzenia: zaimplementuj węzeł podrzędny LIN na mikrokontrolerze z UART i detekcją przerwy; ułóż harmonogram dla pięciu węzłów z różnymi okresami; dodaj wolny kanał szeregowy SENT (bity w półbajcie statusu w 16 kolejnych ramkach); porównaj CRC-4 SENT w wersji „legacy” (bez dodatkowego zera) i zalecanej.

## Zadania

1. Ile trwa nominalnie ramka LIN z 4 B danych przy 9,6 kb/s?
2. Oblicz PID dla ID = 0x01.
3. Po co LIN-owi bajt synchronizacji 0x55?
4. Impuls kalibracyjny SENT trwał 182 µs. Jaki jest rzeczywisty tick i jaką wartość ma półbajt o okresie 64 µs?
5. Dlaczego czujnik przepustnicy wysyła przez SENT dwa kanały o przeciwnych charakterystykach?

<details>
<summary>Odpowiedzi</summary>

1. $(34 + 50)/9600 = 8\text{,}75$ ms
2. ID = 000001: $P_0 = 1\oplus 0\oplus 0\oplus 0 = 1$, $P_1 = \neg(0\oplus 0\oplus 0\oplus 0) = 1$ → PID = 0xC1
3. Naprzemienne zbocza pozwalają węzłom podrzędnym z niedokładnym oscylatorem RC zmierzyć rzeczywistą szybkość transmisji i dostroić UART przed odbiorem PID
4. Tick = 182/56 = 3,25 µs; 64/3,25 ≈ 19,7 → 20 ticków → wartość 20 − 12 = 8
5. Dla wykrywania uszkodzeń (wymaganie bezpieczeństwa funkcjonalnego): suma lub porównanie kanałów ujawnia błąd jednego toru pomiarowego, zwarcie lub zamrożenie wartości
</details>

## Źródła

- [LIN Specification Package 2.2A (PDF)](https://community.nxp.com/pwmxy87654/attachments/pwmxy87654/16-bit/18786/3/LIN_Specification_Package_2.2A.pdf)
- [Microchip — LIN Data Link Layer](https://developerhelp.microchip.com/xwiki/bin/view/applications/lin/data-link-layer/)
- [Allegro AN296244 — Using SENT output protocol (PDF)](https://www.allegromicro.com/-/media/files/application-notes/an296244-using-sent-output-protocol-with-a17700.pdf?sc_lang=en)
- [NXP/Freescale AN4852 — Using the SENT transmitter module (PDF)](https://investors.freescale.com/docs/en/application-note/AN4852.pdf)
- [09.05 UART, SPI, I²C](../09-mikrokontrolery-embedded/05-uart-spi-i2c.md)
