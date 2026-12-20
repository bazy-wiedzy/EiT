# 29.01 — Podstawy napędu elektrycznego: moment, bezwładność, przekładnie

## Po co to jest

Silniki elektryczne zużywają ok. połowy energii elektrycznej wytwarzanej na świecie, a każdy z nich — od wentylatora w laptopie po napęd tramwaju — wymaga elektroniki, która nim steruje. Zanim wybierze się silnik i sterownik, trzeba policzyć, czego wymaga obciążenie: jaki moment, jaka prędkość, jaka bezwładność i w jakim czasie trzeba rozpędzić układ. Błędy w tym rachunku kończą się przegrzanym silnikiem, niestabilną regulacją albo napędem dwukrotnie droższym niż potrzeba.

## Teoria w pigułce

### Siła i moment elektromagnetyczny

- Siła na przewodnik z prądem w polu: $F = B I l$ (siła Lorentza, [02.03](../02-fizyka-i-materialy/03-magnetyzm-i-indukcja.md)); moment uzwojenia: $T = k_T I$, gdzie $k_T$ — stała momentu [N·m/A].
- Wirujące uzwojenie w polu indukuje **siłę elektromotoryczną** (SEM, back-EMF) $e = k_E \omega$; w jednostkach SI $k_E$ [V·s/rad] $= k_T$ [N·m/A] (zasada zachowania energii: $e i = T \omega$).
- Moc mechaniczna $P = T\omega$; $\omega = 2\pi n/60$ dla $n$ w obr/min.

### Równanie ruchu

$$J\frac{d\omega}{dt} = T_e - T_L - B\omega$$

$J$ — bezwładność (wirnik + obciążenie) [kg·m²], $T_L$ — moment obciążenia, $B$ — tarcie wiskotyczne. Ustalona prędkość jest tam, gdzie charakterystyka silnika $T_e(\omega)$ przecina charakterystykę obciążenia $T_L(\omega)$; punkt pracy jest stabilny, jeśli $dT_e/d\omega < dT_L/d\omega$.

Typowe obciążenia: stały moment (dźwig, przenośnik), moment $\sim\omega^2$ (wentylator, pompa — moc $\sim\omega^3$, stąd ogromne oszczędności z regulacji prędkości), stała moc (nawijarka, wrzeciono przy dużych prędkościach).

### Przekładnie i bezwładność zastępcza

Przekładnia o przełożeniu $i$ (silnik obraca się $i$ razy szybciej): moment obciążenia widziany przez silnik $T_L/(i\eta)$, bezwładność obciążenia widziana przez silnik $J_L/i^2$. Ruch liniowy (masa $m$ na bębnie o promieniu $r$): $T = mgr$, $J = mr^2$. Przy przyspieszaniu z minimalnym momentem silnika optymalne przełożenie dopasowuje bezwładności: $i_{opt} = \sqrt{J_L/J_M}$. W serwonapędach dąży się do stosunku $J_L/(i^2 J_M)$ rzędu 1–10 — większe niedopasowanie utrudnia sztywną regulację.

### Kwadranty i praca generatorowa

Napęd może pracować w czterech ćwiartkach płaszczyzny (prędkość, moment): napędzanie w obu kierunkach i **hamowanie** w obu kierunkach. Przy hamowaniu silnik staje się prądnicą — energia wraca do obwodu zasilania i trzeba ją rozproszyć w rezystorze lub oddać do sieci/akumulatora ([08](08-falownik-i-praktyka-napedu.md)).

### Dobór silnika

Moment szczytowy (przyspieszanie) i **moment skuteczny** (RMS w cyklu pracy — decyduje o nagrzewaniu): $T_{RMS} = \sqrt{\frac{1}{t_c}\int T^2 dt}$ ≤ moment znamionowy ciągły; prędkość maksymalna; stała czasowa cieplna silnika (krótkie przeciążenia są dopuszczalne).

## Przykład rozwiązany

Wciągarka: masa 200 kg, bęben $r = 0\text{,}1$ m ($J_{bęben} = 0\text{,}05$ kg·m²), prędkość liny 1 m/s, silnik $J_M = 2\cdot 10^{-3}$ kg·m², sprawność przekładni 90%.

| Przełożenie | Moment na wale silnika | Prędkość silnika | Bezwładność zastępcza |
|---|---|---|---|
| 5 | 43,6 N·m | 477 obr/min | 84,0 g·m² |
| 10 | 21,8 N·m | 955 obr/min | 22,5 g·m² |
| 20 | 10,9 N·m | 1910 obr/min | 7,13 g·m² |
| 30 | 7,27 N·m | 2865 obr/min | 4,28 g·m² |

Dopasowanie bezwładności daje $i_{opt} = \sqrt{2\text{,}05/0\text{,}002} \approx 32$. Dla $i = 30$ i silnika o charakterystyce liniowej (moment rozruchowy 40 N·m, prędkość biegu jałowego 3300 obr/min) ustala się prędkość 2701 obr/min (lina 0,94 m/s), osiągana w 95% po 111 ms; moc na wale 2055 W, z czego 1849 W to praca podnoszenia (reszta — straty przekładni).

## Typowe pułapki

