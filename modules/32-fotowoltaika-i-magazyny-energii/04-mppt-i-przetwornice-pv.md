# 32.04 — Śledzenie punktu mocy maksymalnej (MPPT) i przetwornice PV

## Po co to jest

Moduł oddaje maksymalną moc tylko przy jednym napięciu, które zmienia się z nasłonecznieniem i temperaturą. Gdyby podłączyć go wprost do akumulatora 12 V lub sztywnego napięcia, przez większość czasu pracowałby daleko od MPP. Dlatego między modułami a odbiornikiem zawsze jest przetwornica sterowana algorytmem **MPPT**, który na bieżąco szuka napięcia mocy maksymalnej. Od jakości tego algorytmu zależy kilka procent energii rocznie — a przy częściowym zacienieniu nawet kilkadziesiąt.

## Teoria w pigułce

### Przetwornica jako „regulowane obciążenie”

Przetwornica DC/DC zmienia rezystancję widzianą przez moduł: dla przetwornicy podwyższającej w trybie ciągłym $R_{we} = R_{obc}(1 - D)^2$, obniżającej $R_{we} = R_{obc}/D^2$. Zmieniając współczynnik wypełnienia $D$, przesuwa się punkt pracy modułu wzdłuż charakterystyki ([15.02](../15-energoelektronika-zasilanie/02-przetwornica-buck.md), [15.03](../15-energoelektronika-zasilanie/03-boost-buck-boost-pompy.md)). W praktyce regulator często zadaje bezpośrednio napięcie wejściowe (pętla napięcia na kondensatorze wejściowym), a MPPT ustala jego wartość zadaną.

Konfiguracje: regulatory ładowania (buck do akumulatora), falowniki z jednym lub kilkoma wejściami MPPT (boost do wspólnej szyny DC, potem mostek), optymalizatory przy modułach.

### Algorytmy

- **Perturb & Observe (P&O)** — zmień napięcie o krok $\Delta V$; jeśli moc wzrosła, idź dalej w tym samym kierunku, jeśli spadła — zawróć. Prosty, ale w stanie ustalonym oscyluje wokół MPP (straty rosną z krokiem), a przy szybko rosnącym nasłonecznieniu może iść w złą stronę (moc rośnie z powodu słońca, nie kroku).
- **Inkrementalna konduktancja (IncCond)** — w MPP $dP/dV = 0$, czyli $dI/dV = -I/V$; porównanie przyrostu konduktancji z konduktancją chwilową mówi, po której stronie MPP jesteśmy. W teorii nie oscyluje w stanie ustalonym, w praktyce szum pomiaru wymaga progu.
- **Zmienny krok** — duży krok daleko od MPP, mały blisko (np. proporcjonalny do $\lvert dP/dV\rvert$).
- **Ułamek napięcia otwartego obwodu** — $V_{mp} \approx 0\text{,}76{-}0\text{,}82\,V_{oc}$; okresowe odłączenie i pomiar $V_{oc}$. Proste, niedokładne, traci energię na pomiary.
- **Globalne MPPT** — okresowe przemiatanie całej charakterystyki (np. co kilka–kilkanaście minut) w poszukiwaniu najwyższego maksimum przy zacienieniu ([03](03-moduly-lancuchy-i-zacienienie.md)).

### Miary

- **Sprawność śledzenia** (statyczna i dynamiczna) — energia pobrana / energia dostępna w MPP; normy (EN 50530) definiują profile testowe z rampami nasłonecznienia.
- **Sprawność przetwarzania** — moc wyjściowa / moc wejściowa przetwornicy; całkowita sprawność to iloczyn obu. Sprawność europejska $\eta_{EU}$ waży sprawności przy różnych obciążeniach zgodnie z typowym klimatem.

### Dobór okresu i kroku

Okres MPPT musi być dłuższy niż czas ustalania przetwornicy i pomiaru (inaczej algorytm reaguje na stany przejściowe), a krok — kompromisem między oscylacjami w stanie ustalonym a szybkością reakcji na zmiany.

