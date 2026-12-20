# Ściąga: 30 Sieci przemysłowe i IoT

> Najważniejsze wzory i reguły modułu [30 Sieci przemysłowe i IoT](../modules/30-sieci-przemyslowe-i-iot/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Architektura ([30.01](../modules/30-sieci-przemyslowe-i-iot/01-architektura-systemow-przemyslowych-i-iot.md))

- Piramida automatyki: czujniki → sterowniki (PLC) → SCADA → MES/ERP; IIoT — bramy brzegowe i chmura
- Czas cyklu i jitter decydują o wyborze sieci

## RS-485 i Modbus ([30.02](../modules/30-sieci-przemyslowe-i-iot/02-rs485-i-modbus.md))

- Ramka Modbus RTU: adres, funkcja, dane, CRC-16 (wielomian 0xA001 odwrócony); przerwa 3,5 znaku między ramkami
- Czas znaku (11 bitów) $t = 11/\text{baud}$; cykl odpytywania $\sum(t_{zapytanie} + t_{odp} + t_{przetw})$

## CAN i CANopen ([30.03](../modules/30-sieci-przemyslowe-i-iot/03-can-i-canopen.md))

- Ramka standardowa: ok. 47 bitów narzutu + 8 × bajty danych + bity wypychane (do ok. 20%)
- Arbitraż bitowy: niższy identyfikator ma wyższy priorytet
- Czas bitu $= (1 + TSEG1 + TSEG2)\cdot t_q$; punkt próbkowania typowo 75–87,5%
- Długość magistrali: opóźnienie propagacji w obie strony < część czasu bitu

## Ethernet przemysłowy ([30.04](../modules/30-sieci-przemyslowe-i-iot/04-ethernet-przemyslowy.md))

- EtherCAT: przetwarzanie ramki w locie, czas cyklu ≈ czas transmisji ramki + opóźnienia węzłów
- PTP (IEEE 1588): przesunięcie $\theta = \frac{(t_2 - t_1) - (t_4 - t_3)}{2}$, opóźnienie $d = \frac{(t_2 - t_1) + (t_4 - t_3)}{2}$
- Ramka 64 B przy 100 Mb/s: 6,72 µs z narzutem

## OPC UA i MQTT ([30.05](../modules/30-sieci-przemyslowe-i-iot/05-opc-ua-i-mqtt.md))

- MQTT: publikuj/subskrybuj przez broker, QoS 0/1/2, tematy hierarchiczne; OPC UA — model informacji, bezpieczeństwo, pub/sub

## Radio krótkiego zasięgu ([30.06](../modules/30-sieci-przemyslowe-i-iot/06-ble-802154-thread-matter.md))

- BLE: kanały 2 MHz, 3 kanały rozgłoszeniowe; zużycie energii zależy od interwału połączenia
- IEEE 802.15.4: 250 kb/s w 2,4 GHz, CSMA-CA; Thread — IPv6 w sieci kratowej; Matter — warstwa aplikacji

## LPWAN ([30.07](../modules/30-sieci-przemyslowe-i-iot/07-lpwan-lora-nbiot.md))

- LoRa: przepływność $R_b = SF\frac{BW}{2^{SF}}CR$; czas nadawania rośnie ok. dwukrotnie na każdy SF
- Czułość LoRa ok. $-174 + 10\log_{10}BW + NF + SNR_{min}$ (SNR ujemne, do −20 dB przy SF12)
- Ograniczenia wypełnienia (duty cycle) w paśmie 868 MHz, np. 1%

## Projekt systemu IoT ([30.08](../modules/30-sieci-przemyslowe-i-iot/08-projekt-systemu-iot.md))

- Czas pracy z baterii $t = \frac{Q}{\bar I}$, uwzględnić samorozładowanie i spadek pojemności w niskiej temperaturze
- Aktualizacje OTA z podpisem i możliwością powrotu
