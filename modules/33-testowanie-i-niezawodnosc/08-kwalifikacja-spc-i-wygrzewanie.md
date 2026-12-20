# 33.08 — Kwalifikacja, statystyczna kontrola procesu i wygrzewanie

## Po co to jest

Projekt, który przeszedł badania na kilku prototypach, musi jeszcze udowodnić, że wytrzyma środowisko pracy (kwalifikacja), a produkcja musi utrzymać jego jakość przez lata w tysiącach egzemplarzy (statystyczna kontrola procesu). Czasem dodatkowo „wygrzewa się” wyroby, by odsiać słabe egzemplarze, zanim trafią do klienta. Ten temat łączy normy badań środowiskowych, wskaźniki zdolności procesu, karty kontrolne i rachunek opłacalności wygrzewania.

## Teoria w pigułce

### Kwalifikacja i badania środowiskowe

- **IEC 60068-2** — rodzina metod badań środowiskowych: zimno (A), suche gorąco (B), wilgotne gorąco stałe (Cab) i cykliczne (Db), zmiany temperatury (N), wibracje sinusoidalne (Fc) i losowe (Fh), udary (Ea), mgła solna (Ka), szczelność i inne. Profil badań wynika z warunków użytkowania (klasy środowiskowe IEC 60721-3) i wymagań klienta.
- **Układy scalone**: JEDEC **JESD47** (kwalifikacja dla zastosowań komercyjnych i przemysłowych) z metodami JESD22 (HTOL, THB/HAST, TC, HTSL, ESD, latch-up); w motoryzacji **AEC-Q100** (układy scalone, klasy temperaturowe Grade 0–3, np. Grade 1: −40…125 °C), **AEC-Q101** (elementy dyskretne), **AEC-Q200** (bierne), **AEC-Q104** (moduły wieloukładowe). Typowa liczność: 3 partie po 77 sztuk bez uszkodzeń dla testów długotrwałych.
- **Moduły i urządzenia**: normy branżowe (motoryzacja: ISO 16750-3/-4 i wymagania producentów, kolej: EN 50155, lotnictwo: DO-160, medycyna: IEC 60601), testy EMC i bezpieczeństwa elektrycznego.
- **Wilgotność i wrażliwość na lutowanie**: klasy MSL (J-STD-020/033) — elementy w plastikowych obudowach chłonią wilgoć i pękają przy lutowaniu („popcorning”), jeśli przekroczy się czas od otwarcia opakowania.

### Statystyczna kontrola procesu (SPC)

- **Wskaźniki zdolności**: $C_p = \frac{USL - LSL}{6\sigma}$ (czy rozrzut mieści się w tolerancji), $C_{pk} = \frac{\min(USL - \mu,\,\mu - LSL)}{3\sigma}$ (uwzględnia przesunięcie średniej). Wymagania: zwykle $C_{pk} \ge 1\text{,}33$ (ok. 63 ppm poza tolerancją przy wycentrowaniu), w motoryzacji dla cech krytycznych $\ge 1\text{,}67$.
- **Karty kontrolne Shewharta**: $\bar X$–R (podgrupy po kilka sztuk), $\bar X$–s, karty dla wartości indywidualnych, karty p i c (odsetek wadliwych, liczba defektów). Granice z rozrzutu procesu (nie z tolerancji!): dla $\bar X$–R z podgrupami po 5: $\bar{\bar X} \pm 0\text{,}577\bar R$, górna granica R: $2\text{,}114\bar R$.
- **Reguły wykrywania** (Western Electric/Nelson): punkt poza granicami, 7–9 punktów po jednej stronie linii centralnej, trend 6 punktów, dwa z trzech w strefie powyżej 2σ — sygnał przyczyny specjalnej, którą trzeba znaleźć i usunąć.
- Analiza systemu pomiarowego (**MSA**, gage R&R) — rozrzut przyrządu pomiarowego nie może „zjadać” tolerancji.

### Wygrzewanie (burn-in) i screening

- Praca egzemplarzy w podwyższonej temperaturze (często pod napięciem, czasem z cyklami) przez godziny–dni, by słabe egzemplarze uszkodziły się w fabryce, a nie u klienta — usuwa część populacji odpowiadającą za wczesne uszkodzenia ($\beta < 1$).
- Ma sens tylko przy znaczącej subpopulacji słabej; zużywa część życia dobrych egzemplarzy, kosztuje sprzęt, czas i energię. Wraz z poprawą procesów wiele branż zastąpiło stałe wygrzewanie wyrywkowym monitorowaniem i **ESS/HASS** (krótkie cykle termiczne i wibracje).
- Ocena: wykres Weibulla reklamacji z wczesnego okresu, model mieszaniny (słabe + mocne), przeliczenie czasu wygrzewania na czas użytkowania współczynnikiem przyspieszenia ([04](04-badania-przyspieszone-i-analiza-weibulla.md)).

