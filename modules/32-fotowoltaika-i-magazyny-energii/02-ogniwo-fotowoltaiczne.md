# 32.02 — Ogniwo fotowoltaiczne: model jednodiodowy, temperatura, sprawność

## Po co to jest

Ogniwo fotowoltaiczne to oświetlone złącze p-n: fotony generują pary elektron–dziura, a pole złącza je rozdziela. Z punktu widzenia elektronika to źródło prądowe równoległe z diodą i rezystancjami. Zrozumienie tego modelu pozwala przewidzieć, jak moduł zachowa się przy zmianie nasłonecznienia, temperatury i obciążenia — a to podstawa doboru falownika, MPPT i diagnostyki instalacji.

## Teoria w pigułce

### Fizyka w skrócie

- Foton o energii większej od przerwy energetycznej $E_g$ (krzem: 1,12 eV, czyli $\lambda < 1\text{,}1\,\mu\text{m}$) generuje parę nośników; nadmiar energii zamienia się w ciepło, fotony o zbyt małej energii nie są pochłaniane. Stąd teoretyczna granica sprawności pojedynczego złącza (Shockley–Queisser) ok. 33% dla optymalnej przerwy, ok. 29–30% dla krzemu.
- Rekombinacja w objętości, na powierzchniach i kontaktach zmniejsza napięcie; technologie PERC, TOPCon i heterozłączowe (HJT) ograniczają rekombinację powierzchniową — dzisiejsze moduły krzemowe mają sprawność ok. 21–24%.
- Ogniwa tandemowe (np. perowskit na krzemie) przekraczają granicę pojedynczego złącza ([22](../22-optoelektronika-fotonika/)).

### Model jednodiodowy

$$I = I_{ph} - I_0\left[\exp\!\left(\frac{V + I R_s}{n N_s V_T}\right) - 1\right] - \frac{V + I R_s}{R_{sh}}$$

- $I_{ph}$ — fotoprąd, proporcjonalny do natężenia promieniowania ($\approx I_{sc}$),
- $I_0$ — prąd nasycenia diody (silnie rośnie z temperaturą: $I_0 \propto T^3 e^{-E_g/kT}$),
- $n$ — współczynnik idealności (1–2), $N_s$ — liczba ogniw w szeregu, $V_T = kT/q$,
- $R_s$ — rezystancja szeregowa (metalizacja, kontakty), $R_{sh}$ — równoległa (upływności, defekty).

Równanie jest uwikłane; rozwiązuje się je numerycznie lub jawnie przez funkcję W Lamberta.

### Parametry

- **Prąd zwarcia** $I_{sc}$, **napięcie obwodu otwartego** $V_{oc} \approx nN_sV_T\ln(I_{sc}/I_0)$ — rośnie logarytmicznie z natężeniem promieniowania.
- **Punkt mocy maksymalnej** (MPP): $V_{mp}$, $I_{mp}$, $P_{mp}$; **współczynnik wypełnienia** $FF = P_{mp}/(V_{oc}I_{sc})$ (dobre moduły krzemowe: 0,78–0,83).
- **Sprawność** $\eta = P_{mp}/(G\cdot A)$.
- **Współczynniki temperaturowe** (krzem): $V_{oc}$ ok. −0,25…−0,30%/K, $P_{mp}$ ok. −0,30…−0,40%/K, $I_{sc}$ ok. +0,05%/K. Moduł w słońcu jest o 20–35 K cieplejszy od otoczenia: $T_c \approx T_a + \frac{NOCT - 20}{800}G$ (NOCT ok. 42–45 °C).
- Przy małym natężeniu (zachmurzenie) sprawność zwykle spada nieznacznie, a przy bardzo małym — wyraźniej przez $R_{sh}$.

### Pomiar charakterystyki

Obciążenie elektroniczne lub kondensator ładowany przez moduł (szybki przebieg I–U), pomiar natężenia promieniowania czujnikiem referencyjnym i temperatury z tyłu modułu; przeliczenie do STC. Elektroluminescencja (zasilenie modułu prądem w kierunku przewodzenia i fotografia w podczerwieni) ujawnia pęknięcia ogniw.

## Przykład rozwiązany

Moduł ok. 400 Wp (54 ogniwa zastępcze w szeregu, $n = 1\text{,}05$, $R_s = 0\text{,}20$ Ω, $R_{sh} = 300$ Ω, $I_{sc} = 13\text{,}9$ A, $V_{oc} = 37\text{,}3$ V w STC, powierzchnia 1,95 m²):

