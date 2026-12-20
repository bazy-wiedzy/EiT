# 31.03 — CAN FD i CAN XL

## Po co to jest

Klasyczny CAN (CAN CC) przenosi tylko 8 bajtów w ramce przy maksymalnie 1 Mb/s, a jego sprawność to ok. 50%. Wraz z rosnącą ilością danych (aktualizacje oprogramowania, uwierzytelnianie ramek, czujniki o wysokiej rozdzielczości) to za mało. **CAN FD** (2012, ISO 11898-1:2015) dodał drugą, szybszą fazę transmisji danych i ramki do 64 B, zachowując arbitraż i odporność CAN. **CAN XL** (CiA 610, standaryzowany w ISO 11898-1:2024) idzie dalej: do 2048 B i 10–20 Mb/s, celując w szkielet strefowy obok Ethernetu. Ten temat uczy liczyć czasy ramek i zrozumieć, co ogranicza szybkość fazy danych.

## Teoria w pigułce

Podstawy CAN (arbitraż, stuffing, bit timing, obsługa błędów) są w [30.03](../30-sieci-przemyslowe-i-iot/03-can-i-canopen.md).

### CAN FD

- **Dwie szybkości**: faza arbitrażu z szybkością nominalną (np. 500 kb/s — wszystkie węzły muszą „słyszeć się” w obrębie bitu, więc długość magistrali ogranicza tę szybkość jak w CAN CC) i faza danych z szybkością danych (2, 5, do 8 Mb/s) — po wygraniu arbitrażu nadaje tylko jeden węzeł, a pozostali tylko słuchają, więc czas propagacji tam i z powrotem przestaje ograniczać bit.
- **Bity sterujące**: FDF (ramka FD), **BRS** (*bit rate switch* — przełączenie na szybkość danych w punkcie próbkowania tego bitu), ESI (stan błędu nadajnika). Brak ramek zdalnych (RTR).
- **DLC** do 15: długości 0–8, 12, 16, 20, 24, 32, 48, 64 B.
- **CRC-17** (do 16 B) lub **CRC-21** (powyżej 16 B), licznik bitów stuffingu (*stuff bit count*, 3 bity w kodzie Graya + parzystość) i **stałe bity stuffingu** co 4 bity w polu CRC — poprawki po wykryciu słabości wczesnej wersji protokołu (dlatego istnieje „ISO CAN FD” i niezgodny z nim „non-ISO CAN FD”).
- **Węzły tylko-CAN CC** na magistrali z ramkami FD zgłaszają błędy formy — wszystkie węzły muszą obsługiwać FD (lub używać nadajników-odbiorników z filtrem FD).
- **Kompensacja opóźnienia nadajnika** (TDC): nadajnik sprawdza każdy swój bit, odczytując go z magistrali. Przy 5 Mb/s bit trwa 200 ns, a opóźnienie pętli nadajnik → magistrala → odbiornik → kontroler sięga ponad 200 ns — bit wraca, gdy nadawany jest już następny. Kontroler mierzy opóźnienie na zboczu bitu FDF→res i porównuje odczyt w **wtórnym punkcie próbkowania** przesuniętym o to opóźnienie.
- **Pierścienie (ringing)** po zboczach i asymetria nadajników-odbiorników ograniczają szybkość danych w topologiach z odgałęzieniami; stąd nadajniki-odbiorniki **SIC** (*signal improvement capability*, CiA 601-4) tłumiące odbicia — umożliwiają 5–8 Mb/s w typowych wiązkach.
- CiA zaleca jednakowy punkt próbkowania we wszystkich węzłach (np. 80% w fazie nominalnej, 70–80% w fazie danych) i jednakowy stosunek kwantów czasu.

### CAN XL

- Ramki do 2048 B danych, nagłówek z polami: typ ładunku (SDT — np. tunelowana ramka Ethernet, CAN CC/FD), identyfikator wirtualnej sieci (VCID), pole akceptacji (32 bity), osobne CRC nagłówka i ramki (CRC-32).
- Faza danych z **przełączaniem trybu nadajnika-odbiornika** (PWM, CAN SIC XL według CiA 610-3) — w fazie danych poziomy są symetryczne i aktywnie wymuszane, co pozwala na 10–20 Mb/s.
- Stałe bity stuffingu co 10 bitów w fazie danych zamiast dynamicznego stuffingu — przewidywalna długość ramki.
- Bezpieczeństwo przez **CANsec** (CiA 613-2): uwierzytelnianie i szyfrowanie na poziomie warstwy łącza.
- Rola: szkielet w architekturze strefowej o niższym koszcie niż Ethernet przy zachowaniu arbitrażu z priorytetami; może przenosić ramki Ethernet (tunelowanie).

## Przykład rozwiązany

Czas ramki w najgorszym przypadku stuffingu (format standardowy, 500 kb/s w fazie arbitrażu):

