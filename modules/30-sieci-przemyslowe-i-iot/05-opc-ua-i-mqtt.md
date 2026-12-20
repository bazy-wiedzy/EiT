# 30.05 — OPC UA i MQTT

## Po co to jest

Sieci polowe przenoszą surowe bajty w ściśle określonym czasie. Wyżej w systemie potrzebne jest coś innego: **dane z opisem** (co to za wartość, w jakich jednostkach, z jakiego urządzenia, czy jest wiarygodna) i dostęp dla wielu odbiorców — SCADA, MES, baz danych, chmury. Dwa protokoły zdominowały tę warstwę: **OPC UA** — bogaty model informacji i bezpieczeństwo wbudowane w protokół, standard przemysłu (IEC 62541), oraz **MQTT** — lekki protokół publikacji–subskrypcji, który mieści się w najmniejszym mikrokontrolerze i stał się podstawą IoT.

## Teoria w pigułce

### OPC UA

- **Przestrzeń adresowa**: graf węzłów (*nodes*) połączonych referencjami. Klasy węzłów: obiekt, zmienna, metoda, typ obiektu, typ zmiennej, typ referencji, typ danych, widok. Każdy węzeł ma identyfikator (*NodeId*: przestrzeń nazw + liczba, napis, GUID lub ciąg bajtów) i atrybuty (nazwa, opis, wartość, typ danych, uprawnienia).
- **Modelowanie typów**: definiuje się typ obiektu (np. „Pompa” ze zmiennymi Ciśnienie, Prędkość i metodą Start), a urządzenia są instancjami — klient może odkryć strukturę bez wcześniejszej znajomości serwera. **Specyfikacje towarzyszące** (*companion specifications*) definiują standardowe modele dla branż: maszyny (OPC UA for Machinery), robotyka, wtryskarki, PackML, urządzenia (DI).
- **Wartość ze statusem i znacznikami czasu**: każda odczytana wartość niesie kod jakości (Good/Uncertain/Bad) i czas źródła oraz serwera.
- **Usługi**: Browse (przeglądanie), Read/Write, Call (metody), **subskrypcje** z elementami monitorowanymi — serwer próbkuje wartość i wysyła powiadomienia tylko przy zmianie większej niż martwa strefa (*deadband*), w zadanym okresie publikacji; zdarzenia i alarmy (Alarms & Conditions), dane historyczne.
- **Bezpieczeństwo**: kanał bezpieczny z certyfikatami X.509 aplikacji, tryby None / Sign / SignAndEncrypt, polityki kryptograficzne (np. Basic256Sha256, polityki ECC), uwierzytelnianie użytkownika (anonimowe, login i hasło, certyfikat, token), role i uprawnienia do węzłów.
- **Transport**: binarny OPC UA TCP (`opc.tcp://`, port 4840) — wydajny; HTTPS/WebSockets.
- **PubSub** (część 14): publikacja wartości bez sesji klient–serwer — przez UDP multicast (z TSN dla deterministycznej komunikacji sterownik–sterownik, inicjatywa *OPC UA FX* dla urządzeń polowych) lub przez broker MQTT/AMQP.

### MQTT (OASIS, wersje 3.1.1 i 5.0)

- **Broker** pośredniczy między **publikującymi** a **subskrybującymi**; klienci łączą się po TCP (port 1883, z TLS 8883) i nie znają się nawzajem.
- **Tematy** hierarchiczne, np. `zaklad/hala2/linia1/pompa3/cisnienie`. Subskrypcja z symbolami wieloznacznymi: `+` — jeden poziom, `#` — wszystkie niższe poziomy.
- **Pakiety**: CONNECT/CONNACK, PUBLISH, PUBACK, PUBREC/PUBREL/PUBCOMP, SUBSCRIBE/SUBACK, PINGREQ/PINGRESP, DISCONNECT. Nagłówek stały ma tylko 2–5 B: typ i flagi (1 B) oraz **długość pozostała** w kodowaniu zmiennej długości (7 bitów na bajt, najstarszy bit oznacza kontynuację; 1–4 B, maks. 268 435 455 B).
- **QoS**: 0 — co najwyżej raz (bez potwierdzenia), 1 — co najmniej raz (PUBACK; możliwe duplikaty), 2 — dokładnie raz (czterostopniowy uzgadniany przepływ; najdroższy). QoS dotyczy odcinka klient–broker; dla całej ścieżki obowiązuje mniejszy z QoS publikacji i subskrypcji.
- **Wiadomości zachowane** (*retained*) — broker przechowuje ostatnią wartość tematu i od razu wysyła ją nowym subskrybentom; **ostatnia wola** (*Last Will*) — wiadomość, którą broker opublikuje, gdy klient zniknie bez rozłączenia (wykrywanie awarii urządzeń); **keep-alive** — okresowy PINGREQ.
- **Sesja trwała**: broker pamięta subskrypcje i buforuje wiadomości QoS 1/2 dla rozłączonego klienta.
- **MQTT 5.0** dodaje m.in. kody przyczyn, właściwości użytkownika, wygasanie wiadomości, subskrypcje współdzielone (rozkład obciążenia), aliasy tematów (krótsze pakiety) i wzorzec żądanie–odpowiedź.
- Ładunek jest dowolny — protokół nie definiuje formatu danych. Konwencje: JSON (czytelny, rozwlekły), CBOR lub Protocol Buffers (zwarte), **Sparkplug B** (Eclipse) — zdefiniowana przestrzeń tematów, stany urządzeń i ładunek Protobuf dla przemysłu.
- **MQTT-SN** — wariant na UDP i sieci bez TCP (np. 802.15.4).

