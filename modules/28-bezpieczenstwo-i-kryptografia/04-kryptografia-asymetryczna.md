# 28.04 — Kryptografia asymetryczna: RSA, Diffie–Hellman, krzywe eliptyczne

## Po co to jest

Szyfr symetryczny wymaga wspólnego klucza — ale jak go uzgodnić z serwerem, którego nigdy wcześniej nie widzieliśmy, i jak urządzenie ma sprawdzić, że aktualizacja pochodzi od producenta, nie przechowując żadnego sekretu? Rozwiązuje to kryptografia z kluczem publicznym: **uzgadnianie klucza** (Diffie–Hellman, ECDH) i **podpis cyfrowy** (RSA, ECDSA, Ed25519). Na nich stoją TLS ([05](05-protokoly-tls-i-pki.md)), bezpieczny rozruch ([06](06-bezpieczenstwo-systemow-wbudowanych.md)) i dowody tożsamości urządzeń.

## Teoria w pigułce

### Podstawa matematyczna

Działania modulo i odwrotność modularna (algorytm Euklidesa), małe twierdzenie Fermata, szybkie potęgowanie „podnoś do kwadratu i mnóż”. Bezpieczeństwo opiera się na problemach trudnych dla klasycznych komputerów:

- **faktoryzacja** dużych liczb (RSA),
- **logarytm dyskretny** w grupie multiplikatywnej modulo $p$ (DH) lub w grupie punktów krzywej eliptycznej (ECDH, ECDSA).

### RSA

- Klucz: liczby pierwsze $p, q$; $n = pq$, $\varphi = (p-1)(q-1)$, $e = 65537$, $d = e^{-1} \bmod \varphi$. Publiczny $(n, e)$, prywatny $d$.
- Podpis: $s = H(m)^d \bmod n$; weryfikacja: $s^e \bmod n = H(m)$. Szyfrowanie: $c = m^e \bmod n$.
- W praktyce zawsze z dopełnieniem: **RSA-PSS** do podpisu, **RSA-OAEP** do szyfrowania („gołe” RSA jest deterministyczne i podatne na manipulacje).

### Diffie–Hellman

Jawne $p, g$. Strony losują $a$, $b$, wysyłają $A = g^a$, $B = g^b \pmod p$; obie obliczają $K = B^a = A^b = g^{ab}$. Podsłuchujący zna $g, A, B$, ale nie potrafi obliczyć $g^{ab}$. **Bez uwierzytelnienia DH jest podatny na atak człowieka w środku** (MITM) — dlatego w TLS wymiana jest podpisana kluczem serwera z certyfikatu. Klucze efemeryczne (nowe w każdej sesji) dają **poufność przyszłą** (forward secrecy).

### Krzywe eliptyczne

Punkty $(x, y)$ spełniające $y^2 = x^3 + ax + b$ nad ciałem skończonym tworzą grupę z dodawaniem punktów; klucz prywatny $k$ to liczba, publiczny $Q = kG$. Ta sama siła przy znacznie krótszych kluczach i szybszych operacjach — kluczowe w mikrokontrolerach i kartach. Stosowane: P-256 (secp256r1), Curve25519 (X25519 do uzgadniania, Ed25519 do podpisów).

| Bezpieczeństwo (bity) | Szyfr symetryczny | RSA / DH | Krzywe eliptyczne |
|---|---|---|---|
| 112 | 3DES (wycofany) | 2048 | 224 |
| 128 | AES-128 | 3072 | 256 |
| 192 | AES-192 | 7680 | 384 |
| 256 | AES-256 | 15360 | 512 |

### Kryptografia postkwantowa

Algorytm Shora na dużym komputerze kwantowym złamałby RSA, DH i krzywe eliptyczne (algorytmy symetryczne i skróty osłabia tylko algorytm Grovera — wystarczy dłuższy klucz). Zagrożenie „przechwyć teraz, odszyfruj później” dotyczy danych o długim okresie poufności i urządzeń o długim cyklu życia. NIST opublikował w sierpniu 2024 standardy **FIPS 203 (ML-KEM)** — enkapsulacja klucza, **FIPS 204 (ML-DSA)** i **FIPS 205 (SLH-DSA)** — podpisy. Okres przejściowy: tryby hybrydowe (np. X25519 + ML-KEM w TLS).

