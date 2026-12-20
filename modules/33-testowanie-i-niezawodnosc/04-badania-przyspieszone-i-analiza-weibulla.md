# 33.04 — Badania przyspieszone i analiza Weibulla

## Po co to jest

Nie można czekać 15 lat, by sprawdzić, czy urządzenie wytrzyma 15 lat. Badania przyspieszone poddają egzemplarze większym narażeniom — temperaturze, wilgotności, cyklom termicznym, wibracjom, napięciu — tak, by te same mechanizmy uszkodzeń zachodziły szybciej. Z wyników trzeba umieć wyciągnąć wnioski: przeliczyć czas testu na czas użytkowania, wyznaczyć górną granicę intensywności uszkodzeń przy zerowej liczbie awarii, oszacować parametry Weibulla z niepełnych danych. Ten temat daje te narzędzia.

## Teoria w pigułce

### Rodzaje badań

- **HALT** (*highly accelerated life test*) — stopniowe zwiększanie narażeń (zimno, gorąco, szybkie zmiany temperatury, wibracje wieloosiowe) aż do uszkodzenia, by znaleźć słabe punkty projektu i granice działania; jakościowe, nie daje MTBF.
- **HASS** (*highly accelerated stress screening*) — narażenia w granicach znalezionych przez HALT stosowane w produkcji do wyłapywania wad.
- **ALT** (*accelerated life test*) — ilościowe: narażenie stałe lub stopniowane, pomiar czasów do uszkodzenia, model przyspieszenia, ekstrapolacja do warunków użytkowania.
- Testy kwalifikacyjne układów scalonych (JEDEC, AEC-Q100): **HTOL** (praca w 125 °C, 1000 h), **THB/HAST** (temperatura i wilgotność pod napięciem), **TC** (cykle temperatury), **HTSL** (przechowywanie w wysokiej temperaturze), ESD, latch-up ([08](08-kwalifikacja-spc-i-wygrzewanie.md)).

### Modele przyspieszenia

- **Arrhenius** (procesy termiczne): $AF = \exp\!\left[\frac{E_a}{k_B}\left(\frac{1}{T_u} - \frac{1}{T_t}\right)\right]$.
- **Peck** (wilgotność + temperatura, korozja): $AF = \left(\frac{RH_t}{RH_u}\right)^{n}\cdot AF_{Arrh}$, $n \approx 2\text{,}7$, $E_a \approx 0\text{,}79$ eV.
- **Coffin–Manson** (zmęczenie przy cyklach termicznych, luty): $AF = (\Delta T_t/\Delta T_u)^m$, $m \approx 2$ dla lutów bezołowiowych SAC (2–3), większe dla innych materiałów; rozszerzenie Norrisa–Landzberga uwzględnia częstotliwość cykli i temperaturę maksymalną.
- **Model potęgowy** napięcia lub obciążenia: $AF = (V_t/V_u)^n$ (dielektryki, kondensatory).
- Warunek poprawności: w teście musi działać **ten sam mechanizm** co w użytkowaniu — zbyt wysoka temperatura może uruchomić mechanizmy, które w praktyce nie występują (topnienie, przemiany materiałowe).

### Wnioskowanie z małej liczby uszkodzeń

- **Test bez uszkodzeń** (*success run*): aby wykazać niezawodność $R$ z ufnością $C$, potrzeba $n = \ln(1 - C)/\ln R$ egzemplarzy bez awarii (np. 22 sztuki dla R = 0,90 przy C = 90%).
- **Górna granica intensywności** przy $r$ uszkodzeniach w łącznym czasie testu $T$ (sztukogodziny): $\lambda_{gór} = \chi^2(C;\,2r + 2)/(2\,T\cdot AF)$. Przy zerze uszkodzeń i ufności 60% to ok. $0\text{,}92/(T\cdot AF)$, przy 90% — ok. $2\text{,}3/(T\cdot AF)$. Tak producenci układów podają FIT z HTOL.

### Analiza Weibulla

- **Wykres prawdopodobieństwa**: $\ln(-\ln(1 - \hat F))$ od $\ln t$ jest prostą o nachyleniu $\beta$; $\hat F$ z rang medianowych (Bernard: $(i - 0\text{,}3)/(n + 0\text{,}4)$).
- **Dane ucięte** (*censored*): testy kończy się przed uszkodzeniem wszystkich egzemplarzy; egzemplarze, które przetrwały, niosą informację i muszą być uwzględnione — metoda **największej wiarygodności** (MLE): uszkodzenia wnoszą $f(t_i)$, egzemplarze sprawne — $R(T_{stop})$.
- Przedziały ufności dla $\beta$, $\eta$ i B10 (metoda Fishera lub ilorazu wiarygodności, bootstrap) — przy kilku uszkodzeniach są szerokie.

