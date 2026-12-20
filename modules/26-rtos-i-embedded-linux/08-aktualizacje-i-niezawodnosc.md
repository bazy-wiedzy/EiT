# 26.08 — Aktualizacje, niezawodność i utrzymanie urządzeń w terenie

## Po co to jest

Urządzenie oddane klientowi będzie pracować latami: z błędami, które wyjdą po miesiącach, z lukami bezpieczeństwa, które trzeba załatać, z zanikami zasilania w najgorszych chwilach i z pamięcią flash, która się zużywa. Aktualizacja zdalna (OTA), która raz na kilkaset razy „ceglą” urządzenie, oznacza tysiące zwrotów. Ten temat zbiera techniki, dzięki którym oprogramowanie wbudowane przeżywa zderzenie z rzeczywistością.

## Teoria w pigułce

### Bezpieczna aktualizacja

- **Schemat A/B:** dwa sloty obrazu; nowy obraz zapisuje się do nieaktywnego, weryfikuje (CRC, a przede wszystkim **podpis cyfrowy** — [moduł 28](../28-bezpieczenstwo-i-kryptografia/)), a dopiero potem **atomowo** przełącza wskaźnik aktywnego slotu (np. dwie kopie zmiennych środowiska z licznikiem i CRC).
- **Licznik prób i potwierdzenie:** bootloader uruchamia nowy obraz z licznikiem; aplikacja potwierdza poprawność dopiero po autoteście (komunikacja działa, czujniki odpowiadają). Brak potwierdzenia po $N$ próbach → **wycofanie** do starego slotu.
- Warianty: aktualizacja z partycji odzyskiwania (mniej pamięci, dłuższa niedostępność), aktualizacje różnicowe (delta), w mikrokontrolerach bootloadery typu MCUboot. W Linuksie: SWUpdate, RAUC, Mender, OSTree.

### Watchdog i odporność na zawieszenie

- Watchdog sprzętowy resetuje procesor, jeśli nie zostanie „nakarmiony” w zadanym czasie. Karmić go należy z zadania, które sprawdza **żywotność wszystkich krytycznych zadań** (każde zgłasza „żyję”), a nie z przerwania timera — inaczej zawieszone zadanie nie zostanie wykryte.
- Watchdog okienkowy wykrywa też zbyt częste karmienie (pętla, która „zwariowała”).
- Po resecie: zapis przyczyny (rejestr przyczyny resetu, ostatni stan w pamięci zachowywanej), licznik restartów, tryb awaryjny przy powtarzających się restartach.

### Pamięć nieulotna

- **Zużycie flash:** typowo $10^4$–$10^5$ cykli kasowania na blok (NOR, SLC NAND), mniej w MLC/TLC. Częsty zapis w to samo miejsce niszczy blok — **równomierne zużywanie** (wear leveling): systemy plików flash (LittleFS w mikrokontrolerach, UBIFS, F2FS), kontrolery w eMMC/SD.
- **Zanik zasilania w trakcie zapisu:** zapisy atomowe (nowa kopia + przełączenie wskaźnika), księgowanie (journaling), sumy kontrolne rekordów.
- W Linuksie: system plików główny **tylko do odczytu** + osobna partycja danych — mniejsze zużycie, brak uszkodzeń systemu przy zaniku zasilania, powtarzalny stan.

### Diagnostyka w terenie

Rejestr zdarzeń w pamięci cyklicznej, liczniki błędów, zrzut stanu przy wyjątku (HardFault na Cortex-M: rejestry, stos), zdalne odczytanie wersji i stanu. Bez tego każde zgłoszenie z terenu to zgadywanie.

## Przykład rozwiązany

10 000 symulowanych aktualizacji: 5% przerwanych zanikiem zasilania w losowym momencie zapisu, 2% wydań z błędem, przez który nowy obraz nie przechodzi autotestu:

| Schemat | działa v1.1 | działa v1.0 (wycofano) | uszkodzone (cegła) |
|---|---|---|---|
| aktualizacja w miejscu | 9322 | — | 678 (511 przez zanik zasilania, 167 przez wadliwe wydanie) |
| A/B z licznikiem prób | 9317 | 683 | 0 |

Schemat A/B kosztuje drugie tyle pamięci na obraz, ale żadna przerwana aktualizacja ani wadliwe wydanie nie unieruchamia urządzenia — w najgorszym razie wraca ono do poprzedniej wersji i można spróbować ponownie.

## Typowe pułapki

- **Brak weryfikacji podpisu** — aktualizacja staje się drogą ataku (każdy może wgrać swoje oprogramowanie).
- **Potwierdzenie nowego obrazu od razu po starcie** zamiast po autoteście — błąd, który ujawnia się po 30 s, nie uruchomi wycofania.
- **Karmienie watchdoga z przerwania timera** — system z zawieszonym zadaniem żyje dalej.
- **Zapis logu lub ustawień co kilka sekund w ten sam blok flash** — urządzenie psuje się po kilku tygodniach.
- **Brak testów przerwania zasilania** — na stole laboratoryjnym zasilanie nie znika, w terenie znika zawsze w najgorszej chwili; testuje się automatem odłączającym zasilanie w losowych momentach.

## Ćwiczenie komputerowe

Aktualizacja w miejscu a schemat A/B z licznikiem prób przy przerwanych zapisach i wadliwych wydaniach:

```python
import zlib
import numpy as np

rng = np.random.default_rng(8)
STARY, NOWY = b"firmware v1.0 " * 500, b"firmware v1.1 " * 520
BLOKI = 16                                     # obraz zapisywany w 16 blokach (zapis flash)

def zapis_z_awaria(obraz, awaria_po):
    """Zapis obrazu blok po bloku; zasilanie znika po 'awaria_po' blokach (None = bez awarii)."""
    n = len(obraz) // BLOKI + 1
    if awaria_po is None:
        return obraz
    return obraz[:awaria_po * n] + b"\xff" * (len(obraz) - awaria_po * n)   # reszta: wykasowany flash

def poprawny(slot):
    return slot is not None and zlib.crc32(slot["dane"]) == slot["crc"]

def aktualizacja_w_miejscu(awaria, wadliwy):
    dane = zapis_z_awaria(NOWY, awaria)
    slot = {"dane": dane, "crc": zlib.crc32(NOWY)}
    if not poprawny(slot):
        return "CEGŁA (uszkodzony jedyny obraz)"
    return "CEGŁA (nowy obraz nie działa)" if wadliwy else "działa v1.1"

def aktualizacja_ab(awaria, wadliwy, max_prob=3):
    sloty = {"A": {"dane": STARY, "crc": zlib.crc32(STARY)}, "B": None}
    env = {"aktywny": "A", "oczekujacy": None, "proby": 0}
    # 1) zapis do nieaktywnego slotu (awaria w trakcie -> slot B uszkodzony, env bez zmian)
    sloty["B"] = {"dane": zapis_z_awaria(NOWY, awaria), "crc": zlib.crc32(NOWY)}
    if awaria is None and poprawny(sloty["B"]):
        env["oczekujacy"] = "B"                 # 2) atomowa zmiana zmiennej środowiska (np. dwie kopie z CRC)
    # 3) bootloader przy kolejnych startach
    for _ in range(max_prob + 2):
        if env["oczekujacy"] and env["proby"] < max_prob:
            env["proby"] += 1
            slot = env["oczekujacy"]
            if poprawny(sloty[slot]) and not wadliwy:
                env.update(aktywny=slot, oczekujacy=None, proby=0)    # aplikacja potwierdza (self-test OK)
                return "działa v1.1"
            continue                            # restart przez watchdog, kolejna próba
        env["oczekujacy"] = None                # wycofanie (rollback)
        return "działa v1.0 (wycofano)" if poprawny(sloty[env["aktywny"]]) else "CEGŁA"
    return "CEGŁA"

for nazwa, f in (("aktualizacja w miejscu", aktualizacja_w_miejscu), ("schemat A/B z licznikiem prób", aktualizacja_ab)):
    wyniki = {}
    for _ in range(10_000):
        awaria = int(rng.integers(0, BLOKI)) if rng.random() < 0.05 else None   # 5% aktualizacji przerwanych
        wadliwy = rng.random() < 0.02                                             # 2% wydań z błędem
        w = f(awaria, wadliwy)
        wyniki[w] = wyniki.get(w, 0) + 1
    print(f"{nazwa}:")
    for w, k in sorted(wyniki.items(), key=lambda x: -x[1]):
        print(f"   {w:34s} {k:5d}")
```

Rozszerzenia: dodaj awarię zasilania podczas zapisu zmiennych środowiska i zaimplementuj dwie kopie z licznikiem sekwencji i CRC, które zawsze pozwalają wybrać poprawną; zbadaj, przy jakiej liczbie prób (`max_prob`) wycofanie jest zbyt szybkie (błędy przejściowe) lub zbyt wolne.

## Zadania

1. Blok flash wytrzymuje $10^5$ cykli kasowania. Ile wytrzyma, jeśli log zapisywany jest co 10 s zawsze w tym samym bloku? A przy równomiernym zużywaniu 1000 bloków?
2. Dlaczego watchdoga karmi się z zadania monitorującego, a nie z przerwania timera?
3. Ile pamięci potrzebuje schemat A/B przy obrazie 6 MB w porównaniu z aktualizacją w miejscu?
4. Dlaczego nowy obraz potwierdza się dopiero po autoteście?
5. Jakie korzyści daje system plików tylko do odczytu w urządzeniu z Linuksem?

<details>
<summary>Odpowiedzi</summary>

1. $10^5\cdot 10\ \text{s} = 10^6$ s ≈ 11,6 doby; przy 1000 blokach ok. 31,7 roku
2. Przerwanie timera działa nawet wtedy, gdy krytyczne zadanie się zawiesiło lub zakleszczyło; zadanie monitorujące karmi watchdoga tylko wtedy, gdy wszystkie krytyczne zadania zgłosiły aktywność, więc zawieszenie któregokolwiek kończy się resetem
3. Dwa sloty: 12 MB (plus mały obszar zmiennych), wobec 6 MB — dwukrotnie więcej na obrazy
4. Wiele błędów ujawnia się dopiero w działaniu (brak komunikacji, zła konfiguracja sprzętu); potwierdzenie po autoteście sprawia, że takie wydanie nie zostanie zatwierdzone i bootloader wycofa się do poprzedniej wersji
5. Brak uszkodzeń systemu plików przy zaniku zasilania, mniejsze zużycie flash, każde urządzenie ma identyczny, znany stan systemu, łatwe aktualizacje całego obrazu i trudniejsze trwałe zmiany przez atakującego
</details>

## Źródła

- [Bootlin — Embedded Linux system development (darmowe slajdy i laboratoria)](https://bootlin.com/training/embedded-linux/) — systemy plików flash, aktualizacje
- [The Buildroot user manual](https://buildroot.org/downloads/manual/manual.html) — budowa obrazów tylko do odczytu
- [FreeRTOS Kernel Book (GitHub)](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book)
- [16.08 Produkcja, montaż, uruchamianie](../16-pcb-emc-konstrukcja/08-produkcja-montaz-uruchamianie.md)