## Przykład rozwiązany

Moduł 400 Wp z [02](02-ogniwo-fotowoltaiczne.md), okres MPPT 0,1 s, profil 30 s: 1000 W/m², szybka rampa w dół (chmura, −200 W/m² na sekundę) do 400 W/m², po 7 s rampa w górę z powrotem do 1000 W/m².

| Algorytm | Sprawność śledzenia | Stan ustalony | Podczas ramp |
|---|---|---|---|
| P&O, krok 0,3 V | 97,35% | 99,95% | 93,91% |
| P&O, krok 1,0 V | 99,19% | 99,46% | 97,99% |
| IncCond, krok 0,3 V | 97,53% | 99,95% | 94,34% |

Mały krok daje świetny stan ustalony, ale w czasie szybkich ramp traci ok. 6% energii (algorytm nie nadąża i myli kierunek); duży krok lepiej śledzi zmiany kosztem stałych oscylacji. Stąd algorytmy ze zmiennym krokiem.

## Typowe pułapki

- **Okres MPPT krótszy niż czas ustalania przetwornicy** — algorytm ocenia moc w stanie przejściowym i błądzi.
- **Szum pomiaru prądu i napięcia** porównywalny z przyrostem mocy od kroku — przypadkowe decyzje; potrzebne uśrednianie i odpowiednia rozdzielczość ADC.
- **Utknięcie w maksimum lokalnym** przy zacienieniu — bez okresowego przemiatania strata może wynosić dziesiątki procent.
- **Ograniczenia przetwornicy** — przy napięciu poza zakresem przetwornicy (np. zimą za wysokie, latem za niskie) MPPT nie może osiągnąć MPP.
- **Regulator PWM zamiast MPPT** w małych instalacjach z akumulatorem — moduł pracuje przy napięciu akumulatora, a nie w MPP (strata 20–30% przy modułach „60-ogniwowych” i akumulatorze 12 V).

## Ćwiczenie komputerowe

Porównanie algorytmów P&O i inkrementalnej konduktancji na modelu modułu przy szybkich zmianach nasłonecznienia:

```python
import numpy as np
from scipy.special import lambertw

q, k = 1.602176634e-19, 1.380649e-23
Ns, n, Rs, Rsh, Isc_ref, Voc_ref = 54, 1.05, 0.20, 300.0, 13.9, 37.3
a = n*Ns*k*298.15/q
I0 = Isc_ref/(np.exp(Voc_ref/a) - 1)
def prad(V, G):
    Iph = Isc_ref*G/1000
    x = Rsh*Rs*I0/(a*(Rs + Rsh))*np.exp(Rsh*(Rs*Iph + Rs*I0 + V)/(a*(Rs + Rsh)))
    return max((Rsh*(Iph + I0) - V)/(Rs + Rsh) - a/Rs*np.real(lambertw(x)), 0.0)
Vgrid = np.linspace(0, 38, 1901)
def pmpp(G):
    return max(V*prad(V, G) for V in Vgrid[::5])
# Profil nasłonecznienia, krok MPPT 0,1 s: 1000 W/m², szybka rampa w dół (chmura, −200 W/m² na s), 400 W/m²,
# szybka rampa w górę, 1000 W/m²
dt = 0.1
t = np.arange(0, 30, dt)
G = np.piecewise(t, [t < 10, (t >= 10) & (t < 13), (t >= 13) & (t < 20), (t >= 20) & (t < 23), t >= 23],
                 [1000, lambda x: 1000 - 200*(x - 10), 400, lambda x: 400 + 200*(x - 20), 1000])
P_dost = np.array([pmpp(g) for g in G])
def po(dV=0.3):
    V, P_prev, kier = 30.0, 0.0, 1
    out = []
    for g in G:
        P = V*prad(V, g)
        if P < P_prev:
            kier = -kier                                   # moc spadła -> zmiana kierunku
        P_prev = P
        out.append(P)
        V += kier*dV
    return np.array(out)
def inccond(dV=0.3, eps=0.02):
    V, V_prev, I_prev = 30.0, 29.7, prad(29.7, G[0])
    out = []
    for g in G:
        I = prad(V, g)
        out.append(V*I)
        dVm, dI = V - V_prev, I - I_prev
        V_prev, I_prev = V, I
        if abs(dVm) < 1e-9:
            krok = 0 if abs(dI) < 1e-3 else (dV if dI > 0 else -dV)
        else:
            s = dI/dVm + I/V                               # dP/dV / V: zero w MPP
            krok = 0 if abs(s) < eps else (dV if s > 0 else -dV)
        V += krok if krok != 0 else 0.0
        if krok == 0:                                      # w MPP: utrzymaj, ale „trąć” co jakiś czas, by wykryć zmiany
            V_prev = V - 1e-6
    return np.array(out)
for nazwa, P in [("P&O, krok 0,3 V", po(0.3)), ("P&O, krok 1,0 V", po(1.0)), ("IncCond, krok 0,3 V", inccond(0.3))]:
    eta = P.sum()/P_dost.sum()
    eta_stale = P[t < 10][20:].sum()/P_dost[t < 10][20:].sum()
    r = ((t >= 10) & (t < 13)) | ((t >= 20) & (t < 23))
    eta_rampa = P[r].sum()/P_dost[r].sum()
    print(f"{nazwa:22s}: sprawność śledzenia {eta*100:6.2f} % (stan ustalony {eta_stale*100:6.2f} %, rampy {eta_rampa*100:6.2f} %)")
```