## Przykład rozwiązany

Współczynniki przyspieszenia: HTOL w 125 °C względem pracy w 55 °C ($E_a$ = 0,7 eV) — 77,7, czyli 1000 h testu odpowiada ok. 8,9 roku pracy; THB 85 °C/85% RH względem 30 °C/60% RH (Peck) — 266 (1000 h ≈ 30 lat); cykle −40…125 °C względem dobowych wahań 40 K (Coffin–Manson, $m = 2\text{,}3$) — 26,0, czyli 1000 cykli ≈ 71 lat dobowych cykli.

Liczność prób bez uszkodzeń: R = 0,90 przy 90% ufności — 22 sztuki; R = 0,95 — 45; R = 0,99 — 230; R = 0,99 przy 95% — 299.

HTOL 3 partie × 77 sztuk × 1000 h (231 000 sztukogodzin):

| Uszkodzenia | Ufność 60% | Ufność 90% |
|---|---|---|
| 0 | ≤ 51,1 FIT | ≤ 128,4 FIT |
| 1 | ≤ 112,7 FIT | ≤ 216,8 FIT |

Analiza Weibulla: 30 egzemplarzy z rozkładu $\beta = 2\text{,}2$, $\eta = 3000$ h, test przerwany po 2000 h — 8 uszkodzeń, 22 egzemplarze sprawne. MLE: $\hat\beta = 2\text{,}49$, $\hat\eta = 3199$ h, B10 = 1294 h (prawdziwe 1079 h) — przy 8 uszkodzeniach estymaty są obarczone dużą niepewnością, co trzeba uwzględnić w decyzjach.

## Typowe pułapki

- **Zbyt wysoka temperatura testu** — nowy mechanizm (np. przekroczenie temperatury zeszklenia laminatu) daje uszkodzenia, których w polu nie będzie, albo maskuje rzeczywiste.
- **Jedna energia aktywacji dla całego urządzenia** — różne mechanizmy mają różne $E_a$; przyspieszenie całości jest sumą ważoną, nie jedną liczbą.
- **Odrzucanie egzemplarzy, które przetrwały** — analiza tylko uszkodzonych zaniża czas życia.
- **„Zero uszkodzeń = intensywność zero”** — górna granica zależy od czasu testu i ufności.
- **Brak analizy przyczyn uszkodzeń** (przekroje, mikroskop, RTG) — bez potwierdzenia mechanizmu ekstrapolacja nie ma podstaw.

## Ćwiczenie komputerowe

Współczynniki przyspieszenia, liczność prób bez uszkodzeń, górne granice intensywności z testu HTOL i estymacja parametrów Weibulla z danych uciętych:

```python
import numpy as np
from scipy import stats, optimize

k_B = 8.617e-5
def AF_arr(Tu, Tt, Ea):
    return np.exp(Ea/k_B*(1/(Tu + 273.15) - 1/(Tt + 273.15)))
# HTOL: 1000 h w 125 °C, praca w 55 °C
AF = AF_arr(55, 125, 0.7)
print(f"Arrhenius (Ea = 0,7 eV) 55 -> 125 °C: AF = {AF:.1f}; 1000 h testu = {1000*AF/8760:.1f} roku pracy")
# Peck (temperatura + wilgotność): AF = (RH_t/RH_u)^n · Arrhenius, n ≈ 2,7, Ea ≈ 0,79 eV; THB 85 °C/85 % RH
AF_peck = (85/60)**2.7*AF_arr(30, 85, 0.79)
print(f"Peck: 85 °C/85 % RH względem 30 °C/60 % RH: AF = {AF_peck:.0f}; 1000 h = {1000*AF_peck/8760:.0f} lat")
# Coffin–Manson (cykle temperatury, zmęczenie lutów): AF = (ΔT_t/ΔT_u)^m, m ≈ 2–2,5 dla lutów SAC
AF_cm = (165/40)**2.3
print(f"Coffin–Manson: cykle −40…125 °C względem dobowych ΔT = 40 K: AF = {AF_cm:.1f}; 1000 cykli = {1000*AF_cm/365:.0f} lat dobowych cykli")

# Test bez uszkodzeń (success run): n = ln(1 − C)/ln(R)
for R, C in [(0.90, 0.90), (0.95, 0.90), (0.99, 0.90), (0.99, 0.95)]:
    print(f"wykazanie R = {R:.2f} przy ufności {C:.0%}: {int(np.ceil(np.log(1 - C)/np.log(R)))} sztuk bez uszkodzenia")
# Wykazanie intensywności uszkodzeń: λ_górne = χ²(C; 2r + 2)/(2·T·AF)
for r, n_szt in [(0, 77*3), (1, 77*3)]:
    T = n_szt*1000                                         # sztukogodziny testu
    for C in (0.6, 0.9):
        lam_up = stats.chi2.ppf(C, 2*r + 2)/(2*T*AF)
        print(f"HTOL {n_szt} szt. × 1000 h, {r} uszk.: λ ≤ {lam_up*1e9:5.1f} FIT przy ufności {C:.0%} (w 55 °C)")

# Estymacja parametrów Weibulla metodą największej wiarygodności z danymi uciętymi (próba przerwana po 2000 h)
rng = np.random.default_rng(4)
beta_true, eta_true = 2.2, 3000.0
czasy = eta_true*rng.weibull(beta_true, 30)
T_stop = 2000.0
uszk = czasy[czasy <= T_stop]
n_cenz = np.sum(czasy > T_stop)
def nll(p):
    b, e = np.exp(p)
    return -(np.sum(np.log(b/e) + (b - 1)*np.log(uszk/e) - (uszk/e)**b) - n_cenz*(T_stop/e)**b)
res = optimize.minimize(nll, x0=np.log([1.0, 1000.0]), method="Nelder-Mead")
b_hat, e_hat = np.exp(res.x)
print(f"\n30 sztuk, test przerwany po {T_stop:.0f} h: {len(uszk)} uszkodzeń, {n_cenz} przetrwało")
print(f"MLE: β = {b_hat:.2f} (prawdziwe {beta_true}), η = {e_hat:.0f} h (prawdziwe {eta_true:.0f} h); "
      f"B10 = {e_hat*(-np.log(0.9))**(1/b_hat):.0f} h (prawdziwe {eta_true*(-np.log(0.9))**(1/beta_true):.0f} h)")
```

Rozszerzenia: powtórz estymację Weibulla 500 razy (bootstrap parametryczny) i wyznacz 90% przedział dla B10; narysuj wykres prawdopodobieństwa Weibulla z rangami medianowymi; zaplanuj test, który z ufnością 90% wykaże B10 ≥ 1000 h przy znanym $\beta = 2$ (test Weibayes).

## Zadania

1. Ile wynosi AF Arrheniusa dla $E_a$ = 1,0 eV między 40 °C a 125 °C?
2. Ile sztuk trzeba przetestować bez uszkodzeń, by wykazać R = 0,98 z ufnością 90%?
3. Test: 500 sztuk × 2000 h, 0 uszkodzeń, AF = 50. Jaka jest górna granica intensywności przy 60% ufności?
4. Dlaczego HALT nie daje MTBF?
5. Czym są dane ucięte i dlaczego nie wolno ich pomijać?

<details>
<summary>Odpowiedzi</summary>

1. $\exp[1\text{,}0/8\text{,}617\cdot 10^{-5}\cdot(1/313\text{,}15 - 1/398\text{,}15)] \approx \exp(7\text{,}91) \approx 2700$
2. $\ln 0\text{,}1/\ln 0\text{,}98 \approx 114$ sztuk
3. $\chi^2(0\text{,}6;\,2)/2 = 0\text{,}916$; $\lambda \le 0\text{,}916/(10^6\cdot 50) \approx 18\text{,}3$ FIT
4. Narażenia są zmienne i ekstremalne (poza warunkami, w których działa model przyspieszenia), a celem jest znalezienie słabych punktów i granic, nie pomiar statystyki czasu do uszkodzenia
5. To egzemplarze, które w chwili zakończenia testu (lub wycofania) jeszcze działały — wiemy tylko, że ich czas życia jest dłuższy od czasu testu; pominięcie ich zaniża szacowany czas życia, bo zostawia w próbie tylko najsłabsze egzemplarze
</details>

## Źródła

- [NIST/SEMATECH e-Handbook — 8.3 Reliability data collection (planowanie testów, testy przyspieszone)](https://itl.nist.gov/div898/handbook/apr/section3/apr3.htm)
- [NIST/SEMATECH e-Handbook — rozdz. 8 (modele przyspieszenia, estymacja z danych uciętych)](https://itl.nist.gov/div898/handbook/apr/apr.htm)
- [Automotive Electronics Council — dokumenty AEC-Q](http://www.aecouncil.com/)
- [23 Technologia mikroelektroniczna](../23-technologia-mikroelektroniczna/) — mechanizmy uszkodzeń układów scalonych
