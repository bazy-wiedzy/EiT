# L12 — Termistor: kalibracja i linearyzacja

> Laboratorium domowe · moduły [08 Miernictwo](../modules/08-miernictwo/) i [M10 MEMS i czujniki inteligentne](../masters/M10-mems-i-czujniki-inteligentne/)

## Cel

Zbudować termometr z termistorem NTC i przetwornikiem A/C, skalibrować go w trzech punktach równaniem Steinharta–Harta, porównać z modelem katalogowym (współczynnik B) i ocenić czułość, rozdzielczość i błąd samonagrzewania.

## Potrzebne wyposażenie

- termistor NTC 10 kΩ (B ≈ 3950), rezystor 10 kΩ 0,1% (lub zmierzony dokładnie), mikrokontroler z A/C 12-bitowym,
- termometr wzorcowy (np. cyfrowy z sondą o znanej dokładności), naczynie z lodem i wodą, kubek z gorącą wodą.

## Przebieg

1. Zbuduj dzielnik: 3,3 V → 10 kΩ → węzeł pomiarowy → NTC → masa; zasilaj go z wyjścia cyfrowego tylko na czas pomiaru.
2. Odczytaj napięcie i przelicz na rezystancję termistora (zależność od napięcia odniesienia A/C się skraca, gdy dzielnik jest zasilany z tego samego napięcia).
3. Kalibracja: zanurz termistor (w woreczku) razem z termometrem wzorcowym w mieszaninie lodu z wodą (0 °C), w wodzie o temperaturze pokojowej i w gorącej wodzie (ok. 60 °C). Zanotuj pary $R$–$T$.
4. Rozwiąż układ równań Steinharta–Harta $1/T = A + B\ln R + C(\ln R)^3$ dla trzech punktów.
5. Sprawdź oba modele (S–H i katalogowy B) w innych temperaturach i porównaj błędy.
6. Oszacuj błąd samonagrzewania: porównaj odczyt przy zasilaniu ciągłym i impulsowym w nieruchomym powietrzu.

## Czego się spodziewać

```python
import numpy as np

# Termistor NTC 10 kΩ (B = 3950) w dzielniku z rezystorem 10 kΩ, A/C 12-bitowy 3,3 V; kalibracja Steinharta–Harta
R0, B, T0, Rs = 10e3, 3950.0, 298.15, 10e3
def R_ntc(Tc): return R0*np.exp(B*(1/(Tc + 273.15) - 1/T0))
# „Rzeczywisty” termistor: współczynnik B rośnie z temperaturą (3920 przy 25 °C, +2 K⁻¹ na każdy kelwin) i R25 = 10,15 kΩ
def R_rzecz(Tc): return 10.15e3*np.exp((3920 + 2.0*(Tc - 25))*(1/(Tc + 273.15) - 1/T0))
# Trzy punkty kalibracji (lód z wodą 0 °C, pokój ok. 25 °C, gorąca woda ok. 60 °C — termometr wzorcowy)
Tk = np.array([0.0, 25.0, 60.0]) + 273.15
Rk = R_rzecz(Tk - 273.15)
L = np.log(Rk)
A = np.vstack([np.ones(3), L, L**3]).T
a, b, c = np.linalg.solve(A, 1/Tk)
print(f"Steinhart–Hart: A = {a:.4e}, B = {b:.4e}, C = {c:.4e}")
for Tc in (10, 40, 80):
    R = R_rzecz(Tc)
    T_sh = 1/(a + b*np.log(R) + c*np.log(R)**3) - 273.15
    T_b = 1/(1/T0 + np.log(R/R0)/B) - 273.15
    print(f"{Tc:3d} °C: wynik z kalibracji S–H {T_sh:6.2f} °C, z katalogowego B {T_b:6.2f} °C")
# Czułość układu i rozdzielczość A/C
for Tc in (0, 25, 60):
    R = R_ntc(Tc); U = 3.3*R/(R + Rs)
    dU = 3.3*(R_ntc(Tc + 0.1)/(R_ntc(Tc + 0.1) + Rs)) - U
    print(f"{Tc:2d} °C: U = {U:.3f} V, czułość {dU/0.1*1e3:6.1f} mV/°C, rozdzielczość {3.3/4096/abs(dU/0.1)*1e3:.0f} m°C na LSB")
# Samonagrzewanie: moc w termistorze przy 25 °C i stała rozpraszania 1,5 mW/K
P = (3.3/2)**2/R0
print(f"samonagrzewanie przy 25 °C: {P*1e3:.3f} mW -> błąd ok. {P/1.5e-3:.2f} °C (zasilanie dzielnika tylko na czas pomiaru)")
```

Dla termistora, którego rzeczywista charakterystyka odbiega od katalogowej (inne R25 i współczynnik B zmieniający się z temperaturą), kalibracja S–H w punktach 0, 25 i 60 °C daje błędy rzędu 0,02–0,2 °C w zakresie 10–80 °C, a model katalogowy — od ok. 0,1 do 0,9 °C. Czułość dzielnika wynosi ok. −31 mV/°C przy 0 °C, −37 mV/°C przy 25 °C i −19 mV/°C przy 60 °C, co daje rozdzielczość 12-bitowego A/C ok. 0,02–0,04 °C na LSB. Samonagrzewanie przy zasilaniu ciągłym (ok. 0,27 mW) to ok. 0,18 °C błędu — dlatego dzielnik zasila się tylko na czas pomiaru.

## Pytania kontrolne

1. Dlaczego czułość dzielnika jest największa w pobliżu temperatury, w której $R_{NTC} = R_s$?
2. Dlaczego trzy punkty kalibracji wystarczają dla równania S–H?
3. Jak ekstrapolacja poza zakres kalibracji wpływa na błąd?
4. Co jeszcze, poza samonagrzewaniem, może zafałszować pomiar temperatury powietrza?

<details>
<summary>Odpowiedzi</summary>

1. Pochodna napięcia dzielnika względem rezystancji jest największa przy równych rezystancjach (punkt środkowy charakterystyki dzielnika)
2. Równanie ma trzy niewiadome ($A$, $B$, $C$) — trzy pary $R$–$T$ dają układ trzech równań liniowych
3. Błąd rośnie poza zakresem, bo model jest dopasowany tylko w punktach kalibracji; w środku zakresu błędy są najmniejsze
4. Np. promieniowanie (słońce, grzejnik), przewodzenie ciepła przez przewody i płytkę z nagrzanymi elementami, bezwładność cieplna czujnika, wilgoć i kondensacja
</details>

## Powiązane tematy

- [08.06](../modules/08-miernictwo/06-czujniki-i-tor-pomiarowy.md) Czujniki i tor pomiarowy
- [M10.05](../masters/M10-mems-i-czujniki-inteligentne/05-odczyt-i-kalibracja-czujnikow.md) Odczyt i kalibracja czujników
- [20.03](../modules/20-metody-numeryczne/03-uklady-rownan-liniowych.md) Układy równań liniowych
