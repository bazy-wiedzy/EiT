# 33.02 — Prognozowanie intensywności uszkodzeń: temperatura, obciążenie, derating

## Po co to jest

Zanim powstanie prototyp, klient lub norma bezpieczeństwa wymaga liczby: MTBF urządzenia, intensywność uszkodzeń bloku istotnego dla bezpieczeństwa (FMEDA, [31.07](../31-elektronika-samochodowa/07-bezpieczenstwo-funkcjonalne-iso26262.md)). Prognozy z katalogów intensywności są niedokładne, ale pokazują, które elementy i które temperatury dominują — a to wskazuje, gdzie poprawić projekt. Ten temat uczy liczyć prognozę, stosować modele temperaturowe i świadomie dobierać zapasy obciążenia (*derating*).

## Teoria w pigułce

### Metoda zliczania elementów i obciążeń

Intensywność uszkodzeń urządzenia (model szeregowy — każde uszkodzenie elementu to uszkodzenie urządzenia) to suma intensywności elementów:

$$\lambda_{urz} = \sum_i n_i\,\lambda_{b,i}\,\pi_{T,i}\,\pi_{S,i}\,\pi_{E}\,\pi_{Q,i}$$

- $\lambda_b$ — intensywność bazowa w warunkach odniesienia,
- $\pi_T$ — współczynnik temperatury, $\pi_S$ — obciążenia (napięcie, moc, prąd względem znamionowych), $\pi_E$ — środowiska (stacjonarne, mobilne, samochodowe, lotnicze), $\pi_Q$ — jakości (kwalifikacja elementu).

Źródła danych: **MIL-HDBK-217F** (1991/1995 — historyczny, bardzo pesymistyczny dla nowoczesnych układów), **Siemens SN 29500** i **IEC 61709** (warunki odniesienia i modele przeliczeń — popularne w Europie i w bezpieczeństwie funkcjonalnym), **FIDES** (uwzględnia proces i profil misji), **Telcordia SR-332**, dane producentów (raporty kwalifikacyjne z FIT dla konkretnych układów) i własne dane z pola — najcenniejsze.

### Modele temperaturowe

- **Arrhenius**: $AF = \exp\!\left[\frac{E_a}{k_B}\left(\frac{1}{T_1} - \frac{1}{T_2}\right)\right]$ ($T$ w kelwinach, $k_B = 8\text{,}617\cdot 10^{-5}$ eV/K). Energie aktywacji typowo 0,3–1,0 eV zależnie od mechanizmu (0,7 eV często przyjmowane dla układów scalonych). Przy 0,7 eV podniesienie temperatury z 40 do 60 °C zwiększa intensywność ok. 4,7 raza.
- **Kondensatory elektrolityczne**: trwałość podwaja się co 10 K spadku temperatury rdzenia: $L = L_0\cdot 2^{(T_0 - T)/10}$ (plus wpływ prądu tętnień, który podgrzewa rdzeń). To zwykle element ograniczający życie zasilaczy.
- **Temperatura elementu**, nie otoczenia — liczy się temperatura złącza lub obudowy w miejscu montażu (pomiar termoparą, kamerą termowizyjną; obliczenia z rezystancji termicznych, [15.07](../15-energoelektronika-zasilanie/07-termika-plytka-emi.md)).

### Derating

Świadome obciążanie elementów poniżej wartości znamionowych, by zmniejszyć intensywność uszkodzeń i zostawić zapas na tolerancje i warunki skrajne. Typowe reguły (np. wytyczne NASA, ECSS, normy branżowe): kondensatory ceramiczne ≤ 50–80% napięcia (dodatkowo efekt DC-bias zmniejsza pojemność), tantalowe ≤ 50% napięcia, rezystory ≤ 50–70% mocy, półprzewodniki — temperatura złącza ≤ 100–125 °C i napięcie ≤ 70–80% wytrzymywanego, złącza — prąd ≤ 50–70% na pin. Wiele mechanizmów zależy od obciążenia potęgowo (np. trwałość izolacji ∝ $U^{-n}$).

### Ograniczenia prognoz

Prognoza katalogowa zakłada stałą intensywność i dominację uszkodzeń elementów. W praktyce dominują: wady produkcyjne (luty, montaż), przeciążenia (ESD, przepięcia), błędy projektowe i mechanizmy zużycia (cykle termiczne lutów, elektrolity, wentylatory). Dlatego prognozę uzupełnia się analizą fizyki uszkodzeń (*physics of failure*) i badaniami ([04](04-badania-przyspieszone-i-analiza-weibulla.md)).

