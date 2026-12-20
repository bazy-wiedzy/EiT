# 28.08 — Bezpieczeństwo sieci i IoT: zapory, segmentacja, wymagania prawne

## Po co to jest

Nawet najlepiej zabezpieczone urządzenie działa w sieci, w której są inne, słabsze. Sterownik PLC z protokołem Modbus/TCP nie ma żadnego uwierzytelniania; tania kamera ma znane luki; laptop serwisanta przynosi złośliwe oprogramowanie. Bezpieczeństwo sieci polega na ograniczeniu, kto z kim może rozmawiać, wykrywaniu nietypowego ruchu i zarządzaniu podatnościami przez cały cykl życia produktu — który w UE jest już obowiązkiem prawnym producenta.

## Teoria w pigułce

### Zapory i segmentacja

- **Zapora bezstanowa** filtruje pakiety po adresach, protokołach i portach; **stanowa** śledzi połączenia (przepuszcza odpowiedzi na ruch wychodzący, blokuje niezamówiony ruch przychodzący). Reguły są sprawdzane kolejno — decyduje pierwsza pasująca; na końcu **domyślnie: odrzuć** (biała lista).
- **Segmentacja:** osobne sieci (VLAN, podsieci) dla urządzeń IoT, sieci biurowej, gości i automatyki; ruch między nimi tylko przez zaporę i tylko wymagany. W automatyce przemysłowej model **stref i kanałów** (zones and conduits) z normy **IEC 62443**.
- **Zero trust:** położenie w sieci wewnętrznej nie daje zaufania — każde połączenie jest uwierzytelniane (mTLS, [05](05-protokoly-tls-i-pki.md)) i autoryzowane.
- **VPN:** IPsec, WireGuard (prosty, na nowoczesnej kryptografii: Curve25519, ChaCha20-Poly1305) do zdalnego serwisu zamiast otwierania portów urządzeń do internetu.
- **IDS/IPS:** systemy wykrywania i blokowania włamań (sygnatury, anomalie ruchu); w sieciach przemysłowych pasywne monitorowanie, bo ruch jest bardzo regularny i każda anomalia jest istotna.

### Sieci bezprzewodowe

- Wi-Fi: **WPA3** (uzgadnianie SAE odporne na słownikowe ataki offline, w przeciwieństwie do WPA2-PSK, gdzie nagrany handshake pozwala łamać hasło offline), w firmach WPA2/3-Enterprise z 802.1X i certyfikatami.
- Bluetooth LE: parowanie LE Secure Connections (ECDH P-256); tryb „Just Works” nie chroni przed MITM.
- Sieci LPWAN i przemysłowe (LoRaWAN, Zigbee, Thread) mają klucze sieciowe i aplikacyjne — bezpieczeństwo zależy od ich unikalności i sposobu dostarczenia do urządzeń.

### Zarządzanie podatnościami

- **CVE** — identyfikatory podatności, **CVSS** — ocena ich wagi (0–10).
- **SBOM** (Software Bill of Materials, formaty SPDX, CycloneDX) — spis wszystkich komponentów oprogramowania z wersjami; pozwala szybko sprawdzić, czy nowa luka w bibliotece (np. w stosie TLS) dotyczy produktu.
- **Polityka ujawniania podatności** (kontakt dla badaczy, np. plik `security.txt`), proces wydawania poprawek, okres wsparcia.

### Wymagania prawne i normy (UE)

- **ETSI EN 303 645** — bazowe wymagania dla konsumenckich urządzeń IoT, m.in.: brak uniwersalnych haseł domyślnych, polityka ujawniania podatności, aktualizowalne oprogramowanie, bezpieczne przechowywanie parametrów bezpieczeństwa, bezpieczna komunikacja, minimalna powierzchnia ataku, ochrona danych osobowych, łatwe usuwanie danych użytkownika.
- **Dyrektywa radiowa (RED), rozporządzenie delegowane (UE) 2022/30** — od 1 sierpnia 2025 r. obowiązkowe wymagania cyberbezpieczeństwa dla urządzeń radiowych łączących się z internetem; normy zharmonizowane **EN 18031-1/-2/-3** (ochrona sieci, danych osobowych, przed oszustwami finansowymi).
- **Akt o cyberodporności (CRA), rozporządzenie (UE) 2024/2847** — dotyczy wszystkich produktów z elementami cyfrowymi; w mocy od 10 grudnia 2024 r., obowiązek zgłaszania aktywnie wykorzystywanych podatności i poważnych incydentów od 11 września 2026 r., pełne stosowanie od 11 grudnia 2027 r. Wymaga m.in. bezpiecznych ustawień domyślnych, obsługi podatności i aktualizacji przez okres wsparcia, SBOM, oznakowania CE także w zakresie cyberbezpieczeństwa.

