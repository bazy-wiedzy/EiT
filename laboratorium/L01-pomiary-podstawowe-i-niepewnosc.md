# L01 — Pomiary podstawowe i niepewność

> Laboratorium domowe · moduły [01 Teoria obwodów](../modules/01-teoria-obwodow/) i [08 Miernictwo](../modules/08-miernictwo/)

## Cel

Nauczyć się mierzyć napięcie, prąd i rezystancję multimetrem tak, żeby wiedzieć, ile wynik jest wart: policzyć niepewność, zauważyć błąd metody (wpływ przyrządu na obwód) i opracować serię pomiarów prostą dopasowaną metodą najmniejszych kwadratów.

## Potrzebne wyposażenie

- multimetr cyfrowy (najlepiej dwa: jeden jako woltomierz, drugi jako amperomierz),
- zasilacz laboratoryjny 0–30 V z ograniczeniem prądu lub bateria 9 V,
- płytka stykowa, rezystory 1 kΩ, 4,7 kΩ, 10 kΩ, 470 kΩ, 1 MΩ (tolerancja 1% lub 5%),
- karta katalogowa multimetru (dokładność zakresów, rezystancja wejściowa).

## Przebieg

1. Zmierz rezystancję każdego rezystora i zapisz wynik z niepewnością obliczoną z dokładności multimetru (procent odczytu + liczba cyfr).
2. Zbuduj dzielnik 10 kΩ / 4,7 kΩ zasilany napięciem 9 V. Zmierz napięcie zasilania, napięcie na rezystorze dolnym i prąd. Porównaj z obliczeniami.
3. Zastąp rezystory wartościami 100 razy większymi (1 MΩ / 470 kΩ) i powtórz pomiar napięcia. Wyjaśnij różnicę, korzystając z rezystancji wejściowej multimetru (typowo 10 MΩ).
4. Ustaw na zasilaczu kolejno prądy 0,5–3 mA przez rezystor 1 kΩ, notując napięcie i prąd. Dopasuj prostą $U = RI + U_0$ i wyznacz $R$ z niepewnością.
5. Sprawdź, czy wynik z kroku 4 zgadza się w granicach niepewności z bezpośrednim pomiarem omomierzem.

## Czego się spodziewać

```python
import numpy as np
rng = np.random.default_rng(1)

# Dzielnik napięcia 10 kΩ / 4,7 kΩ z zasilaczem 9 V; rezystory ±1 %, multimetr ±(0,5 % + 2 cyfry) na zakresie 20 V
U, R1, R2 = 9.0, 10e3, 4.7e3
U2 = U*R2/(R1 + R2)
print(f"teoria: U2 = {U2:.3f} V, prąd {U/(R1 + R2)*1e3:.3f} mA")
# Niepewność wyniku z tolerancji rezystorów (Monte Carlo, rozkład prostokątny)
r1 = R1*(1 + rng.uniform(-0.01, 0.01, 100000)); r2 = R2*(1 + rng.uniform(-0.01, 0.01, 100000))
u2 = U*r2/(r1 + r2)
print(f"rozrzut z tolerancji: odch. std. {u2.std()*1e3:.1f} mV, zakres {u2.min():.3f}–{u2.max():.3f} V")
# Błąd graniczny multimetru dla odczytu ok. 2,878 V (rozdzielczość 0,001 V)
dU = 0.005*U2 + 2*0.001
print(f"błąd graniczny multimetru: ±{dU*1e3:.1f} mV, niepewność standardowa (prostokątny) {dU/np.sqrt(3)*1e3:.1f} mV")

# Wpływ rezystancji wewnętrznej woltomierza na pomiar dzielnika z dużymi rezystorami
for Rv in (10e6, 1e6):
    for skala in (1, 100):
        r1, r2 = R1*skala, R2*skala
        r2v = r2*Rv/(r2 + Rv)
        print(f"R1 = {r1/1e3:6.0f} kΩ, R2 = {r2/1e3:5.0f} kΩ, woltomierz {Rv/1e6:4.0f} MΩ: "
              f"wskazanie {U*r2v/(r1 + r2v):.3f} V (błąd {100*(r2v/(r1 + r2v)/(r2/(r1 + r2)) - 1):+.2f} %)")

# Opracowanie serii pomiarów prawa Ohma: dopasowanie prostej U = R·I metodą najmniejszych kwadratów
I = np.array([0.5, 1.0, 1.5, 2.0, 2.5, 3.0])*1e-3
Um = 1000*I*(1 + rng.normal(0, 0.003, I.size)) + rng.normal(0, 0.002, I.size)   # „pomiary” rezystora 1 kΩ
A = np.vstack([I, np.ones_like(I)]).T
(R, U0), res, *_ = np.linalg.lstsq(A, Um, rcond=None)
s = np.sqrt(res[0]/(I.size - 2))
uR = s/np.sqrt(np.sum((I - I.mean())**2))
print(f"dopasowanie: R = {R:.1f} Ω ± {uR:.1f} Ω (k = 1), przesunięcie {U0*1e3:+.1f} mV")
```

