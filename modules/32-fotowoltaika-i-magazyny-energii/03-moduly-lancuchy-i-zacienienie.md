# 32.03 — Moduły, łańcuchy i zacienienie

## Po co to jest

Pojedyncze ogniwo daje ok. 0,6–0,7 V, więc łączy się je szeregowo w moduły, a moduły w łańcuchy (*stringi*) o napięciu setek woltów. Połączenie szeregowe ma jednak słabość: najsłabsze ogniwo ogranicza prąd całego łańcucha. Liść, komin czy pas śniegu na jednym ogniwie potrafi zmniejszyć moc modułu o jedną trzecią, a bez zabezpieczeń — przegrzać ogniwo. Ten temat pokazuje, jak działają diody bocznikujące, skąd biorą się wielokrotne maksima mocy i jak dobrać liczbę modułów w łańcuchu do falownika.

## Teoria w pigułce

### Połączenia

- **Szeregowo**: napięcia się sumują, prąd jest wspólny — ogniwo o mniejszym fotoprądzie wymusza pracę pozostałych przy swoim prądzie albo samo przechodzi w polaryzację zaporową.
- **Równolegle**: prądy się sumują, napięcie wspólne — mniej wrażliwe na zacienienie, ale wymaga zabezpieczenia przed prądem wstecznym (bezpieczniki łańcuchowe przy wielu łańcuchach równoległych).
- Typowy moduł: 108–144 ogniwa połówkowe w układzie dwóch połówek równoległych po 54–72 ogniwa, podzielony na 3 podłańcuchy z **diodami bocznikującymi** w puszce przyłączeniowej.

### Zacienienie i gorące punkty

