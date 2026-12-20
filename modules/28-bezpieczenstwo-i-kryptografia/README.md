# 28 — Bezpieczeństwo i kryptografia

## Cel modułu

Projektować i oceniać zabezpieczenia urządzeń elektronicznych i systemów komunikacyjnych: budować model zagrożeń i szacować siłę haseł i kluczy, dobierać szyfry symetryczne i tryby pracy (AES-GCM, AEAD), odróżniać sumę kontrolną od uwierzytelniania (HMAC), rozumieć RSA, Diffiego–Hellmana i krzywe eliptyczne oraz kierunek kryptografii postkwantowej, weryfikować certyfikaty i protokół TLS, wdrażać bezpieczny rozruch z ochroną przed cofnięciem wersji i bezpieczne przechowywanie kluczy, znać ataki kanałami bocznymi i wstrzykiwaniem błędów — oraz zabezpieczać sieci IoT zgodnie z wymaganiami prawnymi UE (RED, CRA, EN 303 645). To odpowiednik przedmiotów „Bezpieczeństwo systemów teleinformatycznych” i „Kryptografia” na kierunkach EiT.

## Wymagania wstępne

- [00 Matematyka](../00-matematyka/) — działania modulo, prawdopodobieństwo.
- [05 Technika cyfrowa](../05-technika-cyfrowa/) — operacje bitowe, XOR.
- [09 Mikrokontrolery](../09-mikrokontrolery-embedded/) — pamięć flash, bootloader, debugowanie.
- [14 Sieci telekomunikacyjne](../14-sieci-telekomunikacyjne/) — TCP/IP.
- [19.02 Python naukowy](../19-programowanie/02-python-naukowy.md) — numpy.
- Pomocniczo: [26 RTOS i Linux wbudowany](../26-rtos-i-embedded-linux/) — dla tematu 06.

## Tematy

| # | Temat | Czas (od zera / odświeżenie) |
|---|---|---|
| 01 | [Podstawy bezpieczeństwa: modele zagrożeń i przestrzenie kluczy](01-podstawy-bezpieczenstwa.md) | 5 h / 2 h |
| 02 | [Szyfry symetryczne i tryby pracy](02-szyfry-symetryczne.md) | 6 h / 2 h |
| 03 | [Funkcje skrótu, MAC i wyprowadzanie kluczy](03-funkcje-skrotu-i-mac.md) | 5 h / 2 h |
| 04 | [Kryptografia asymetryczna: RSA, Diffie–Hellman, krzywe eliptyczne](04-kryptografia-asymetryczna.md) | 7 h / 3 h |
| 05 | [Protokoły: TLS, certyfikaty i infrastruktura klucza publicznego](05-protokoly-tls-i-pki.md) | 6 h / 2 h |
| 06 | [Bezpieczeństwo systemów wbudowanych: bezpieczny rozruch i przechowywanie kluczy](06-bezpieczenstwo-systemow-wbudowanych.md) | 6 h / 2 h |
| 07 | [Ataki sprzętowe i kanały boczne](07-ataki-sprzetowe-i-kanaly-boczne.md) | 6 h / 2 h |
| 08 | [Bezpieczeństwo sieci i IoT: zapory, segmentacja, wymagania prawne](08-bezpieczenstwo-sieci-i-iot.md) | 5 h / 2 h |

## Test wejściowy (diagnoza)

Około 30 minut.

1. Ile wynosi $17 \bmod 5$ i $3^4 \bmod 7$?
2. Oblicz $1011_2 \oplus 0110_2$. Co da ponowne wykonanie XOR wyniku z $0110_2$?
3. Ile różnych wartości ma liczba 128-bitowa (rząd wielkości w potęgach 10)?
4. Jakie jest prawdopodobieństwo, że wśród 23 osób dwie mają urodziny tego samego dnia (w przybliżeniu)?
5. Do czego służy suma CRC w ramce Ethernet?
6. Co robi bootloader w mikrokontrolerze?

<details>
<summary>Odpowiedzi</summary>

1. 2 oraz $81 \bmod 7 = 4$
2. $1101_2$; ponowny XOR z $0110_2$ daje z powrotem $1011_2$ (XOR jest swoją odwrotnością)
3. $2^{128} \approx 3\text{,}4\cdot 10^{38}$
4. Ok. 50% (paradoks urodzin)
5. Do wykrywania przypadkowych błędów transmisji
6. Uruchamia się po resecie, inicjalizuje sprzęt, opcjonalnie przyjmuje nowe oprogramowanie i przekazuje sterowanie do aplikacji