Dzielnik 10 kΩ / 4,7 kΩ przy 9 V daje 2,878 V i 0,612 mA. Tolerancja rezystorów 1% rozrzuca wynik w zakresie 2,839–2,917 V (odchylenie standardowe 16 mV), a błąd graniczny typowego multimetru na tym odczycie to ±16,4 mV — obie niepewności są tego samego rzędu. Woltomierz 10 MΩ prawie nie wpływa na dzielnik 10 kΩ (−0,03%), ale przy dzielniku 1 MΩ / 470 kΩ zaniża wynik o 3,1%, a woltomierz 1 MΩ — aż o 24%. Dopasowanie prostej do sześciu punktów daje $R$ z niepewnością kilku omów.

## Pytania kontrolne

1. Dlaczego amperomierz włącza się szeregowo, a woltomierz równolegle, i jak każdy z nich zaburza obwód?
2. Multimetr ma dokładność ±(0,5% + 2 cyfry) na zakresie 20 V. Ile wynosi błąd graniczny odczytu 5,000 V?
3. Jak zmierzyć napięcie na rezystorze 1 MΩ, nie zaburzając obwodu?
4. Dlaczego dopasowanie prostej daje lepszy wynik niż jeden pomiar?

<details>
<summary>Odpowiedzi</summary>

1. Amperomierz musi przewodzić ten sam prąd co obwód (ma małą rezystancję, wprowadza spadek napięcia); woltomierz mierzy różnicę potencjałów (ma dużą rezystancję, pobiera mały prąd) — każdy zmienia obwód tym bardziej, im bardziej jego rezystancja odbiega od ideału względem rezystancji obwodu
2. $0\text{,}005\cdot 5 + 2\cdot 0\text{,}001 = 0\text{,}027$ V
3. Przyrządem o znacznie większej rezystancji wejściowej (elektrometr, wtórnik na wzmacniaczu operacyjnym o wejściu MOS) albo metodą kompensacyjną; ewentualnie skorygować wynik obliczeniowo, znając $R_V$
4. Uśrednia losowe błędy wielu punktów, oddziela przesunięcie zera ($U_0$) od nachylenia i pozwala ocenić niepewność z rozrzutu punktów
</details>

## Powiązane tematy

- [01.01](../modules/01-teoria-obwodow/01-pojecia-i-prawa.md) Podstawowe pojęcia i prawa
- [08.01](../modules/08-miernictwo/01-metrologia-i-niepewnosc.md) Metrologia i niepewność pomiaru
- [08.02](../modules/08-miernictwo/02-multimetr-i-pomiary-podstawowe.md) Multimetr i pomiary podstawowe
- [20.08](../modules/20-metody-numeryczne/08-optymalizacja-i-dopasowanie.md) Optymalizacja i dopasowanie modeli