### Kiedy który

| Kryterium | OPC UA (klient–serwer) | MQTT |
|---|---|---|
| Model danych | bogaty, samoopisujący, typy | brak (umowa w ładunku lub Sparkplug) |
| Wzorzec | zapytania, subskrypcje, metody | publikacja–subskrypcja przez broker |
| Narzut i zasoby | większe (ale istnieją stosy na MCU, np. open62541) | bardzo małe |
| Bezpieczeństwo | w protokole (certyfikaty aplikacji, role) | TLS + uwierzytelnianie i listy dostępu brokera |
| Typowe miejsce | sterownik ↔ SCADA/MES, integracja maszyn | urządzenie/brama ↔ chmura, telemetria |

Oba współistnieją: OPC UA PubSub może używać MQTT jako transportu.

## Przykład rozwiązany

Kodowanie długości pozostałej: 127 → `7f` (1 B), 128 → `80 01` (2 B), 16 384 → `80 80 01` (3 B), maksymalnie 268 435 455 → `ff ff ff 7f` (4 B).

Pomiar temperatury, wilgotności i napięcia baterii publikowany w temacie `dom/salon/czujnik1` (MQTT 3.1.1):

| Ładunek | QoS 0 | QoS 1 |
|---|---|---|
| JSON `{"t":21.37,"rh":45.2,"bat":3.71}` — 32 B | pakiet 54 B (dane 59%) | 56 B (57%) |
| binarnie 3 × 16 bitów — 6 B | 28 B (21%) | 30 B (20%) |

Dla małych ładunków dominuje nazwa tematu (stąd aliasy tematów w MQTT 5.0). Na łączu pakiet binarny QoS 1 wraz z PUBACK zajmuje ok. 114 B z nagłówkami TCP/IPv4, 158 B z TLS 1.3 i 198 B z TCP/IPv6 + TLS 1.3.

Niezawodność (model uproszczony: każda próba ginie, jeśli zginie PUBLISH lub PUBACK, utrata pakietu 5%): QoS 0 traci 5% wiadomości, QoS 1 z trzema próbami — $9\text{,}27\cdot 10^{-4}$. Ceną są duplikaty: w 4,8% przypadków PUBLISH dochodzi, a ginie PUBACK — odbiorca musi tolerować powtórzenia (idempotentne przetwarzanie, numer sekwencyjny w ładunku) albo trzeba użyć QoS 2.

## Typowe pułapki

- **Broker otwarty na świat bez uwierzytelniania** — w internecie działają tysiące takich brokerów, które ujawniają dane i pozwalają sterować urządzeniami.
- **QoS 2 „na wszelki wypadek”** — czterokrotny ruch i stan w brokerze; zwykle wystarcza QoS 1 z idempotentnym odbiorcą.
- **Temat bez struktury** (np. wszystko w `dane`) — brak możliwości filtrowania i nadawania uprawnień.
- **Zbyt krótki keep-alive na łączu komórkowym** — urządzenie budzi radio tylko po to, by wysłać PINGREQ.
- **OPC UA w trybie None „bo certyfikaty są trudne”** — znosi całe bezpieczeństwo protokołu.
- **Subskrypcja OPC UA bez martwej strefy** — powiadomienie o każdej zmianie szumu pomiarowego.

## Ćwiczenie komputerowe

Kodowanie długości w MQTT, budowa pakietu PUBLISH, narzut protokołów i rachunek niezawodności QoS:

```python
import json, struct

def remaining_length(n: int) -> bytes:
    """Kodowanie zmiennej długości MQTT: 7 bitów na bajt, najstarszy bit = 'jest dalej'."""
    out = bytearray()
    while True:
        b = n % 128; n //= 128
        out.append(b | (0x80 if n else 0))
        if not n:
            return bytes(out)
def dekoduj_rl(b: bytes):
    mn, wart = 1, 0
    for i, x in enumerate(b):
        wart += (x & 0x7F) * mn; mn *= 128
        if not x & 0x80:
            return wart, i + 1
for n in (0, 127, 128, 16383, 16384, 2097151, 268435455):
    k = remaining_length(n)
    assert dekoduj_rl(k)[0] == n
    print(f"długość {n:9d} -> {k.hex(' ')} ({len(k)} B)")

def publish_v311(temat: str, ladunek: bytes, qos=0, pid=1):
    zm = struct.pack(">H", len(temat)) + temat.encode() + (struct.pack(">H", pid) if qos else b"")
    reszta = zm + ladunek
    return bytes([0x30 | (qos << 1)]) + remaining_length(len(reszta)) + reszta
pomiar = {"t": 21.37, "rh": 45.2, "bat": 3.71}
lad_json = json.dumps(pomiar, separators=(",", ":")).encode()
lad_bin = struct.pack("<hHH", 2137, 452, 3710)              # 0,01 °C, 0,1 %, mV
for nazwa, lad in [("JSON", lad_json), ("binarnie", lad_bin)]:
    for qos in (0, 1):
        p = publish_v311("dom/salon/czujnik1", lad, qos)
        print(f"{nazwa:8s} QoS{qos}: ładunek {len(lad):2d} B, pakiet PUBLISH {len(p)} B, "
              f"udział danych {len(lad)/len(p)*100:.0f} %")
# Narzut transportu: TCP/IPv4 40 B + (opcjonalnie) TLS 1.3 22 B na rekord (nagłówek 5 B, typ 1 B, znacznik AEAD 16 B); QoS1 dodaje PUBACK (4 B)
p = publish_v311("dom/salon/czujnik1", lad_bin, 1)
for opis, narzut in [("TCP/IPv4", 40), ("TCP/IPv4 + TLS 1.3", 40 + 22), ("TCP/IPv6 + TLS 1.3", 60 + 22)]:
    print(f"{opis:20s}: publikacja QoS1 + PUBACK ≈ {len(p) + 4 + 2*narzut} B na łączu")
# Rachunek QoS: prawdopodobieństwo utraty wiadomości przy p utraty pakietu i ponowieniach
p_strata = 0.05
for qos, opis in [(0, "QoS 0 (co najwyżej raz)"), (1, "QoS 1 (co najmniej raz, 3 próby)")]:
    pr = p_strata if qos == 0 else (1 - (1 - p_strata)**2)**3   # utrata PUBLISH lub PUBACK w każdej z 3 prób
    print(f"{opis:34s}: P(utrata) = {pr:.2e}")
# Ile duplikatów przy QoS1: PUBLISH doszedł, PUBACK zginął -> ponowienie
p_dup = (1 - p_strata) * p_strata
print(f"QoS 1: P(duplikatu w pierwszej próbie) = {p_dup:.3f} -> odbiorca musi być idempotentny albo użyć QoS 2")
```

Rozszerzenia: dodaj kodowanie ładunku w CBOR (biblioteka cbor2) i porównaj rozmiar z JSON; zbuduj pakiet MQTT 5.0 z aliasem tematu; uruchom brokera Mosquitto i klienta paho-mqtt, zmierz rzeczywisty ruch Wiresharkiem; postaw serwer OPC UA (python-opcua lub asyncua) z typem obiektu „Pompa” i przeglądaj go klientem UaExpert.

## Zadania

1. Zakoduj długość pozostałą 300 w MQTT.
2. Czujnik subskrybuje temat z QoS 0, a publikujący wysyła z QoS 1. Z jakim QoS czujnik otrzyma wiadomość?
3. Po co MQTT ma mechanizm ostatniej woli?
4. Czym subskrypcja OPC UA różni się od cyklicznego odczytu (Read) przez klienta?
5. Które tematy obejmie subskrypcja `zaklad/+/linia1/#`: `zaklad/hala2/linia1/pompa3/cisnienie`, `zaklad/hala2/linia2/pompa1`, `zaklad/linia1/pompa1`?

<details>
<summary>Odpowiedzi</summary>

1. 300 = 2·128 + 44 → bajty `ac 02` (44 + 128 = 0xAC, potem 2)
2. QoS 0 — obowiązuje mniejszy z poziomów publikacji i subskrypcji
3. Broker publikuje ją, gdy klient zniknie bez poprawnego rozłączenia (utrata zasilania, zerwane łącze) — inni dowiadują się o awarii urządzenia, np. przez temat stanu `.../status = offline`
4. W subskrypcji serwer sam próbkuje wartość i wysyła tylko zmiany (z martwą strefą) w okresie publikacji; klient nie generuje zapytań, a ruch spada do zmian
5. Tylko pierwszy: `+` dopasowuje dokładnie jeden poziom (`hala2`), więc `zaklad/linia1/...` nie pasuje, a w drugim jest `linia2`
</details>

## Źródła

- [OPC UA Online Reference](https://reference.opcfoundation.org/) — część 1 (koncepcje), 3 (przestrzeń adresowa), 4 (usługi), 14 (PubSub)
- [OASIS MQTT 5.0](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html)
- [28.05 Protokoły TLS i PKI](../28-bezpieczenstwo-i-kryptografia/05-protokoly-tls-i-pki.md)
- [14.05 Transport i QoS](../14-sieci-telekomunikacyjne/05-transport-i-qos.md)