- **Pominięcie bezwładności przy doborze** — silnik dźwiga obciążenie statyczne, ale nie przyspiesza w wymaganym czasie albo regulacja jest niestabilna.
- **Dobór na moment szczytowy zamiast skuteczny** (przewymiarowanie) albo odwrotnie (przegrzewanie przy pracy cyklicznej).
- **Mylenie obr/min z rad/s** — błąd o czynnik 9,55 w mocy i stałych.
- **Zapomnienie o pracy generatorowej** przy opuszczaniu ładunku i hamowaniu — przepięcie w obwodzie DC uszkadza sterownik.
- **Luz w przekładni** w pętli regulacji położenia — cykl graniczny (drgania).

## Ćwiczenie komputerowe

Dobór przełożenia wciągarki i symulacja rozruchu z równania ruchu:

```python
import numpy as np

# Napęd dźwigu: bęben r = 0,1 m, masa 200 kg, przekładnia i, silnik o momencie znamionowym 10 N·m przy 3000 obr/min
g, m, r = 9.81, 200.0, 0.1
J_silnik, J_beben = 2.0e-3, 0.05             # kg·m²
v_cel = 1.0                                   # m/s — prędkość podnoszenia
for i in (5, 10, 20, 30):
    T_obc = m * g * r / i / 0.9                       # moment obciążenia przeniesiony na wał silnika (sprawność przekładni 90%)
    n_silnik = v_cel / r * i * 60 / (2 * np.pi)       # obr/min silnika
    J_zast = J_silnik + (J_beben + m * r**2) / i**2   # bezwładność widziana przez silnik
    print(f"i = {i:2d}: moment obciążenia {T_obc:5.2f} N·m, prędkość silnika {n_silnik:6.0f} obr/min, "
          f"J zastępcze {J_zast*1e3:6.2f} g·m²")
J_obc = J_beben + m * r**2
print(f"przekładnia dopasowująca bezwładności i_opt = sqrt(J_obc/J_silnik) = {np.sqrt(J_obc / J_silnik):.1f}")

# Rozruch dla i = 30: równanie ruchu J dω/dt = T_silnik(ω) - T_obc, charakterystyka silnika liniowa (moment maleje z prędkością)
i = 30
T_obc = m * g * r / i / 0.9
J_zast = J_silnik + J_obc / i**2
T_rozr, w0 = 40.0, 3300 * 2 * np.pi / 60     # moment rozruchowy i prędkość biegu jałowego
dt, w, t = 1e-4, 0.0, 0.0
while w < 0.95 * (w0 * (1 - T_obc / T_rozr)):
    T_m = T_rozr * (1 - w / w0)
    w += dt * (T_m - T_obc) / J_zast
    t += dt
w_ust = w0 * (1 - T_obc / T_rozr)
print(f"prędkość ustalona {w_ust * 60 / (2 * np.pi):.0f} obr/min (lina {w_ust / i * r:.3f} m/s), "
      f"czas do 95%: {t * 1e3:.0f} ms, stała czasowa J·w0/T_rozr = {J_zast * w0 / T_rozr * 1e3:.0f} ms")
print(f"moc na wale {T_obc * w_ust:.0f} W, moc użyteczna podnoszenia {m * g * w_ust / i * r:.0f} W")
```

Rozszerzenia: policz moment skuteczny dla cyklu: przyspieszanie 0,2 s, jazda 2 s, hamowanie 0,2 s, postój 1 s; dodaj obciążenie wentylatorowe $T_L = k\omega^2$ i znajdź punkt pracy; sprawdź, jak zmienia się czas rozruchu w funkcji przełożenia i porównaj minimum z $i_{opt}$.

## Zadania

1. Silnik ma $k_T = 0\text{,}1$ N·m/A. Jaki moment daje przy 15 A i jaką SEM indukuje przy 3000 obr/min?
2. Wentylator pobiera 2 kW przy 1500 obr/min. Ile pobierze przy 1000 obr/min?
3. Masa 50 kg na pasie o kole $r = 0\text{,}05$ m, przekładnia $i = 10$. Ile wynosi bezwładność obciążenia widziana przez silnik?
4. Silnik pracuje cyklicznie: 1 s z momentem 6 N·m, 3 s z momentem 2 N·m. Jaki jest moment skuteczny?
5. Kiedy punkt pracy napędu jest stabilny statycznie?

<details>
<summary>Odpowiedzi</summary>

1. $T = 1\text{,}5$ N·m; $e = 0\text{,}1 \cdot 314\text{,}16 \approx 31\text{,}4$ V
2. Moc $\sim n^3$: $2 \cdot (2/3)^3 \approx 0\text{,}59$ kW
3. $J = mr^2/i^2 = 50 \cdot 0\text{,}0025/100 = 1\text{,}25\cdot 10^{-3}$ kg·m²
4. $T_{RMS} = \sqrt{(36\cdot 1 + 4\cdot 3)/4} = \sqrt{12} \approx 3\text{,}46$ N·m
5. Gdy po małym wzroście prędkości moment obciążenia rośnie bardziej niż moment silnika, czyli $dT_e/d\omega < dT_L/d\omega$ — nadwyżka momentu hamuje i układ wraca do punktu pracy
</details>

## Źródła

- [MIT 6.685 Electric Machines (2013) — notatki wykładowe J. Kirtleya](https://ocw.mit.edu/courses/6-685-electric-machines-fall-2013) — elektromechanika i maszyny elektryczne od podstaw
- [Microchip — Motor Control Algorithms (zbiór not aplikacyjnych)](https://www.microchip.com/en-us/solutions/technologies/motor-control-and-drive/motor-control-algorithms) — przegląd typów silników i metod sterowania
- [10.01 Modele obiektów](../10-automatyka/01-modele-obiektow.md) — modele dynamiczne układów