- Zacienione ogniwo przy prądzie łańcucha większym od swojego fotoprądu jest polaryzowane zaporowo napięciem pozostałych ogniw podłańcucha i **rozprasza moc** (gorący punkt — *hot spot*), co może uszkodzić folię EVA, szkło, a nawet spowodować pożar.
- **Dioda bocznikująca** (Schottky'ego lub aktywna z MOSFET) przewodzi, gdy napięcie podłańcucha staje się ujemne — ogranicza napięcie zaporowe do kilkunastu woltów i przepuszcza prąd łańcucha obok zacienionego fragmentu.
- Charakterystyka P–U modułu lub łańcucha z częściowym zacienieniem ma **kilka maksimów lokalnych** — prosty algorytm MPPT może utknąć w niewłaściwym ([04](04-mppt-i-przetwornice-pv.md)).
- Moduły z ogniwami połówkowymi i układem „górna–dolna połowa” lepiej znoszą zacienienie poziome (np. pas śniegu u dołu).

### Elektronika na poziomie modułu (MLPE)

- **Optymalizatory mocy** — przetwornica DC/DC przy każdym module z własnym MPPT; łańcuch pracuje przy prądzie wspólnym, a każdy moduł w swoim MPP. Umożliwiają też szybkie wyłączenie napięcia na dachu (*rapid shutdown*).
- **Mikrofalowniki** — falownik przy każdym module (lub parze modułów), wyjście AC.
- Opłacają się przy złożonym zacienieniu i dachach o wielu orientacjach; przy jednolitym dachu bez cieni zysk energii jest mały.

### Dobór łańcucha do falownika

1. **Maksymalne napięcie**: $N\cdot V_{oc}(T_{min}) \le U_{DC,max}$ falownika, gdzie $V_{oc}(T) = V_{oc,STC}[1 + \beta_{V_{oc}}(T - 25\,°\text{C})]$, a $T_{min}$ — najniższa temperatura w miejscu instalacji (w Polsce przyjmuje się −20…−25 °C).
2. **Dolna granica MPPT**: $N\cdot V_{mp}(T_{max}) \ge U_{MPPT,min}$ (gorący moduł latem, 65–75 °C).
3. **Górna granica MPPT**: $N\cdot V_{mp}(T_{min}) \le U_{MPPT,max}$, by nie tracić energii zimą.
4. **Prąd**: $I_{sc}$ łańcucha (z zapasem na wzrost temperaturowy i albedo) poniżej maksymalnego prądu wejścia MPPT.
5. **Stosunek DC/AC** — moc modułów zwykle 1,1–1,3 mocy falownika; przycinanie (*clipping*) w rzadkie słoneczne południa kosztuje mało energii, a falownik pracuje częściej z wysoką sprawnością.

### Bezpieczeństwo DC

Napięcie łańcucha istnieje zawsze, gdy świeci, i nie da się go wyłączyć wyłącznikiem po stronie AC. Łuk DC nie gaśnie sam jak łuk AC przy przejściu przez zero — złącza muszą być tej samej marki i poprawnie zaciśnięte; falowniki mają detekcję łuku (AFCI) i monitoring rezystancji izolacji.

## Przykład rozwiązany

Moduł z 3 podłańcuchami po 18 ogniw zastępczych i diodami bocznikującymi (spadek 0,4 V):

| Stan | Moc maksymalna | Maksima lokalne |
|---|---|---|
| bez zacienienia | 396,5 W przy 30,2 V | jedno |
| jedno ogniwo zacienione w 75% | 259,1 W przy 19,8 V | 259 W @ 19,8 V i 132 W @ 28,2 V |
| dwa ogniwa w różnych podłańcuchach (75%) | 121,7 W przy 9,3 V | 122 W @ 9,3 V i 121 W @ 35,5 V |

Jedno zacienione ogniwo „wyłącza” podłańcuch (dioda bocznikuje 1/3 modułu) — zostaje ok. 2/3 mocy. Drugie maksimum (132 W przy wyższym napięciu) odpowiada pracy całego modułu przy prądzie ograniczonym przez zacienione ogniwo. Bez diody bocznikującej zacienione ogniwo przy prądzie łańcucha 12 A dochodzi do napięcia przebicia (ok. −12 V) i rozprasza ok. 145 W na powierzchni kilkuset cm² — gorący punkt.

Dobór łańcucha: moduł $V_{oc}$ = 37,3 V, $V_{mp}$ = 30,3 V, współczynniki −0,27%/K ($V_{oc}$) i −0,34%/K ($V_{mp}$); falownik 1000 V, MPPT 200–850 V. Przy −20 °C $V_{oc}$ = 41,83 V → maksymalnie 23 moduły; przy 70 °C $V_{mp}$ = 25,66 V → co najmniej 8 modułów; górna granica MPPT zimą pozwala na 24. Łańcuch może więc mieć od 8 do 23 modułów.

## Typowe pułapki

- **Liczenie maksymalnego napięcia z $V_{oc}$ w STC** — mroźny, słoneczny poranek przekracza napięcie falownika i go uszkadza.
- **Łańcuchy o różnej liczbie modułów na jednym wejściu MPPT** — wspólne napięcie odbiega od MPP każdego z nich.
- **Moduły o różnych orientacjach w jednym łańcuchu** — prąd ogranicza moduł najsłabiej oświetlony.
- **Ignorowanie zacienienia porannego i wieczornego** — antena czy komin rzuca długi cień właśnie wtedy, gdy instalacja wschód–zachód produkuje najwięcej.
- **Mieszanie złączy różnych producentów** — przegrzewanie i łuk DC na złączu.

## Ćwiczenie komputerowe

Charakterystyka modułu z zacienionymi ogniwami i diodami bocznikującymi, maksima lokalne, gorący punkt i dobór liczby modułów w łańcuchu:

```python
import numpy as np
from scipy.signal import find_peaks

q, k = 1.602176634e-19, 1.380649e-23
Vt = k*298.15/q
# Ogniwo (połówkowe ogniwa modułu traktujemy zastępczo jak pełne): Isc 13,9 A, Voc 0,69 V
Isc, Voc_c, n, Rs_c, Rsh_c = 13.9, 0.69, 1.05, 0.0037, 5.6
I0 = Isc/(np.exp(Voc_c/(n*Vt)) - 1)
_Vs = np.linspace(-12.0, 0.75, 20001)
_cache = {}
def v_ogniwa(I, Iph):
    """Napięcie ogniwa przy zadanym prądzie (interpolacja odwrotnej charakterystyki); przebicie wsteczne ok. −12 V."""
    if Iph not in _cache:
        Ic = Iph - I0*(np.exp(_Vs/(n*Vt)) - 1) - _Vs/Rsh_c          # prąd w funkcji napięcia złącza
        _cache[Iph] = (Ic[::-1], _Vs[::-1])
    Ic, Vj = _cache[Iph]
    return np.interp(I, Ic, Vj) - I*Rs_c
def podlancuch(I, Iph_list):
    """20 ogniw w szeregu z diodą bocznikującą (spadek 0,4 V)."""
    V = sum(v_ogniwa(I, Iph) for Iph in Iph_list)
    return max(V, -0.4)
def modul(I, zacienienie):
    """3 podłańcuchy po 18 ogniw; zacienienie: dict {(podłańcuch, ogniwo): ułamek światła}."""
    V = 0
    for s in range(3):
        Iph = [Isc*zacienienie.get((s, c), 1.0) for c in range(18)]
        V += podlancuch(I, Iph)
    return V
def krzywa(zac):
    I = np.linspace(0, Isc*0.999, 400)
    V = np.array([modul(i, zac) for i in I])
    P = V*I
    return I, V, P
for opis, zac in [("bez zacienienia", {}), ("jedno ogniwo zacienione w 75 %", {(0, 5): 0.25}),
                  ("dwa ogniwa w różnych podłańcuchach (75 %)", {(0, 5): 0.25, (1, 5): 0.25})]:
    I, V, P = krzywa(zac)
    i = np.argmax(P)
    srt = np.argsort(V); Vs, Ps = V[srt], P[srt]
    piki, _ = find_peaks(Ps, prominence=2)                 # lokalne maksima krzywej P(V)
    print(f"{opis:44s}: Pmax {P[i]:5.1f} W przy {V[i]:5.1f} V; lokalne maksima: "
          + ", ".join(f"{Ps[j]:.0f} W @ {Vs[j]:.1f} V" for j in piki))
# Moc tracona w zacienionym ogniwie bez diody bocznikującej (prąd łańcucha wymusza pracę wsteczną)
I_lan = 12.0
v = v_ogniwa(I_lan, Isc*0.25)
print(f"zacienione ogniwo przy prądzie {I_lan} A (bez diody): napięcie {v:.1f} V, rozpraszana moc {-v*I_lan:.0f} W (gorący punkt)")

# Dobór łańcucha do falownika: Vmax 1000 V, zakres MPPT 200–850 V
Voc_stc, Vmp_stc, beta_voc, beta_vmp = 37.3, 30.3, -0.0027, -0.0034
T_min, T_max_ogn = -20, 70
Voc_zima = Voc_stc*(1 + beta_voc*(T_min - 25))
Vmp_lato = Vmp_stc*(1 + beta_vmp*(T_max_ogn - 25))
n_max = int(1000 // Voc_zima)
n_min = int(np.ceil(200 / Vmp_lato))
n_mppt = int(850 // (Vmp_stc*(1 + beta_vmp*(T_min - 25))))
print(f"Voc przy −20 °C: {Voc_zima:.2f} V -> maks. {n_max} modułów (1000 V); Vmp przy 70 °C: {Vmp_lato:.2f} V -> min. {n_min} modułów")
print(f"górna granica MPPT (Vmp zimą ≤ 850 V): maks. {n_mppt} modułów -> łańcuch od {n_min} do {min(n_max, n_mppt)} modułów")
```

Rozszerzenia: zbuduj łańcuch z 10 modułów, z których dwa są zacienione, i znajdź globalne maksimum; porównaj energię dobową łańcucha z optymalizatorami (każdy moduł w swoim MPP) i bez nich dla przesuwającego się cienia; dodaj zależność napięcia przebicia ogniw od temperatury.

## Zadania

1. Moduł ma 3 diody bocznikujące. Ile mocy (w przybliżeniu) zostaje po całkowitym zacienieniu jednego ogniwa?
2. Moduł: $V_{oc} = 49\text{,}5$ V, $\beta = -0\text{,}28\%/\text{K}$. Ile modułów zmieści się w łańcuchu dla falownika 1100 V przy −25 °C?
3. Dlaczego zacienione ogniwo bez diody bocznikującej się grzeje, choć nie dociera do niego światło?
4. Kiedy optymalizatory mocy dają wyraźny zysk energii, a kiedy prawie żaden?
5. Co oznacza stosunek DC/AC równy 1,25 i dlaczego się go stosuje?

<details>
<summary>Odpowiedzi</summary>

1. Ok. 2/3 mocy (jeden z trzech podłańcuchów jest zbocznikowany)
2. $V_{oc}(-25\,°\text{C}) = 49\text{,}5\cdot(1 + 0\text{,}0028\cdot 50) = 56\text{,}43$ V; $1100/56\text{,}43 = 19\text{,}5$ → 19 modułów
3. Prąd łańcucha (wymuszony przez pozostałe ogniwa) płynie przez nie w kierunku, który przy braku fotoprądu wymaga polaryzacji zaporowej; napięcie zaporowe razy prąd to moc rozpraszana w ogniwie
4. Przy zacienieniu części modułów, różnych orientacjach lub niedopasowaniu modułów; przy jednolicie oświetlonym dachu bez cieni zysk to zwykle ułamki procenta–kilka procent, a dochodzą straty samych przetwornic
5. Moc modułów jest 1,25 razy większa od mocy falownika; falownik częściej pracuje z wysoką sprawnością i taniej uzyskuje się więcej energii, a obcinanie mocy w rzadkich szczytach kosztuje niewiele
</details>

## Źródła

- [PVEducation — Bypass diodes, mismatch, hot spots](https://pveducation.org/pvcdrom/welcome-to-pvcdrom)
- [A. Smets i in. — Solar Energy (TU Delft, PDF)](https://courses.edx.org/c4x/DelftX/ET.3034TU/asset/solar_energy_v1.1.pdf) — rozdział o modułach i projektowaniu systemu
- [pvlib python — Single diode models (praca w polaryzacji zaporowej)](https://pvlib-python.readthedocs.io/en/stable/user_guide/modeling_topics/singlediode.html)
