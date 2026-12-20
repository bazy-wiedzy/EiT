# M13.07 — Komputer pokładowy i oprogramowanie

> ścieżka magisterska (II stopień)

## Po co to jest

Satelita przez większość czasu działa sam — poza zasięgiem stacji, w środowisku, które przekłamuje bity i zawiesza procesory. Komputer pokładowy (OBC) i jego oprogramowanie muszą zarządzać podsystemami, wykonywać zaplanowane polecenia, zbierać telemetrię, a przede wszystkim wykrywać awarie i przywracać działanie bez udziału człowieka. Ten temat pokazuje architekturę OBC, zasady FDIR (wykrywanie, izolacja i usuwanie awarii), tryby pracy i strukturę danych telemetrycznych.

## Teoria w pigułce

### Architektura sprzętowa

- Procesory: mikrokontrolery COTS (Cortex-M, Cortex-R z lockstepem), procesory kosmiczne (LEON/SPARC — GR712RC, GR740; RISC-V — NOEL-V), SoC z FPGA (Zynq) dla przetwarzania danych ładunku, rosnąco moduły z akceleratorami do przetwarzania na orbicie.
- Pamięci: SRAM/SDRAM z EDAC i odświeżaniem ([03](03-projektowanie-odporne-na-promieniowanie.md)), MRAM i FRAM (odporne na SEU, nieulotne — stan systemu, liczniki), flash z kodami korekcyjnymi i wieloma kopiami obrazu programu.
- Magistrale: CAN (CubeSat, z protokołem CSP lub CANopen), I²C (popularne, ale podatne na zawieszenie magistrali — konieczny reset), RS-422, SpaceWire i SpaceFibre (większe satelity), Ethernet.
- Nadzór: zewnętrzny watchdog sprzętowy (odporny na SEU w procesorze), wyłączniki SEL, nadzorca zasilania; w ważnych misjach — dwa OBC w zimnej redundancji z logiką przełączania.

### Oprogramowanie

- RTOS (FreeRTOS, RTEMS, Zephyr) lub Linux na mocniejszych platformach ([26](../../modules/26-rtos-i-embedded-linux/)); szkielety lotne: F Prime (NASA JPL), cFS (NASA Goddard), KubOS i inne.
- Usługi: obsługa telekomend (natychmiastowych i z harmonogramu czasowego), zbieranie telemetrii housekeeping i jej zapis, synchronizacja czasu (GNSS, telekomenda), aktualizacja oprogramowania w locie (dwa obrazy, weryfikacja CRC i podpisu, powrót do obrazu złotego), dzienniki zdarzeń.
- Standardy: ECSS-E-ST-40C (oprogramowanie), PUS (ECSS-E-ST-70-41) dla usług TM/TC, pakiety CCSDS ([06](06-lacznosc-satelitarna.md)).

### FDIR i tryby pracy

- **Wykrywanie**: kontrola zakresów parametrów, liczniki błędów, sygnały życia zadań, watchdogi (sprzętowy i programowe), CRC i porównanie kopii, monitorowanie prądów.
- **Izolacja i usuwanie**: hierarchia — ponowienie operacji → reset peryferium → reset podsystemu (odcięcie zasilania) → reset OBC → przełączenie na zapas → tryb bezpieczny.
- **Tryby**: rozruch po wyrzuceniu (odliczanie, rozkładanie anten, detumbling), bezpieczny (minimum odbiorników, orientacja na Słońce, łączność z Ziemią, czekanie na operatorów), nominalny, specjalne (przetwarzanie ładunku, manewry). Przejścia sterowane automatem stanów z jasno zdefiniowanymi warunkami.
- **Zasada**: każda awaria, z której satelita nie może wyjść sam, musi prowadzić do trybu, w którym słucha poleceń z Ziemi i ma energię.

### Dostępność

Dla zawieszeń o częstości λ i czasie odzyskania $t_{rec}$ dostępność $A = 1/(1 + \lambda t_{rec})$. Watchdog skraca $t_{rec}$ z godzin (czekanie na przelot i reakcję operatora) do sekund.

## Przykład rozwiązany

CRC-16-CCITT (wielomian 0x1021, wartość początkowa 0xFFFF) — pole kontroli ramek CCSDS — dla ciągu „123456789” daje 0x29B1, zgodnie z wartością kontrolną.

