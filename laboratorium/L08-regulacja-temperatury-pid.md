# L08 — Regulacja temperatury regulatorem PID

> Laboratorium domowe · moduły [10 Automatyka](../modules/10-automatyka/) i [09 Mikrokontrolery](../modules/09-mikrokontrolery-embedded/)

## Cel

Zidentyfikować model cieplny prostego obiektu (rezystor mocy na radiatorze), dobrać nastawy regulatora P i PI, zaimplementować regulator z ochroną przed nasyceniem całki na mikrokontrolerze i porównać przebiegi z symulacją.

## Potrzebne wyposażenie

- rezystor mocy 22 Ω / 10 W na małym radiatorze, zasilacz 12 V (≥ 1 A),
- MOSFET z poziomem logicznym (np. IRLZ44N) i rezystor bramki 100 Ω, dioda gasikowa nie jest potrzebna przy obciążeniu rezystancyjnym,
- termistor NTC 10 kΩ przyklejony pastą termoprzewodzącą do rezystora (pomiar jak w [L12](L12-termistor-kalibracja-i-linearyzacja.md)),
- mikrokontroler z PWM i A/C.

## Bezpieczeństwo

Rezystor nagrzewa się do ok. 75 °C przy pełnej mocy — nie dotykaj go, połóż na niepalnym podłożu i dodaj programowe wyłączenie powyżej np. 80 °C.

## Przebieg

1. Test skokowy: przy wypełnieniu 50% rejestruj temperaturę co sekundę przez 30–40 minut. Wyznacz wzmocnienie $K$ [°C na jednostkę wypełnienia], stałą czasową $\tau$ i opóźnienie $L$ (model inercyjny z opóźnieniem).
2. Oblicz nastawy P i PI (Ziegler–Nichols z modelu oraz łagodniejsze, np. SIMC).
3. Zaimplementuj regulator z okresem 0,5–1 s, ograniczeniem wyjścia 0–1 i zatrzymaniem całkowania w nasyceniu.
4. Zadaj 50 °C ze startu w temperaturze pokojowej; zapisz przebiegi temperatury i wypełnienia dla każdej nastawy.
5. Porównaj z symulacją; sprawdź reakcję na zakłócenie (dmuchnięcie wentylatorem).

## Czego się spodziewać

```python
import numpy as np

# Regulacja temperatury rezystora mocy 22 Ω (12 V, sterowanie PWM przez MOSFET) na małym radiatorze, czujnik NTC
P_max = 12**2/22
Rth, Cth, T0, opozn = 8.0, 60.0, 22.0, 10.0      # K/W, J/K, °C, s (opóźnienie przewodzenia do czujnika)
print(f"moc maksymalna {P_max:.2f} W, temperatura ustalona przy pełnej mocy {T0 + P_max*Rth:.1f} °C, "
      f"stała czasowa {Rth*Cth:.0f} s")

def symulacja(Kp, Ti, T_zad=50.0, t_kon=1800, dt=0.5):
    n = int(t_kon/dt); d = int(opozn/dt)
    T = np.full(n, T0); u = np.zeros(n); calka = 0.0
    for k in range(1, n):
        Tm = T[max(k - 1 - d, 0)]                    # pomiar opóźniony
        e = T_zad - Tm
        u_nas = Kp*(e + calka/Ti) if Ti else Kp*e
        if 0 < u_nas < 1 or (u_nas >= 1 and e < 0) or (u_nas <= 0 and e > 0):
            calka += e*dt                             # anti-windup: całkuj tylko poza nasyceniem
        u[k] = np.clip(u_nas, 0, 1)
        T[k] = T[k-1] + dt*(u[k]*P_max - (T[k-1] - T0)/Rth)/Cth
    t = np.arange(n)*dt
    return t, T, u

# Test skokowy (odpowiedź na 50 % mocy) i nastawy metodą CHR/ZN z modelu FOPDT: K, τ, L
K, tau, L = P_max*Rth, Rth*Cth, opozn               # wzmocnienie [°C na jednostkę wypełnienia]
for nazwa, Kp, Ti in [("P (ZN)", tau/(K*L), None), ("PI (ZN)", 0.9*tau/(K*L), 3.3*L),
                      ("PI (łagodne, SIMC)", tau/(K*2*L), min(tau, 8*L))]:
    t, T, u = symulacja(Kp, Ti)
    przer = T.max() - 50
    ust = t[np.flatnonzero(np.abs(T - 50) > 0.5)[-1]] if np.any(np.abs(T - 50) > 0.5) else 0
    print(f"{nazwa:20s}: K_p = {Kp:.3f}/°C, T_i = {Ti if Ti else 0:5.0f} s — przeregulowanie {przer:+.1f} °C, "
          f"uchyb po 30 min {50 - T[-1]:+.2f} °C, " +
          (f"ustalenie ±0,5 °C po {ust:.0f} s" if ust < t[-1] else "nie wchodzi w pas ±0,5 °C"))
```

Moc maksymalna 6,55 W ogrzałaby rezystor do ok. 74 °C, stała czasowa obiektu to ok. 480 s. Ponieważ przez większość nagrzewania regulator i tak pracuje z pełną mocą (nasycenie), wszystkie nastawy dają podobny czas dojścia; różnią się końcówką. Regulator P zostawia uchyb ustalony ok. 0,6 °C i nie wchodzi w pas ±0,5 °C. PI z nastawami Zieglera–Nicholsa ustala się w ok. 360 s, łagodniejszy PI — w ok. 385 s, oba bez przeregulowania dzięki ochronie przed nasyceniem całki (bez niej przeregulowanie byłoby duże).

## Pytania kontrolne

1. Dlaczego regulator P ma uchyb ustalony w tym obiekcie?
2. Co to jest nasycenie całki (windup) i jak się objawia bez zabezpieczenia?
3. Jak opóźnienie pomiaru wpływa na dopuszczalne wzmocnienie regulatora?
4. Dlaczego składowa D jest tu mało przydatna?

<details>
<summary>Odpowiedzi</summary>

1. Utrzymanie temperatury powyżej otoczenia wymaga stałej mocy, a regulator P daje niezerowe wyjście tylko przy niezerowym uchybie
2. Gdy wyjście jest nasycone, całka nadal rośnie; po dojściu do zadanej wartości regulator długo „oddaje” nagromadzoną całkę — duże przeregulowanie i wolne ustalanie
3. Opóźnienie dodaje przesunięcie fazy rosnące z częstotliwością, zmniejszając zapas fazy — im większe opóźnienie względem stałej czasowej, tym mniejsze dopuszczalne wzmocnienie
4. Obiekt jest wolny, a pomiar temperatury zaszumiony — różniczkowanie wzmacnia szum, a zysk w szybkości jest niewielki
</details>

## Powiązane tematy

- [10.02](../modules/10-automatyka/02-odpowiedzi-czasowe-i-uchyb.md) Odpowiedzi czasowe i uchyb ustalony
- [10.05](../modules/10-automatyka/05-regulatory-pid.md) Regulatory PID i dobór nastaw
- [10.07](../modules/10-automatyka/07-regulacja-cyfrowa.md) Regulacja cyfrowa
- [10.08](../modules/10-automatyka/08-zastosowania-w-elektronice.md) Zastosowania w elektronice