| Ładunek | CAN CC 500 kb/s | CAN FD bez BRS | CAN FD 500k/2M | CAN FD 500k/5M |
|---|---|---|---|---|
| 8 B | 270,0 µs | 294,0 µs | 124,5 µs | 90,6 µs |
| 16 B | 540,0 µs (2 ramki) | 454,0 µs | 164,5 µs | 106,6 µs |
| 32 B | 1080,0 µs (4 ramki) | 784,0 µs | 247,0 µs | 139,6 µs |
| 64 B | 2160,0 µs (8 ramek) | 1424,0 µs | 407,0 µs | 203,6 µs |

Przy 8 B bez przełączania szybkości CAN FD jest nawet wolniejszy od CAN CC (dłuższe CRC i pola sterujące). Przepływność użyteczna przy 64 B: 1,26 Mb/s przy 2 Mb/s w fazie danych (63% szybkości danych), 2,51 Mb/s przy 5 Mb/s (50% — faza arbitrażu i zakończenia przy 500 kb/s waży coraz więcej). CAN CC z ramkami 8 B daje tylko 0,237 Mb/s.

CAN XL (przybliżenie z nagłówkiem ok. 100 bitów i 10% stałych bitów stuffingu): 2048 B przy 10 Mb/s — ramka ok. 1903,2 µs, przepływność 8,61 Mb/s; przy 20 Mb/s — 16,44 Mb/s.

Kompensacja opóźnienia przy pętli 255 ns: przy 1 Mb/s to 25,5% bitu, przy 2 Mb/s 51,0%, przy 5 Mb/s 127,5% i przy 8 Mb/s 204,0% bitu — powyżej ok. 2 Mb/s TDC jest konieczna.

## Typowe pułapki

- **Stary węzeł CAN CC na magistrali z ramkami FD** — niszczy każdą ramkę FD ramkami błędów.
- **Różne punkty próbkowania fazy danych w węzłach** — działa przy 2 Mb/s, zawodzi przy 5 Mb/s.
- **Brak włączonej TDC** przy szybkości danych powyżej ok. 1–2 Mb/s — nadajnik widzi błędy bitów we własnych ramkach.
- **Długie odgałęzienia i gwiazdy** z wysoką szybkością danych — pierścienie po zboczach przekłamują bity; pomaga topologia liniowa, terminacja i nadajniki SIC.
- **Wybór CAN FD bez BRS „dla kompatybilności”** — dłuższe ramki bez zysku szybkości.

## Ćwiczenie komputerowe

Czasy ramek CAN CC, CAN FD i (w przybliżeniu) CAN XL, przepływność użyteczna i ocena potrzeby kompensacji opóźnienia nadajnika:

```python
import math

DLC_DL = [0, 1, 2, 3, 4, 5, 6, 7, 8, 12, 16, 20, 24, 32, 48, 64]
def can_cc(n, R):
    bity = 47 + 8*n + (34 + 8*n - 1)//4                   # najgorszy przypadek bit stuffingu
    return bity / R
def can_fd(n, R_nom, R_dat, brs=True):
    assert n in DLC_DL
    arb = 17                                               # SOF, ID 11, RRS, IDE, FDF, res, BRS (szybkość nominalna)
    dane = 1 + 4 + 8*n                                     # ESI, DLC, dane (już po przełączeniu)
    crc = 17 if n <= 16 else 21
    stuff_dyn = (arb + dane - 1)//4                        # najgorszy przypadek stuffingu dynamicznego
    st_arb = round(stuff_dyn * arb/(arb + dane))
    st_dat = stuff_dyn - st_arb
    pole_crc = 4 + crc                                     # licznik stuffingu (SBC) + CRC
    fixed = math.ceil(pole_crc/4)                          # stałe bity stuffingu co 4 bity w polu CRC
    koniec = 1 + 1 + 1 + 7 + 3                             # ogranicznik CRC, ACK, ogranicznik ACK, EOF, IFS (nominalnie)
    if not brs:
        R_dat = R_nom
    t = (arb + st_arb + koniec)/R_nom + (dane + st_dat + pole_crc + fixed)/R_dat
    return t
print("ładunek  CAN CC 500k   CAN FD 500k/500k   CAN FD 500k/2M   CAN FD 500k/5M")
for n in (8, 16, 32, 64):
    cc = f"{can_cc(n, 500e3)*1e6:9.1f} µs" if n <= 8 else f"{math.ceil(n/8)*can_cc(8, 500e3)*1e6:6.1f} µs ({math.ceil(n/8)} ramki)"
    print(f"{n:5d} B  {cc:>18s}  {can_fd(n, 500e3, 500e3, False)*1e6:12.1f} µs  "
          f"{can_fd(n, 500e3, 2e6)*1e6:12.1f} µs  {can_fd(n, 500e3, 5e6)*1e6:12.1f} µs")
for R_d in (2e6, 5e6):
    t = can_fd(64, 500e3, R_d)
    print(f"CAN FD 500k/{R_d/1e6:.0f}M, 64 B: przepływność użyteczna {64*8/t/1e6:.2f} Mb/s (sprawność {64*8/t/R_d*100:.0f} % szybkości danych)")
print(f"CAN CC 500k, 8 B: przepływność użyteczna {64/can_cc(8, 500e3)/1e6:.3f} Mb/s")

# CAN XL (przybliżenie): faza arbitrażu ok. 30 bitów + 15 bitów końcowych przy 500 kb/s;
# faza danych: nagłówek ~100 bitów + dane + stałe bity stuffingu (1 na 10)
for n, R_d in [(64, 10e6), (512, 10e6), (2048, 10e6), (2048, 20e6)]:
    t = 45/500e3 + (8*n + 100)*1.1/R_d
    print(f"CAN XL {n:4d} B przy {R_d/1e6:.0f} Mb/s: ramka ok. {t*1e6:7.1f} µs, przepływność {8*n/t/1e6:.2f} Mb/s")

# Kompensacja opóźnienia nadajnika (TDC): przy wysokiej szybkości danych opóźnienie pętli TX→RX przekracza bit
petla = 255e-9                                             # opóźnienie nadajnika-odbiornika i kontrolera (najgorsze)
for R_d in (1e6, 2e6, 5e6, 8e6):
    T = 1/R_d
    print(f"{R_d/1e6:.0f} Mb/s: bit {T*1e9:5.0f} ns, opóźnienie pętli = {petla/T*100:5.1f} % bitu "
          f"-> {'potrzebna TDC (drugi punkt próbkowania)' if petla > 0.7*T else 'wystarczy zwykły punkt próbkowania'}")
```