Pakiet telemetrii CCSDS z APID 0x123, licznikiem 42 i 7 bajtami danych (temperatura 21,5 °C jako float, wartość −12, wartość 7) ma 13 bajtów: `01 23 c0 2a 00 06 41 ac 00 00 ff f4 07`. Odczyt nagłówka odtwarza APID, licznik i długość; ramka z dołączonym CRC przechodzi kontrolę, a przekłamanie jednego bitu zostaje wykryte.

Dostępność OBC przy jednym zawieszeniu na 30 dni:

| Sposób odzyskania | Dostępność | Przestój na rok |
|---|---|---|
| tylko z Ziemi (6 h: przelot + komenda) | 99,1736% | 4343,8 min |
| watchdog sprzętowy (restart 30 s) | 99,9988% | 6,1 min |
| watchdog + stan w FRAM (5 s) | 99,9998% | 1,0 min |

Symulacja pętli głównej (cykl 100 ms, prawdopodobieństwo zawieszenia $2\cdot 10^{-5}$ na cykl, timeout watchdoga 5 s, rozruch 2 s): na milion cykli 17 resetów i 0,119% utraconego czasu.

## Typowe pułapki

- **Watchdog „karmiony” z przerwania zegarowego** — zawieszona pętla główna dalej go karmi; karmić trzeba po potwierdzeniu działania wszystkich zadań.
- **Zawieszona magistrala I²C** — jeden zawieszony układ blokuje całą magistralę; potrzebne odzyskiwanie (impulsy zegara, odcięcie zasilania układu).
- **Licznik restartów bez zabezpieczenia** — pętla restartów może wyczerpać baterię lub zniszczyć flash; trzeba ograniczyć i przejść do trybu bezpiecznego.
- **Aktualizacja bez obrazu złotego** — błąd w nowym oprogramowaniu kończy misję.

## Ćwiczenie komputerowe

CRC-16-CCITT dla ramek CCSDS, budowa i odczyt pakietu przestrzennego, dostępność z różnymi sposobami odzyskiwania i symulacja pętli z watchdogiem:

```python
import struct
import numpy as np

# 1) CRC-16-CCITT (wielomian 0x1021, start 0xFFFF) — pole kontroli ramek CCSDS TM/TC
def crc16_ccitt(dane: bytes, crc=0xFFFF):
    for b in dane:
        crc ^= b << 8
        for _ in range(8):
            crc = ((crc << 1) ^ 0x1021) if crc & 0x8000 else (crc << 1)
            crc &= 0xFFFF
    return crc
print(f"CRC-16-CCITT('123456789') = 0x{crc16_ccitt(b'123456789'):04X} (wartość kontrolna 0x29B1)")

# 2) Pakiet przestrzenny CCSDS (Space Packet): nagłówek główny 6 bajtów
def space_packet(apid, licznik, dane, tc=False, sec_hdr=False):
    w1 = (0 << 13) | (int(tc) << 12) | (int(sec_hdr) << 11) | (apid & 0x7FF)
    w2 = (0b11 << 14) | (licznik & 0x3FFF)          # flagi sekwencji 11 = pakiet niepodzielony
    w3 = len(dane) - 1                               # długość pola danych minus 1
    return struct.pack(">HHH", w1, w2, w3) + dane
tm = space_packet(apid=0x123, licznik=42, dane=struct.pack(">fhB", 21.5, -12, 7))
print("pakiet TM:", tm.hex(" "), f"({len(tm)} B)")
w1, w2, w3 = struct.unpack(">HHH", tm[:6])
print(f"odczyt: APID 0x{w1 & 0x7FF:03X}, licznik {w2 & 0x3FFF}, długość danych {w3 + 1} B, "
      f"temperatura {struct.unpack('>f', tm[6:10])[0]} °C")
ramka = tm + struct.pack(">H", crc16_ccitt(tm))
uszk = bytearray(ramka); uszk[8] ^= 0x04
print(f"CRC ramki poprawnej: {crc16_ccitt(ramka) == 0}, po przekłamaniu jednego bitu: {crc16_ccitt(bytes(uszk)) == 0}")

# 3) Dostępność komputera pokładowego: zawieszenia (SEFI) z częstością λ, odzyskanie przez watchdog lub z Ziemi
lam = 1/(30*86400)                    # jedno zawieszenie na 30 dni
for nazwa, t_rec in [("tylko z Ziemi (czekanie na przelot + komenda)", 6*3600),
                     ("watchdog sprzętowy (restart 30 s)", 30), ("watchdog + stan w pamięci FRAM (5 s)", 5)]:
    A = 1/(1 + lam*t_rec)
    print(f"{nazwa:46s}: dostępność {A*100:.4f} %, przestój {(1 - A)*365*24*60:7.1f} min/rok")

# 4) Symulacja: pętla główna z watchdogiem — zadanie czasem się zawiesza (prawdopodobieństwo na cykl)
rng = np.random.default_rng(7)
cykle, p_zawis, timeout = 1_000_000, 2e-5, 50   # cykl 100 ms, timeout watchdoga 5 s
stracone, resety = 0, 0
i = 0
while i < cykle:
    if rng.random() < p_zawis:
        resety += 1; stracone += timeout + 20      # czas do resetu + 2 s rozruchu
        i += timeout + 20
    else:
        i += 1
print(f"symulacja {cykle} cykli: {resety} resetów watchdoga, utracone {stracone/cykle*100:.3f} % czasu")
```

