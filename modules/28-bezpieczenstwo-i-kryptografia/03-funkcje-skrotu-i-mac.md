# 28.03 — Funkcje skrótu, MAC i wyprowadzanie kluczy

## Po co to jest

Funkcja skrótu to „odcisk palca” danych: sprawdza integralność obrazu oprogramowania, jest sercem podpisów cyfrowych i łańcuchów zaufania przy rozruchu, a w postaci HMAC uwierzytelnia ramki w protokołach przemysłowych i IoT. Inżynier elektronik zna już sumy kontrolne CRC z modułu [13](../13-telekomunikacja/README.md) — tu zobaczy, dlaczego CRC wykrywa błędy transmisji, ale nie chroni przed celową zmianą.

## Teoria w pigułce

### Kryptograficzna funkcja skrótu

$h = H(m)$ — stała długość (SHA-256: 256 bitów) dla wiadomości dowolnej długości. Wymagania:

- **odporność na odwrócenie** (preimage): dla danego $h$ nie da się znaleźć $m$ — praca $\sim 2^{n}$;
- **odporność na drugi przeciwobraz**: dla danego $m$ nie da się znaleźć $m' \ne m$ o tym samym skrócie — $\sim 2^{n}$;
- **odporność na kolizje**: nie da się znaleźć żadnej pary $m \ne m'$, $H(m) = H(m')$ — z paradoksu urodzin $\sim 2^{n/2}$ (oczekiwanie $\sqrt{\pi/2 \cdot 2^n}$).

Stan techniki: **SHA-2** (SHA-256, SHA-384, SHA-512), **SHA-3** (Keccak), BLAKE2/BLAKE3. **MD5 i SHA-1 są złamane** (znane praktyczne kolizje) — nie wolno ich używać do podpisów.

### CRC to nie zabezpieczenie

CRC jest liniowy: $\mathrm{CRC}(a \oplus b) = \mathrm{CRC}(a) \oplus \mathrm{CRC}(b) \oplus \mathrm{CRC}(0)$ (dla wiadomości równej długości). Atakujący zmienia treść ramki i **przelicza lub koryguje sumę bez żadnego sekretu**. CRC wykrywa przypadkowe błędy, nie celowe zmiany.

### MAC — uwierzytelnianie wiadomości

- **MAC** (Message Authentication Code) $t = \mathrm{MAC}_K(m)$ — bez klucza nie da się obliczyć poprawnego znacznika dla nowej wiadomości.
- **HMAC**: $\mathrm{HMAC}_K(m) = H\big((K \oplus opad) \Vert H((K \oplus ipad) \Vert m)\big)$ — bezpieczny także dla funkcji skrótu z „rozszerzaniem długości” (SHA-256), w odróżnieniu od naiwnego $H(K \Vert m)$.
- Inne: CMAC (na AES), Poly1305, GMAC (część GCM).
- **Ochrona przed powtórzeniem** (replay): MAC nie wystarcza — nagrana poprawna ramka „otwórz zamek” zostanie przyjęta ponownie. Potrzebny licznik, znacznik czasu lub wyzwanie–odpowiedź (challenge–response) objęte MAC.
- Znacznik można skracać (np. do 32–64 bitów w ramkach magistrali CAN — AUTOSAR SecOC), ale wtedy szansa zgadnięcia to $2^{-t}$ na próbę — konieczny limit prób.

### Wyprowadzanie kluczy i hasła

- **HKDF** (RFC 5869) — z wspólnego sekretu (np. z wymiany Diffiego–Hellmana) wyprowadza wiele kluczy: szyfrujący, MAC, dla każdego kierunku.
- **Hasła:** przechowuje się nie hasło i nie zwykły skrót, ale wynik **celowo kosztownej** funkcji z losową **solą**: PBKDF2, scrypt, **Argon2** (dodatkowo kosztowny pamięciowo — utrudnia ataki na GPU i układach ASIC). Sól uniemożliwia ataki tablicami tęczowymi i łamanie wielu haseł naraz.

## Przykład rozwiązany