**Ocena:** 1 — temat 04; 2 — 02; 3–4 — 01; 5 — 03; 6 — 06.
</details>

## Projekt modułowy: zabezpieczony węzeł IoT

- [ ] **Model zagrożeń (temat 01):** dla węzła pomiarowego z łącznością Wi-Fi/MQTT (np. ESP32 lub STM32 z modułem sieciowym) — zasoby, atakujący, STRIDE, priorytety.
- [ ] **Komunikacja (tematy 02–05):** MQTT przez TLS 1.3 z weryfikacją certyfikatu brokera i uwierzytelnieniem klienta certyfikatem (mTLS) z własnego prywatnego CA; sprawdzenie, że zmieniony lub obcy certyfikat jest odrzucany.
- [ ] **Bezpieczny rozruch i aktualizacje (temat 06):** podpisane obrazy (np. MCUboot lub mechanizm producenta), licznik ochrony przed cofnięciem, zablokowany port debugowania w wersji produkcyjnej; test wgrania obrazu zmodyfikowanego i starszego.
- [ ] **Kanały boczne (temat 07):** porównanie haseł/znaczników w stałym czasie; opcjonalnie pomiar poboru prądu podczas AES oscyloskopem lub ChipWhispererem.
- [ ] **Sieć (temat 08):** osobna podsieć IoT z zaporą (biała lista), SBOM oprogramowania węzła, lista kontrolna zgodności z ETSI EN 303 645.
- [ ] **Raport:** model zagrożeń, zastosowane środki, wyniki testów i ryzyko szczątkowe.

## Sprawdzian końcowy modułu

- [ ] Buduję model zagrożeń (STRIDE) i liczę siłę haseł, kluczy i prawdopodobieństwo kolizji.
- [ ] Dobieram szyfr i tryb pracy (AEAD), wiem, dlaczego nie ECB i dlaczego nonce nie może się powtórzyć.
- [ ] Odróżniam CRC, skrót i MAC; stosuję HMAC, ochronę przed powtórzeniem i KDF do haseł.
- [ ] Liczę RSA i Diffiego–Hellmana na małych liczbach, porównuję siłę kluczy RSA i ECC, znam standardy postkwantowe.
- [ ] Weryfikuję łańcuch certyfikatów, opisuję uzgadnianie TLS 1.3, znam pułapki TLS w urządzeniach.
- [ ] Projektuję łańcuch bezpiecznego rozruchu z OTP, licznikiem wersji i ochroną kluczy.
- [ ] Wyjaśniam ataki czasowe, CPA i wstrzykiwanie błędów oraz środki zaradcze.
- [ ] Projektuję segmentację i reguły zapory, znam wymagania RED, CRA i EN 303 645.

## Główne źródła modułu

| Źródło | Najlepsze do |
|---|---|
| [D. Boneh, V. Shoup — A Graduate Course in Applied Cryptography (darmowa)](https://toc.cryptobook.us/) | Kryptografia stosowana od podstaw: szyfry, MAC, klucz publiczny, protokoły |
| [R. Anderson — Security Engineering, wyd. 3 (darmowe rozdziały)](https://www.cl.cam.ac.uk/~rja14/book.html) | Inżynieria bezpieczeństwa, ochrona fizyczna, kanały boczne |
| [MIT 6.858 Computer Systems Security (2014)](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014) | Bezpieczeństwo systemów i sieci, wykłady wideo |
| [NIST SP 800-57 Part 1 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-57-part-1/rev-5/final) | Zarządzanie kluczami i ich siła |
| [RFC 9846 — TLS 1.3](https://www.rfc-editor.org/rfc/rfc9846.html) | Specyfikacja TLS 1.3 |
| [MCUboot](https://docs.mcuboot.com/) i [Trusted Firmware-M](https://trustedfirmware-m.readthedocs.io/) | Bezpieczny rozruch i usługi bezpieczeństwa w mikrokontrolerach |
| [ChipWhisperer](https://github.com/newaetech/chipwhisperer) | Praktyczne ataki kanałami bocznymi i wstrzykiwanie błędów |
| [ETSI EN 303 645](https://www.etsi.org/technologies/consumer-iot-security) | Wymagania bezpieczeństwa konsumenckiego IoT |
| J.-P. Aumasson — *Serious Cryptography* (płatna) | Przystępny przegląd współczesnej kryptografii |
| S. Mangard, E. Oswald, T. Popp — *Power Analysis Attacks* (płatna) | Analiza mocy w szczegółach |
