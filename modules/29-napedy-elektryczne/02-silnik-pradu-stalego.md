# 29.02 — Silnik prądu stałego i regulacja kaskadowa

## Po co to jest

Szczotkowy silnik prądu stałego z magnesami trwałymi jest najprostszym silnikiem do sterowania: moment jest proporcjonalny do prądu, prędkość do napięcia. Napędza zabawki, wycieraczki, pompy, siłowniki szyb, małe roboty. Ważniejsze jednak, że jego model i **regulacja kaskadowa** (pętla prądu wewnątrz pętli prędkości, a ta wewnątrz pętli położenia) są wzorcem dla wszystkich nowoczesnych napędów — sterowanie wektorowe silników prądu przemiennego ([06](06-pmsm-i-sterowanie-wektorowe.md)) sprowadza je właśnie do „silnika DC”.

## Teoria w pigułce

### Model

$$u = R i + L\frac{di}{dt} + k\omega, \qquad J\frac{d\omega}{dt} = k i - B\omega - T_L$$

- Stan ustalony: $\omega = (U - R i)/k$, $i = (T_L + B\omega)/k$ — charakterystyka mechaniczna to prosta: prędkość biegu jałowego $\omega_0 = U/k$, prąd i moment rozruchowy $U/R$ i $kU/R$ (często wielokrotnie większy od znamionowego — potrzebne ograniczenie prądu).
- Stałe czasowe: elektryczna $\tau_e = L/R$ (zwykle 0,1–5 ms) i elektromechaniczna $\tau_m = JR/k^2$ (zwykle 5–100 ms).
- Transmitancja prędkości od napięcia (przy $B \approx 0$): $\dfrac{\Omega(s)}{U(s)} = \dfrac{1/k}{\tau_m\tau_e s^2 + \tau_m s + 1}$.

### Mostek H i PWM

Cztery tranzystory pozwalają przyłożyć $\pm U$ (oba kierunki, hamowanie). Napięcie średnie $u = (2D-1)U$ (PWM bipolarne) lub $u = DU$ (unipolarne). Częstotliwość PWM wybiera się tak, aby tętnienia prądu $\Delta i \approx U/(4 L f_{PWM})$ były małe (zwykle 16–40 kHz — poza pasmem słyszalnym). Szczotki i komutator: iskrzenie, zużycie, zakłócenia — dlatego kondensatory przeciwzakłóceniowe na zaciskach i dławiki.

### Regulacja kaskadowa

1. **Pętla prądu (momentu)** — najszybsza, pasmo 0,5–5 kHz. Regulator PI z zerem kompensującym biegun $R/L$: $K_p = L\omega_c$, $K_i = R\omega_c$ daje pętlę otwartą $\omega_c/s$. Ogranicza prąd (ochrona) i niweluje wpływ SEM (dodatkowo kompensacja wyprzedzająca $+k\omega$).
2. **Pętla prędkości** — pasmo 5–20 razy mniejsze, PI, wyjście = zadany prąd (z ograniczeniem); całkowanie wstrzymywane w nasyceniu (**anti-windup**).
3. **Pętla położenia** — P lub PI z wyprzedzeniem prędkości, jeszcze wolniejsza.

Kaskada ułatwia strojenie (pętle od środka), ograniczenia prądu i prędkości są naturalne. Pomiar prądu: bocznik + wzmacniacz, próbkowanie zsynchronizowane ze środkiem okresu PWM ([08](08-falownik-i-praktyka-napedu.md)).

## Przykład rozwiązany

Silnik 24 V: $R = 0\text{,}6$ Ω, $L = 0\text{,}8$ mH, $k = 0\text{,}055$ V·s/rad, $J = 6\cdot 10^{-5}$ kg·m². Bieg jałowy 4167 obr/min, prąd rozruchowy bez ograniczenia 40 A (moment 2,2 N·m), $\tau_e = 1\text{,}33$ ms, $\tau_m = 11\text{,}9$ ms.

