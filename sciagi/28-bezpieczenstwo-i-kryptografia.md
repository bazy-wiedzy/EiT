# Ściąga: 28 Bezpieczeństwo i kryptografia

> Najważniejsze wzory i reguły modułu [28 Bezpieczeństwo i kryptografia](../modules/28-bezpieczenstwo-i-kryptografia/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Podstawy ([28.01](../modules/28-bezpieczenstwo-i-kryptografia/01-podstawy-bezpieczenstwa.md))

- Przestrzeń kluczy $2^n$; średni czas ataku siłowego $2^{n-1}/v$
- Entropia hasła $L\log_2 N$ ($L$ znaków z alfabetu $N$)
- Paradoks urodzinowy: kolizja po ok. $2^{n/2}$ próbach

## Szyfry symetryczne ([28.02](../modules/28-bezpieczenstwo-i-kryptografia/02-szyfry-symetryczne.md))

- AES: blok 128 bitów, klucz 128/192/256; tryby: GCM (szyfrowanie z uwierzytelnieniem), CTR, CBC
- Nonce w CTR/GCM nie może się powtórzyć z tym samym kluczem

## Skróty i MAC ([28.03](../modules/28-bezpieczenstwo-i-kryptografia/03-funkcje-skrotu-i-mac.md))

- SHA-256 — 256 bitów (odporność na kolizje 128 bitów); HMAC $= H((K\oplus opad)\,\Vert\,H((K\oplus ipad)\,\Vert\,m))$
- Wyprowadzanie kluczy: HKDF; hasła: PBKDF2, scrypt, Argon2

## Kryptografia asymetryczna ([28.04](../modules/28-bezpieczenstwo-i-kryptografia/04-kryptografia-asymetryczna.md))

- RSA: $n = pq$, $ed \equiv 1 \pmod{\varphi(n)}$, $c = m^e \bmod n$, $m = c^d \bmod n$
- Diffie–Hellman: $K = g^{ab} \bmod p$; krzywe eliptyczne — 256-bitowy klucz ≈ 128 bitów bezpieczeństwa (RSA ok. 3072 bity)
- Kryptografia postkwantowa: ML-KEM, ML-DSA (patrz [M14.08](../masters/M14-technika-kwantowa/08-komunikacja-kwantowa-i-kryptografia.md))

## Protokoły i systemy wbudowane ([28.05](../modules/28-bezpieczenstwo-i-kryptografia/05-protokoly-tls-i-pki.md)) ([28.06](../modules/28-bezpieczenstwo-i-kryptografia/06-bezpieczenstwo-systemow-wbudowanych.md))

- TLS 1.3: wymiana kluczy (EC)DHE, certyfikaty X.509, łańcuch zaufania
- Bezpieczny rozruch: łańcuch weryfikacji podpisów od niezmiennego ROM; klucze w elemencie bezpiecznym

## Ataki sprzętowe i sieci ([28.07](../modules/28-bezpieczenstwo-i-kryptografia/07-ataki-sprzetowe-i-kanaly-boczne.md)) ([28.08](../modules/28-bezpieczenstwo-i-kryptografia/08-bezpieczenstwo-sieci-i-iot.md))

- Kanały boczne: czas, pobór mocy (SPA, DPA, CPA), elektromagnetyczne; obrona: operacje w stałym czasie, maskowanie
- Wstrzykiwanie błędów: zakłócenia napięcia i zegara, laser
- Segmentacja sieci, zasada najmniejszych uprawnień, aktualizacje (wymagania prawne np. CRA w UE)
