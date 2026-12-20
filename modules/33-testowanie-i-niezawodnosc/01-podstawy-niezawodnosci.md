# 33.01 — Podstawy niezawodności: intensywność uszkodzeń, MTBF, Weibull

## Po co to jest

„Ile to wytrzyma?” — pyta klient, dział gwarancji i inżynier bezpieczeństwa. Odpowiedź wymaga języka probabilistycznego: nie wiadomo, kiedy uszkodzi się konkretny egzemplarz, ale można opisać, jaki odsetek populacji przetrwa określony czas i jak zmienia się ryzyko uszkodzenia z wiekiem. Ten temat wprowadza podstawowe pojęcia — funkcję niezawodności, intensywność uszkodzeń, MTBF i rozkład Weibulla — oraz najczęstsze nieporozumienia wokół nich.

## Teoria w pigułce

### Funkcje opisujące czas do uszkodzenia $T$

- **Dystrybuanta** $F(t) = P(T \le t)$ — odsetek uszkodzonych do chwili $t$; **funkcja niezawodności** $R(t) = 1 - F(t)$.
- **Gęstość** $f(t) = dF/dt$.
- **Intensywność uszkodzeń** (*hazard rate*) $h(t) = f(t)/R(t)$ — chwilowe ryzyko uszkodzenia egzemplarza, który dotąd przetrwał. Związek: $R(t) = \exp\bigl(-\int_0^t h(u)\,du\bigr)$.
- **MTTF** $= \int_0^\infty R(t)\,dt$ (elementy nienaprawialne); **MTBF** — średni czas między uszkodzeniami w systemach naprawialnych (przy stałej intensywności liczbowo równy $1/\lambda$).
- Jednostka **FIT** = 1 uszkodzenie na $10^9$ urządzeniogodzin.

### Rozkład wykładniczy

$h(t) = \lambda$ = const, $R(t) = e^{-\lambda t}$, MTBF $= 1/\lambda$. Brak pamięci: egzemplarz po 10 latach jest „jak nowy”. Opisuje okres uszkodzeń przypadkowych i jest podstawą większości prognoz i norm, ale nie opisuje zużycia.

**Częste nieporozumienie**: MTBF 200 000 h nie znaczy, że urządzenie pracuje 23 lata. Po czasie równym MTBF przetrwa tylko $e^{-1} \approx 37\%$ egzemplarzy, a MTBF mówi o odsetku uszkodzeń w okresie użytkowania — 1/MTBF to ok. 4,4% populacji rocznie przy MTBF 200 000 h.

### Rozkład Weibulla

$$R(t) = \exp\!\left[-\left(\frac{t}{\eta}\right)^{\beta}\right], \qquad h(t) = \frac{\beta}{\eta}\left(\frac{t}{\eta}\right)^{\beta - 1}$$

- $\eta$ — parametr skali (czas, po którym uszkodzi się 63,2% populacji),
- $\beta$ — parametr kształtu: $\beta < 1$ — malejąca intensywność (wczesne uszkodzenia, wady produkcyjne), $\beta = 1$ — stała (wykładniczy), $\beta > 1$ — rosnąca (zużycie: zmęczenie lutów, wysychanie elektrolitu, elektromigracja).
- MTTF $= \eta\,\Gamma(1 + 1/\beta)$; **czas B10** — po którym uszkodzi się 10% populacji: $\eta(-\ln 0\text{,}9)^{1/\beta}$ (miara stosowana dla łożysk, wentylatorów, przekaźników).

### Krzywa wannowa

Intensywność uszkodzeń populacji jako suma mechanizmów (konkurujące ryzyka — intensywności się dodają): malejąca na początku (wady ukryte, eliminowane wygrzewaniem i kontrolą, [08](08-kwalifikacja-spc-i-wygrzewanie.md)), płaska w okresie użytkowania, rosnąca przy zużyciu. Celem projektu jest, by zużycie zaczynało się po zakończeniu przewidzianego okresu eksploatacji.