## Przykład rozwiązany

Analiza listy reguł zapory bramki IoT (ćwiczenie): reguła „dodatkowa dla czujnika 7” (TCP 8883 z 10.0.10.7) jest **zasłonięta** przez wcześniejszą regułę dla całej podsieci 10.0.10.0/24 — nigdy nie zadziała (tu: zbędna, bo ma tę samą akcję). Reguła 5 przepuszcza niezaszyfrowane MQTT (port 1883) z sieci czujników — pozostałość po testach, do usunięcia. Reguła 7 (blokada NTP z 10/8) działa tylko dla adresów spoza 10.0.0.0/16, bo dla tej podsieci wcześniejsza reguła 4 przepuszcza ruch — kolejność reguł zmienia znaczenie zapory. SSH z sieci czujników i MQTT z internetu nie pasują do żadnej reguły i są odrzucane domyślnie.

## Typowe pułapki

- **Urządzenia przemysłowe lub kamery wystawione bezpośrednio do internetu** (przekierowanie portów, UPnP) — wyszukiwarki urządzeń indeksują je w ciągu godzin.
- **Płaska sieć** — jedna przejęta żarówka Wi-Fi daje dostęp do serwera plików i sterowników.
- **Reguła „pozwól wszystko” dodana „na chwilę”** i nigdy nieusunięta; reguły zasłonięte i sprzeczne, których nikt nie rozumie.
- **Brak SBOM i procesu aktualizacji** — producent nie wie, które produkty zawierają podatną bibliotekę.
- **Bezpieczeństwo przez ukrycie portu** (usługa na niestandardowym porcie bez uwierzytelniania).

## Ćwiczenie komputerowe

Ocena pakietów przez listę reguł zapory (pierwsza pasująca, domyślnie odrzuć) i wykrywanie reguł zasłoniętych:

```python
import ipaddress as ip

# Zapora sieciowa bramki IoT: reguły sprawdzane po kolei, decyduje pierwsza pasująca (domyślnie: odrzuć)
REGULY = [
    ("pozwól", "tcp", "10.0.10.0/24", 8883, "MQTT przez TLS z sieci czujników"),
    ("pozwól", "tcp", "10.0.99.5/32", 22,   "SSH tylko ze stacji serwisowej"),
    ("odrzuć", "tcp", "0.0.0.0/0",    23,   "telnet zawsze zablokowany"),
    ("pozwól", "udp", "10.0.0.0/16",  123,  "NTP z sieci wewnętrznej"),
    ("pozwól", "tcp", "10.0.10.0/24", 1883, "MQTT bez szyfrowania (pozostałość po testach!)"),
    ("pozwól", "tcp", "10.0.10.7/32", 8883, "dodatkowa reguła dla czujnika 7"),
    ("odrzuć", "udp", "10.0.0.0/8",   123,  "blokada NTP z całej sieci 10/8"),
]

def decyzja(proto, zrodlo, port):
    for nr, (akcja, pr, siec, pt, opis) in enumerate(REGULY, 1):
        if pr == proto and pt == port and ip.ip_address(zrodlo) in ip.ip_network(siec):
            return akcja, nr
    return "odrzuć", "domyślna"

for pakiet in (("tcp", "10.0.10.15", 8883), ("tcp", "10.0.10.15", 22), ("tcp", "10.0.99.5", 22),
               ("tcp", "192.168.1.50", 23), ("udp", "10.0.3.3", 123), ("udp", "10.7.0.1", 123),
               ("tcp", "10.0.10.15", 1883), ("tcp", "203.0.113.9", 8883)):
    akcja, nr = decyzja(*pakiet)
    print(f"{pakiet[0]} {pakiet[1]:>13s} -> port {pakiet[2]:5d}: {akcja:7s} (reguła {nr})")

# Analiza: reguły zasłonięte (nigdy nie zadziałają, bo wcześniejsza reguła obejmuje cały ich zakres)
for j, (a2, p2, s2, t2, o2) in enumerate(REGULY):
    for i, (a1, p1, s1, t1, o1) in enumerate(REGULY[:j]):
        if p1 == p2 and t1 == t2 and ip.ip_network(s2).subnet_of(ip.ip_network(s1)):
            rodzaj = "zbędna" if a1 == a2 else "SPRZECZNA (nigdy nie zadziała, choć ma inną akcję)"
            print(f"reguła {j + 1} ({o2}) zasłonięta przez regułę {i + 1}: {rodzaj}")
            break
print("niezaszyfrowany port 1883 dostępny z sieci czujników — reguła 5 do usunięcia")
```