Rozszerzenia: policz obciążenie magistrali dla zestawu komunikatów z [30.03](../30-sieci-przemyslowe-i-iot/03-can-i-canopen.md) przeniesionego na CAN FD 500k/2M z łączeniem sygnałów w ramki 64 B; zbuduj bitowy model ramki CAN FD z CRC-17 i stałymi bitami stuffingu; dobierz nastawy bit timingu dla zegara 80 MHz, 500 kb/s / 4 Mb/s.

## Zadania

1. Dlaczego szybkość fazy arbitrażu w CAN FD jest ograniczona długością magistrali, a szybkość fazy danych już nie (w tym samym sensie)?
2. Ile wynosi długość danych dla DLC = 13 w CAN FD?
3. Ramka CAN FD 64 B przy 500 kb/s / 2 Mb/s trwa ok. 407 µs. Ile takich ramek na sekundę zmieści magistrala przy obciążeniu 50%?
4. Co robi kompensacja opóźnienia nadajnika (TDC)?
5. Czym CAN XL różni się od CAN FD poza długością ramki i szybkością?

<details>
<summary>Odpowiedzi</summary>

1. W arbitrażu i potwierdzeniu wszystkie węzły nadają jednocześnie i muszą zobaczyć wynik w obrębie jednego bitu (propagacja tam i z powrotem przed punktem próbkowania); w fazie danych nadaje jeden węzeł, a odbiorcy tylko próbkują — ograniczeniem są zbocza, pierścienie i opóźnienie pętli nadajnika (kompensowane TDC)
2. 32 B
3. $0\text{,}5/407\,\mu\text{s} \approx 1228$ ramek/s
4. Mierzy opóźnienie pętli nadajnik–magistrala–odbiornik i sprawdza nadawane bity we wtórnym punkcie próbkowania przesuniętym o to opóźnienie, bo przy krótkim bicie odczyt własnego bitu przychodzi już w czasie następnego
5. Stałe bity stuffingu (przewidywalna długość), przełączanie trybu nadajnika-odbiornika w fazie danych (CAN SIC XL), pola typu ładunku, wirtualnych sieci i akceptacji, możliwość tunelowania Ethernetu, bezpieczeństwo CANsec
</details>

## Źródła

- [CAN in Automation — CAN FD: the basic idea](https://www.can-cia.org/can-knowledge/can-fd-the-basic-idea)
- [CAN in Automation — CAN XL](https://www.can-cia.org/can-knowledge/can-xl)
- [CAN in Automation — CANdictionary (PDF, 2026)](https://can-cia.org/fileadmin/cia/documents/brochures/can_dictionary_v13_2026.pdf)
- [F. Hartwich — Introducing CAN XL into CAN networks (iCC 2020, PDF)](https://www2.can-cia.org/fileadmin/resources/documents/proceedings/2020_hartwich.pdf)
- [30.03 CAN i CANopen](../30-sieci-przemyslowe-i-iot/03-can-i-canopen.md)