## Przykład rozwiązany

**RSA na małych liczbach:** $p = 61$, $q = 53$, $n = 3233$, $\varphi = 3120$, $e = 17$, $d = 17^{-1} \bmod 3120 = 2753$. Szyfrowanie $m = 65$: $c = 65^{17} \bmod 3233 = 2790$; odszyfrowanie $2790^{2753} \bmod 3233 = 65$.

**Diffie–Hellman:** $p = 23$, $g = 5$, $a = 6$, $b = 15$: $A = 5^6 \bmod 23 = 8$, $B = 5^{15} \bmod 23 = 19$; wspólny klucz $19^6 \bmod 23 = 8^{15} \bmod 23 = 2$.

## Typowe pułapki

- **Słaba losowość przy generowaniu kluczy** — urządzenia generujące klucze RSA tuż po pierwszym uruchomieniu (mało entropii) miały wspólne czynniki $p$; wystarczyło obliczyć NWD par kluczy z internetu.
- **Powtórzony losowy parametr $k$ w ECDSA** — dwa podpisy z tym samym $k$ ujawniają klucz prywatny (tak złamano podpisy w znanej konsoli do gier); używa się deterministycznego $k$ (RFC 6979) lub Ed25519.
- **„Gołe” RSA bez PSS/OAEP**.
- **Niesprawdzanie, czy otrzymany punkt leży na krzywej** — atak nieprawidłowej krzywej ujawnia klucz.
- **Własna implementacja arytmetyki** podatna na kanały boczne ([07](07-ataki-sprzetowe-i-kanaly-boczne.md)) — używa się bibliotek o stałym czasie wykonania.

## Ćwiczenie komputerowe

Dydaktyczne RSA (podpis), Diffie–Hellman i ECDH na małej krzywej eliptycznej:

```python
import hashlib
import random

rnd = random.Random(4)

def pierwsza(n, k=20):                       # test Millera–Rabina
    if n < 4: return n in (2, 3)
    d, s = n - 1, 0
    while d % 2 == 0: d //= 2; s += 1
    for _ in range(k):
        x = pow(rnd.randrange(2, n - 1), d, n)
        if x in (1, n - 1): continue
        for _ in range(s - 1):
            x = x * x % n
            if x == n - 1: break
        else:
            return False
    return True

def losowa_pierwsza(bity):
    while True:
        p = rnd.getrandbits(bity) | (1 << bity - 1) | 1
        if pierwsza(p): return p

# 1) RSA (klucz 512-bitowy — dydaktycznie; w praktyce co najmniej 2048–3072 bity)
e = 65537
while True:
    p, q = losowa_pierwsza(256), losowa_pierwsza(256)
    phi = (p - 1) * (q - 1)
    if phi % e: break
n = p * q
d = pow(e, -1, phi)
h = int.from_bytes(hashlib.sha256(b"firmware v1.1").digest(), "big") % n
podpis = pow(h, d, n)                         # podpis = skrót^d mod n (bez paddingu — tylko ilustracja)
print(f"RSA: n ma {n.bit_length()} bitów; weryfikacja podpisu: {pow(podpis, e, n) == h}")
h2 = int.from_bytes(hashlib.sha256(b"firmware v6.6").digest(), "big") % n
print(f"     ten sam podpis dla zmienionego obrazu: {pow(podpis, e, n) == h2}")

# 2) Diffie–Hellman w grupie multiplikatywnej modulo liczba pierwsza
P = losowa_pierwsza(127); g = 3
a, b = rnd.randrange(2, P - 1), rnd.randrange(2, P - 1)
A, B = pow(g, a, P), pow(g, b, P)            # przesyłane jawnie
print(f"DH: wspólny sekret zgodny po obu stronach: {pow(B, a, P) == pow(A, b, P)}")

# 3) Krzywa eliptyczna y^2 = x^3 + 2x + 3 nad ciałem F_97 — dodawanie punktów i ECDH
pk, ak, bk = 97, 2, 3
def dodaj(P1, P2):
    if P1 is None: return P2
    if P2 is None: return P1
    (x1, y1), (x2, y2) = P1, P2
    if x1 == x2 and (y1 + y2) % pk == 0: return None          # punkt w nieskończoności
    if P1 == P2:
        l = (3 * x1 * x1 + ak) * pow(2 * y1, -1, pk) % pk
    else:
        l = (y2 - y1) * pow(x2 - x1, -1, pk) % pk
    x3 = (l * l - x1 - x2) % pk
    return (x3, (l * (x1 - x3) - y1) % pk)
def mnoz(k, Pt):                                                # „podwajaj i dodawaj”
    R = None
    while k:
        if k & 1: R = dodaj(R, Pt)
        Pt = dodaj(Pt, Pt); k >>= 1
    return R
G = (0, 10)                                     # punkt o największym rzędzie na tej krzywej (100 punktów)
assert (G[1]**2 - G[0]**3 - ak * G[0] - bk) % pk == 0
rzad = next(k for k in range(1, 200) if mnoz(k, G) is None)
ka, kb = 23, 41
print(f"krzywa: punkt G = {G} ma rząd {rzad}; ECDH: {mnoz(kb, mnoz(ka, G))} == {mnoz(ka, mnoz(kb, G))}")

# Porównywalne poziomy bezpieczeństwa (NIST SP 800-57): bity symetryczne -> RSA/DH -> krzywe eliptyczne
for sym, rsa, ecc in ((112, 2048, 224), (128, 3072, 256), (192, 7680, 384), (256, 15360, 512)):
    print(f"bezpieczeństwo {sym} bitów: RSA/DH {rsa} bitów, krzywe eliptyczne {ecc} bitów")
```

