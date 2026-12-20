# 28.02 — Szyfry symetryczne i tryby pracy

## Po co to jest

Szyfr symetryczny (ten sam klucz po obu stronach) chroni niemal wszystkie dane w ruchu i w spoczynku: ramki Wi-Fi (WPA2/WPA3), Bluetooth LE, połączenia TLS po uzgodnieniu klucza, szyfrowane dyski, zaszyfrowane obrazy oprogramowania. W mikrokontrolerach AES jest zwykle realizowany sprzętowo. Sam algorytm to jednak połowa sukcesu — o bezpieczeństwie decyduje **tryb pracy** i sposób użycia wektorów inicjalizujących; błędy właśnie tu są najczęstsze.

## Teoria w pigułce

### Szyfry blokowe i strumieniowe

- **Szyfr blokowy** to odwracalna permutacja bloku $n$ bitów zależna od klucza: $C = E_K(P)$, $P = D_K(C)$. Standard: **AES** (blok 128 bitów, klucz 128/192/256 bitów, 10/12/14 rund, FIPS 197). DES (56 bitów) jest złamany siłowo; 3DES wycofany.
- Konstrukcje: **sieć podstawień i permutacji** (AES: SubBytes — nieliniowy S-box, ShiftRows, MixColumns, AddRoundKey) oraz **sieć Feistela** (DES): $L_{i+1} = R_i$, $R_{i+1} = L_i \oplus F(K_i, R_i)$ — odwracalna dla dowolnej funkcji $F$.
- **Szyfr strumieniowy** generuje strumień klucza $s$ i szyfruje $C = P \oplus s$ (ChaCha20 — szybki programowo, bez akceleratora). Ten sam strumień nie może zostać użyty dwa razy.

### Tryby pracy

| Tryb | Działanie | Uwagi |
|---|---|---|
| ECB | każdy blok osobno | **nie używać** — takie same bloki jawne dają takie same szyfrogramy |
| CBC | $C_i = E_K(P_i \oplus C_{i-1})$, $C_0 = IV$ | IV losowy i nieprzewidywalny; dopełnianie (padding) — podatne na ataki z wyrocznią dopełnienia |
| CTR | $C_i = P_i \oplus E_K(\text{nonce}\,\Vert\,i)$ | szyfr strumieniowy z blokowego; równoległy; nonce nie może się powtórzyć |
| GCM | CTR + uwierzytelnienie (GHASH) | **AEAD**: poufność + integralność w jednym; nonce 96 bitów, unikalny dla klucza |
| CCM | CTR + CBC-MAC | AEAD używany w Bluetooth LE, IEEE 802.15.4, Zigbee |

- **AEAD** (Authenticated Encryption with Associated Data) — szyfruje dane i uwierzytelnia je razem z nagłówkiem przesyłanym jawnie (np. adres, numer ramki). Dziś domyślny wybór: AES-GCM, AES-CCM, ChaCha20-Poly1305.
- Sam szyfr **nie zapewnia integralności**: w trybie CTR odwrócenie bitu szyfrogramu odwraca ten sam bit tekstu jawnego (atakujący zmieni „010” na „990” bez znajomości klucza).

### Klucze

- Klucze z **TRNG + DRBG** (NIST SP 800-90A), wyprowadzane funkcją KDF (HKDF), osobne do szyfrowania i uwierzytelniania, przechowywane w bezpiecznym elemencie lub zabezpieczonej pamięci, rotowane.
- Unikalny klucz dla każdego urządzenia (wyprowadzany np. z klucza głównego i numeru seryjnego) — wyciek z jednego egzemplarza nie kompromituje serii.

## Przykład rozwiązany

Obraz z dużymi jednolitymi obszarami (np. 1400 bloków, z czego tylko 2 różne) zaszyfrowany w trybie ECB daje w szyfrogramie tylko 2 różne bloki — kształt obrazu pozostaje widoczny („pingwin w ECB”). Tryby CBC i CTR dają 1400 różnych bloków.

**Ponowne użycie nonce w CTR:** $C_1 = P_1 \oplus s$, $C_2 = P_2 \oplus s$, więc $C_1 \oplus C_2 = P_1 \oplus P_2$. Jeśli atakujący zna $P_1$ (np. standardowy nagłówek lub komunikat statusu), odczytuje $P_2 = C_1 \oplus C_2 \oplus P_1$ — w ćwiczeniu odzyskuje hasło do sterownika bez znajomości klucza. W GCM powtórzenie nonce dodatkowo ujawnia klucz uwierzytelniający i pozwala podrabiać wiadomości.

## Typowe pułapki

- **ECB** jako „domyślny” tryb w bibliotece (np. stałe `AES_ECB` w przykładach producenta).
- **Stały lub licznikowy IV w CBC**, **nonce zerowany po restarcie** w CTR/GCM — licznik nonce trzeba trwale zapisywać lub łączyć z losowością; po resecie urządzenia nonce zaczyna się od zera i powtarza.
- **Szyfrowanie bez uwierzytelniania** — modyfikacja bitów szyfrogramu przechodzi niezauważona; zawsze AEAD albo szyfr + MAC (najpierw szyfrowanie, potem MAC z szyfrogramu).
- **Porównywanie znacznika uwierzytelniającego przez `memcmp`** — wycieka czas ([07](07-ataki-sprzetowe-i-kanaly-boczne.md)).
- **Klucz jako stała w kodzie** (`const uint8_t key[16] = {...}`) — odczytywany z pliku aktualizacji.

## Ćwiczenie komputerowe

Dydaktyczny szyfr Feistela w trybach ECB, CBC i CTR; atak na ponowne użycie nonce w CTR:

```python
import hashlib
import os

# Szyfr blokowy do celów dydaktycznych: sieć Feistela, blok 8 bajtów, funkcja rundy z SHA-256
# (NIE do zastosowań — w praktyce AES z biblioteki kryptograficznej)
def runda(klucz, i, polowa):
    return hashlib.sha256(klucz + bytes([i]) + polowa).digest()[:4]

def xor(a, b):
    return bytes(x ^ y for x, y in zip(a, b))

def szyfruj_blok(k, blok, rundy=8):
    L, R = blok[:4], blok[4:]
    for i in range(rundy):
        L, R = R, xor(L, runda(k, i, R))
    return R + L

def deszyfruj_blok(k, blok, rundy=8):
    R, L = blok[:4], blok[4:]
    for i in reversed(range(rundy)):
        L, R = xor(R, runda(k, i, L)), L
    return L + R

klucz = b"klucz-dydaktyczny"
assert deszyfruj_blok(klucz, szyfruj_blok(klucz, b"ABCDEFGH")) == b"ABCDEFGH"

def ecb(k, dane):
    return b"".join(szyfruj_blok(k, dane[i:i + 8]) for i in range(0, len(dane), 8))

def cbc(k, dane, iv):
    wynik, poprz = b"", iv
    for i in range(0, len(dane), 8):
        poprz = szyfruj_blok(k, xor(dane[i:i + 8], poprz))
        wynik += poprz
    return wynik

def ctr(k, dane, nonce):
    strumien = b"".join(szyfruj_blok(k, nonce + i.to_bytes(4, "big")) for i in range(len(dane) // 8 + 1))
    return xor(dane, strumien)

# „Obraz” z dużymi jednolitymi obszarami (np. mapa bitowa logo): wiele powtarzających się bloków
obraz = (b"\x00" * 8 * 50 + b"\xff" * 8 * 20) * 20
for nazwa, kr in (("ECB", ecb(klucz, obraz)), ("CBC", cbc(klucz, obraz, os.urandom(8))),
                  ("CTR", ctr(klucz, obraz, os.urandom(4)))):
    bloki = {kr[i:i + 8] for i in range(0, len(kr), 8)}
    print(f"tryb {nazwa}: {len(obraz) // 8} bloków jawnych (2 różne), w szyfrogramie {len(bloki)} różnych bloków")

# Ponowne użycie nonce w trybie CTR: XOR dwóch szyfrogramów = XOR tekstów jawnych
nonce = os.urandom(4)
p1 = b"PRZELEW 100 PLN NA KONTO 1234567890"
p2 = b"HASLO DO STEROWNIKA: Tajne!2026xyzw"
c1, c2 = ctr(klucz, p1, nonce), ctr(klucz, p2, nonce)
odzyskane = xor(xor(c1, c2), p1)                 # atakujący zna (lub zgadł) p1
print(f"znany p1 + dwa szyfrogramy z tym samym nonce -> p2 = {odzyskane.decode()!r}")
```

Rozszerzenia: zaszyfruj prosty obraz (np. tablicę numpy z kształtem litery) w trybie ECB i wyświetl szyfrogram jako obraz; zademonstruj zmianę bitu tekstu jawnego w trybie CTR przez odwrócenie bitu szyfrogramu; jeśli masz pakiet `cryptography`, porównaj z AES-GCM i sprawdź, że zmodyfikowany szyfrogram jest odrzucany.

## Zadania

1. Dlaczego tryb ECB ujawnia strukturę danych, a CTR nie?
2. W trybie CTR przesłano ramkę „MOC=010”. Atakujący zna jej treść. Jak zmieni ją na „MOC=990” bez klucza? Co by temu zapobiegło?
3. Urządzenie używa AES-GCM z nonce = licznik zapisany w RAM. Co się dzieje po zaniku zasilania?
4. Ile maksymalnie wiadomości można zaszyfrować jednym kluczem AES-GCM z losowym 96-bitowym nonce, jeśli prawdopodobieństwo powtórzenia ma być mniejsze niż $2^{-32}$?
5. Dlaczego sieć Feistela jest odwracalna niezależnie od funkcji rundy $F$?

<details>
<summary>Odpowiedzi</summary>

1. ECB szyfruje każdy blok niezależnie tym samym przekształceniem, więc równe bloki jawne dają równe szyfrogramy; w CTR każdy blok jest maskowany innym fragmentem strumienia klucza (inny licznik), więc równe bloki jawne dają różne szyfrogramy
2. Wykona XOR szyfrogramu z wartością „MOC=010” XOR „MOC=990” — zmienią się tylko bity odpowiadające cyfrom; zapobiega temu uwierzytelnianie (AEAD lub MAC), które wykryje zmianę
3. Licznik zaczyna od zera, nonce się powtarzają → ujawnienie XOR tekstów jawnych i klucza uwierzytelniającego GHASH (możliwość podrabiania); licznik trzeba trwale zapisywać (z zapasem) lub wyprowadzać nowy klucz sesyjny po starcie
4. Ok. $2^{32}$ wiadomości (z $n^2/2^{97} \le 2^{-32}$ → $n \le 2^{32\text{,}5}$; zalecenie NIST: $2^{32}$)
5. Z $L_{i+1}, R_{i+1}$ odtwarzamy $R_i = L_{i+1}$, a następnie $L_i = R_{i+1} \oplus F(K_i, R_i)$ — funkcję $F$ trzeba tylko obliczyć, nie odwracać
</details>

## Źródła

- [D. Boneh, V. Shoup — A Graduate Course in Applied Cryptography](https://toc.cryptobook.us/) — szyfry blokowe, tryby pracy, AEAD (rozdz. 3–9)
- [NIST SP 800-57 Part 1 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-57-part-1/rev-5/final) — zarządzanie kluczami
- [MIT 6.858 Computer Systems Security](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014) — kryptografia w praktyce systemów