## Przykład rozwiązany

Płytka sterownika (mikrokontroler, flash, przetwornica, 4 tranzystory MOSFET, 4 kondensatory elektrolityczne przy dławiku — o 10 K cieplejsze, 60 MLCC, 120 rezystorów, 6 złączy, 800 połączeń lutowanych; środowisko $\pi_E = 2$):

| Temperatura płytki | $\lambda$ | MTBF |
|---|---|---|
| 40 °C | 414 FIT | 2 415 459 h (275,7 roku) |
| 55 °C | 1059 FIT | 944 400 h (107,8 roku) |
| 70 °C | 2795 FIT | 357 721 h (40,8 roku) |
| 85 °C | 7372 FIT | 135 649 h (15,5 roku) |

Podniesienie temperatury o 30 K zwiększa intensywność prawie siedmiokrotnie; w gorących warunkach dominują kondensatory elektrolityczne. Przyspieszenie Arrheniusa przy 0,7 eV: ×4,7 dla 40 → 60 °C, ×254 dla 40 → 125 °C.

Kondensator elektrolityczny 5000 h w 105 °C: w 85 °C wytrzyma 20 000 h (2,3 roku pracy ciągłej), w 65 °C 80 000 h (9,1 roku), w 45 °C 320 000 h (36,5 roku) — każde 20 K chłodniej to czterokrotnie dłużej.

Derating kondensatora ceramicznego (model potęgowy z wykładnikiem 3): przy 50% napięcia znamionowego intensywność uszkodzeń spada do 0,125, przy 30% do 0,027 wartości przy pełnym napięciu.

## Typowe pułapki

- **Temperatura otoczenia zamiast temperatury elementu** — element przy radiatorze czy dławiku bywa o 20–40 K cieplejszy.
- **Porównywanie MTBF z różnych metod** (MIL-HDBK-217F, SN 29500, FIDES) — różnią się nawet o rząd wielkości; porównywać można tylko prognozy wykonane tą samą metodą.
- **Kondensator 105 °C „bo ma zapas”** bez liczenia temperatury rdzenia z prądem tętnień.
- **Kondensator ceramiczny 6,3 V na szynie 5 V** — formalnie mieści się w napięciu, ale traci większość pojemności (DC-bias) i jest mocno obciążony.
- **Prognoza jako cel sam w sobie** — liczy się, które elementy dominują i co z tym zrobić, a nie „ładny” MTBF.

## Ćwiczenie komputerowe

Prognoza intensywności uszkodzeń płytki w funkcji temperatury, przyspieszenie Arrheniusa, trwałość kondensatora elektrolitycznego i wpływ deratingu:

```python
import numpy as np

k_B = 8.617e-5                                             # eV/K
def AF_arrhenius(T_use, T_test, Ea):
    return np.exp(Ea/k_B*(1/(T_use + 273.15) - 1/(T_test + 273.15)))
# Prosta predykcja: λ = λ_bazowa(40 °C) × π_T × π_obciążenia × π_środowiska (ilość z liczbą sztuk)
elementy = [  # nazwa, szt., λ_b [FIT przy 40 °C], Ea [eV]
    ("mikrokontroler",               1, 20, 0.7),
    ("pamięć flash",                 1, 10, 0.7),
    ("przetwornica DC/DC (układ)",   1, 15, 0.7),
    ("MOSFET mocy",                  4, 5, 0.7),
    ("kondensator elektrolityczny",  4, 10, 0.0),        # osobny model (reguła 10 K)
    ("kondensator ceramiczny MLCC", 60, 0.5, 0.3),
    ("rezystor SMD",               120, 0.1, 0.2),
    ("złącze",                       6, 2, 0.1),
    ("lutowanie (połączenia)",     800, 0.01, 0.1),
]
def lambda_plytki(T, pi_E=2.0, kond_T=None):
    lam = 0.0
    for nazwa, n, lb, Ea in elementy:
        if "elektrolityczny" in nazwa:
            Tc = T + 10 if kond_T is None else kond_T          # kondensator przy cewce: +10 K
            piT = 2**((Tc - 40)/10)                             # trwałość połowi się co 10 K
        else:
            piT = AF_arrhenius(40, T, Ea)
        lam += n*lb*piT*pi_E
    return lam
for T in (40, 55, 70, 85):
    lam = lambda_plytki(T)
    print(f"temperatura płytki {T} °C: λ = {lam:6.0f} FIT, MTBF = {1e9/lam:8.0f} h = {1e9/lam/8760:5.1f} lat")
print(f"przyspieszenie Arrheniusa (Ea = 0,7 eV) 40 -> 60 °C: ×{AF_arrhenius(40, 60, 0.7):.1f}; 40 -> 125 °C: ×{AF_arrhenius(40, 125, 0.7):.0f}")

# Trwałość kondensatora elektrolitycznego: L = L0 · 2^((T0 − T)/10) · (współczynnik tętnień)
L0, T0 = 5000, 105                                         # 5000 h przy 105 °C (karta katalogowa)
for T in (105, 85, 65, 45):
    print(f"kondensator {T:3d} °C: trwałość {L0*2**((T0 - T)/10):8.0f} h = {L0*2**((T0 - T)/10)/8760:5.1f} lat")
# Derating: wpływ obciążenia napięciem kondensatora ceramicznego (model potęgowy, wykładnik 3)
for Vr in (1.0, 0.8, 0.5, 0.3):
    print(f"obciążenie napięciowe MLCC {Vr*100:3.0f} %: względna intensywność uszkodzeń ×{Vr**3/1.0**3:.3f}")
```

