# 31.06 — AUTOSAR i diagnostyka: UDS, ISO-TP, DoIP, OBD

## Po co to jest

Sterownik w samochodzie to nie tylko algorytm sterowania: musi komunikować się z dziesiątkami innych sterowników, zapisywać kody usterek, dać się zdiagnozować w serwisie i zaprogramować na linii produkcyjnej lub zdalnie. Żeby oprogramowanie od różnych dostawców dało się złożyć w jeden pojazd, przemysł ustandaryzował architekturę (**AUTOSAR**) i diagnostykę (**UDS**, ISO 14229). Ten temat pokazuje warstwy AUTOSAR, mechanizm segmentacji ISO-TP i usługi UDS, z których korzysta każdy tester diagnostyczny i bootloader.

## Teoria w pigułce

### AUTOSAR Classic Platform

Dla sterowników na mikrokontrolerach z twardymi wymaganiami czasu rzeczywistego i bezpieczeństwa (do ASIL D):

- **Warstwa aplikacji** — komponenty oprogramowania (SWC) z portami (nadawca–odbiorca, klient–serwer), niezależne od sprzętu.
- **RTE** (*runtime environment*) — generowana warstwa łącząca komponenty między sobą i z oprogramowaniem podstawowym; realizuje **wirtualną magistralę funkcyjną** (komponent nie wie, czy partner jest w tym samym sterowniku, czy po drugiej stronie CAN).
- **Oprogramowanie podstawowe** (BSW): usługi (system operacyjny OSEK/AUTOSAR OS, pamięć nieulotna NvM, diagnostyka Dcm/Dem, zarządzanie siecią, kryptografia), abstrakcja sterownika ECU, warstwa abstrakcji mikrokontrolera (MCAL — sterowniki CAN, ADC, PWM, DIO), stosy komunikacyjne (Com, PduR, CanTp, SecOC).
- Konfiguracja statyczna w plikach ARXML i generacja kodu — brak dynamicznej alokacji, wszystko znane w czasie kompilacji.

### AUTOSAR Adaptive Platform

Dla komputerów wysokiej wydajności (ADAS, komputer centralny): system POSIX (np. Linux, QNX), C++14/17, komunikacja usługowa ara::com (SOME/IP, DDS), dynamiczne uruchamianie aplikacji, zarządzanie stanem, aktualizacje i konfiguracja w trakcie życia pojazdu. Classic i Adaptive współistnieją w jednym pojeździe; wspólne elementy (protokoły, metodologia) są w **Foundation**.

### ISO-TP (ISO 15765-2)

Ramka CAN ma 8 B, a wiadomość diagnostyczna może mieć do 4095 B (w CAN FD i nowej wersji normy — więcej). Transport dzieli ją na ramki z polem PCI:

| Typ | Pierwszy półbajt | Zawartość |
|---|---|---|
| Single Frame (SF) | 0 | długość 0–7, dane |
| First Frame (FF) | 1 | długość 12-bit, pierwsze 6 B danych |
| Consecutive Frame (CF) | 2 | numer sekwencyjny 0–15 (cyklicznie), 7 B danych |
| Flow Control (FC) | 3 | stan (kontynuuj/czekaj/przepełnienie), **BS** (ile CF przed kolejnym FC; 0 = bez ograniczeń), **STmin** (minimalny odstęp CF) |

Odbiorca po FF wysyła FC i w ten sposób dostosowuje tempo do swojej pamięci i szybkości przetwarzania. Czasy oczekiwania (N_Bs, N_Cr) chronią przed zawieszeniem transmisji.

### UDS (ISO 14229)

Model klient (tester) – serwer (sterownik). Żądanie zaczyna się identyfikatorem usługi (SID); odpowiedź pozytywna ma SID + 0x40, negatywna to `7F SID NRC`.

| SID | Usługa | Uwagi |
|---|---|---|
| 0x10 | DiagnosticSessionControl | sesje: domyślna, rozszerzona, programowania |
| 0x11 | ECUReset | |
| 0x27 | SecurityAccess | wyzwanie–odpowiedź (ziarno–klucz) przed operacjami chronionymi; nowocześniej 0x29 Authentication z certyfikatami |
| 0x22 / 0x2E | Read/WriteDataByIdentifier | identyfikatory danych (DID), np. 0xF190 — VIN |
| 0x19 / 0x14 | ReadDTCInformation / ClearDiagnosticInformation | kody usterek ze statusem i zamrożonymi danymi (snapshot) |
| 0x31 | RoutineControl | uruchomienie procedur (kasowanie pamięci, test siłownika) |
| 0x34 / 0x36 / 0x37 | RequestDownload / TransferData / RequestTransferExit | programowanie przez bootloader |
| 0x3E | TesterPresent | podtrzymanie sesji |
| 0x85 | ControlDTCSetting | wstrzymanie zapisu DTC (np. podczas programowania) |

Częste kody NRC: 0x11 usługa nieobsługiwana, 0x13 zła długość, 0x22 warunki niespełnione, 0x31 wartość poza zakresem, 0x33 dostęp zabroniony, 0x35 zły klucz, **0x78 odpowiedź w toku** (serwer potrzebuje więcej czasu — np. kasowanie flash).

