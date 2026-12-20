# 28.05 — Protokoły: TLS, certyfikaty i infrastruktura klucza publicznego

## Po co to jest

Gdy czujnik wysyła dane do brokera MQTT, falownik łączy się z chmurą producenta, a przeglądarka otwiera panel routera — działa TLS. Łączy on wszystko z poprzednich tematów: uzgodnienie klucza (ECDH), uwierzytelnienie serwera certyfikatem (podpis cyfrowy), szyfrowanie z uwierzytelnianiem (AES-GCM, ChaCha20-Poly1305). W urządzeniach wbudowanych najczęstsze błędy to nie złamane algorytmy, ale **wyłączona lub błędna weryfikacja certyfikatu** i zegar, którego nie ma.

## Teoria w pigułce

### Certyfikaty X.509 i PKI

- **Certyfikat** wiąże klucz publiczny z tożsamością (nazwa domeny, numer seryjny urządzenia) i jest podpisany przez **urząd certyfikacji** (CA). Zawiera: podmiot, wystawcę, klucz publiczny, okres ważności, rozszerzenia (Subject Alternative Name, Basic Constraints CA:TRUE/FALSE, Key Usage).
- **Łańcuch zaufania:** certyfikat serwera ← pośredni CA ← główny CA (root), którego certyfikat jest zapisany w magazynie zaufanych certyfikatów klienta (w urządzeniu: w oprogramowaniu lub zabezpieczonej pamięci).
- Weryfikacja: podpis każdego ogniwa kluczem wystawcy, okres ważności (potrzebny poprawny czas!), prawo wystawcy do bycia CA, zgodność nazwy z serwerem, do którego się łączymy, status odwołania (CRL, OCSP).
- **Przypinanie** (pinning) — klient akceptuje tylko konkretny klucz lub CA; mniej zależności od globalnego PKI, ale trudniejsza wymiana kluczy (trzeba zaplanować zapasowy klucz).
- **Prywatne PKI** dla urządzeń: każde urządzenie dostaje na linii produkcyjnej własną parę kluczy (najlepiej generowaną w bezpiecznym elemencie) i certyfikat od CA producenta; serwer uwierzytelnia urządzenie certyfikatem klienta (**mTLS**).

### TLS 1.3

1. ClientHello: obsługiwane zestawy szyfrów, udział klucza ECDH (key_share), SNI (nazwa serwera).
2. ServerHello: wybrany zestaw i udział ECDH serwera → obie strony liczą wspólny sekret i wyprowadzają klucze (HKDF); dalsza część uzgadniania jest już szyfrowana.
3. Certificate + CertificateVerify (podpis całej dotychczasowej wymiany kluczem serwera) + Finished (MAC wymiany).
4. Dane aplikacji szyfrowane AEAD.

Uzgadnianie zajmuje 1 RTT (0-RTT przy wznowieniu — dane 0-RTT mogą być powtórzone przez atakującego, więc nie mogą wywoływać nieodwracalnych akcji). TLS 1.3 usunął przestarzałe mechanizmy (RSA key transport, CBC, RC4, SHA-1, kompresję) — każda sesja ma poufność przyszłą. Nad UDP działa **DTLS** (CoAP, LwM2M), a **QUIC** wbudowuje TLS 1.3 w transport (HTTP/3).

### Ograniczenia urządzeń

- Pamięć: bufor rekordu TLS do 16 KB (rozszerzenie max_fragment_length lub record_size_limit go zmniejsza), łańcuch certyfikatów kilka KB, ECDSA P-256 wymaga mniej pamięci i czasu niż RSA 2048.
- **Czas:** bez zegara RTC z podtrzymaniem urządzenie po starcie nie zna daty — nie może sprawdzić ważności certyfikatu. Rozwiązania: bezpieczne źródło czasu (np. uwierzytelniony NTP/NTS), zapis ostatniego znanego czasu jako dolnej granicy.
- **Rotacja certyfikatów:** certyfikat serwera (np. 90-dniowe certyfikaty publicznych CA) i główny CA wygasają w trakcie życia urządzenia — magazyn zaufanych CA musi być aktualizowalny.

## Przykład rozwiązany

Weryfikacja łańcucha „mqtt.przyklad.pl ← Intermediate CA ← Root CA” (ćwiczenie): poprawny łańcuch w 2026 r. → OK; ten sam łańcuch w 2028 r. → certyfikat serwera wygasł; zmiana nazwy w treści certyfikatu na „bank.przyklad.pl” → zły podpis (podpis obejmuje nazwę); certyfikat podpisany kluczem atakującego, który podaje się za Intermediate CA → zły podpis; połączenie z innym serwerem przy poprawnym łańcuchu → nazwa się nie zgadza; odwołany pośredni CA → odrzucenie. Każdy z tych warunków to osobna linia kodu, którą w urządzeniu łatwo pominąć.