Kaskada: pętla prądu 1 kHz ($K_p = L\omega_c = 5\text{,}0$ V/A, $K_i = R\omega_c = 3770$ V/(A·s)), pętla prędkości 50 Hz, ograniczenie prądu 8 A. Skok prędkości 0 → 2000 obr/min: 90% po 26,1 ms (rozpędzanie przy prądzie granicznym 8 A), przeregulowanie 1,2%. Skok obciążenia 0,2 N·m: chwilowy spadek o 78 obr/min, powrót do 2000 obr/min dzięki członowi całkującemu; prąd ustalony 3,71 A, zgodnie z $(T_L + B\omega)/k$.

## Typowe pułapki

- **Brak ograniczenia prądu** — przy rozruchu lub zablokowaniu wirnika prąd $U/R$ uszkadza mostek i rozmagnesowuje magnesy.
- **Windup całkowania** w pętli prędkości przy nasyceniu prądu — duże przeregulowanie po rozpędzeniu.
- **Pętla prędkości strojona szybciej niż pętla prądu** — kaskada traci sens, układ oscyluje.
- **Pomiar prądu w przypadkowej chwili okresu PWM** — odczytuje się tętnienia zamiast wartości średniej.
- **Zbyt niska częstotliwość PWM** przy małej indukcyjności — duże tętnienia prądu, grzanie, pisk.

## Ćwiczenie komputerowe

Model silnika DC z regulacją kaskadową (PI prądu i PI prędkości z anti-windup), skok prędkości i skok obciążenia:

```python
import numpy as np

# Silnik DC z magnesami trwałymi: parametry katalogowe (rząd wielkości silnika 24 V / 100 W)
R, L, k, J, B = 0.6, 0.8e-3, 0.055, 6e-5, 2e-5   # Ω, H, V·s/rad = N·m/A, kg·m², N·m·s/rad
U_zas = 24.0
w0 = U_zas / k
print(f"prędkość biegu jałowego {w0 * 60 / (2*np.pi):.0f} obr/min, prąd zwarcia (rozruchu) {U_zas / R:.0f} A, "
      f"moment rozruchowy {k * U_zas / R:.2f} N·m")
tau_e, tau_m = L / R, J * R / k**2
print(f"elektryczna stała czasowa L/R = {tau_e*1e3:.2f} ms, elektromechaniczna J·R/k² = {tau_m*1e3:.1f} ms")

# Regulacja kaskadowa: wewnętrzna pętla prądu (PI, kompensacja bieguna L/R), zewnętrzna pętla prędkości (PI)
dt = 10e-6
wc_i = 2 * np.pi * 1000                        # pasmo pętli prądu 1 kHz
Kp_i, Ki_i = L * wc_i, R * wc_i
wc_w = 2 * np.pi * 50                          # pasmo pętli prędkości 50 Hz (20x mniejsze)
Kp_w = J * wc_w / k
Ki_w = Kp_w * wc_w / 5
I_max = 8.0                                    # ograniczenie prądu (ochrona silnika i mostka)

t = np.arange(0, 0.25, dt)
w_zad = np.where(t < 0.01, 0.0, 2000 * 2*np.pi/60)
T_obc = np.where(t < 0.15, 0.0, 0.2)           # skok momentu obciążenia 0,2 N·m w chwili 150 ms
i_a = w = calk_i = calk_w = 0.0
W, I, U = np.zeros_like(t), np.zeros_like(t), np.zeros_like(t)
for n in range(len(t)):
    # regulator prędkości z ograniczeniem i anti-windup (całkowanie wstrzymane w nasyceniu)
    e_w = w_zad[n] - w
    i_zad = Kp_w * e_w + calk_w
    if abs(i_zad) < I_max:
        calk_w += Ki_w * e_w * dt
    i_zad = np.clip(i_zad, -I_max, I_max)
    # regulator prądu, napięcie ograniczone napięciem zasilania mostka H (PWM uśrednione)
    e_i = i_zad - i_a
    u = Kp_i * e_i + calk_i + k * w              # + kompensacja SEM
    if abs(u) < U_zas:
        calk_i += Ki_i * e_i * dt
    u = np.clip(u, -U_zas, U_zas)
    # model silnika
    i_a += dt * (u - R * i_a - k * w) / L
    w += dt * (k * i_a - B * w - T_obc[n]) / J
    W[n], I[n], U[n] = w, i_a, u
obr = W * 60 / (2 * np.pi)
cel = 2000
t_nar = t[np.argmax(obr >= 0.9 * cel)] - 0.01
przereg = (obr[(t > 0.01) & (t < 0.15)].max() - cel) / cel * 100
spadek = cel - obr[t > 0.15].min()
print(f"skok prędkości 0 -> 2000 obr/min: czas do 90% {t_nar*1e3:.1f} ms, przeregulowanie {przereg:.1f}%, "
      f"maks. prąd {I.max():.2f} A (limit {I_max} A)")
print(f"skok obciążenia 0,2 N·m: chwilowy spadek prędkości {spadek:.0f} obr/min, prąd ustalony {I[-1]:.2f} A "
      f"(teoria (T+B·w)/k = {(0.2 + B*W[-1]) / k:.2f} A), prędkość końcowa {obr[-1]:.0f} obr/min")
```

