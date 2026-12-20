# 28.01 — Podstawy bezpieczeństwa: modele zagrożeń i przestrzenie kluczy

## Po co to jest

Każde urządzenie podłączone do sieci — licznik energii, kamera, sterownik przemysłowy, falownik fotowoltaiczny, zamek do drzwi — jest celem ataków, a od 2027 roku wymagania bezpieczeństwa produktów z elementami cyfrowymi są w Unii Europejskiej obowiązkowe (akt o cyberodporności, [08](08-bezpieczenstwo-sieci-i-iot.md)). Bezpieczeństwo nie jest dodatkiem na końcu projektu: zaczyna się od pytań, co chronimy, przed kim i ile atakujący jest gotów zainwestować — i od rachunku, który pokazuje, czy hasło, klucz lub kod PIN w ogóle stanowi przeszkodę.

## Teoria w pigułce

### Cele bezpieczeństwa

- **Poufność** (confidentiality) — dane widzi tylko uprawniony.
- **Integralność** (integrity) — dane i oprogramowanie nie zostały zmienione niepostrzeżenie.
- **Dostępność** (availability) — system działa mimo ataku (np. zalewania żądaniami).
- Dodatkowo: **uwierzytelnianie** (kto mówi), **autoryzacja** (co mu wolno), **niezaprzeczalność** (podpis cyfrowy).

### Model zagrożeń

1. Zasoby (klucze, dane użytkownika, oprogramowanie, funkcja bezpieczeństwa urządzenia).
2. Atakujący: zdalny przez sieć, z fizycznym dostępem (kradzież, serwis), wewnętrzny, z laboratorium (analiza mocy, wstrzykiwanie błędów — [07](07-ataki-sprzetowe-i-kanaly-boczne.md)).
3. Powierzchnia ataku: interfejsy sieciowe, radiowe, porty debugowania, aktualizacje, aplikacja mobilna, chmura.
4. Klasyfikacja zagrożeń, np. **STRIDE**: podszywanie (Spoofing), modyfikacja (Tampering), wypieranie się (Repudiation), ujawnienie informacji (Information disclosure), odmowa usługi (Denial of service), podniesienie uprawnień (Elevation of privilege).
5. Środki zaradcze i ryzyko szczątkowe.

### Zasady

- **Zasada Kerckhoffsa:** bezpieczeństwo ma zależeć tylko od tajności klucza, nie algorytmu („bezpieczeństwo przez ukrycie” się nie sprawdza — oprogramowanie urządzeń jest rutynowo odczytywane i analizowane).
- **Najmniejsze uprawnienia**, **obrona w głąb** (kilka niezależnych warstw), **bezpieczne ustawienia domyślne** (brak wspólnych haseł fabrycznych), **minimalna powierzchnia ataku** (wyłączone nieużywane usługi i porty).
- Nie projektuje się własnych algorytmów kryptograficznych — używa się sprawdzonych bibliotek (mbedTLS, wolfSSL, libsodium, sprzętowe akceleratory w mikrokontrolerach).

### Rachunek przestrzeni kluczy

- Klucz o $b$ bitach losowości wymaga średnio $2^{b-1}$ prób. Hasło z $L$ znaków alfabetu o $A$ symbolach ma co najwyżej $L\log_2 A$ bitów (hasła wybierane przez ludzi — znacznie mniej).
- **Paradoks urodzin:** wśród $n$ losowych wartości $k$-bitowych kolizja pojawia się z prawdopodobieństwem $\approx 1 - e^{-n^2/2^{k+1}}$, czyli realnie już przy $n \approx 2^{k/2}$ — ważne dla skrótów, identyfikatorów i jednorazowych wartości (nonce).
- Ataki **online** (przez interfejs urządzenia) ogranicza się limitem prób i opóźnieniami; ataki **offline** (na wykradziony skrót hasła) — tylko kosztowną funkcją wyprowadzania klucza (PBKDF2, scrypt, Argon2).

## Przykład rozwiązany

Średni czas ataku siłowego (połowa przestrzeni):

| Sekret | Bity | Szybkość ataku | Czas |
|---|---|---|---|
| PIN 4 cyfry, próby online | 13,3 | 10/s | 500 s |
| hasło 8 znaków [a-z0-9], offline na GPU | 41,4 | $10^{10}$/s | 141 s |
| hasło 12 znaków drukowalnych | 78,8 | $10^{10}$/s | $8\text{,}6\cdot 10^5$ lat |
| klucz 56 bitów (DES) | 56 | $10^{12}$/s | 10 h |
| klucz 128 bitów (AES) | 128 | $10^{18}$/s (fikcyjnie szybki atakujący) | $5\text{,}4\cdot 10^{12}$ lat |

Kod PIN chroni tylko razem z limitem prób; krótkie hasło po wycieku skrótu nie chroni wcale. **Kolizje:** wśród ok. 77 000 losowych wartości 32-bitowych kolizja ma prawdopodobieństwo 50%, wśród 5 mld wartości 64-bitowych — także ok. 50%. Losowy 96-bitowy nonce w AES-GCM pozwala na najwyżej ok. $2^{32}$ wiadomości na klucz, jeśli prawdopodobieństwo powtórzenia ma pozostać poniżej $2^{-32}$.

## Typowe pułapki

