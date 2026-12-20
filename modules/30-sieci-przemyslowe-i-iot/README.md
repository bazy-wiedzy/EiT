# 30 — Sieci przemysłowe i Internet rzeczy

## Cel modułu

Projektować komunikację urządzeń w automatyce i Internecie rzeczy: dobierać sieć do wymaganego czasu cyklu i liczby urządzeń, implementować Modbus RTU na RS-485 i komunikację CAN/CANopen, rozumieć Ethernet przemysłowy (PROFINET, EtherCAT) z synchronizacją zegarów, przesyłać dane przez OPC UA i MQTT, wybierać łącza radiowe krótkiego zasięgu (BLE, IEEE 802.15.4, Thread, Matter) i rozległe sieci niskiej mocy (LoRaWAN, NB-IoT, LTE-M), a na końcu złożyć z tego kompletny system IoT z budżetem energii, aktualizacjami zdalnymi i bezpieczeństwem. To odpowiednik przedmiotów „Sieci przemysłowe”, „Systemy rozproszone w automatyce” i „Internet rzeczy”.

## Wymagania wstępne

- [09 Mikrokontrolery](../09-mikrokontrolery-embedded/) — UART, SPI, CAN, RS-485 od strony sprzętu.
- [13 Telekomunikacja](../13-telekomunikacja/) — modulacje, budżet łącza, kanał radiowy.
- [14 Sieci telekomunikacyjne](../14-sieci-telekomunikacyjne/) — model warstwowy, Ethernet, IP, TCP/UDP.
- [26 RTOS i embedded Linux](../26-rtos-i-embedded-linux/) — zadania czasu rzeczywistego, aktualizacje.
- [28 Bezpieczeństwo i kryptografia](../28-bezpieczenstwo-i-kryptografia/) — TLS, uwierzytelnianie urządzeń.

## Tematy

| # | Temat | Czas (od zera / odświeżenie) |
|---|---|---|
| 01 | [Architektura systemów przemysłowych i IoT](01-architektura-systemow-przemyslowych-i-iot.md) | 4 h / 1 h |
| 02 | [RS-485 i Modbus RTU](02-rs485-i-modbus.md) | 5 h / 2 h |
| 03 | [CAN i CANopen](03-can-i-canopen.md) | 6 h / 2 h |
| 04 | [Ethernet przemysłowy: PROFINET, EtherCAT, synchronizacja zegarów](04-ethernet-przemyslowy.md) | 6 h / 2 h |
| 05 | [OPC UA i MQTT](05-opc-ua-i-mqtt.md) | 5 h / 2 h |
| 06 | [Radio krótkiego zasięgu: BLE, IEEE 802.15.4, Thread, Matter](06-ble-802154-thread-matter.md) | 6 h / 2 h |
| 07 | [LPWAN: LoRa i LoRaWAN, NB-IoT, LTE-M](07-lpwan-lora-nbiot.md) | 6 h / 2 h |
| 08 | [Projekt systemu IoT: energia, aktualizacje, skalowanie](08-projekt-systemu-iot.md) | 6 h / 2 h |

## Test wejściowy (diagnoza)

Około 40 minut.

1. Ile bitów zajmuje jeden znak UART w formacie 8E1 i ile znaków na sekundę przesyła łącze 19 200 b/s?
2. Czym różni się transmisja różnicowa (RS-485) od asymetrycznej (RS-232)?
3. Co robi CRC i dlaczego wykrywa więcej błędów niż suma kontrolna bajtów?
4. Na jakiej zasadzie działa CSMA/CD lub CSMA/CA?
5. Czym różni się TCP od UDP z punktu widzenia urządzenia z baterią?
6. Odbiornik ma czułość −120 dBm, nadajnik 14 dBm, anteny po 0 dBi. Jakie maksymalne tłumienie trasy można pokonać?

<details>
<summary>Odpowiedzi</summary>

1. 11 bitów (start, 8 danych, parzystość, stop); 19 200/11 ≈ 1745 znaków/s
2. Odbiornik mierzy różnicę napięć dwóch przewodów skrętki, więc zakłócenia wspólne się znoszą; możliwe długie linie (do ok. 1200 m) i wiele urządzeń na jednej parze
3. Traktuje dane jak wielomian i dzieli przez wielomian generujący; wykrywa wszystkie błędy pojedyncze, podwójne, nieparzyste (przy odpowiednim wielomianie) i paczki błędów krótsze niż stopień wielomianu
4. Nasłuch przed nadawaniem; przy wykryciu kolizji (CD) lub zajętości (CA) losowe odczekanie (backoff), którego zakres rośnie z kolejnymi próbami
5. TCP wymaga zestawienia połączenia, potwierdzeń i utrzymywania stanu — więcej czasu aktywnego radia; UDP wysyła pojedynczy datagram bez potwierdzeń
6. 134 dB

**Ocena:** 1 — temat 02; 2 — 02 i 03; 3 — 02–03; 4 — 06; 5 — 05 i 08; 6 — 07.
</details>

## Projekt modułowy: system monitoringu z bramą przemysłową