| Warunki | $V_{oc}$ | $I_{sc}$ | MPP | $P_{mp}$ | FF | Sprawność |
|---|---|---|---|---|---|---|
| 1000 W/m², 25 °C | 37,28 V | 13,89 A | 30,29 V × 13,11 A | 397,0 W | 0,767 | 20,3% |
| 1000 W/m², 65 °C | 33,18 V | 14,17 A | 26,05 V × 13,16 A | 342,8 W | 0,729 | 17,6% |
| 800 W/m², 45 °C | 34,89 V | 11,22 A | 28,30 V × 10,51 A | 297,5 W | 0,760 | 19,0% |
| 500 W/m², 25 °C | 36,26 V | 6,95 A | 30,50 V × 6,52 A | 199,0 W | 0,790 | 20,4% |
| 200 W/m², 25 °C | 34,89 V | 2,78 A | 29,89 V × 2,56 A | 76,4 W | 0,788 | 19,6% |

Współczynniki temperaturowe z modelu: $V_{oc}$ −0,275%/K, $P_{mp}$ −0,342%/K. Przy 25 °C otoczenia i 1000 W/m² ogniwo (NOCT 43 °C) ma 53,8 °C i moduł daje 358 W zamiast 397 W; w chłodny wiosenny dzień (5 °C, 600 W/m²) ogniwo ma 22,2 °C i moduł daje 242 W.

## Typowe pułapki

- **Traktowanie modułu jak źródła napięciowego** — to źródło prądowe przy napięciach poniżej MPP; zwarcie modułu jest dla niego bezpieczne, przerwa łuku DC już nie.
- **Dobór napięcia łańcucha z $V_{oc}$ w STC** — mrozem $V_{oc}$ rośnie o kilkanaście procent i może przekroczyć napięcie dopuszczalne falownika ([03](03-moduly-lancuchy-i-zacienienie.md)).
- **Pomiar w zmiennym nasłonecznieniu bez czujnika referencyjnego** — przejście chmury w czasie pomiaru zniekształca charakterystykę.
- **Pomijanie $R_s$ przy dużych prądach** — moduły z dużymi ogniwami mają prąd 13–18 A i straty na złączach oraz przewodach rosną z kwadratem prądu.

## Ćwiczenie komputerowe

Model jednodiodowy rozwiązany funkcją W Lamberta, parametry modułu przy różnym nasłonecznieniu i temperaturze, współczynniki temperaturowe i temperatura ogniwa z NOCT:

```python
import numpy as np
from scipy.special import lambertw

q, k = 1.602176634e-19, 1.380649e-23
def iv(V, Iph, I0, Rs, Rsh, nNsVt):
    """Model jednodiodowy, rozwiązanie jawne przez funkcję W Lamberta."""
    a = nNsVt
    x = Rsh*Rs*I0/(a*(Rs + Rsh)) * np.exp(Rsh*(Rs*Iph + Rs*I0 + V)/(a*(Rs + Rsh)))
    return (Rsh*(Iph + I0) - V)/(Rs + Rsh) - a/Rs*np.real(lambertw(x))
# Moduł 400 Wp (54 ogniwa połówkowe w szeregu, dwie połówki równolegle — modelujemy jako 54 ogniwa zastępcze)
Ns, n = 54, 1.05
Isc_ref, Voc_ref = 13.9, 37.3
Rs, Rsh = 0.20, 300.0
def parametry(G, T_c):
    T = T_c + 273.15
    Vt = k*T/q
    a = n*Ns*Vt
    Iph = Isc_ref*G/1000*(1 + 0.0005*(T_c - 25))          # współczynnik temperaturowy prądu +0,05 %/K
    # I0 z Voc w STC, potem zależność I0 ~ T³·exp(−Eg/kT)
    a_ref = n*Ns*k*298.15/q
    I0_ref = Isc_ref/(np.exp(Voc_ref/a_ref) - 1)
    Eg = 1.12*q
    I0 = I0_ref*(T/298.15)**3*np.exp(Eg/k*(1/298.15 - 1/T))
    return Iph, I0, a
def charakterystyka(G, T_c):
    Iph, I0, a = parametry(G, T_c)
    V = np.linspace(0, 45, 4501)
    I = iv(V, Iph, I0, Rs, Rsh, a)
    m = I >= 0
    V, I = V[m], I[m]
    P = V*I
    i = np.argmax(P)
    return dict(Voc=V[-1], Isc=I[0], Vmp=V[i], Imp=I[i], Pmp=P[i], FF=P[i]/(V[-1]*I[0]))
A = 1.722*1.134                                            # powierzchnia modułu [m²]
for G, T in [(1000, 25), (1000, 65), (800, 45), (500, 25), (200, 25)]:
    c = charakterystyka(G, T)
    print(f"G = {G:4d} W/m², T = {T:2d} °C: Voc {c['Voc']:5.2f} V, Isc {c['Isc']:5.2f} A, "
          f"MPP {c['Vmp']:5.2f} V × {c['Imp']:5.2f} A = {c['Pmp']:5.1f} W, FF {c['FF']:.3f}, sprawność {c['Pmp']/(G*A)*100:4.1f} %")
c25, c65 = charakterystyka(1000, 25), charakterystyka(1000, 65)
print(f"współczynniki temperaturowe: Voc {(c65['Voc']/c25['Voc'] - 1)/40*100:.3f} %/K, Pmp {(c65['Pmp']/c25['Pmp'] - 1)/40*100:.3f} %/K")
# Temperatura ogniwa z NOCT: T_c = T_a + (NOCT − 20)/800 · G
NOCT = 43
for Ta, G in [(25, 1000), (5, 600), (32, 900)]:
    Tc = Ta + (NOCT - 20)/800*G
    print(f"otoczenie {Ta} °C, {G} W/m² -> ogniwo {Tc:.1f} °C, moc {charakterystyka(G, Tc)['Pmp']:.0f} W")
```