Rozszerzenia: zaimplementuj automat trybów pracy (rozruch, bezpieczny, nominalny) z warunkami przejść zależnymi od napięcia baterii, liczby restartów i braku kontaktu; zbuduj na mikrokontrolerze z FreeRTOS pętlę z watchdogiem sprzętowym, który karmi się dopiero po zgłoszeniu życia przez wszystkie zadania; uruchom przykładową aplikację F Prime i obejrzyj jej telemetrię w interfejsie naziemnym.

## Zadania

1. OBC zawiesza się raz na 10 dni; odzyskanie z Ziemi trwa średnio 12 h. Ile wynosi dostępność?
2. Dlaczego stan systemu (liczniki, tryb) przechowuje się w MRAM lub FRAM, a nie w SRAM?
3. Zbuduj nagłówek pakietu CCSDS (w hex) dla telekomendy z APID 0x045, licznikiem 5 i 3 bajtami danych (bez nagłówka dodatkowego).
4. Wymień kolejne kroki eskalacji FDIR po wykryciu braku odpowiedzi czujnika na magistrali.
5. Co powinien robić satelita w trybie bezpiecznym?

<details>
<summary>Odpowiedzi</summary>

1. $1/(1 + 12/240) \approx 95\text{,}2\%$
2. Są nieulotne (przetrwają reset i odcięcie zasilania) i odporne na SEU (zapis magnetyczny lub ferroelektryczny), więc stan nie zostanie przekłamany ani utracony
3. Słowo 1: typ TC = 1 → 0x1000 | 0x045 = 0x1045; słowo 2: 0xC000 | 5 = 0xC005; słowo 3: 3 − 1 = 0x0002 → `10 45 C0 05 00 02`
4. Ponowienie transakcji → reset magistrali (np. impulsy zegara I²C) → odcięcie i ponowne włączenie zasilania czujnika → przełączenie na czujnik zapasowy lub tryb bez tego czujnika → zgłoszenie zdarzenia w telemetrii; przy awariach krytycznych — tryb bezpieczny
5. Wyłączyć zbędne odbiorniki, ustawić orientację zapewniającą ładowanie (na Słońce), utrzymać temperaturę baterii, nadawać beacon i nasłuchiwać telekomend, zapisywać dziennik zdarzeń do analizy przez operatorów
</details>

## Źródła

- [NASA — State-of-the-Art of Small Spacecraft Technology](https://www.nasa.gov/smallsat-institute/sst-soa) — rozdział o awionice i oprogramowaniu
- [F Prime — CCSDS Protocol Functionality (NASA JPL)](https://fprime.jpl.nasa.gov/devel/docs/reference/system-functional/ccsds-protocol/) — implementacja protokołów CCSDS w szkielecie lotnym
- [CCSDS 132.0-B-3 — TM Space Data Link Protocol (PDF)](https://public.ccsds.org/Pubs/132x0b3.pdf)
- [MIT 16.851 Satellite Engineering (2003)](https://ocw.mit.edu/courses/16-851-satellite-engineering-fall-2003) — wykłady o oprogramowaniu satelitów
- [26.08 Aktualizacje i niezawodność](../../modules/26-rtos-i-embedded-linux/08-aktualizacje-i-niezawodnosc.md)