## Typowe pułapki

- **`verify = NONE`** lub `CURLOPT_SSL_VERIFYPEER = 0` „bo w laboratorium nie działało” — szyfrowanie bez uwierzytelnienia serwera jest bezużyteczne wobec MITM.
- **Niesprawdzanie nazwy hosta** — dowolny ważny certyfikat (np. atakującego dla jego domeny) zostaje zaakceptowany.
- **Brak zegara** → wyłączenie sprawdzania dat → akceptowanie wygasłych lub skompromitowanych certyfikatów.
- **Jeden klucz prywatny klienta we wszystkich urządzeniach** — wyciek z jednego egzemplarza pozwala podszyć się pod całą flotę.
- **Przypięty certyfikat bez planu wymiany** — po jego wygaśnięciu urządzenia tracą łączność na zawsze.
- **Dopuszczanie TLS 1.0/1.1 lub zestawów bez poufności przyszłej** dla „kompatybilności”.

## Ćwiczenie komputerowe

Dydaktyczna hierarchia certyfikatów (RSA 512 bitów) i weryfikacja łańcucha z typowymi przypadkami odrzucenia:

```python
import hashlib
import random

rnd = random.Random(5)
def pierwsza(n):
    if n % 2 == 0: return False
    d, s = n - 1, 0
    while d % 2 == 0: d //= 2; s += 1
    for _ in range(16):
        x = pow(rnd.randrange(2, n - 1), d, n)
        if x in (1, n - 1): continue
        for _ in range(s - 1):
            x = x * x % n
            if x == n - 1: break
        else: return False
    return True
def losowa_pierwsza(b):
    while True:
        x = rnd.getrandbits(b) | 1 << (b - 1) | 1
        if pierwsza(x): return x
def klucze(bity=512):                                  # RSA dydaktycznie małe (w praktyce >= 2048 bitów)
    while True:
        p, q = losowa_pierwsza(bity // 2), losowa_pierwsza(bity // 2)
        if ((p - 1) * (q - 1)) % 65537:
            return {"n": p * q, "e": 65537, "d": pow(65537, -1, (p - 1) * (q - 1))}
def skrot(dane, n):
    return int.from_bytes(hashlib.sha256(dane).digest(), "big") % n
def podpisz(klucz, dane):
    return pow(skrot(dane, klucz["n"]), klucz["d"], klucz["n"])
def sprawdz(publ, dane, podpis):
    return pow(podpis, publ["e"], publ["n"]) == skrot(dane, publ["n"])

def certyfikat(podmiot, klucz_podmiotu, wystawca, klucz_wystawcy, od, do, ca=False):
    tresc = f"{podmiot}|{klucz_podmiotu['n']}|{wystawca}|{od}|{do}|CA={ca}".encode()
    return {"podmiot": podmiot, "publ": {"n": klucz_podmiotu["n"], "e": 65537}, "wystawca": wystawca,
            "od": od, "do": do, "ca": ca, "tresc": tresc, "podpis": podpisz(klucz_wystawcy, tresc)}

# Hierarchia: główny urząd certyfikacji (zaufany, zapisany w urządzeniu) -> pośredni -> certyfikat serwera
k_root, k_pos, k_serw = klucze(), klucze(), klucze()
root = certyfikat("Root CA", k_root, "Root CA", k_root, 2020, 2040, ca=True)
posredni = certyfikat("Intermediate CA", k_pos, "Root CA", k_root, 2024, 2030, ca=True)
serwer = certyfikat("mqtt.przyklad.pl", k_serw, "Intermediate CA", k_pos, 2026, 2027)
zaufane = {"Root CA": root}

def weryfikuj(lancuch, nazwa, rok, odwolane=()):
    for cert, wyst in zip(lancuch, lancuch[1:] + [None]):
        wystawca = wyst if wyst is not None else zaufane.get(cert["wystawca"])
        if wystawca is None or wystawca["podmiot"] != cert["wystawca"]:
            return f"nieznany wystawca {cert['wystawca']}"
        if not sprawdz(wystawca["publ"], cert["tresc"], cert["podpis"]):
            return f"zły podpis certyfikatu {cert['podmiot']}"
        if not cert["od"] <= rok <= cert["do"]:
            return f"certyfikat {cert['podmiot']} poza okresem ważności"
        if cert is not lancuch[0] and not cert["ca"]:
            return f"{cert['podmiot']} nie jest urzędem certyfikacji"
        if cert["podmiot"] in odwolane:
            return f"certyfikat {cert['podmiot']} odwołany"
    return "OK" if lancuch[0]["podmiot"] == nazwa else "nazwa serwera się nie zgadza"

podrobiony = dict(serwer, podmiot="bank.przyklad.pl")
podrobiony["tresc"] = serwer["tresc"].replace(b"mqtt.przyklad.pl", b"bank.przyklad.pl")
k_obcy = klucze()
obcy = certyfikat("mqtt.przyklad.pl", k_obcy, "Intermediate CA", k_obcy, 2026, 2027)   # „pośrednik” bez prawa
przypadki = [("poprawny łańcuch, rok 2026", [serwer, posredni], "mqtt.przyklad.pl", 2026, ()),
             ("ten sam łańcuch w 2028 roku", [serwer, posredni], "mqtt.przyklad.pl", 2028, ()),
             ("zmieniona nazwa w certyfikacie", [podrobiony, posredni], "bank.przyklad.pl", 2026, ()),
             ("certyfikat podpisany cudzym kluczem", [obcy, posredni], "mqtt.przyklad.pl", 2026, ()),
             ("łączenie z innym serwerem", [serwer, posredni], "inny.przyklad.pl", 2026, ()),
             ("pośredni urząd odwołany", [serwer, posredni], "mqtt.przyklad.pl", 2026, ("Intermediate CA",))]
for opis, lanc, nazwa, rok, odw in przypadki:
    print(f"{opis:38s}: {weryfikuj(lanc, nazwa, rok, odw)}")
```