- **Wspólne hasło fabryczne** dla wszystkich urządzeń — jeden wyciek kompromituje całą serię (tak powstał botnet Mirai).
- **Klucz zapisany w oprogramowaniu** wszystkich urządzeń — odczytanie jednej pamięci flash daje klucz do wszystkich.
- **Losowość z `rand()`** lub z zegara zamiast sprzętowego generatora liczb losowych (TRNG) i DRBG — przewidywalne klucze.
- **Własny „szyfr”** (XOR ze stałą, przestawianie bajtów) — łamany w minuty.
- **Myślenie „nikt nie będzie atakował naszego urządzenia”** — ataki są zautomatyzowane i masowe; skanery znajdują nowe urządzenia w internecie w ciągu minut.

## Ćwiczenie komputerowe

Czas ataku siłowego dla różnych sekretów i prawdopodobieństwo kolizji (paradoks urodzin):

```python
import math

# Przestrzeń kluczy i czas ataku siłowego
rok = 365.25 * 24 * 3600
for nazwa, bity, szybkosc in (("PIN 4 cyfry (próby online, 10/s)", math.log2(1e4), 10),
                              ("hasło 8 znaków [a-z0-9] (GPU, 1e10/s)", 8 * math.log2(36), 1e10),
                              ("hasło 12 znaków drukowalnych (1e10/s)", 12 * math.log2(95), 1e10),
                              ("klucz 56 bitów, DES (1e12/s)", 56, 1e12),
                              ("klucz 128 bitów, AES (1e18/s — fikcyjnie szybki atakujący)", 128, 1e18)):
    t = 2**bity / 2 / szybkosc                          # średnio połowa przestrzeni
    jednostka = (f"{t:.1f} s" if t < 3600 else f"{t / 3600:.1f} h" if t < 86400 * 30
                 else f"{t / rok:.2e} lat")
    print(f"{nazwa:60s}: {bity:6.1f} bitów, średni czas {jednostka}")

# Paradoks urodzin: prawdopodobieństwo kolizji n losowych wartości k-bitowych
def p_kolizji(n, k):
    return 1 - math.exp(-n * (n - 1) / 2 / 2**k)

for k, n in ((32, 77_000), (64, 5e9), (96, 2**32)):
    print(f"{n:.3g} losowych wartości {k}-bitowych (np. nonce, skrót): P(kolizja) = {p_kolizji(n, k):.3f};"
          f" 50% przy n = {math.sqrt(2 * math.log(2) * 2**k):.3g}")

# Nonce 96-bitowy w AES-GCM losowany przy każdej wiadomości: ile wiadomości przy P(kolizja) <= 2^-32?
n_max = math.sqrt(2 * 2**96 * 2**-32)
print(f"AES-GCM z losowym 96-bitowym nonce: dla P(powtórzenia) <= 2^-32 najwyżej ok. 2^{math.log2(n_max):.0f} wiadomości na klucz")
```

Rozszerzenia: dodaj atak słownikowy (hasła ze słownika 10 mln wpisów) i porównaj z siłowym; policz, ile musi trwać jedno wyprowadzenie klucza (PBKDF2), by 8-znakowe hasło wytrzymało offline rok przy $10^{10}$ prób/s bez tej funkcji; przygotuj model zagrożeń STRIDE dla inteligentnego gniazdka z Wi-Fi.

## Zadania

1. Ile bitów entropii ma losowe 10-znakowe hasło z małych liter i cyfr? Ile średnio trwa jego złamanie offline przy $10^{10}$ prób/s?
2. Urządzenie blokuje się po 10 błędnych próbach kodu PIN (4 cyfry). Jakie jest prawdopodobieństwo, że atakujący zgadnie PIN?
3. Przy ilu losowych identyfikatorach 64-bitowych prawdopodobieństwo kolizji osiąga ok. 50%?
4. Rozwiń skrót STRIDE i podaj przykład każdego zagrożenia dla kamery IP.
5. Co mówi zasada Kerckhoffsa i dlaczego jest szczególnie ważna dla urządzeń wbudowanych?

<details>
<summary>Odpowiedzi</summary>

1. $10\log_2 36 \approx 51\text{,}7$ bitu; $2^{50\text{,}7}/10^{10}$ s ≈ 2,1 doby
2. $10/10\,000 = 0\text{,}1\%$ (zakładając losowy PIN)
3. Ok. $\sqrt{2\ln 2\cdot 2^{64}} \approx 5\cdot 10^9$
4. Spoofing — podszycie się pod serwer aktualizacji; Tampering — podmiana oprogramowania kamery; Repudiation — brak dziennika, kto zmienił konfigurację; Information disclosure — podgląd strumienia wideo bez szyfrowania; Denial of service — zalewanie żądaniami, aż kamera przestanie nagrywać; Elevation of privilege — błąd w interfejsie WWW dający powłokę roota
5. Algorytm (i całe oprogramowanie) należy uznać za znany atakującemu, bezpieczeństwo może zależeć tylko od tajnego klucza; oprogramowanie urządzeń jest łatwo odczytywane z pamięci flash lub z plików aktualizacji i analizowane, więc „tajny algorytm” nie stanowi ochrony
</details>

## Źródła

- [R. Anderson — Security Engineering, wyd. 3 (darmowe rozdziały)](https://www.cl.cam.ac.uk/~rja14/book.html) — modele zagrożeń, inżynieria bezpieczeństwa systemów
- [MIT 6.858 Computer Systems Security (2014)](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014) — modele zagrożeń, wykłady wideo
- [NIST SP 800-57 Part 1 Rev. 5 — Recommendation for Key Management](https://csrc.nist.gov/publications/detail/sp/800-57-part-1/rev-5/final) — siła kluczy i zarządzanie nimi
- [00.06 Prawdopodobieństwo i statystyka](../00-matematyka/06-prawdopodobienstwo-i-statystyka.md)