Rozszerzenia: wyłącz anti-windup i porównaj przeregulowanie; zwiększ pasmo pętli prędkości do 300 Hz (bliżej pętli prądu) i obserwuj oscylacje; dodaj pętlę położenia (regulator P) i zadaj ruch o 10 obrotów z profilem trapezowym prędkości; zastąp uśredniony model mostka modelem z przełączaniem PWM 20 kHz i obejrzyj tętnienia prądu.

## Zadania

1. Silnik: $U = 12$ V, $R = 2$ Ω, $k = 0\text{,}02$ V·s/rad. Oblicz prędkość biegu jałowego, prąd i moment rozruchowy.
2. Ten sam silnik obciążono momentem 0,05 N·m (pomijając tarcie). Jaki płynie prąd i jaka jest prędkość?
3. Jaka jest elektromechaniczna stała czasowa tego silnika przy $J = 10^{-5}$ kg·m²?
4. Jak dobrać nastawy regulatora PI prądu, by pętla otwarta miała postać $\omega_c/s$?
5. Po co w pętli prądu dodaje się składnik $k\omega$ do napięcia zadanego?

<details>
<summary>Odpowiedzi</summary>

1. $\omega_0 = 600$ rad/s ≈ 5730 obr/min; $I = 6$ A; $T = 0\text{,}12$ N·m
2. $I = 0\text{,}05/0\text{,}02 = 2\text{,}5$ A; $\omega = (12 - 5)/0\text{,}02 = 350$ rad/s ≈ 3342 obr/min
3. $\tau_m = JR/k^2 = 10^{-5}\cdot 2/4\cdot 10^{-4} = 50$ ms
4. $K_p = L\omega_c$, $K_i = R\omega_c$: zero regulatora $K_i/K_p = R/L$ skraca biegun obiektu $1/(R + sL)$, zostaje $\omega_c/s$
5. To kompensacja wyprzedzająca SEM: regulator nie musi „odkrywać” całkowaniem napięcia równoważącego SEM, więc prąd nie spada przy zmianach prędkości, a pętla prądu działa jak przy nieruchomym wirniku
</details>

## Źródła

- [Microchip — Motor Control Algorithms (m.in. AN905 Brushed DC Motor Fundamentals)](https://www.microchip.com/en-us/solutions/technologies/motor-control-and-drive/motor-control-algorithms)
- [MIT 6.685 Electric Machines](https://ocw.mit.edu/courses/6-685-electric-machines-fall-2013) — maszyny prądu stałego
- [10.05 Regulatory PID](../10-automatyka/05-regulatory-pid.md) i [10.08 Zastosowania w elektronice](../10-automatyka/08-zastosowania-w-elektronice.md)
- [09.03 Timery i PWM](../09-mikrokontrolery-embedded/03-timery-i-pwm.md)
