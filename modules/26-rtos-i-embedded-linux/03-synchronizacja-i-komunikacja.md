# 26.03 — Synchronizacja i komunikacja między zadaniami

## Po co to jest

Zadania w systemie wbudowanym współdzielą dane (ostatni pomiar, nastawy), urządzenia (magistrala I²C, UART, karta SD) i muszą przekazywać sobie zdarzenia. Bez właściwej synchronizacji pojawiają się błędy, które ujawniają się raz na tydzień: rozdarte odczyty wielobajtowych zmiennych, zakleszczenia, odwrócenie priorytetów. To ostatnie zawiesiło w 1997 roku łazik Mars Pathfinder — i zostało naprawione zdalnie włączeniem dziedziczenia priorytetu.

## Teoria w pigułce

### Mechanizmy

| Mechanizm | Do czego | Uwagi |
|---|---|---|
| **Kolejka** | Przekazywanie danych (kopiowanie elementów), producent–konsument | Podstawowy mechanizm w FreeRTOS; blokuje przy pustej/pełnej |
| **Semafor binarny** | Sygnalizacja zdarzenia (np. z przerwania do zadania) | Brak właściciela |
| **Semafor zliczający** | Zliczanie zdarzeń lub dostępnych zasobów | |
| **Muteks** | Wzajemne wykluczanie dostępu do zasobu | Ma właściciela, **dziedziczenie priorytetu**; tylko właściciel go zwalnia; nie z przerwań |
| **Flagi zdarzeń** (event groups) | Czekanie na kombinację zdarzeń | |
| **Powiadomienia zadań** | Lekki semafor/skrzynka 32-bitowa wbudowana w zadanie | Najszybsze w FreeRTOS |
| **Sekcja krytyczna** | Wyłączenie przerwań/planisty na bardzo krótko | Tylko na kilka instrukcji |

### Odwrócenie priorytetów

Zadanie niskie (L) trzyma muteks; zadanie wysokie (H) czeka na niego; zadanie średnie (M), niezwiązane z zasobem, wywłaszcza L — H czeka na M, choć ma wyższy priorytet. Rozwiązania:

- **Dziedziczenie priorytetu:** właściciel muteksu tymczasowo dostaje priorytet najwyższego czekającego. Czas blokowania H ograniczony do długości sekcji krytycznych niższych zadań.
- **Pułap priorytetu** (priority ceiling): muteks podnosi priorytet właściciela do z góry ustalonego pułapu — zapobiega też zakleszczeniom.

### Zakleszczenie

Cztery warunki (wzajemne wykluczanie, trzymanie i czekanie, brak wywłaszczania zasobów, cykl oczekiwania). Praktyczne zapobieganie: **globalna kolejność pobierania muteksów**, limit czasu oczekiwania, jeden „właściciel” zasobu (zadanie-serwer, do którego inne wysyłają żądania kolejką).

### Dane współdzielone

Zmienne 64-bitowe na procesorze 32-bitowym, struktury i pola bitowe mogą zostać odczytane w połowie zapisu (rozdarcie). `volatile` nie zapewnia atomowości — potrzebny muteks, sekcja krytyczna lub typ atomowy (`<stdatomic.h>`).

## Przykład rozwiązany

Zadanie L (priorytet 1) od chwili 0 wykonuje sekcję krytyczną długości 4 z muteksem; H (priorytet 3) przychodzi w chwili 2 i po 1 jednostce pracy potrzebuje muteksu; M (priorytet 2) przychodzi w chwili 3 i liczy przez 10 jednostek. Oś czasu (litera = wykonywane zadanie):

| Wariant | Oś czasu | Czas odpowiedzi H |
|---|---|---|
| bez dziedziczenia | `LLHMMMMMMMMMMLLHHHL` | 16 |
| z dziedziczeniem | `LLHLLHHHMMMMMMMMMML` | 6 |

Bez dziedziczenia H czeka na zakończenie M, które z zasobem nie ma nic wspólnego — opóźnienie H zależy od dowolnie długiego zadania średniego priorytetu. Z dziedziczeniem L dostaje priorytet H, kończy sekcję, a H rusza zaraz potem; M kończy później (15 zamiast 10), co jest poprawne.

## Typowe pułapki

- **Semafor binarny zamiast muteksu** do ochrony zasobu — brak dziedziczenia priorytetu.
- **Muteks pobierany w przerwaniu** — niedozwolone (przerwanie nie może czekać ani dziedziczyć priorytetu).
- **Długa sekcja krytyczna z wyłączonymi przerwaniami** — psuje opóźnienia przerwań całego systemu.
- **Pobieranie dwóch muteksów w różnej kolejności** w różnych zadaniach — zakleszczenie, które pojawia się rzadko.
- **Przekazywanie wskaźnika do zmiennej lokalnej przez kolejkę** — po wyjściu z funkcji wskaźnik wskazuje na nieaktualne dane.

## Ćwiczenie komputerowe

Symulacja odwrócenia priorytetów z muteksem bez dziedziczenia i z dziedziczeniem priorytetu:

```python
# Odwrócenie priorytetów (jak w Mars Pathfinder, 1997) i dziedziczenie priorytetu w muteksie
def symuluj(dziedziczenie, t_max=40):
    # każde zadanie: przybycie, priorytet, program = lista (rodzaj, czas): 'cpu' albo 'sekcja' (z muteksem)
    zad = {
        "L": dict(przyb=0, prio=1, prog=[("sekcja", 4), ("cpu", 1)]),
        "H": dict(przyb=2, prio=3, prog=[("cpu", 1), ("sekcja", 2), ("cpu", 1)]),
        "M": dict(przyb=3, prio=2, prog=[("cpu", 10)]),
    }
    for z in zad.values():
        z.update(krok=0, zostalo=z["prog"][0][1], koniec=None)
    wlasciciel = None
    os_czasu = []
    for t in range(t_max):
        def prio_efektywny(n):
            p = zad[n]["prio"]
            if dziedziczenie and wlasciciel == n:   # właściciel muteksu dziedziczy najwyższy priorytet czekających
                czekajacy = [m for m in zad if m != n and gotowe(m) and potrzebuje_muteksu(m)]
                p = max([p] + [zad[m]["prio"] for m in czekajacy])
            return p
        def gotowe(n):
            z = zad[n]
            return z["przyb"] <= t and z["koniec"] is None
        def potrzebuje_muteksu(n):
            z = zad[n]
            return z["prog"][z["krok"]][0] == "sekcja" and wlasciciel != n
        kandydaci = [n for n in zad if gotowe(n) and not (potrzebuje_muteksu(n) and wlasciciel is not None)]
        if not kandydaci:
            os_czasu.append("."); continue
        n = max(kandydaci, key=prio_efektywny)
        z = zad[n]
        if z["prog"][z["krok"]][0] == "sekcja":
            wlasciciel = n
        z["zostalo"] -= 1
        os_czasu.append(n)
        if z["zostalo"] == 0:
            if z["prog"][z["krok"]][0] == "sekcja":
                wlasciciel = None
            z["krok"] += 1
            if z["krok"] == len(z["prog"]):
                z["koniec"] = t + 1
            else:
                z["zostalo"] = z["prog"][z["krok"]][1]
    return "".join(os_czasu).rstrip("."), {n: z["koniec"] - z["przyb"] for n, z in zad.items()}

for d in (False, True):
    os_czasu, odp = symuluj(d)
    print(f"{'z dziedziczeniem priorytetu' if d else 'bez dziedziczenia        '}: {os_czasu}")
    print(f"   czasy odpowiedzi: H = {odp['H']}, M = {odp['M']}, L = {odp['L']}")
```

Rozszerzenia: dodaj protokół pułapu priorytetu i drugi zasób; zbuduj scenariusz zakleszczenia (dwa zadania, dwa muteksy w odwrotnej kolejności) i wykryj go w symulacji; na sprzęcie z FreeRTOS odtwórz odwrócenie priorytetów z semaforem binarnym i z muteksem, mierząc czas reakcji zadania H.

## Zadania

1. Do czego jest ograniczony czas blokowania zadania wysokiego priorytetu przy dziedziczeniu priorytetu?
2. Wymień trzy różnice między muteksem a semaforem binarnym w FreeRTOS.
3. Dwa zadania używają muteksów A i B. Jak w najprostszy sposób zapobiec zakleszczeniu?
4. Czym różni się przekazywanie przez kolejkę danych przez kopię od przekazywania wskaźnika?
5. Od czego w przykładzie zależy czas odpowiedzi H = 16 bez dziedziczenia?

<details>
<summary>Odpowiedzi</summary>

1. Do długości sekcji krytycznych zadań o niższym priorytecie, które używają tego samego muteksu (przy jednym zasobie — do jednej najdłuższej takiej sekcji)
2. Muteks ma właściciela (tylko on może go zwolnić), stosuje dziedziczenie priorytetu, nie może być używany w przerwaniach; semafor binarny nie ma właściciela, może być dawany z przerwania (`xSemaphoreGiveFromISR`), służy do sygnalizacji
3. Zawsze pobierać muteksy w tej samej kolejności (najpierw A, potem B) we wszystkich zadaniach
4. Kopia jest bezpieczna (nadawca może od razu nadpisać swoje dane), ale kosztuje czas i pamięć przy dużych elementach; wskaźnik jest szybki, ale wymaga gwarancji, że dane żyją i nie są modyfikowane, dopóki odbiorca ich nie przetworzy (np. pula buforów z jawnym zwalnianiem)
5. Od czasu pracy zadania M (10 jednostek), które nie korzysta z zasobu — gdyby M liczyło 100 jednostek, H czekałoby ponad 100
</details>

## Źródła

- [FreeRTOS Kernel Book (GitHub)](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book) — kolejki, semafory, muteksy, dziedziczenie priorytetu, flagi zdarzeń, powiadomienia
- [Bootlin — Embedded Linux system development (darmowe slajdy i laboratoria)](https://bootlin.com/training/embedded-linux/) — wątki i synchronizacja w Linuksie
- [19.04 C: wskaźniki i pamięć](../19-programowanie/04-c-wskazniki-i-pamiec.md)