### DoIP i OBD

- **DoIP** (ISO 13400) — UDS przez TCP/IP, port 13400, z odkrywaniem pojazdu i aktywacją routingu; programowanie dużych obrazów przez Ethernet zamiast godzin na CAN.
- **OBD-II / EOBD** — ustawowa diagnostyka emisji (SAE J1979, ISO 15031): standardowe złącze, tryby (np. 0x01 — dane bieżące, 0x03 — kody usterek), identyfikatory PID (prędkość obrotowa, temperatura). Nowsze **OBDonUDS** (SAE J1979-2) przenosi to na usługi UDS; **WWH-OBD** (ISO 27145) to wersja globalna.

## Przykład rozwiązany

Odczyt numeru VIN: żądanie `22 F1 90` mieści się w ramce SF `03 22 F1 90`. Odpowiedź `62 F1 90` + 17 znaków VIN (20 B) wymaga segmentacji: FF `10 14 62 F1 90 57 56 57` (długość 0x14 = 20), potem CF `21 5A 5A 5A 31 4B 5A 41` i `22 57 30 30 30 30 30 31`. Odbiorca po FF wysyła FC (np. `30 00 00` — kontynuuj, bez limitu bloku, STmin 0).

Programowanie obrazu 1 MiB blokami po 4093 B (TransferData z czasem zapisu flash 2 ms na blok):

| Łącze | Czas |
|---|---|
| CAN 500 kb/s, ramki 8 B, STmin 0 | 41,2 s |
| CAN 500 kb/s, STmin 1 ms (wolny odbiorca) | 151,0 s |
| CAN FD 500 kb/s / 2 Mb/s, ramki 64 B | 7,4 s |
| DoIP na 100 Mb/s (ok. 60% sprawności, bez czasu zapisu) | 0,14 s |

STmin ustawiony przez bootloader zbyt ostrożnie potrafi wydłużyć programowanie kilkakrotnie, a przejście na CAN FD skraca je ponad pięciokrotnie.

## Typowe pułapki

- **Zły numer sekwencyjny CF** (zaczyna się od 1, po 15 wraca do 0) — odbiorca przerywa transmisję.
- **Ignorowanie NRC 0x78** — tester uznaje brak odpowiedzi za błąd i przerywa programowanie w trakcie kasowania flash.
- **Brak TesterPresent** — sesja rozszerzona wygasa (zwykle po 5 s) i sterownik wraca do sesji domyślnej w środku operacji.
- **Słaby algorytm ziarno–klucz** (stała tablica, krótkie ziarno) — dostęp do programowania dla każdego, kto podsłucha kilka wymian; współcześnie stosuje się uwierzytelnianie certyfikatami.
- **Zapis DTC przy każdej chwilowej anomalii** — bez kwalifikacji (liczniki, debouncing) pamięć usterek zapełnia się fałszywymi alarmami.

## Ćwiczenie komputerowe

Segmentacja i składanie ISO-TP, przykład usługi UDS i czas programowania sterownika przez różne łącza:

```python
import math

# ISO-TP (ISO 15765-2) na CAN klasycznym: segmentacja wiadomości diagnostycznej UDS
def segmentuj(dane: bytes):
    if len(dane) <= 7:
        return [bytes([len(dane)]) + dane]                               # Single Frame
    ramki = [bytes([0x10 | (len(dane) >> 8), len(dane) & 0xFF]) + dane[:6]]   # First Frame
    sn, i = 1, 6
    while i < len(dane):
        ramki.append(bytes([0x20 | sn]) + dane[i:i+7])                   # Consecutive Frame
        sn = (sn + 1) & 0xF; i += 7
    return ramki
def scal(ramki):
    pci = ramki[0][0] >> 4
    if pci == 0:
        return ramki[0][1:1 + (ramki[0][0] & 0xF)]
    dl = ((ramki[0][0] & 0xF) << 8) | ramki[0][1]
    wyn, oczek = bytearray(ramki[0][2:]), 1
    for r in ramki[1:]:
        assert r[0] >> 4 == 2 and r[0] & 0xF == oczek, "zły numer sekwencyjny"
        wyn += r[1:]; oczek = (oczek + 1) & 0xF
    return bytes(wyn[:dl])
# Odczyt numeru VIN: żądanie 22 F1 90, odpowiedź 62 F1 90 + 17 znaków
zad = bytes([0x22, 0xF1, 0x90])
odp = bytes([0x62, 0xF1, 0x90]) + b"WVWZZZ1KZAW000001"
for nazwa, m in [("żądanie", zad), ("odpowiedź", odp)]:
    r = segmentuj(m)
    print(f"{nazwa}: {len(m)} B -> {len(r)} ramk{'a' if len(r) == 1 else 'i'}: " + " | ".join(x.hex(' ') for x in r))
assert scal(segmentuj(odp)) == odp
print("odpowiedź negatywna 7F 22 31 = requestOutOfRange; 7F 34 78 = responsePending (serwer prosi o cierpliwość)")

# Czas wgrywania 1 MiB (TransferData 0x36 w blokach) przez ISO-TP
def czas_flash(rozmiar, R_nom, R_dat, ramka_B, BS=0, STmin=0.0, fd=False, blok=4093):
    """BS=0: bez ponownej kontroli przepływu w bloku; STmin: minimalny odstęp ramek CF."""
    def t_ramki(n):
        if not fd:
            return (47 + 8*8 + (34 + 64 - 1)//4) / R_nom                 # ramka CAN 8 B, najgorszy stuffing
        arb, dane = 17, 1 + 4 + 8*n
        crc = 17 if n <= 16 else 21
        st = (arb + dane - 1)//4
        return (arb + 13 + st*arb//(arb + dane))/R_nom + (dane + st - st*arb//(arb + dane) + 4 + crc + math.ceil((4 + crc)/4))/R_dat
    lad_cf = ramka_B - 1
    t = 0.0
    n_blokow = math.ceil(rozmiar / blok)
    for _ in range(n_blokow):
        msg = blok + 2                                                    # 36 + licznik bloku
        n_cf = math.ceil((msg - (ramka_B - 2)) / lad_cf)
        t += t_ramki(ramka_B) + t_ramki(8 if not fd else 8)               # FF + Flow Control
        t += n_cf * max(t_ramki(ramka_B), STmin)
        t += 2e-3                                                         # zapis do flash i odpowiedź 76
    return t
M = 1024*1024
print(f"1 MiB przez CAN 500 kb/s (ramki 8 B, STmin 0): {czas_flash(M, 500e3, 500e3, 8):.1f} s")
print(f"1 MiB przez CAN 500 kb/s (STmin = 1 ms):        {czas_flash(M, 500e3, 500e3, 8, STmin=1e-3):.1f} s")
print(f"1 MiB przez CAN FD 500k/2M (ramki 64 B):        {czas_flash(M, 500e3, 2e6, 64, fd=True):.1f} s")
print(f"1 MiB przez DoIP, Ethernet 100 Mb/s (~60 % sprawności, bez czasu zapisu): {M*8/(100e6*0.6):.2f} s")
```

Rozszerzenia: dodaj obsługę Flow Control z BS = 8 (FC co 8 ramek) i policz wpływ na czas; zaimplementuj prosty serwer UDS z usługami 0x10, 0x22 i 0x3E z odpowiedziami negatywnymi; na Linuksie użyj modułu jądra `can-isotp` i biblioteki `udsoncan` na wirtualnym interfejsie vcan.

## Zadania

1. Ile ramek CAN (SF/FF/CF) potrzeba na wiadomość UDS o długości 100 B?
2. Tester wysłał `27 01`, sterownik odpowiedział `7F 27 37`. Co się stało (NRC 0x37 — wymagany czas opóźnienia nie upłynął)?
3. Dlaczego bootloader ustawia STmin większe od zera?
4. Jaka jest odpowiedź pozytywna na żądanie `10 03`?
5. Czym różni się AUTOSAR Classic od Adaptive pod względem konfiguracji oprogramowania?

<details>
<summary>Odpowiedzi</summary>

1. FF niesie 6 B, zostaje 94 B → $\lceil 94/7\rceil = 14$ CF; razem 15 ramek (plus ramki FC od odbiorcy)
2. Po wcześniejszych nieudanych próbach podania klucza sterownik wymusza odczekanie (ochrona przed zgadywaniem); próbę można powtórzyć dopiero po upływie czasu blokady
3. Bo odbiór i zapis danych (bufor, przetwarzanie, czasem bezpośredni zapis flash) zajmuje czas; bez odstępu przepełniłby się bufor kontrolera CAN lub ISO-TP
4. `50 03` (często z parametrami czasowymi P2 i P2*)
5. Classic: konfiguracja statyczna w ARXML, generacja kodu, wszystko znane w czasie kompilacji; Adaptive: aplikacje uruchamiane i aktualizowane w czasie życia, komunikacja usługowa odkrywana dynamicznie, system POSIX
</details>

## Źródła

- [CSS Electronics — UDS Explained](https://www.csselectronics.com/pages/uds-protocol-tutorial-unified-diagnostic-services)
- [CAN Newsletter — UDSonCAN: a diagnostic protocol for various CAN applications (PDF)](https://old.can-cia.org/fileadmin/resources/documents/publications/cnlm_issues/september_2023/cnlm_23-3_p18_udsoncan-a_diagnostic_protocol_for_various_can_applications_torsten_gedenk_emotas_embedded_communication.pdf)
- [AUTOSAR — standardy](https://autosar.org/standards)
- [MathWorks — Comparison of AUTOSAR Classic and Adaptive Platforms](https://www.mathworks.com/help/autosar/ug/autosar-platform-comparison.html)
- [26.08 Aktualizacje i niezawodność](../26-rtos-i-embedded-linux/08-aktualizacje-i-niezawodnosc.md)
