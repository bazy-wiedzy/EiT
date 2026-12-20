# 30.04 — Ethernet przemysłowy: PROFINET, EtherCAT, synchronizacja zegarów

## Po co to jest

Zwykły Ethernet ma ogromną przepustowość, tanie układy i wspólną infrastrukturę z IT, ale nie gwarantuje czasu dostarczenia: ramki czekają w kolejkach przełączników, a stos TCP/IP wnosi opóźnienia setek mikrosekund. Ethernet przemysłowy (PROFINET, EtherCAT, EtherNet/IP, POWERLINK, Sercos III) rozwiązuje to na różne sposoby i pozwala sterować wieloosiowymi maszynami z czasem cyklu rzędu 100 µs i synchronizacją lepszą niż 1 µs. Ten temat wyjaśnia, skąd biorą się te liczby.

## Teoria w pigułce

### Dlaczego zwykły Ethernet nie wystarcza

- Ramka minimalna 64 B + preambuła 8 B + przerwa 12 B = 84 B, czyli 6,72 µs przy 100 Mb/s — nawet dla 2 bajtów danych. Odpytywanie setek urządzeń osobnymi ramkami to setki mikrosekund samego narzutu.
- Przełącznik typu *store-and-forward* opóźnia ramkę o czas jej odebrania (do 122 µs dla 1518 B przy 100 Mb/s) plus czas w kolejce za innymi ramkami — nieprzewidywalny jitter.
- Stos IP w systemie operacyjnym dokłada zmienne opóźnienia programowe.

### PROFINET (PI, IEC 61158/61784)

- **PROFINET IO** w modelu dostawca–konsument: sterownik (IO-Controller) i urządzenia (IO-Device) cyklicznie wymieniają dane procesowe w ramkach Ethernet z własnym typem (EtherType 0x8892), z pominięciem TCP/IP. Konfiguracja i parametry przez UDP/IP, diagnostyka przez standardowe usługi.
- **RT** (*real time*): priorytet VLAN (802.1Q) w przełącznikach, czasy cyklu typowo 1–10 ms na standardowym sprzęcie.
- **IRT** (*isochronous real time*): specjalne przełączniki w urządzeniach rezerwują w każdym cyklu okno czasowe tylko dla ruchu izochronicznego (zaplanowanego offline), reszta ruchu w pozostałej części cyklu; cykle do 31,25 µs i jitter poniżej 1 µs — dla napędów.
- **Klasy zgodności** CC-A, CC-B (diagnostyka sieci, SNMP, LLDP), CC-C (IRT). Redundancja mediów **MRP** w pierścieniu. Nowa generacja przenosi IRT na standardowe **TSN** ([M08.06](../../masters/M08-sieci-5g-i-6g/06-tsn-i-sieci-deterministyczne.md)).

### EtherCAT (ETG, IEC 61158)

- **Przetwarzanie w locie**: jedna ramka Ethernet (lub kilka) przechodzi przez wszystkie urządzenia w łańcuchu i wraca do sterownika. Każde urządzenie sprzętowo (w układzie ESC) odczytuje „swoje” dane i wstawia własne, gdy ramka przez nie przepływa, opóźniając ją tylko o czas rzędu setek nanosekund do mikrosekundy.
- Topologia logiczna to pierścień (ostatnie urządzenie zawraca ramkę), fizycznie linia, drzewo lub gwiazda z odgałęzieniami.
- Sprawność bliska przepustowości łącza przy większych porcjach danych; dla bardzo małych porcji dominuje opóźnienie przejścia przez urządzenia.
- **Licznik roboczy** (WKC) w każdym datagramie — każde urządzenie, które poprawnie obsłużyło datagram, zwiększa go; sterownik od razu wie, czy wszystkie urządzenia odpowiedziały.
- Sterownik nie potrzebuje specjalnego sprzętu — wystarczy standardowa karta sieciowa i oprogramowanie czasu rzeczywistego (np. Linux z PREEMPT_RT, [26.07](../26-rtos-i-embedded-linux/07-czas-rzeczywisty-w-linuksie.md)).
- Protokoły aplikacyjne przez EtherCAT: CoE (CANopen over EtherCAT — słownik obiektów i profil CiA 402 dla napędów), FoE (pliki), EoE (tunelowanie Ethernetu).

### Synchronizacja zegarów

- **Zegary rozproszone EtherCAT** (*distributed clocks*): każdy ESC ma 64-bitowy zegar z rozdzielczością 1 ns. Sterownik mierzy opóźnienia propagacji (znaczniki czasu przejścia ramki tam i z powrotem w każdym porcie), ustawia przesunięcia, a następnie cyklicznie koryguje dryf względem zegara wzorcowego (pierwszego urządzenia) regulatorem. Uzyskuje się synchronizację wyraźnie lepszą niż 1 µs, co pozwala wszystkim napędom zatrzaskiwać wejścia i ustawiać wyjścia w tej samej chwili.
- **PTP** (IEEE 1588, profil gPTP z 802.1AS w TSN): wymiana komunikatów Sync/Follow_Up/Delay_Req ze znacznikami czasu sprzętowymi, opóźnienie wyznaczane z założenia symetrii toru; dokładność rzędu dziesiątek nanosekund w sieciach z przełącznikami obsługującymi PTP.
- Po co: w maszynie wieloosiowej błąd czasu $\Delta t$ przy prędkości $v$ daje błąd położenia $v\Delta t$ między osiami — 1 µs przy 1 m/s to 1 µm.