Rozszerzenia: dodaj prąd tętnień kondensatora (wzrost temperatury rdzenia $\Delta T = I^2 R_{ESR} R_{th}$) i policz jego trwałość; wyznacz, który element dominuje w każdej temperaturze; sprawdź, o ile wzrośnie MTBF po zastąpieniu elektrolitów polimerowymi (model Arrheniusa z $E_a$ ok. 0,5 eV zamiast reguły 10 K — wartości przykładowe).

## Zadania

1. Oblicz współczynnik przyspieszenia Arrheniusa dla $E_a = 0\text{,}5$ eV między 50 °C a 100 °C.
2. Kondensator 2000 h w 105 °C pracuje w 75 °C. Jaka jest jego przybliżona trwałość?
3. Płytka ma 300 FIT w 40 °C, a po zmianie obudowy pracuje w 60 °C ($E_a = 0\text{,}7$ eV dla całości). Ile wynosi nowe MTBF?
4. Dlaczego MIL-HDBK-217F daje pesymistyczne wyniki dla nowoczesnej elektroniki?
5. Podaj dwie reguły deratingu i uzasadnij je.

<details>
<summary>Odpowiedzi</summary>

1. $\exp[0\text{,}5/8\text{,}617\cdot 10^{-5}\cdot(1/323\text{,}15 - 1/373\text{,}15)] = \exp(2\text{,}41) \approx 11\text{,}1$
2. $2000\cdot 2^{30/10} = 16\,000$ h
3. $300\cdot 4\text{,}7 \approx 1410$ FIT → MTBF ≈ 710 000 h
4. Dane i modele pochodzą z lat 80.–90.; jakość i niezawodność elementów poprawiły się od tego czasu o rzędy wielkości, a handbook nie był aktualizowany od 1995 r.
5. Np. kondensatory ceramiczne ≤ 50–80% napięcia (mniejsze naprężenie dielektryka, mniejszy spadek pojemności przez DC-bias), rezystory ≤ 50–70% mocy (niższa temperatura, mniejszy dryf), temperatura złącza półprzewodników z zapasem (wykładnicza zależność mechanizmów od temperatury)
</details>

## Źródła

- [MIL-HDBK-217F — Reliability Prediction of Electronic Equipment (PDF)](https://www.navsea.navy.mil/Portals/103/Documents/NSWC_Crane/SD-18/Test%20Methods/MILHDBK217.pdf)
- [A. Peter, D. Das, M. Pecht — Critique of MIL-HDBK-217 (National Academies Press)](https://www.nap.edu/read/18987/chapter/17)
- [NIST/SEMATECH e-Handbook — 8.1 (modele przyspieszenia)](https://itl.nist.gov/div898/handbook/apr/section1/apr1.htm)
- [15.07 Termika, płytka, EMI](../15-energoelektronika-zasilanie/07-termika-plytka-emi.md)