Rozszerzenia: dodaj rozszerzenie „pathLen” ograniczające długość łańcucha pod pośrednim CA; zaimplementuj przypinanie klucza publicznego serwera (porównanie skrótu SHA-256 klucza); na komputerze z dostępem do sieci wywołaj `openssl s_client -connect przyklad.pl:443 -showcerts` i odczytaj łańcuch oraz uzgodnione parametry.

## Zadania

1. Wymień, co klient TLS musi sprawdzić w certyfikacie serwera.
2. Urządzenie bez RTC startuje z datą 1 stycznia 1970 r. Jak wpłynie to na TLS i jak to rozwiązać?
3. Czym różni się TLS z uwierzytelnieniem tylko serwera od mTLS? Kiedy stosuje się mTLS w IoT?
4. Dlaczego TLS 1.3 zapewnia poufność przyszłą, a wymiana klucza RSA w TLS 1.2 nie?
5. Jakie ryzyko niesie przypięcie certyfikatu serwera w oprogramowaniu urządzenia, które będzie używane 15 lat?

<details>
<summary>Odpowiedzi</summary>

1. Podpis każdego certyfikatu łańcucha kluczem wystawcy aż do zaufanego głównego CA, okres ważności, uprawnienie CA (Basic Constraints) i dopuszczalne użycie klucza, zgodność nazwy (SAN) z nazwą serwera, status odwołania; dodatkowo CertificateVerify — dowód, że serwer ma klucz prywatny
2. Wszystkie certyfikaty wyglądają na „jeszcze nieważne” → połączenia odrzucane (albo programista wyłączy weryfikację dat). Rozwiązanie: RTC z podtrzymaniem, uwierzytelnione źródło czasu (NTS), zapisany ostatni znany czas lub czas wbudowania oprogramowania jako dolna granica
3. W mTLS także klient przedstawia certyfikat i dowodzi posiadania klucza prywatnego; w IoT serwer (chmura, broker) uwierzytelnia w ten sposób każde urządzenie zamiast haseł lub wspólnych tokenów
4. TLS 1.3 używa tylko efemerycznego (EC)DHE — klucze sesji nie dają się odtworzyć z długoterminowego klucza serwera; w TLS 1.2 z RSA key transport sekret był szyfrowany kluczem serwera, więc jego późniejszy wyciek pozwalał odszyfrować nagrane sesje
5. Certyfikat (a nawet główny CA) wygaśnie lub zostanie wymieniony wcześniej — bez zaplanowanego klucza zapasowego i mechanizmu aktualizacji magazynu zaufania urządzenia utracą łączność
</details>

## Źródła

- [RFC 9846 — The Transport Layer Security (TLS) Protocol Version 1.3 (lipiec 2026, zastępuje RFC 8446)](https://www.rfc-editor.org/rfc/rfc9846.html)
- [D. Boneh, V. Shoup — A Graduate Course in Applied Cryptography](https://toc.cryptobook.us/) — uwierzytelnione uzgadnianie kluczy, certyfikaty
- [MIT 6.858 Computer Systems Security](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014) — SSL/TLS i PKI w praktyce
- [14 Sieci telekomunikacyjne](../14-sieci-telekomunikacyjne/README.md) — stos TCP/IP, na którym działa TLS