Rozszerzenia: dopasuj parametry modelu ($I_0$, $n$, $R_s$, $R_{sh}$) do zmierzonej charakterystyki metodą najmniejszych kwadratów (scipy.optimize.least_squares); porównaj z funkcjami `pvlib.pvsystem.singlediode` i `calcparams_desoto`; zbadaj wpływ $R_s$ = 0,1–0,6 Ω na FF.

## Zadania

1. Moduł ma $V_{oc} = 40$ V, $I_{sc} = 11$ A i $P_{mp} = 350$ W. Ile wynosi FF?
2. O ile procent spadnie moc modułu o współczynniku −0,35%/K, gdy ogniwo nagrzeje się z 25 °C do 60 °C?
3. Dlaczego $V_{oc}$ rośnie tylko logarytmicznie z natężeniem promieniowania, a $I_{sc}$ liniowo?
4. Oblicz temperaturę ogniwa dla NOCT = 45 °C, otoczenia 30 °C i 900 W/m².
5. Jaki wpływ na charakterystykę mają mała $R_{sh}$ i duża $R_s$?

<details>
<summary>Odpowiedzi</summary>

1. $FF = 350/(40\cdot 11) \approx 0\text{,}795$
2. $35\cdot 0\text{,}35 = 12\text{,}25\%$
3. $I_{sc} \approx I_{ph}$ jest proporcjonalny do liczby fotonów; $V_{oc} = nN_sV_T\ln(I_{ph}/I_0 + 1)$ — zależy od logarytmu fotoprądu
4. $T_c = 30 + (45 - 20)/800\cdot 900 \approx 58\text{,}1$ °C
5. Mała $R_{sh}$ pochyla charakterystykę w obszarze małych napięć (prąd spada wraz z napięciem) i obniża sprawność przy słabym oświetleniu; duża $R_s$ pochyla charakterystykę przy napięciach bliskich $V_{oc}$ — obie zmniejszają FF
</details>

## Źródła

- [PVEducation — Solar cell operation, IV curve, fill factor](https://pveducation.org/pvcdrom/welcome-to-pvcdrom)
- [pvlib python — Single diode models](https://pvlib-python.readthedocs.io/en/stable/user_guide/modeling_topics/singlediode.html)
- [A. Smets i in. — Solar Energy (TU Delft, PDF)](https://courses.edx.org/c4x/DelftX/ET.3034TU/asset/solar_energy_v1.1.pdf)
- [03.01 Złącze p-n](../03-przyrzady-polprzewodnikowe/01-zlacze-pn.md) i [22.04 Fotodetektory](../22-optoelektronika-fotonika/04-fotodetektory.md)
