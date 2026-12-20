# 30.02 — RS-485 i Modbus RTU

## Po co to jest

Modbus powstał w 1979 r. dla sterowników PLC i do dziś jest „językiem wspólnym” automatyki: mówią nim liczniki energii, falowniki, regulatory temperatury, czujniki, magazyny energii i falowniki fotowoltaiczne. Najczęściej działa na **RS-485** — różnicowej, wielopunktowej linii, która przenosi dane na setki metrów w zakłóceniach hali produkcyjnej. Umiejętność zbudowania ramki z CRC, policzenia czasów i poprawnego okablowania magistrali rozwiązuje większość problemów „urządzenie nie odpowiada”.

## Teoria w pigułce

### Warstwa fizyczna RS-485 (TIA/EIA-485)

- Para skrętki A/B (różnie oznaczane przez producentów!), sygnał różnicowy; odbiornik rozpoznaje stan przy różnicy co najmniej ±200 mV, nadajnik daje co najmniej 1,5 V na obciążeniu 54 Ω.
- Do 32 **obciążeń jednostkowych** (nowsze nadajniki-odbiorniki 1/4 lub 1/8 obciążenia — do 128–256 urządzeń), napięcie wspólne od −7 do +12 V.
- Długość do ok. 1200 m przy niskich szybkościach; iloczyn długość × szybkość rzędu $10^8$ m·b/s jako orientacyjna granica.
- **Topologia magistrali** (łańcuch), krótkie odgałęzienia; **terminatory 120 Ω** tylko na obu końcach (dopasowanie do impedancji falowej skrętki, [11.03](../11-pole-em-linie-anteny/03-linie-transmisyjne.md)) — razem 60 Ω.
- **Polaryzacja spoczynkowa** (*fail-safe biasing*): rezystor do zasilania na linii A (lub B, zależnie od konwencji) i do masy na drugiej, by przy braku nadawania różnica przekraczała 200 mV i odbiorniki nie widziały szumu jako znaków. Wiele nowoczesnych nadajników-odbiorników ma wbudowany próg fail-safe.
- Półdupleks: nadajnik włączany sygnałem DE tylko na czas ramki — sterowanie DE z przerwania „koniec nadawania” UART (nie „bufor pusty”!), inaczej ucina się ostatni bajt.
- Masa: mimo transmisji różnicowej potrzebny jest przewód odniesienia (lub izolacja galwaniczna), by utrzymać napięcie wspólne w zakresie.

### Modbus — model danych

| Tablica | Dostęp | Typowe funkcje |
|---|---|---|
| Coils (bity wyjściowe) | odczyt/zapis | 0x01 odczyt, 0x05 zapis jednego, 0x0F zapis wielu |
| Discrete inputs (bity wejściowe) | odczyt | 0x02 |
| Holding registers (rejestry 16-bit) | odczyt/zapis | 0x03 odczyt, 0x06 zapis jednego, 0x10 zapis wielu |
| Input registers (rejestry 16-bit) | odczyt | 0x04 |

Rejestry są 16-bitowe big-endian; wartości 32-bitowe i zmiennoprzecinkowe zajmują dwa rejestry w kolejności ustalonej przez producenta (częsty problem: zamienione słowa). Adresy w ramce liczy się od 0, a dokumentacje często podają „rejestr 40001” — to ten sam rejestr 0 tablicy holding.

### Ramka RTU

`[adres 1 B][funkcja 1 B][dane 0–252 B][CRC 2 B, młodszy bajt pierwszy]`

- Adres 1–247, 0 = rozgłoszenie (bez odpowiedzi).
- Odpowiedź z błędem: funkcja z ustawionym najstarszym bitem (0x83) i kod wyjątku (1 — niedozwolona funkcja, 2 — niedozwolony adres, 3 — niedozwolona wartość, 4 — błąd urządzenia).
- **CRC-16/MODBUS**: wielomian 0x8005 w postaci odwróconej 0xA001, wartość początkowa 0xFFFF.
- **Granice ramek wyznacza cisza**: znak RTU ma 11 bitów (start, 8 danych, parzystość lub drugi bit stopu, stop); przerwa ≥ 3,5 znaku kończy ramkę, przerwa > 1,5 znaku wewnątrz ramki ją unieważnia. Powyżej 19 200 b/s specyfikacja zaleca stałe 1,75 ms (t3,5) i 0,75 ms (t1,5).
- **Modbus TCP**: ta sama jednostka PDU w ramce TCP (port 502) z nagłówkiem MBAP (identyfikator transakcji, długość, identyfikator jednostki), bez CRC.