### Systemy naprawialne

Liczba uszkodzeń w czasie (proces Poissona przy stałej intensywności), **ROCOF** — intensywność występowania uszkodzeń; wykres skumulowanej liczby uszkodzeń w czasie (prosta — stała intensywność, wypukła — pogarszanie, wklęsła — poprawa, np. po usuwaniu wad wczesnych).

## Przykład rozwiązany

Urządzenie o intensywności 500 FIT: MTBF = 2 000 000 h (228 lat). W pracy ciągłej po roku uszkodzonych jest 0,44%, po 5 latach 2,17%, po 10 latach 4,29%, a po czasie równym MTBF — 63,21%. Z floty 10 000 sztuk w 2-letniej gwarancji uszkodzi się ok. 87.

Weibull z $\eta = 50\,000$ h:

| $\beta$ | Charakter | $h(100\,\text{h})$ | $h(10\,000\,\text{h})$ | $h(80\,000\,\text{h})$ | MTTF | $F$(1 rok) |
|---|---|---|---|---|---|---|
| 0,5 | wczesne uszkodzenia | 223 607 FIT | 22 361 FIT | 7906 FIT | 100 000 h | 34,20% |
| 1,0 | losowe (wykładniczy) | 20 000 FIT | 20 000 FIT | 20 000 FIT | 50 000 h | 16,07% |
| 3,0 | zużycie | ≈ 0 FIT | 2400 FIT | 153 600 FIT | 44 649 h | 0,54% |

Ten sam parametr skali daje skrajnie różne zachowanie: przy $\beta = 3$ w pierwszym roku uszkadza się tylko 0,54% populacji, ale ryzyko rośnie szybko po kilku latach.

Krzywa wannowa z trzech mechanizmów (wczesne $\beta = 0\text{,}5$, losowe 500 FIT, zużycie $\beta = 4$, $\eta = 200\,000$ h): 112 303 FIT po 10 h, 11 680 FIT po 1000 h, minimum ok. 2394 FIT po 50 000 h, wzrost do 9850 FIT po 150 000 h.

## Typowe pułapki

- **MTBF jako „czas życia”** — to odwrotność intensywności uszkodzeń w okresie losowym, nie czas do zużycia.
- **Stała intensywność dla elementów zużywających się** (wentylatory, kondensatory elektrolityczne, przekaźniki, akumulatory) — prognoza ignoruje główną przyczynę uszkodzeń po latach.
- **Mieszanie godzin kalendarzowych z godzinami pracy** — urządzenie pracujące 8 h dziennie gromadzi 2920 h rocznie, nie 8760.
- **Wnioskowanie z małej liczby uszkodzeń bez przedziałów ufności** — „0 uszkodzeń w 1000 h” nie znaczy „intensywność zero” ([04](04-badania-przyspieszone-i-analiza-weibulla.md)).
- **Uśrednianie populacji o różnych mechanizmach** — mieszanina słabych i mocnych egzemplarzy daje pozornie malejącą intensywność.

## Ćwiczenie komputerowe

Rozkład wykładniczy, flota w okresie gwarancji, intensywność uszkodzeń Weibulla dla różnych parametrów kształtu i krzywa wannowa:

```python
import numpy as np
from math import gamma

# Rozkład wykładniczy: stała intensywność uszkodzeń
lam_fit = 500                                              # FIT = uszkodzeń na 1e9 h
lam = lam_fit*1e-9
MTBF = 1/lam
print(f"λ = {lam_fit} FIT -> MTBF = {MTBF:.0f} h = {MTBF/8760:.0f} lat")
for t_lat in (1, 5, 10, MTBF/8760):
    R = np.exp(-lam*t_lat*8760)
    print(f"  po {t_lat:5.1f} latach pracy ciągłej: R = {R:.4f}, uszkodzonych {(1 - R)*100:.2f} %")
# Flota 10 000 urządzeń: oczekiwana liczba reklamacji w 2-letniej gwarancji
N = 10000
print(f"flota {N}: w 2 lata uszkodzi się ok. {N*(1 - np.exp(-lam*2*8760)):.0f} urządzeń")

# Rozkład Weibulla: R(t) = exp(−(t/η)^β), h(t) = (β/η)(t/η)^(β−1)
eta = 50000.0
for beta, opis in [(0.5, "wczesne uszkodzenia"), (1.0, "losowe, rozkład wykładniczy"), (3.0, "zużycie")]:
    h = lambda t: beta/eta*(t/eta)**(beta - 1)
    mttf = eta*gamma(1 + 1/beta)
    F1 = 1 - np.exp(-(8760/eta)**beta)
    print(f"β = {beta:3.1f} ({opis}): h(100 h) = {h(100)*1e9:9.0f} FIT, h(10 000 h) = {h(1e4)*1e9:8.0f} FIT, "
          f"h(80 000 h) = {h(8e4)*1e9:8.0f} FIT, MTTF = {mttf:.0f} h, F(1 rok) = {F1*100:.2f} %")
# Krzywa wannowa jako suma trzech mechanizmów (konkurencyjne ryzyka: intensywności się dodają)
t = np.array([10, 100, 1000, 1e4, 5e4, 1e5, 1.5e5])
h_tot = 0.5/2e6*(t/2e6)**-0.5 + 1/2e6 + 4/2e5*(t/2e5)**3
for ti, hi in zip(t, h_tot):
    print(f"t = {ti:8.0f} h: h(t) = {hi*1e9:8.1f} FIT")
```

Rozszerzenia: wygeneruj 1000 czasów z rozkładu Weibulla i narysuj wykres prawdopodobieństwa Weibulla ($\ln(-\ln(1 - F))$ od $\ln t$) — nachylenie to $\beta$; zasymuluj flotę z mieszaniną 2% słabych egzemplarzy i pokaż, jak zmienia się empiryczna intensywność uszkodzeń.

## Zadania

1. Element ma 200 FIT. Ile wynosi MTBF w latach i prawdopodobieństwo przetrwania 10 lat pracy ciągłej?
2. Urządzenie z 50 elementami po 100 FIT. Ile wynosi intensywność uszkodzeń urządzenia (zakładając, że każde uszkodzenie elementu jest uszkodzeniem urządzenia)?
3. Wentylator ma Weibulla $\beta = 3$, $\eta = 80\,000$ h. Oblicz czas B10.
4. Co oznacza $\beta < 1$ w analizie reklamacji i jakie działanie sugeruje?
5. Dlaczego po czasie równym MTBF działa tylko ok. 37% egzemplarzy?

<details>
<summary>Odpowiedzi</summary>

1. MTBF = $5\cdot 10^6$ h ≈ 571 lat; $R = e^{-200\cdot 10^{-9}\cdot 87\,600} \approx 0\text{,}983$
2. 5000 FIT (MTBF 200 000 h)
3. $80\,000\cdot(-\ln 0\text{,}9)^{1/3} = 80\,000\cdot 0\text{,}472 \approx 37\,800$ h
4. Malejącą intensywność — dominują wczesne uszkodzenia (wady produkcyjne, słabe elementy); należy poprawić proces, kontrolę lub wprowadzić wygrzewanie
5. Dla rozkładu wykładniczego $R(\text{MTBF}) = e^{-\lambda\cdot 1/\lambda} = e^{-1} \approx 0\text{,}368$
</details>

## Źródła

- [NIST/SEMATECH e-Handbook — 8.1 Introduction (pojęcia, krzywa wannowa, rozkłady)](https://itl.nist.gov/div898/handbook/apr/section1/apr1.htm)
- [NIST/SEMATECH e-Handbook — rozdz. 8 (spis treści)](https://itl.nist.gov/div898/handbook/apr/apr_d.htm)
- [21.01 Zmienne i wektory losowe](../21-procesy-losowe-szum/01-zmienne-i-wektory-losowe.md)