Rozszerzenia: zaimplementuj podpis ECDSA na krzywej z ćwiczenia i pokaż odzyskanie klucza prywatnego z dwóch podpisów z tym samym $k$; wygeneruj kilka kluczy RSA ze wspólnym czynnikiem i znajdź go przez `math.gcd`; zmierz czas `pow(h, d, n)` dla kluczy 1024, 2048 i 3072 bitów.

## Zadania

1. RSA: $p = 11$, $q = 17$, $e = 7$. Oblicz $n$, $\varphi$, $d$ i zaszyfruj $m = 5$.
2. DH: $p = 29$, $g = 2$, $a = 9$, $b = 13$. Oblicz $A$, $B$ i wspólny klucz.
3. Dlaczego niezabezpieczona wymiana Diffiego–Hellmana jest podatna na atak MITM?
4. Ile bitów musi mieć klucz RSA, a ile klucz na krzywej eliptycznej, by zapewnić poziom bezpieczeństwa AES-128?
5. Które algorytmy są zagrożone przez komputery kwantowe i co je zastąpi?

<details>
<summary>Odpowiedzi</summary>

1. $n = 187$, $\varphi = 160$, $d = 23$ ($7\cdot 23 = 161 \equiv 1$), $c = 5^7 \bmod 187 = 146$ (sprawdzenie: $146^{23} \bmod 187 = 5$)
2. $A = 2^9 \bmod 29 = 19$, $B = 2^{13} \bmod 29 = 14$, $K = 14^9 \bmod 29 = 3$
3. Atakujący przechwytuje $A$ i $B$, podstawia własne wartości i uzgadnia osobne klucze z każdą stroną, przekazując (i odczytując) ruch; zapobiega temu uwierzytelnienie wymiany (podpis kluczem z certyfikatu)
4. RSA 3072 bity, krzywa 256 bitów
5. RSA, DH, ECDH, ECDSA/EdDSA (algorytm Shora); zastępowane przez ML-KEM (FIPS 203) do uzgadniania kluczy oraz ML-DSA (FIPS 204) i SLH-DSA (FIPS 205) do podpisów; AES i SHA-2 wystarczy stosować z dłuższymi kluczami/skrótami
</details>

## Źródła

- [D. Boneh, V. Shoup — A Graduate Course in Applied Cryptography](https://toc.cryptobook.us/) — RSA, DH, krzywe eliptyczne, podpisy (część II)
- [NIST SP 800-57 Part 1 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-57-part-1/rev-5/final) — porównywalne siły kluczy
- [NIST — pierwsze standardy kryptografii postkwantowej (FIPS 203, 204, 205)](https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards)