Ramka sterująca „USTAW MOC=010 W” z CRC-32 = 0xF2BBB7B6. Atakujący zmienia ją na „USTAW MOC=990 W” i oblicza nowe CRC z liniowości: $\mathrm{CRC}(m) \oplus \mathrm{CRC}(m \oplus m') \oplus \mathrm{CRC}(0) = $ 0x3A1FFD28 — dokładnie tyle, ile obliczy odbiornik, więc ramka zostanie przyjęta. Z HMAC-SHA256 (klucz znany tylko nadajnikowi i odbiornikowi) zmieniona ramka ze starym znacznikiem jest odrzucana, a nowego znacznika nie da się obliczyć bez klucza.

**Kolizje:** dla skrótu obciętego do 24 bitów oczekiwana liczba wiadomości do pierwszej kolizji to $\sqrt{\pi/2 \cdot 2^{24}} \approx 5134$; w symulacji kolizja wystąpiła po 3112 wiadomościach. Dla pełnego SHA-256 potrzeba ok. $2^{128}$ prób.

## Typowe pułapki

- **CRC lub suma kontrolna jako „podpis” oprogramowania** — atakujący przelicza ją po modyfikacji.
- **MAC jako $H(K \Vert m)$** z SHA-256 — atak rozszerzenia długości; używa się HMAC.
- **Brak ochrony przed powtórzeniem** — poprawny, nagrany wcześniej komunikat zostaje przyjęty ponownie (pilot do bramy, polecenie „otwórz”).
- **Hasła jako SHA-256 bez soli** — po wycieku bazy łamane w godziny na GPU.
- **MD5/SHA-1** w nowych projektach (nawet „tylko do sprawdzania integralności” pliku z serwera — atakujący dobierze kolizję).

## Ćwiczenie komputerowe

Podrabianie CRC-32 bez klucza, HMAC odrzucający zmienioną ramkę i paradoks urodzin dla skróconego skrótu:

```python
import hashlib
import hmac
import zlib

# 1) CRC-32 nie jest zabezpieczeniem: jest liniowy, więc da się poprawić sumę po zmianie treści bez żadnego klucza
m = b"USTAW MOC=010 W"
m2 = b"USTAW MOC=990 W"
crc_m = zlib.crc32(m)
zero = bytes(len(m))
crc_podrobiony = crc_m ^ zlib.crc32(bytes(a ^ b for a, b in zip(m, m2))) ^ zlib.crc32(zero)
print(f"CRC-32 oryginału 0x{crc_m:08X}; podrobiony CRC dla zmienionej ramki 0x{crc_podrobiony:08X},"
      f" prawdziwy 0x{zlib.crc32(m2):08X} -> {'zgodny, odbiornik przyjmie ramkę' if crc_podrobiony == zlib.crc32(m2) else 'niezgodny'}")

# 2) HMAC-SHA256 z tajnym kluczem: zmiana treści bez klucza jest wykrywana
klucz = b"tajny-klucz-urzadzenia-32-bajty!"
znacznik = hmac.new(klucz, m, hashlib.sha256).digest()
ok = hmac.compare_digest(hmac.new(klucz, m2, hashlib.sha256).digest(), znacznik)   # porównanie w stałym czasie
print(f"HMAC: znacznik oryginału {znacznik.hex()[:16]}..., zmieniona ramka z tym znacznikiem -> {'przyjęta' if ok else 'odrzucona'}")

# 3) Paradoks urodzin: kolizja skrótu obciętego do 24 bitów
widziane, n = {}, 0
while True:
    s = hashlib.sha256(f"wiadomosc {n}".encode()).digest()[:3]
    if s in widziane:
        break
    widziane[s] = n; n += 1
print(f"kolizja 24-bitowego skrótu po {n + 1} wiadomościach ({widziane[s]} i {n}); oczekiwane ok. sqrt(pi/2 * 2^24) = {int((3.14159 / 2 * 2**24)**0.5)}")
print("dla pełnego SHA-256 kolizja wymaga ok. 2^128 prób — niewykonalne")
```

Rozszerzenia: dodaj licznik ramek do danych objętych HMAC i pokaż odrzucenie powtórzonej ramki; zmierz w Pythonie czas `hashlib.pbkdf2_hmac` dla 1, 100 000 i 600 000 iteracji i policz, ile prób na sekundę zostaje atakującemu; powtórz eksperyment kolizji dla 20, 28 i 32 bitów i porównaj z $\sqrt{\pi/2\cdot 2^n}$.

## Zadania

1. Ile średnio prób potrzeba do znalezienia kolizji skrótu 32-bitowego? A drugiego przeciwobrazu?
2. Dlaczego CRC-32 nie chroni przed celową modyfikacją, choć bardzo dobrze wykrywa błędy transmisji?
3. Znacznik MAC w ramce CAN skrócono do 24 bitów. Jakie jest prawdopodobieństwo podrobienia ramki w jednej próbie i co należy dodać do protokołu?
4. Do czego służy sól przy przechowywaniu haseł?
5. Pilot bramy wysyła stałą ramkę „OTWÓRZ” z poprawnym HMAC. Jaki atak jest możliwy i jak go uniemożliwić?

<details>
<summary>Odpowiedzi</summary>

1. Kolizja: ok. $\sqrt{\pi/2 \cdot 2^{32}} \approx 8\cdot 10^4$ prób; drugi przeciwobraz: ok. $2^{32} \approx 4\cdot 10^9$
2. CRC jest liniowy i jawny (bez klucza) — każdy może obliczyć poprawny CRC dla dowolnie zmienionej ramki; jest zaprojektowany na losowe błędy, a nie na przeciwnika
3. $2^{-24} \approx 6\cdot 10^{-8}$; potrzebne liczniki świeżości (freshness counter) i wykrywanie/ograniczanie serii błędnych ramek
4. Losowa sól (unikalna dla każdego użytkownika) sprawia, że te same hasła dają różne skróty, uniemożliwia tablice tęczowe i wymusza łamanie każdego hasła osobno
5. Atak powtórzenia (nagranie i odtworzenie ramki); rozwiązanie: rosnący licznik (rolling code) lub wyzwanie–odpowiedź, oba objęte MAC
</details>

## Źródła

- [D. Boneh, V. Shoup — A Graduate Course in Applied Cryptography](https://toc.cryptobook.us/) — funkcje skrótu, MAC, HMAC (rozdz. 6–8)
- [R. Anderson — Security Engineering, wyd. 3](https://www.cl.cam.ac.uk/~rja14/book.html) — protokoły uwierzytelniania, ataki powtórzenia
- [13.06 Kodowanie kanałowe](../13-telekomunikacja/06-kodowanie-kanalowe.md) — CRC jako kod wykrywający błędy