Rozszerzenia: dodaj zakresy portów i wykrywanie reguł częściowo nakładających się; zaimplementuj zaporę stanową (tablica połączeń: odpowiedź przepuszczana tylko na wcześniej wysłane zapytanie); przygotuj listę reguł dla sieci z trzema strefami (biuro, IoT, automatyka) według zasady najmniejszych uprawnień. W systemie Linux te same reguły zapisuje się w `nftables`.

## Zadania

1. Czym różni się zapora stanowa od bezstanowej?
2. Dlaczego ostatnią regułą zapory powinno być „odrzuć wszystko”?
3. Dlaczego nagrany handshake WPA2-PSK pozwala łamać hasło offline, a WPA3-SAE nie?
4. Do czego służy SBOM i dlaczego jest ważny przy wykryciu nowej podatności w popularnej bibliotece?
5. Od kiedy w UE obowiązują wymagania cyberbezpieczeństwa dla urządzeń radiowych (RED) i kiedy w pełni zacznie obowiązywać CRA?

<details>
<summary>Odpowiedzi</summary>

1. Bezstanowa ocenia każdy pakiet niezależnie (adresy, porty); stanowa śledzi stan połączeń i przepuszcza pakiety należące do połączeń zestawionych zgodnie z regułami (np. odpowiedzi na ruch wychodzący), odrzucając niezamówiony ruch przychodzący
2. Biała lista: przepuszczane jest tylko to, co jawnie dozwolone; nowa, nieprzewidziana usługa lub port nie zostanie przypadkiem otwarty
3. W WPA2-PSK handshake zawiera dane pozwalające sprawdzić dowolne odgadnięte hasło bez kontaktu z siecią; SAE to uzgodnienie oparte na haśle (PAKE), w którym każda próba odgadnięcia wymaga interakcji z punktem dostępowym — offline nie da się weryfikować hipotez
4. SBOM to wykaz wszystkich komponentów i ich wersji w produkcie; pozwala natychmiast ustalić, które produkty i wersje zawierają podatny komponent i wymagają poprawki
5. RED: od 1 sierpnia 2025 r. (rozporządzenie delegowane 2022/30, normy EN 18031); CRA: pełne stosowanie od 11 grudnia 2027 r. (obowiązki zgłaszania od 11 września 2026 r.)
</details>

## Źródła

- [ETSI — Consumer IoT Security (EN 303 645)](https://www.etsi.org/technologies/consumer-iot-security)
- [Rozporządzenie (UE) 2024/2847 — akt o cyberodporności (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2024/2847/oj)
- [Decyzja wykonawcza (UE) 2025/138 — normy zharmonizowane EN 18031 dla dyrektywy radiowej (EUR-Lex)](https://eur-lex.europa.eu/eli/dec_impl/2025/138/oj/eng)
- [MIT 6.858 Computer Systems Security](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014) — bezpieczeństwo sieci
- [14 Sieci telekomunikacyjne](../14-sieci-telekomunikacyjne/README.md) — adresacja IP, routing, VLAN