### Inne

EtherNet/IP (ODVA) — protokół CIP na TCP/UDP, popularny w Ameryce; **IO-Link** — punkt-punkt do czujników (nie Ethernet, ale wspólnie z nim stosowany); **Single Pair Ethernet** 10BASE-T1L — do 1 km na jednej parze z zasilaniem, także w strefach zagrożonych wybuchem (Ethernet-APL).

## Przykład rozwiązany

Porównanie EtherCAT z odpytywaniem osobnymi ramkami (100 Mb/s, 1 µs przejścia przez urządzenie, 10 m kabla między urządzeniami):

| Konfiguracja | EtherCAT | Osobne ramki do i od każdego |
|---|---|---|
| 10 urządzeń × 4 B | 18,4 µs | 134,4 µs |
| 100 urządzeń × 4 B | 146,2 µs | 1344 µs |
| 100 urządzeń × 32 B (3 ramki) | 378,5 µs | 1344 µs |
| 1000 urządzeń × 2 B (2 ramki) | 1268,3 µs | 13 440 µs |

Sprawność EtherCAT (czas danych użytecznych do czasu cyklu) rośnie z ilością danych na urządzenie: 21,9% dla 4 B i 67,6% dla 32 B przy 100 urządzeniach — dla małych porcji dominują opóźnienia przejścia.

Zegary rozproszone: z 10-nanosekundowych znaczników czasu pięciu urządzeń opóźnienia propagacji wyznaczono z błędem do 3 ns. Pięć zegarów z odchyłkami oscylatorów do ±50 ppm i błędem początkowym do 4846 ns regulator PI (cykl 1 ms, szum pomiaru 10 ns) sprowadza do 8 ns po 50 cyklach; dalej błąd utrzymuje się na poziomie szumu (11 ns po 400 cyklach).

## Typowe pułapki

- **Zwykły przełącznik w sieci IRT lub EtherCAT** — psuje harmonogram lub w ogóle przerywa łańcuch.
- **Mieszanie ruchu biurowego z ruchem sterowania bez VLAN i priorytetów** — duży transfer pliku wprowadza jitter do cyklu.
- **Sterownik na zwykłym systemie operacyjnym** — opóźnienia programowe (setki µs) większe niż czas cyklu sieci.
- **Kable i złącza biurowe w hali** — wibracje, olej, zakłócenia od falowników; stosuje się kable przemysłowe i złącza M12.
- **Topologia liniowa bez redundancji** — awaria jednego urządzenia odcina wszystkie za nim (rozwiązanie: pierścień z MRP lub redundancja kabla w EtherCAT).

## Ćwiczenie komputerowe

Czas cyklu EtherCAT a odpytywanie osobnymi ramkami, pomiar opóźnień propagacji i synchronizacja zegarów regulatorem PI:

```python
import numpy as np
rng = np.random.default_rng(4)

R = 100e6
def ethercat_cykl(N, bajty_na_urz, t_przejscia=1e-6, kabel_m=10):
    """Jedna ramka przechodzi przez wszystkie urządzenia i wraca (pierścień logiczny)."""
    dane = N*bajty_na_urz
    n_ramek = int(np.ceil(dane / 1486))                    # ładunek ramki Ethernet ≤ 1500 B (minus nagłówki EtherCAT)
    ramka = 8 + 14 + 2 + 10 + dane/n_ramek + 2 + 4 + 12   # preambuła, nagłówek Eth, nagłówek EtherCAT, datagram, WKC, FCS, IFG
    ramka = max(ramka, 84)
    t_ser = n_ramek*ramka*8/R
    t_prop = N*t_przejscia + 2*N*kabel_m*5e-9               # przejście przez urządzenie + kabel tam i z powrotem
    return t_ser + t_prop, n_ramek
def eth_ramka_na_urz(N, bajty_na_urz):
    """Osobna ramka (min. 64 B + preambuła 8 B + IFG 12 B) do i od każdego urządzenia."""
    ramka = max(8 + 14 + bajty_na_urz + 4 + 12, 84)
    return 2*N*ramka*8/R
for N, b in [(10, 4), (100, 4), (100, 32), (1000, 2)]:
    t_ec, r = ethercat_cykl(N, b)
    print(f"N={N:4d}, {b:2d} B/urządzenie: EtherCAT {t_ec*1e6:7.1f} µs ({r} ramk{'a' if r == 1 else 'i'}), "
          f"osobne ramki {eth_ramka_na_urz(N, b)*1e6:8.1f} µs, sprawność EtherCAT {N*b*8/R/t_ec*100:4.1f} %")

# Distributed clocks: pomiar opóźnienia propagacji i korekcja dryfu zegarów
N = 5
opoz = np.cumsum(rng.uniform(0.6e-6, 1.2e-6, N))          # rzeczywiste opóźnienia od mastera do urządzeń
# znaczniki czasu: ramka mija urządzenie w drodze tam (t_tam) i z powrotem (t_pow); czas powrotu ramki do mastera
T_pow = 2*opoz[-1] + 0.4e-6
t_tam = opoz
t_pow = T_pow - opoz
zn = lambda t: np.round(t / 10e-9) * 10e-9                 # znaczniki czasu z rozdzielczością 10 ns
opoz_est = (zn(T_pow) - (zn(t_pow) - zn(t_tam))) / 2      # z symetrii toru
print("opóźnienia rzeczywiste [ns]:", np.round(opoz*1e9).astype(int))
print("opóźnienia zmierzone  [ns]:", np.round(opoz_est*1e9).astype(int))

ppm = rng.uniform(-50, 50, N)                              # odchyłki oscylatorów
dt = 1e-3                                                  # cykl 1 ms
kp, ki = 0.3, 0.05
offset = rng.uniform(-5e-6, 5e-6, N)                       # błąd początkowy
korekta = np.zeros(N); calka = np.zeros(N)
historia = []
for k in range(400):
    offset += (ppm*1e-6 - korekta) * dt                    # dryf minus korekta częstotliwości
    blad = offset + rng.normal(0, 10e-9, N)                # pomiar z szumem 10 ns
    calka += blad
    korekta = (kp*blad + ki*calka) / dt                    # regulator PI na częstotliwość
    historia.append(np.max(np.abs(offset)))
historia = np.array(historia)
print(f"maks. błąd synchronizacji: start {historia[0]*1e9:.0f} ns, po 50 cyklach {historia[49]*1e9:.0f} ns, "
      f"po 400 cyklach {historia[-1]*1e9:.0f} ns")
# Ile kosztuje brak synchronizacji: oś 1 m/s, błąd czasu 1 µs -> błąd pozycji
for t_err in (1e-6, 100e-9):
    print(f"błąd czasu {t_err*1e9:5.0f} ns przy 1 m/s -> błąd pozycji {t_err*1e6:.2f} µm")
```

Rozszerzenia: dodaj asymetrię toru (różne opóźnienia tam i z powrotem) i pokaż błąd, jakiego nie wykryje metoda zakładająca symetrię; zmień okres korekcji z 1 ms na 10 ms i sprawdź wpływ na błąd; uruchom otwarty sterownik EtherCAT (SOEM lub IgH EtherLAB) z gotowym modułem I/O.

## Zadania

1. Ile trwa nadanie minimalnej ramki Ethernet (z preambułą i przerwą) przy 100 Mb/s?
2. Dlaczego EtherCAT nie potrzebuje specjalnej karty sieciowej w sterowniku, a PROFINET IRT potrzebuje specjalnych przełączników w urządzeniach?
3. Co mówi sterownikowi licznik roboczy (WKC) w EtherCAT?
4. Dwie osie poruszają się z prędkością 0,5 m/s, ich zegary różnią się o 2 µs. Jaki błąd położenia względnego powstaje?
5. Na jakim założeniu opiera się wyznaczanie opóźnienia w PTP i co je łamie?

<details>
<summary>Odpowiedzi</summary>

1. 84 B × 8 / 100 Mb/s = 6,72 µs
2. W EtherCAT całe przetwarzanie „w locie” wykonują układy ESC w urządzeniach, a sterownik tylko wysyła i odbiera zwykłe ramki; w IRT harmonogram okien czasowych egzekwują przełączniki w każdym urządzeniu, więc muszą być specjalne
3. Ile urządzeń poprawnie obsłużyło dany datagram — porównanie z wartością oczekiwaną natychmiast pokazuje brak lub awarię urządzenia
4. 1 µm
5. Na symetrii toru (opóźnienie tam = opóźnienie z powrotem); łamią je różne długości par w kablu, asymetryczne opóźnienia PHY i przełączników bez obsługi PTP oraz kolejki
</details>

## Źródła

- [EtherCAT Technology Group — technologia](https://www.ethercat.org/en/technology.html) i [broszura ETG (PDF)](https://www.ethercat.org/pdf/english/ETG_Brochure_EN.pdf)
- [PROFINET System Description (PI, PDF)](https://se.profibus.com/fileadmin/media/downloadsection/technical_description_%26_books/PROFINET_System_Description_engl_2018_Update.pdf)
- [IEEE 802.1 TSN Task Group](https://1.ieee802.org/tsn/)
- [14.03 Ethernet i przełączanie](../14-sieci-telekomunikacyjne/03-ethernet-i-przelaczanie.md)
