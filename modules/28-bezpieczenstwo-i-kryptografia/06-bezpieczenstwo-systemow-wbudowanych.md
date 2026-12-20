# 28.06 — Bezpieczeństwo systemów wbudowanych: bezpieczny rozruch i przechowywanie kluczy

## Po co to jest

Atakujący, który podmieni oprogramowanie urządzenia, przejmuje je całkowicie — może podsłuchiwać, sterować, wykraść klucze i użyć urządzenia jako przyczółka w sieci. Dlatego mikrokontrolery i procesory aplikacyjne mają dziś sprzętowe mechanizmy: **bezpieczny rozruch** (uruchamiany jest tylko podpisany kod), ochronę przed cofnięciem wersji, izolację sekretów (TrustZone, bezpieczny element), blokadę portów debugowania. Ten temat łączy kryptografię z [02–04](04-kryptografia-asymetryczna.md) z aktualizacjami z [26.08](../26-rtos-i-embedded-linux/08-aktualizacje-i-niezawodnosc.md).

## Teoria w pigułce

### Łańcuch zaufania przy rozruchu

1. **Korzeń zaufania** (root of trust): niezmienny kod w ROM procesora oraz skrót klucza publicznego producenta zapisany w jednorazowo programowalnych bezpiecznikach (OTP/eFuse).
2. ROM sprawdza, czy klucz publiczny w nagłówku obrazu ma skrót równy temu w OTP, a następnie weryfikuje podpis bootloadera.
3. Bootloader (np. MCUboot, U-Boot z FIT image) weryfikuje podpis aplikacji lub jądra; jądro może weryfikować system plików (dm-verity).
4. Każde ogniwo uruchamia następne tylko po pozytywnej weryfikacji — kompromitacja wymaga złamania podpisu lub błędu w kodzie weryfikującym.

Wariant **pomiarowy** (measured boot): każde ogniwo zapisuje skrót następnego do rejestrów PCR układu TPM; urządzenie może później udowodnić serwerowi, co uruchomiło (**atestacja**).

### Ochrona przed cofnięciem wersji

Podpisany, ale stary obraz z publicznie znaną luką jest „legalny” — bez dodatkowego mechanizmu atakujący wgra go i wykorzysta lukę. Rozwiązanie: **licznik bezpieczeństwa** w OTP lub monotonicznym liczniku sprzętowym; bootloader odrzuca obrazy o wersji mniejszej niż licznik, a po udanej aktualizacji licznik jest nieodwracalnie zwiększany. Liczba bitów OTP ogranicza liczbę podniesień — licznik podnosi się tylko przy poprawkach bezpieczeństwa.

### Przechowywanie sekretów

| Mechanizm | Co daje |
|---|---|
| Ochrona odczytu flash (np. RDP poziom 1/2 w STM32, APPROTECT w nRF) | blokada odczytu pamięci przez debugger; poziom nieodwracalny wyłącza debug na stałe |
| Blokada lub uwierzytelniony debug (JTAG/SWD) | port debugowania otwierany tylko po wyzwaniu–odpowiedzi z kluczem producenta |
| TrustZone-M / TrustZone-A | podział na świat bezpieczny i niebezpieczny; klucze i usługi kryptograficzne w świecie bezpiecznym (np. Trusted Firmware-M, OP-TEE) |
| Bezpieczny element (SE), TPM | osobny, odporny na ataki fizyczne układ; klucz prywatny nigdy go nie opuszcza, operacje (podpis, ECDH) wykonywane wewnątrz |
| PUF (fizycznie nieklonowalna funkcja) | klucz wyprowadzany z rozrzutu produkcyjnego krzemu przy każdym starcie, nie jest nigdzie zapisany |
| Szyfrowanie obrazu i pamięci zewnętrznej | odczyt zewnętrznej pamięci flash nie ujawnia kodu ani danych |

### Proces produkcji i cyklu życia

- **Provisioning:** na linii produkcyjnej każde urządzenie generuje (lub otrzymuje) unikalną parę kluczy i certyfikat; stacja programująca i klucze producenta są chronione (HSM).
- Klucz podpisujący oprogramowanie trzyma się w HSM, z kontrolą dostępu i planem jego unieważnienia i wymiany (w OTP rezerwuje się miejsce na skrót klucza zapasowego).
- Na końcu życia: bezpieczne wymazanie danych użytkownika (reset fabryczny).

