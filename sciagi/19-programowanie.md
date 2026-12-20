# Ściąga: 19 Programowanie dla elektronika

> Najważniejsze reguły i idiomy modułu [19 Programowanie](../modules/19-programowanie/). Przykłady i zadania są w tematach modułu.

## Python ([19.01](../modules/19-programowanie/01-python-podstawy.md)) ([19.02](../modules/19-programowanie/02-python-naukowy.md))

- Wektoryzacja zamiast pętli: `y = np.sin(2*np.pi*f*t)`; maski logiczne `x[x > 0]`
- Wczytanie danych: `np.loadtxt("plik.csv", delimiter=",", skiprows=1)`; dopasowanie prostej `np.polyfit(x, y, 1)`
- Wykres: `plt.plot(t, y); plt.xlabel("t [s]"); plt.grid(); plt.savefig("wykres.png")`

## C: typy i pamięć ([19.03](../modules/19-programowanie/03-c-podstawy.md)) ([19.04](../modules/19-programowanie/04-c-wskazniki-i-pamiec.md))

- Typy o stałym rozmiarze z `<stdint.h>`: `uint8_t`, `int16_t`, `uint32_t`
- Wskaźnik `*p` (wartość), `&x` (adres); tablica w wyrażeniu to wskaźnik na pierwszy element
- `sizeof` struktury może zawierać wyrównanie (padding); `static` w funkcji — zmienna trwała

## C blisko sprzętu ([19.05](../modules/19-programowanie/05-c-bity-i-sprzet.md))

- Ustawienie bitu `x |= (1u << n)`, kasowanie `x &= ~(1u << n)`, przełączenie `x ^= (1u << n)`, test `(x >> n) & 1u`
- Pole bitowe: `(x & MASKA) >> PRZES`
- Stałoprzecinkowo Q15: wartość $v = x/2^{15}$; mnożenie `(int32_t)a * b >> 15` z nasyceniem
- Przepełnienie liczb ze znakiem w C to zachowanie niezdefiniowane — używać typów bez znaku lub szerszych

## Algorytmy ([19.06](../modules/19-programowanie/06-struktury-danych-i-algorytmy.md))

- Złożoność: wyszukiwanie liniowe $O(n)$, binarne $O(\log n)$, sortowanie $O(n\log n)$
- Bufor kołowy: indeks `(i + 1) & (N - 1)` dla $N = 2^k$

## Git i narzędzia ([19.07](../modules/19-programowanie/07-git.md)) ([19.08](../modules/19-programowanie/08-testy-debugowanie-powloka.md))

- `git status`, `git add -p`, `git commit -m`, `git log --oneline`, `git switch -c gałąź`, `git diff`
- Testy jednostkowe dla logiki niezależnej od sprzętu; debugger (gdb: `break`, `run`, `next`, `print`)