## Przykład rozwiązany

Odczyt 10 rejestrów holding od adresu 0 z urządzenia 1: zapytanie `01 03 00 00 00 0A C5 CD`. Odpowiedź z wartościami 230, 2310, 2305, 2298, 501, 499, 0, 1, 65535, 42 ma 25 B (adres, funkcja, liczba bajtów 0x14 = 20, dane, CRC `E8 65`). Przekłamanie jednego bitu danych wykrywa CRC.

Czasy transakcji (zapytanie 8 B + odpowiedź 25 B + dwie przerwy t3,5 + 1 ms reakcji urządzenia): przy 9600 b/s znak trwa 1,146 ms, t3,5 = 4,010 ms, transakcja 46,8 ms (21 transakcji/s); przy 19 200 b/s — 23,9 ms (42/s); przy 115 200 b/s (t3,5 = 1,75 ms) — 7,7 ms (131/s). Przy wysokich szybkościach dominują przerwy i czas reakcji, nie transmisja.

Polaryzacja: dwa terminatory 120 Ω (60 Ω), zasilanie 5 V; aby uzyskać 200 mV, rezystory polaryzujące muszą spełniać $5\cdot 60/(2R_b + 60) \ge 0\text{,}2$, czyli $R_b \le 720$ Ω (w praktyce 560–680 Ω tylko w jednym miejscu magistrali).

## Typowe pułapki

- **Zamienione A i B** — część producentów oznacza odwrotnie; objaw: same błędy ramek.
- **Terminatory w każdym urządzeniu** — przy dziesięciu urządzeniach obciążenie spada do 12 Ω i nadajniki nie dają rady.
- **Brak polaryzacji** — w ciszy odbiorniki generują przypadkowe znaki, które psują wykrywanie początku ramki.
- **DE wyłączane za wcześnie** — ostatni bajt (często CRC) ucięty.
- **Wykrywanie końca ramki „po liczbie bajtów” bez timeoutu** — jedna przekłamana ramka rozsynchronizowuje odbiór na zawsze.
- **Kolejność słów w liczbach 32-bitowych** i adresy od 0 lub od 1 — zawsze sprawdzić z dokumentacją urządzenia.

## Ćwiczenie komputerowe

CRC-16/MODBUS, budowa i parsowanie ramek, wyjątki, czasy transakcji i dobór rezystorów polaryzujących:

```python
import struct

def crc16_modbus(data: bytes) -> int:
    """CRC-16/MODBUS: wielomian 0xA001 (odwrócony 0x8005), wartość początkowa 0xFFFF."""
    crc = 0xFFFF
    for b in data:
        crc ^= b
        for _ in range(8):
            crc = (crc >> 1) ^ 0xA001 if crc & 1 else crc >> 1
    return crc
def ramka(adres, funkcja, dane: bytes) -> bytes:
    pdu = bytes([adres, funkcja]) + dane
    return pdu + struct.pack("<H", crc16_modbus(pdu))     # CRC: najpierw młodszy bajt
# Odczyt 10 rejestrów (funkcja 0x03) od adresu 0 z urządzenia 1
zap = ramka(1, 0x03, struct.pack(">HH", 0, 10))
print("zapytanie:", zap.hex(" ").upper())
assert zap[-2:] == bytes([0xC5, 0xCD])                    # wartość z przykładów specyfikacji
# Odpowiedź: liczba bajtów + rejestry (big-endian)
rej = [230, 2310, 2305, 2298, 501, 499, 0, 1, 65535, 42]
odp = ramka(1, 0x03, bytes([2*len(rej)]) + struct.pack(">" + "H"*len(rej), *rej))
print("odpowiedź:", odp.hex(" ").upper())
def parsuj(r: bytes):
    if crc16_modbus(r[:-2]) != struct.unpack("<H", r[-2:])[0]:
        return "błąd CRC"
    if r[1] & 0x80:
        return f"wyjątek, kod {r[2]}"
    n = r[2]
    return list(struct.unpack(">" + "H"*(n//2), r[3:3+n]))
print("odczytane rejestry:", parsuj(odp))
uszk = bytearray(odp); uszk[5] ^= 0x04
print("po przekłamaniu jednego bitu:", parsuj(bytes(uszk)))
print("odpowiedź wyjątku (niedozwolony adres):", parsuj(ramka(1, 0x83, bytes([0x02]))))

# Czasy: znak RTU = 11 bitów (start, 8 danych, parzystość/stop, stop); odstęp między ramkami 3,5 znaku (min. 1,75 ms > 19,2 kb/s)
for bps in (9600, 19200, 115200):
    t_zn = 11 / bps
    t35 = 3.5*t_zn if bps <= 19200 else 1.75e-3
    t_cykl = (len(zap) + len(odp)) * t_zn + 2*t35 + 1e-3   # + 1 ms czasu reakcji urządzenia
    print(f"{bps:6d} b/s: znak {t_zn*1e3:.3f} ms, przerwa t3,5 = {t35*1e3:.3f} ms, transakcja 10 rejestrów {t_cykl*1e3:.1f} ms "
          f"-> {1/t_cykl:.0f} transakcji/s")
# RS-485: dwa terminatory 120 Ω (razem 60 Ω), polaryzacja spoczynkowa ≥ 200 mV dla jednoznacznego stanu
Vcc, Rt = 5.0, 60.0
Rb_max = (Vcc*Rt/0.2 - Rt) / 2
print(f"rezystory polaryzujące (do 5 V i do masy) najwyżej {Rb_max:.0f} Ω, by uzyskać ≥ 200 mV na 60 Ω")
```

Rozszerzenia: zaimplementuj funkcję 0x10 (zapis wielu rejestrów) i wyjątek dla zbyt dużej liczby rejestrów (powyżej 123); zbuduj wersję Modbus TCP z nagłówkiem MBAP; przetestuj z prawdziwym urządzeniem lub symulatorem (biblioteka pymodbus) przez konwerter USB–RS-485.

## Zadania

1. Ile wynosi czas t3,5 przy 38 400 b/s według zaleceń specyfikacji?
2. Ile maksymalnie rejestrów można odczytać jedną funkcją 0x03 i dlaczego?
3. Urządzenie odpowiada `01 83 02 C0 F1`. Co to znaczy?
4. Magistrala ma 15 urządzeń, w każdym włączony terminator 120 Ω. Jaka jest rezystancja obciążenia nadajnika?
5. Dlaczego przy 115 200 b/s skrócenie czasu reakcji urządzenia daje więcej niż dalsze zwiększanie szybkości?

<details>
<summary>Odpowiedzi</summary>

1. 1,75 ms (powyżej 19 200 b/s wartość stała)
2. 125 — odpowiedź ma pole liczby bajtów 1 B i PDU ograniczone do 253 B: $2\cdot 125 = 250$ B danych
3. Wyjątek dla funkcji 0x03, kod 2: niedozwolony adres danych (rejestr poza zakresem urządzenia)
4. $120/15 = 8$ Ω — za mało dla nadajnika RS-485 (min. 54 Ω), terminatory zostawia się tylko na końcach
5. Transmisja 33 B to przy 115 200 b/s ok. 3,2 ms, a przerwy (2 × 1,75 ms) i reakcja urządzenia (1 ms) dają ponad połowę czasu transakcji; tych składników szybkość łącza nie skraca
</details>

## Źródła

- [Modbus Organization — specyfikacje](https://modbus.org/modbus-specifications) — Application Protocol V1.1b3, Modbus over Serial Line V1.02
- [09.06 CAN, RS-485, USB, radio](../09-mikrokontrolery-embedded/06-can-rs485-usb-radio.md)
- [09.05 UART, SPI, I²C](../09-mikrokontrolery-embedded/05-uart-spi-i2c.md)
- [13.06 Kodowanie kanałowe](../13-telekomunikacja/06-kodowanie-kanalowe.md) — kody CRC