Rozszerzenia: dodaj P&O ze zmiennym krokiem (proporcjonalnym do $\lvert\Delta P/\Delta V\rvert$) i porównaj; dodaj szum pomiaru 0,5% i zobacz, jak zmienia się sprawność; zamodeluj moduł częściowo zacieniony z [03](03-moduly-lancuchy-i-zacienienie.md) i zaimplementuj przemiatanie globalne co 60 s.

## Zadania

1. Przetwornica podwyższająca pracuje z obciążeniem 50 Ω. Przy jakim $D$ moduł zobaczy 8 Ω?
2. Dlaczego P&O może przy rosnącym nasłonecznieniu oddalać się od MPP?
3. Jaki warunek na $dI/dV$ spełnia punkt mocy maksymalnej?
4. Moduł ma $V_{oc} = 37$ V. Jakie napięcie pracy da metoda ułamkowa ze współczynnikiem 0,8?
5. Sprawność śledzenia 99,5% i sprawność przetwornicy 97,5%. Ile wynosi sprawność całkowita?

<details>
<summary>Odpowiedzi</summary>

1. $8 = 50(1 - D)^2$ → $1 - D = 0\text{,}4$ → $D = 0\text{,}6$
2. Moc rośnie z powodu słońca niezależnie od kierunku kroku; algorytm interpretuje to jako „dobry kierunek” i kontynuuje, nawet jeśli oddala się od MPP — błąd ujawnia się dopiero, gdy nasłonecznienie przestaje rosnąć
3. $dI/dV = -I/V$ (bo $dP/dV = I + V\,dI/dV = 0$)
4. 29,6 V
5. $0\text{,}995\cdot 0\text{,}975 \approx 0\text{,}970$ — 97,0%
</details>

## Źródła

- [PVEducation — Maximum power point tracking](https://pveducation.org/pvcdrom/welcome-to-pvcdrom)
- [A. Smets i in. — Solar Energy (TU Delft, PDF)](https://courses.edx.org/c4x/DelftX/ET.3034TU/asset/solar_energy_v1.1.pdf) — elektronika systemów PV
- [15.03 Przetwornice boost, buck-boost i pompy ładunku](../15-energoelektronika-zasilanie/03-boost-buck-boost-pompy.md)
- [15.06 Sterowanie i kompensacja przetwornic](../15-energoelektronika-zasilanie/06-sterowanie-i-kompensacja.md)
