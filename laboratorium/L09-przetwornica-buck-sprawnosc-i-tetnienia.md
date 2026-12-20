# L09 — Przetwornica obniżająca: sprawność i tętnienia

> Laboratorium domowe · moduł [15 Energoelektronika i zasilanie](../modules/15-energoelektronika-zasilanie/)

## Cel

Zmierzyć sprawność, tętnienia i odpowiedź na skok obciążenia gotowego modułu przetwornicy buck, porównać z modelem strat i nauczyć się poprawnie mierzyć tętnienia oscyloskopem.

## Potrzebne wyposażenie

- moduł przetwornicy obniżającej (np. na układzie MP1584 lub LM2596) ustawiony na 5 V,
- zasilacz 12 V, dwa multimetry (lub moduły pomiaru mocy), rezystory obciążenia 100 Ω, 25 Ω, 10 Ω, 5 Ω, 2,5 Ω o odpowiedniej mocy (lub obciążenie elektroniczne),
- oscyloskop z krótką sprężynką masy na sondzie.

## Bezpieczeństwo

Rezystory obciążenia przy 2 A rozpraszają 10 W — dobierz moc z zapasem. Nie przekraczaj prądu modułu; zasilacz ustaw z ograniczeniem prądu.

## Przebieg

1. Dla obciążeń od 50 mA do 2 A zmierz napięcie i prąd wejściowy oraz wyjściowy (cztery pomiary). Policz sprawność i straty.
2. Zmierz tętnienia wyjścia: sprzężenie AC, ograniczenie pasma 20 MHz, sonda z krótką masą bezpośrednio na kondensatorze wyjściowym. Porównaj z pomiarem długim przewodem masy.
3. Obejrzyj napięcie w węźle przełączającym (SW): wypełnienie, przerzuty, przejście w tryb nieciągły przy małym obciążeniu.
4. Zrób skok obciążenia (np. przełączając drugi rezystor) i zmierz spadek napięcia i czas powrotu.

## Czego się spodziewać

```python
import numpy as np

# Gotowy moduł przetwornicy buck (np. na układzie MP1584 / LM2596): 12 V -> 5 V, pomiar sprawności i tętnień
Uwe, Uwy, fsw, L, C, ESR = 12.0, 5.0, 340e3, 22e-6, 22e-6, 0.010
D = Uwy/Uwe
dI = (Uwe - Uwy)*D/(L*fsw)
print(f"wypełnienie {D:.3f}, tętnienia prądu cewki {dI*1e3:.0f} mA p-p")
print(f"tętnienia napięcia: od pojemności {dI/(8*fsw*C)*1e3:.1f} mV, od ESR {dI*ESR*1e3:.1f} mV p-p")
print(f"granica pracy ciągłej (CCM): prąd obciążenia > {dI/2*1e3:.0f} mA")
# Model strat: przewodzenie (R_on górny 0,15 Ω, dioda Schottky 0,45 V lub synchroniczny 0,1 Ω), przełączanie, stałe
for nazwa, synchr in [("z diodą Schottky'ego", False), ("synchroniczna", True)]:
    print(nazwa)
    for Io in (0.05, 0.2, 0.5, 1.0, 2.0):
        Irms2 = Io**2 + dI**2/12
        P = D*Irms2*0.15 + (1 - D)*(Irms2*0.10 if synchr else 0.45*Io) + Irms2*0.03   # klucze + cewka DCR 30 mΩ
        P += 0.5*Uwe*Io*20e-9*fsw + 0.5*Uwe**2*300e-12*fsw + 12*1.2e-3                 # przełączanie, C_oss, pobór własny
        Pwy = Uwy*Io
        print(f"  I = {Io:4.2f} A: straty {P*1e3:6.0f} mW, sprawność {Pwy/(Pwy + P)*100:5.1f} %, prąd wejściowy {(Pwy + P)/Uwe*1e3:5.0f} mA")
# Pomiar sprawności: wpływ niepewności multimetrów ±0,5 % na każdy z 4 pomiarów (U i I na wejściu i wyjściu)
print(f"niepewność sprawności (4 pomiary po 0,5 %, sumowane kwadratowo): ±{np.sqrt(4)*0.5:.1f} % wartości")
```

Przy 12 → 5 V wypełnienie wynosi 0,417, a tętnienia prądu cewki 22 µH ok. 390 mA; tętnienia napięcia to kilka mV od pojemności i ok. 4 mV od ESR. Poniżej ok. 195 mA moduł przechodzi w pracę nieciągłą (model strat jest tam tylko przybliżeniem). Model daje dla wersji z diodą Schottky'ego sprawność ok. 92–93% w zakresie 0,2–1 A i ok. 91% przy 2 A; wersja synchroniczna — ok. 96–97% i 93%. Przy małych obciążeniach dominują straty stałe (pobór własny, przełączanie). Niepewność sprawności z czterech pomiarów po 0,5% wynosi ok. ±1% wartości — porównując moduły, trzeba to uwzględnić.

## Pytania kontrolne

1. Dlaczego sprawność spada zarówno przy bardzo małym, jak i dużym obciążeniu?
2. Dlaczego pomiar tętnień z długim przewodem masy pokazuje szpilki, których „nie ma”?
3. Co zmienia zastąpienie diody tranzystorem synchronicznym?
4. Jak zmienią się tętnienia prądu cewki przy zasilaniu 24 V?

<details>
<summary>Odpowiedzi</summary>

1. Przy małym obciążeniu dominują straty stałe (przełączanie, pobór sterownika) względem małej mocy wyjściowej, przy dużym — straty przewodzenia rosnące z kwadratem prądu
2. Pętla masy sondy działa jak antena odbierająca pole magnetyczne szybkich zboczy prądu i tworzy rezonans z pojemnością sondy
3. Spadek napięcia na kluczu dolnym maleje z ok. 0,45 V do $I\cdot R_{DS,on}$ — przy niskim napięciu wyjściowym to duża część strat
4. $\Delta I = (24 - 5)\cdot(5/24)/(L f)$ ≈ 530 mA — wzrosną (przy 12 V: 390 mA)
</details>

## Powiązane tematy

- [15.02](../modules/15-energoelektronika-zasilanie/02-przetwornica-buck.md) Przetwornica obniżająca (buck)
- [15.04](../modules/15-energoelektronika-zasilanie/04-elementy-straty-sprawnosc.md) Dobór elementów, straty i sprawność
- [15.07](../modules/15-energoelektronika-zasilanie/07-termika-plytka-emi.md) Termika, układ płytki i zakłócenia
- [08.03](../modules/08-miernictwo/03-oscyloskop.md) Oscyloskop i sondy