## Przykład rozwiązany

Napięcie wyjściowe zasilacza 3,300 V ± 50 mV, 500 pomiarów: średnia 3310,2 mV, odchylenie 12,17 mV → $C_p = 1\text{,}37$, $C_{pk} = 1\text{,}09$ (proces przesunięty w górę), oczekiwane 534,5 ppm poza tolerancją. Karta $\bar X$ (podgrupy po 5): linia centralna 3310,1 mV, granice 3292,3–3327,9 mV; górna granica karty R 65,2 mV. Po przesunięciu średniej procesu o +15 mV pierwsza podgrupa poza granicami pojawia się w 4. próbce, a $C_{pk}$ spada do 0,69 — karta sygnalizuje problem, zanim wadliwość wzrośnie do procentów.

Wygrzewanie populacji z 2% słabych egzemplarzy (Weibull $\beta = 0\text{,}5$, $\eta = 2000$ h) i 98% dobrych (wykładniczy, MTTF 2 mln h), w 125 °C ze współczynnikiem przyspieszenia 78 względem 55 °C:

| Wygrzewanie | Równoważna praca | Odpada w fabryce | Uszkodzenia u klienta w 1. roku |
|---|---|---|---|
| brak | 0 h | 0,00% | 21 816 ppm |
| 24 h | 1872 h | 1,33% | 10 019 ppm |
| 48 h | 3744 h | 1,67% | 7857 ppm |
| 168 h | 13 104 h | 2,49% | 5198 ppm |

Doba wygrzewania usuwa większość słabych egzemplarzy i ponad dwukrotnie zmniejsza reklamacje w pierwszym roku; dalsze wydłużanie daje coraz mniej, a zużywa życie dobrych egzemplarzy — punkt optymalny wyznacza koszt wygrzewania wobec kosztu reklamacji.

## Typowe pułapki

- **Granice karty kontrolnej równe tolerancji** — karta przestaje wykrywać przesunięcia procesu, zanim wyroby wypadną z tolerancji.
- **$C_{pk}$ z kilkunastu pomiarów** — niepewność estymaty jest ogromna; potrzeba dziesiątek–setek pomiarów i stabilnego procesu.
- **Kwalifikacja na egzemplarzach z laboratorium**, nie z linii produkcyjnej — inny proces, inne wyniki.
- **Wygrzewanie w temperaturze uruchamiającej nowe mechanizmy** albo bez zasilania i obciążenia — nie odsiewa właściwych wad.
- **Zmiana dostawcy lub procesu bez ponownej kwalifikacji** (PCN — powiadomienie o zmianie produktu, JESD46) — klasyczna przyczyna nagłego wzrostu reklamacji.

## Ćwiczenie komputerowe

Wskaźniki zdolności procesu, karta kontrolna $\bar X$–R z wykrywaniem przesunięcia i rachunek wygrzewania dla populacji ze słabą subpopulacją:

```python
import numpy as np
from scipy import stats
rng = np.random.default_rng(8)

# --- Zdolność procesu: napięcie wyjściowe zasilacza 3,300 V ± 50 mV ---
LSL, USL = 3.250, 3.350
x = rng.normal(3.310, 0.012, 500)
mu, s = x.mean(), x.std(ddof=1)
Cp = (USL - LSL)/(6*s)
Cpk = min(USL - mu, mu - LSL)/(3*s)
ppm = (stats.norm.sf((USL - mu)/s) + stats.norm.cdf((LSL - mu)/s))*1e6
print(f"średnia {mu*1e3:.1f} mV, odchylenie {s*1e3:.2f} mV: Cp = {Cp:.2f}, Cpk = {Cpk:.2f}, oczekiwane {ppm:.1f} ppm poza tolerancją")
# Karta kontrolna X̄–R (podgrupy po 5): stałe A2 = 0,577, D3 = 0, D4 = 2,114
pod = x[:250].reshape(50, 5)
xbar, R = pod.mean(axis=1), np.ptp(pod, axis=1)
Xbb, Rb = xbar.mean(), R.mean()
UCL, LCL = Xbb + 0.577*Rb, Xbb - 0.577*Rb
print(f"karta X̄: linia centralna {Xbb*1e3:.1f} mV, granice {LCL*1e3:.1f}–{UCL*1e3:.1f} mV; karta R: górna granica {2.114*Rb*1e3:.1f} mV")
# Przesunięcie procesu o +15 mV: po ilu podgrupach karta je wykryje?
nowe = rng.normal(3.325, 0.012, (30, 5)).mean(axis=1)
poza = np.where((nowe > UCL) | (nowe < LCL))[0]
print(f"po przesunięciu średniej o +15 mV pierwsza podgrupa poza granicami: nr {poza[0] + 1 if len(poza) else 'brak'}; "
      f"Cpk spada do {min(USL - 3.325, 3.325 - LSL)/(3*0.012):.2f}")

# --- Wygrzewanie (burn-in): populacja ze słabą podgrupą (wczesne uszkodzenia) ---
# 2 % sztuk słabych (Weibull β = 0,5, η = 2000 h), reszta: β = 1, η = 2e6 h
p_slabe = 0.02
def F(t):
    return p_slabe*(1 - np.exp(-(t/2000)**0.5)) + (1 - p_slabe)*(1 - np.exp(-t/2e6))
AF = 78                                                    # 125 °C względem 55 °C, Ea = 0,7 eV (z tematu 04)
for t_bi in (0, 24, 48, 168):
    t_eq = t_bi*AF                                         # równoważny czas pracy w warunkach użytkowania
    odp = F(t_eq)
    F_rok = (F(t_eq + 8760) - F(t_eq))/(1 - F(t_eq))
    print(f"wygrzewanie {t_bi:3d} h w 125 °C (≈ {t_eq:5.0f} h pracy): odpada {odp*100:5.2f} % sztuk, "
          f"uszkodzenia u klienta w 1. roku {F_rok*1e6:6.0f} ppm")
```

Rozszerzenia: zaimplementuj reguły Western Electric i sprawdź, która pierwsza wykrywa przesunięcie o 0,5σ; policz przedział ufności dla $C_{pk}$ (metoda Bissella) dla 30 i 500 pomiarów; dodaj koszt wygrzewania na godzinę i koszt reklamacji i znajdź optymalny czas wygrzewania.

## Zadania

1. Tolerancja 10 ± 0,3, $\mu = 10\text{,}1$, $\sigma = 0\text{,}05$. Oblicz $C_p$ i $C_{pk}$.
2. Dlaczego granic karty kontrolnej nie ustala się z tolerancji?
3. Co oznacza klasa AEC-Q100 Grade 1?
4. Kiedy wygrzewanie ma sens, a kiedy jest stratą?
5. Co to jest MSL i dlaczego ma znaczenie przy montażu?

<details>
<summary>Odpowiedzi</summary>

1. $C_p = 0\text{,}6/0\text{,}3 = 2\text{,}0$; $C_{pk} = \min(0\text{,}2;\,0\text{,}4)/0\text{,}15 \approx 1\text{,}33$
2. Karta ma wykrywać zmiany procesu (przyczyny specjalne) względem jego naturalnego rozrzutu; granice z tolerancji są zwykle znacznie szersze i sygnalizowałyby problem dopiero, gdy wyroby już wypadają poza specyfikację
3. Kwalifikacja układu do pracy w temperaturze otoczenia od −40 do 125 °C (typowo komora silnika poza najgorętszymi miejscami)
4. Ma sens, gdy w populacji jest istotna subpopulacja słabych egzemplarzy (malejąca intensywność uszkodzeń, $\beta < 1$ w reklamacjach) i koszt reklamacji jest wysoki; jest stratą, gdy proces jest dojrzały, wczesnych uszkodzeń prawie nie ma, a wygrzewanie zużywa życie i kosztuje
5. Poziom wrażliwości na wilgoć (Moisture Sensitivity Level) — ile czasu element w plastikowej obudowie może leżeć poza szczelnym opakowaniem przed lutowaniem rozpływowym; przekroczenie grozi rozwarstwieniem i pęknięciem obudowy przez parujące podczas lutowania wilgoć — elementy trzeba wtedy wysuszyć
</details>

## Źródła

- [NIST/SEMATECH e-Handbook — spis treści (rozdz. 6: monitorowanie procesu, karty kontrolne, zdolność procesu)](https://itl.nist.gov/div898/handbook/navi.htm)
- [Automotive Electronics Council — dokumenty AEC-Q](http://www.aecouncil.com/)
- [NIST/SEMATECH e-Handbook — rozdz. 8 (wygrzewanie, modele mieszanin)](https://itl.nist.gov/div898/handbook/apr/apr.htm)
- [16.08 Produkcja, montaż, uruchamianie](../16-pcb-emc-konstrukcja/08-produkcja-montaz-uruchamianie.md)