- [ ] **Warstwa obiektowa (tematy 02–03):** dwa węzły na mikrokontrolerach z czujnikami: jeden jako urządzenie Modbus RTU na RS-485 (rejestry pomiarowe i konfiguracyjne), drugi wysyłający ramki CAN z pomiarami co 10 ms; pomiar czasów odpowiedzi analizatorem stanów logicznych.
- [ ] **Brama (tematy 01, 05):** Raspberry Pi lub podobny komputer odpytuje Modbus i odbiera CAN, publikuje dane do brokera MQTT (Mosquitto) z TLS i udostępnia je przez serwer OPC UA (np. open62541 lub python-opcua).
- [ ] **Węzeł radiowy (tematy 06–07):** czujnik bateryjny wysyłający pomiary przez BLE (rozgłaszanie) lub LoRaWAN; pomiar prądu w czasie nadawania i snu, obliczenie czasu pracy na baterii.
- [ ] **System (temat 08):** baza szeregów czasowych i wizualizacja (np. InfluxDB + Grafana), alarmy, aktualizacja oprogramowania węzła przez sieć z weryfikacją podpisu.
- [ ] **Raport:** budżet czasu cyklu, budżet energii, analiza zagrożeń (kto może podsłuchać lub wstrzyknąć dane w każdej warstwie).

## Sprawdzian końcowy modułu

- [ ] Dobieram sieć i czas cyklu do dynamiki procesu i liczby urządzeń, rozumiem piramidę automatyki i podział OT/IT.
- [ ] Buduję i dekoduję ramki Modbus RTU z CRC, liczę czasy transakcji, poprawnie terminuję i polaryzuję RS-485.
- [ ] Liczę długość ramki CAN z bit stuffingiem, obciążenie magistrali, nastawy bit timingu i zależność długości od szybkości; znam obiekty CANopen.
- [ ] Wyjaśniam, jak PROFINET i EtherCAT osiągają czasy cyklu poniżej milisekundy i jak działają zegary rozproszone.
- [ ] Projektuję model danych OPC UA i tematy MQTT, dobieram QoS, liczę narzut protokołów.
- [ ] Porównuję BLE, Zigbee/Thread i Matter, liczę energię rozgłaszania i wpływ obciążenia na CSMA-CA.
- [ ] Liczę czas w eterze LoRa, budżet łącza i limity duty cycle; wiem, kiedy wybrać NB-IoT lub LTE-M.
- [ ] Szacuję czas pracy węzła na baterii, planuję aktualizacje OTA, ponawianie połączeń i bezpieczeństwo całego systemu.

## Główne źródła modułu

| Źródło | Najlepsze do |
|---|---|
| [Modbus Organization — specyfikacje](https://modbus.org/modbus-specifications) | Modbus Application Protocol V1.1b3 i Modbus over Serial Line V1.02 |
| [TI SLOA101 — Introduction to the Controller Area Network (PDF)](https://www.ti.com/lit/pdf/sloa101) | Podstawy CAN: ramki, arbitraż, warstwa fizyczna |
| [CAN in Automation — CAN knowledge](https://www.can-cia.org/can-knowledge/can-fd-the-basic-idea) | CAN FD, CAN XL, CANopen od organizacji standaryzującej |
| [EtherCAT Technology Group — technologia](https://www.ethercat.org/en/technology.html) | Zasada „przetwarzania w locie”, zegary rozproszone |
| [PROFINET System Description (PI, PDF)](https://se.profibus.com/fileadmin/media/downloadsection/technical_description_%26_books/PROFINET_System_Description_engl_2018_Update.pdf) | Klasy zgodności, RT/IRT, diagnostyka, redundancja |
| [OPC UA Online Reference](https://reference.opcfoundation.org/) | Pełne specyfikacje OPC UA (IEC 62541) online |
| [OASIS MQTT 5.0](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html) | Norma protokołu MQTT |
| [OpenThread — Thread Primer](https://openthread.io/guides/thread-primer) | Thread: role węzłów, routing, 6LoWPAN, routery brzegowe |
| [Semtech — LoRa Modem Design Guide (PDF)](https://www.mouser.com/pdfdocs/semtech-lora-modem-design.pdf) | Modulacja LoRa i wzór na czas w eterze |
| [The Things Network — dokumentacja LoRaWAN](https://www.thethingsnetwork.org/docs/lorawan/duty-cycle/) | Architektura LoRaWAN, duty cycle, polityka uczciwego użycia |
| [GSMA — Mobile IoT Deployment Guide (PDF, 2026)](https://www.gsma.com/solutions-and-impact/technologies/internet-of-things/wp-content/uploads/2026/02/Mobile-IoT-Deployment-Guide-digital.pdf) | NB-IoT i LTE-M: PSM, eDRX, zasięg, funkcje sieci |
| R. Zurawski (red.) — *Industrial Communication Technology Handbook* (płatna) | Przegląd sieci przemysłowych |
| O. Hersent i in. — *The Internet of Things: Key Applications and Protocols* (płatna) | Protokoły IoT od warstwy fizycznej po aplikację |