## Przykład rozwiązany

Symulacja bootloadera w ROM (ćwiczenie) z OTP zawierającym skrót klucza producenta i licznik minimalnej wersji 3:

| Obraz | Wynik |
|---|---|
| poprawny obraz v5 | uruchomiony |
| obraz v5 z dopisanym kodem | odrzucony — zły podpis |
| obraz podpisany kluczem atakującego (z jego kluczem publicznym w nagłówku) | odrzucony — skrót klucza nie pasuje do OTP |
| stary obraz v2, poprawnie podpisany przez producenta | odrzucony — ochrona przed cofnięciem |
| po podniesieniu licznika do 5: obraz v4 producenta | odrzucony |

Kluczowy szczegół: urządzenie nie ufa kluczowi publicznemu dołączonemu do obrazu, dopóki nie porówna go ze skrótem zapisanym w niezmiennej pamięci.

## Typowe pułapki

- **Port SWD/JTAG pozostawiony otwarty** w produkcji — odczyt pamięci i kluczy w kilka minut.
- **Weryfikacja podpisu, ale bez ochrony przed cofnięciem** — atakujący wgrywa starą, dziurawą wersję.
- **Sprawdzenie podpisu „w jednym miejscu”** podatne na wstrzyknięcie błędu (glitch) — jedno pominięte rozgałęzienie i kod startuje; stosuje się podwójne sprawdzenia, wartości z dużą odległością Hamminga zamiast `true/false`, losowe opóźnienia ([07](07-ataki-sprzetowe-i-kanaly-boczne.md)).
- **TOCTOU** (time of check to time of use): obraz zweryfikowany w zewnętrznej pamięci flash, a następnie ponownie z niej czytany przy wykonaniu — atakujący podmienia go między sprawdzeniem a użyciem.
- **Klucz prywatny do podpisywania na laptopie programisty** lub w repozytorium.

## Ćwiczenie komputerowe

Bootloader w ROM ze skrótem klucza w OTP, weryfikacją podpisu i licznikiem ochrony przed cofnięciem:

```python
import hashlib
import random

rnd = random.Random(6)
def pierwsza(n):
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
def klucze(bity=512):
    while True:
        p, q = losowa_pierwsza(bity // 2), losowa_pierwsza(bity // 2)
        if ((p - 1) * (q - 1)) % 65537:
            return {"n": p * q, "e": 65537, "d": pow(65537, -1, (p - 1) * (q - 1))}
H = lambda b: hashlib.sha256(b).digest()
def podpisz(k, dane): return pow(int.from_bytes(H(dane), "big") % k["n"], k["d"], k["n"])
def sprawdz(n, dane, podpis): return pow(podpis, 65537, n) == int.from_bytes(H(dane), "big") % n

# Producent: klucz podpisujący; w urządzeniu w bezpiecznikach OTP tylko SKRÓT klucza publicznego + licznik wersji
k_oem = klucze()
OTP = {"skrot_klucza": H(str(k_oem["n"]).encode()), "min_wersja": 3}

def obraz(kod, wersja, klucz):
    naglowek = f"wersja={wersja}".encode()
    return {"kod": kod, "naglowek": naglowek, "klucz_publ": klucz["n"],
            "podpis": podpisz(klucz, naglowek + H(kod))}

def rom_bootloader(img):
    """Kod w ROM procesora — niezmienny korzeń zaufania (root of trust)."""
    if H(str(img["klucz_publ"]).encode()) != OTP["skrot_klucza"]:
        return "STOP: klucz publiczny obrazu nie pasuje do skrótu w OTP"
    if not sprawdz(img["klucz_publ"], img["naglowek"] + H(img["kod"]), img["podpis"]):
        return "STOP: zły podpis (obraz zmieniony)"
    wersja = int(img["naglowek"].split(b"=")[1])
    if wersja < OTP["min_wersja"]:
        return f"STOP: wersja {wersja} < minimalna {OTP['min_wersja']} (ochrona przed cofnięciem)"
    return f"start wersji {wersja}"

dobry = obraz(b"\x01\x02 kod v5", 5, k_oem)
zmieniony = dict(dobry, kod=b"\x01\x02 kod v5 + backdoor")
k_atak = klucze()
obcy = obraz(b"kod atakujacego", 9, k_atak)
stary = obraz(b"kod v2 z luka", 2, k_oem)              # prawdziwy podpis producenta, ale stara, dziurawa wersja
for opis, img in (("poprawny obraz v5", dobry), ("obraz v5 zmodyfikowany", zmieniony),
                  ("obraz podpisany kluczem atakującego", obcy), ("legalny, ale stary obraz v2", stary)):
    print(f"{opis:38s}: {rom_bootloader(img)}")
OTP["min_wersja"] = 5                                  # po udanej aktualizacji licznik w OTP rośnie (nieodwracalnie)
print(f"po podniesieniu licznika do 5, obraz v4 z podpisem producenta: {rom_bootloader(obraz(b'kod v4', 4, k_oem))}")
```

