# 26.01 — Systemy czasu rzeczywistego i szeregowanie zadań

## Po co to jest

Regulator silnika, który policzy wynik 2 ms za późno, jest równie zły jak regulator, który policzy go źle. Oprogramowanie wbudowane ma zwykle wiele zadań o różnych okresach i terminach: odczyt czujników, pętla regulacji, komunikacja, interfejs użytkownika, zapis danych. Teoria szeregowania pozwala **udowodnić**, zanim urządzenie trafi do klienta, że każde zadanie zawsze zdąży — i wybrać między prostą pętlą główną, systemem operacyjnym czasu rzeczywistego (RTOS) a Linuksem.

## Teoria w pigułce

### Pojęcia

- **Czas rzeczywisty** = poprawność zależy od czasu wyniku, a nie tylko od wartości. **Twardy** (hard) — przekroczenie terminu to awaria (poduszka powietrzna, zabezpieczenie falownika); **miękki** (soft) — pogorszenie jakości (zacięcie dźwięku, wideo).
- **Zadanie okresowe** $\tau_i$: czas wykonania w najgorszym przypadku $C_i$ (WCET), okres $T_i$, termin $D_i$ (często $D_i = T_i$). **Opóźnienie** (latency) — od zdarzenia do reakcji; **jitter** — rozrzut tego czasu.
- **Wykorzystanie procesora** $U = \sum C_i/T_i$.

### Architektury oprogramowania

| Architektura | Opis | Najgorszy czas reakcji |
|---|---|---|
| Pętla główna (superloop) | Funkcje wywoływane po kolei w nieskończonej pętli | Suma czasów wszystkich funkcji |
| Pętla + przerwania | Pilne rzeczy w przerwaniach, reszta w pętli | Przerwania: krótki; reszta jak wyżej |
| Planista kooperacyjny | Zadania same oddają procesor | Najdłuższy fragment bez oddania procesora |
| RTOS z wywłaszczaniem | Zadanie o wyższym priorytecie przerywa niższe | Wynika z analizy szeregowania (poniżej) |

### Szeregowanie o stałych priorytetach (RMS) i EDF

- **RMS** (rate-monotonic): wyższy priorytet dla krótszego okresu — optymalny wśród stałych priorytetów dla $D = T$.
- **Test Liu–Laylanda** (wystarczający): $U \leq n(2^{1/n} - 1)$; dla $n = 3$ — 0,780, dla dużego $n$ — $\ln 2 \approx 0\text{,}693$.
- **Analiza czasu odpowiedzi** (RTA, dokładna dla stałych priorytetów): najgorszy czas odpowiedzi zadania $i$ to najmniejszy punkt stały równania

$$R_i = C_i + \sum_{j \in hp(i)}\left\lceil\frac{R_i}{T_j}\right\rceil C_j,$$

gdzie $hp(i)$ to zadania o wyższym priorytecie; zadanie jest szeregowalne, gdy $R_i \leq D_i$. Do $C_i$ dolicza się czas blokowania na zasobach ([03](03-synchronizacja-i-komunikacja.md)) i narzut przełączania kontekstu.
- **EDF** (najwcześniejszy termin najpierw, priorytety dynamiczne): szeregowalny wtedy i tylko wtedy, gdy $U \leq 1$ (dla $D = T$) — lepsze wykorzystanie, ale trudniejsza implementacja i gorsze zachowanie przy przeciążeniu.

### WCET

Czas wykonania w najgorszym przypadku mierzy się (oscyloskop na pinie GPIO, licznik cykli DWT w Cortex-M) z zapasem albo szacuje narzędziami analizy statycznej. Pamięć podręczna, przerwania i dostęp do flash z oczekiwaniem sprawiają, że średni czas mówi niewiele.

## Przykład rozwiązany

Trzy zadania (czas w ms): czujnik $C = 1$, $T = 4$; regulator $C = 2$, $T = 6$; komunikacja $C = 3$, $T = 12$. $U = 0\text{,}833 > 0\text{,}780$ — test Liu–Laylanda nie rozstrzyga. RTA:

- czujnik: $R = 1$ ≤ 4;
- regulator: $R = 2 + \lceil 3/4\rceil\cdot 1 = 3$ ≤ 6;
- komunikacja: iteracja $3 \to 6 \to 8 \to 9 \to 10 \to 10$: $R = 10$ ≤ 12.

Wszystkie zdążą; symulacja planisty na hiperokresie 12 ms daje dokładnie te same czasy [1, 3, 10]. Po dodaniu rejestratora ($C = 1$, $T = 24$): $U = 0\text{,}875$, rejestrator ma $R = 11 \leq 24$ — wciąż szeregowalne.

## Typowe pułapki

- **WCET zmierzony jako średnia** — rzadkie długie ścieżki (obsługa błędów, zapis do flash) przekraczają termin raz na godzinę.
- **Priorytety nadane „według ważności”**, a nie według okresów i terminów — ważne, ale rzadkie zadanie o wysokim priorytecie zagłodzi szybkie zadanie regulacji.
- **Pominięcie czasu przerwań i przełączania kontekstu** w analizie.
- **Długie obliczenia w przerwaniu** — przerwanie ma zawsze najwyższy „priorytet” i psuje analizę wszystkich zadań.
- **Test Liu–Laylanda traktowany jako warunek konieczny** — przekroczenie granicy nie oznacza nieszeregowalności (jak w przykładzie).

## Ćwiczenie komputerowe

Test Liu–Laylanda, analiza czasu odpowiedzi (RTA) i symulacja planisty z wywłaszczaniem:

```python
import math

# Zadania okresowe (C = czas wykonania, T = okres = termin), priorytety wg częstotliwości (RMS)
zadania = [("czujnik",    1, 4),
           ("regulator",  2, 6),
           ("komunikacja", 3, 12)]
zadania.sort(key=lambda z: z[2])                 # krótszy okres -> wyższy priorytet
n = len(zadania)
U = sum(C / T for _, C, T in zadania)
granica = n * (2**(1 / n) - 1)
print(f"wykorzystanie procesora U = {U:.3f}, granica Liu-Laylanda dla n = {n}: {granica:.3f}"
      f" -> test wystarczający {'spełniony' if U <= granica else 'NIEROZSTRZYGAJĄCY'}")

# Analiza czasu odpowiedzi (RTA): R = C_i + suma_j<i ceil(R / T_j) C_j  (iteracja do punktu stałego)
def rta(zadania):
    wyniki = []
    for i, (nazwa, C, T) in enumerate(zadania):
        R = C
        while True:
            R_nowe = C + sum(math.ceil(R / Tj) * Cj for _, Cj, Tj in zadania[:i])
            if R_nowe == R or R_nowe > T:
                break
            R = R_nowe
        wyniki.append((nazwa, R_nowe, T))
    return wyniki

for nazwa, R, T in rta(zadania):
    print(f"  {nazwa:12s}: najgorszy czas odpowiedzi {R:2d} przy terminie {T:2d} -> {'OK' if R <= T else 'PRZEKROCZONY'}")

# Symulacja planisty z wywłaszczaniem (priorytety stałe) na hiperokresie — sprawdzenie RTA
H = math.lcm(*[T for _, _, T in zadania])
pozostalo = [0] * n; start = [0] * n; najgorszy = [0] * n
for t in range(H):
    for i, (_, C, T) in enumerate(zadania):
        if t % T == 0:
            pozostalo[i] = C; start[i] = t        # nowe zadanie (zakładamy, że poprzednie skończone)
    gotowe = [i for i in range(n) if pozostalo[i] > 0]
    if gotowe:
        i = gotowe[0]                             # najwyższy priorytet
        pozostalo[i] -= 1
        if pozostalo[i] == 0:
            najgorszy[i] = max(najgorszy[i], t + 1 - start[i])
print(f"symulacja na hiperokresie {H}: najgorsze czasy odpowiedzi {najgorszy}")

# Dodanie zadania: czy zmieści się jeszcze rejestrator (C = 1, T = 24)?
z2 = sorted(zadania + [("rejestrator", 1, 24)], key=lambda z: z[2])
print(f"po dodaniu rejestratora: U = {sum(C / T for _, C, T in z2):.3f};",
      ", ".join(f"{nm} R={R}/{T}" for nm, R, T in rta(z2)))
print(f"planista EDF (najwcześniejszy termin) — warunek konieczny i wystarczający U <= 1: {sum(C / T for _, C, T in z2) <= 1}")
```

Rozszerzenia: dodaj czas blokowania $B_i$ (sekcja krytyczna zadania o niższym priorytecie) do RTA; zaimplementuj w symulacji planistę EDF i znajdź zestaw zadań szeregowalny przez EDF, a nie przez RMS; zmierz WCET funkcji na mikrokontrolerze licznikiem cykli.

## Zadania

1. Ile wynosi granica Liu–Laylanda dla dwóch zadań, a ile dla bardzo wielu?
2. Czy zadania ($C = 2$, $T = 5$) i ($C = 2$, $T = 7$) są szeregowalne przez RMS? Uzasadnij najprostszym testem.
3. Policz RTA dla zadań ($C = 1$, $T = 3$), ($C = 2$, $T = 5$), ($C = 1$, $T = 10$).
4. Podaj po jednym przykładzie systemu twardego i miękkiego czasu rzeczywistego.
5. Dlaczego w architekturze pętli głównej najgorszy czas reakcji to suma czasów wszystkich funkcji?

<details>
<summary>Odpowiedzi</summary>

1. $2(\sqrt2 - 1) = 0\text{,}828$; dla $n \to \infty$: $\ln 2 = 0\text{,}693$
2. $U = 0\text{,}4 + 0\text{,}286 = 0\text{,}686 \leq 0\text{,}828$ — tak, test wystarczający spełniony
3. $R_1 = 1$; $R_2 = 2 + \lceil R_2/3\rceil$: $2 \to 3 \to 3$ → $R_2 = 3 \leq 5$; $R_3 = 1 + \lceil R_3/3\rceil + 2\lceil R_3/5\rceil$: $1 \to 4 \to 5 \to 5$ → $R_3 = 5 \leq 10$; szeregowalne
4. Twardy: sterownik poduszki powietrznej, zabezpieczenie nadprądowe przekształtnika, regulacja ABS; miękki: odtwarzacz audio/wideo, interfejs użytkownika, wideokonferencja
5. Zdarzenie może nastąpić tuż po sprawdzeniu go w pętli — reakcja nastąpi dopiero po wykonaniu wszystkich pozostałych funkcji i powrocie na początek pętli
</details>

## Źródła

- [FreeRTOS Kernel Book (GitHub)](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book) — rozdz. 1 (po co RTOS) i o planiście
- [Bootlin — Embedded Linux system development (darmowe slajdy i laboratoria)](https://bootlin.com/training/embedded-linux/) — szkolenie z Linuksa czasu rzeczywistego
- [09.07 Oprogramowanie embedded](../09-mikrokontrolery-embedded/07-oprogramowanie-embedded.md)
- G. Buttazzo — *Hard Real-Time Computing Systems* (płatna)