Rozszerzenia: dodaj drugi etap (bootloader weryfikujący aplikację własnym kluczem, którego skrót jest w podpisanym nagłówku bootloadera); dodaj „klucz zapasowy” w OTP i procedurę unieważnienia klucza głównego; zasymuluj wstrzyknięcie błędu, które z prawdopodobieństwem 1% pomija instrukcję porównania, i porównaj skuteczność ataku dla pojedynczego i podwójnego sprawdzenia.

## Zadania

1. Dlaczego w OTP zapisuje się skrót klucza publicznego, a nie cały klucz lub klucz prywatny?
2. Czym różni się bezpieczny rozruch (secure boot) od rozruchu mierzonego (measured boot)?
3. Producent wydał poprawkę v7 usuwającą krytyczną lukę z v6. Co musi zrobić, aby atakujący nie mógł wgrać v6?
4. Urządzenie ma 32 bity OTP na licznik bezpieczeństwa, każde podniesienie przepala jeden bit. Ile razy można podnieść licznik i jaka strategia to uwzględnia?
5. Wymień trzy sposoby ochrony klucza prywatnego urządzenia przed odczytem.

<details>
<summary>Odpowiedzi</summary>

1. Klucz prywatny nie może być w urządzeniu (weryfikacja potrzebuje tylko publicznego); skrót (32 bajty) zajmuje mniej kosztownej pamięci OTP niż klucz RSA, a w połączeniu z kluczem publicznym w obrazie daje tę samą pewność — podmieniony klucz miałby inny skrót
2. Secure boot blokuje uruchomienie niepodpisanego kodu; measured boot nie blokuje, ale zapisuje skróty uruchomionych komponentów (np. w PCR układu TPM), co pozwala na zdalną atestację i np. zwolnienie kluczy tylko dla znanej konfiguracji
3. Oznaczyć v7 wyższym licznikiem bezpieczeństwa i po udanym uruchomieniu v7 podnieść licznik w OTP do tej wartości, aby bootloader odrzucał v6 i starsze
4. 32 razy; licznik podnosi się tylko dla wydań usuwających poważne luki (nie przy każdej wersji), a zwykły numer wersji jest oddzielny
5. Na przykład: bezpieczny element lub TPM (klucz nie opuszcza układu), TrustZone (świat bezpieczny), PUF, ochrona odczytu flash i blokada debugowania, szyfrowanie pamięci kluczem z OTP
</details>

## Źródła

- [MCUboot — dokumentacja (projekt bootloadera, podpisane i szyfrowane obrazy)](https://docs.mcuboot.com/)
- [Trusted Firmware-M — dokumentacja (bezpieczny rozruch, ochrona przed cofnięciem, usługi PSA)](https://trustedfirmware-m.readthedocs.io/)
- [R. Anderson — Security Engineering, wyd. 3](https://www.cl.cam.ac.uk/~rja14/book.html) — ochrona fizyczna, tamper resistance
- [26.08 Aktualizacje i niezawodność](../26-rtos-i-embedded-linux/08-aktualizacje-i-niezawodnosc.md) — aktualizacje A/B i wycofanie
