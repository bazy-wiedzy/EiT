# 29.06 — Silnik PMSM i sterowanie polowo zorientowane (FOC)

## Po co to jest

Sterowanie polowo zorientowane (Field Oriented Control, sterowanie wektorowe) to dziś standard w napędach o wysokiej jakości: samochody elektryczne, roboty przemysłowe, serwonapędy, gimbale, pralki z napędem bezpośrednim, coraz częściej także drony i hulajnogi. FOC zamienia trójfazowy silnik prądu przemiennego w „silnik prądu stałego”: jeden prąd odpowiada za strumień, drugi za moment, oba są stałe w ustalonym stanie i reguluje się je zwykłymi regulatorami PI. Efekt — gładki moment od zerowej prędkości, wysoka sprawność i dynamika.

## Teoria w pigułce

### Transformacje

- **Clarke** (abc → αβ, wersja zachowująca amplitudę): $i_\alpha = \frac{2}{3}\big(i_a - \frac{1}{2}i_b - \frac{1}{2}i_c\big)$, $i_\beta = \frac{1}{\sqrt{3}}(i_b - i_c)$. Przy $i_a + i_b + i_c = 0$ wystarczy mierzyć dwa prądy.
- **Park** (αβ → dq, układ wirujący z wirnikiem, kąt elektryczny $\theta_e$): $i_d = i_\alpha\cos\theta_e + i_\beta\sin\theta_e$, $i_q = -i_\alpha\sin\theta_e + i_\beta\cos\theta_e$.
- Oś $d$ — w kierunku strumienia magnesów, oś $q$ — prostopadle (moment). Symetryczne prądy sinusoidalne zsynchronizowane z wirnikiem dają w układzie dq stałe $i_d$, $i_q$.

### Model PMSM w dq

$$u_d = R i_d + L_d\frac{di_d}{dt} - \omega_e L_q i_q, \qquad u_q = R i_q + L_q\frac{di_q}{dt} + \omega_e (L_d i_d + \psi_m)$$

$$T_e = \tfrac{3}{2}p\big(\psi_m i_q + (L_d - L_q) i_d i_q\big)$$

Dla magnesów powierzchniowych ($L_d = L_q$) moment zależy tylko od $i_q$, więc zadaje się $i_d = 0$. Dla magnesów zagnieżdżonych (IPMSM, $L_d < L_q$) ujemny $i_d$ daje dodatkowy moment reluktancyjny — strategia **MTPA** (maksimum momentu na amper).

### Pętla FOC (co okres PWM, typowo 10–20 kHz)

1. Pomiar prądów faz (boczniki, przetworniki A/C zsynchronizowane z PWM) i kąta wirnika (enkoder, resolver, czujniki Halla z interpolacją lub estymator).
2. Clarke → Park → $i_d$, $i_q$.
3. Regulatory PI prądów $i_d$, $i_q$ z **odsprzężeniem** członów krzyżowych ($-\omega_e L_q i_q$, $+\omega_e(L_d i_d + \psi_m)$); nad nimi pętla prędkości (i położenia) — kaskada jak w [02](02-silnik-pradu-stalego.md).
4. Ograniczenie wektora napięcia do okręgu realizowalnego przez falownik.
5. Odwrotna transformacja Parka → $u_\alpha$, $u_\beta$ → **SVPWM** → wypełnienia trzech gałęzi.

### Modulacja wektorowa (SVPWM)

Falownik trójfazowy ma 8 stanów łączników (6 wektorów aktywnych, 2 zerowe); SVPWM składa zadany wektor napięcia z dwóch sąsiednich wektorów aktywnych i zerowych. Równoważnie: modulacja sinusoidalna z dodaną składową wspólną (min–max). Maksymalna amplituda napięcia fazowego $U_{dc}/\sqrt{3}$ zamiast $U_{dc}/2$ przy SPWM — **15,5% więcej** napięcia z tego samego obwodu DC.

### Granica napięciowa i osłabianie pola

Gdy SEM $\omega_e\psi_m$ zbliża się do $U_{dc}/\sqrt{3}$, regulator nie może już wymusić prądu $i_q$. Dalsze zwiększanie prędkości wymaga **osłabiania pola** — ujemnego $i_d$, który częściowo znosi strumień magnesów (kosztem prądu i ryzyka rozmagnesowania).

### Sterowanie bezczujnikowe

Obserwatory SEM (np. ślizgowy SMO, z pętlą PLL), filtry Kalmana — działają od kilku procent prędkości znamionowej; przy zerowej prędkości: wstrzykiwanie sygnału wysokiej częstotliwości (HFI), wykorzystujące różnicę $L_d \ne L_q$.

## Przykład rozwiązany

PMSM: $p = 4$, $R = 0\text{,}35$ Ω, $L_d = L_q = 0\text{,}6$ mH, $\psi_m = 0\text{,}012$ Wb (stała momentu $\frac{3}{2}p\psi_m = 0\text{,}072$ N·m/A), $U_{dc} = 24$ V.

- Transformacje: prądy 5 A przesunięte o 90° względem strumienia → $i_d = 0\text{,}000$ A, $i_q = 5\text{,}000$ A.
- Napięcie fazowe maks.: SPWM 12,00 V, SVPWM 13,86 V.
- FOC (pętle prądu 800 Hz, prędkości 30 Hz, ograniczenie 10 A, regulacja co 50 µs): rozpędzanie do 250 rad/s w 8,6 ms, $\lvert i_d\rvert$ nie przekracza 0,002 A; po obciążeniu 0,05 N·m ustala się $i_q = 0\text{,}71$ A — tyle, ile wynika z $(T_L + B\omega)/(1\text{,}5p\psi_m)$ — i prędkość 250,0 rad/s. Podczas rozpędzania wypełnienie dochodzi do 1 (granica napięciowa: przy 250 rad/s SEM wynosi $4\cdot 250\cdot 0\text{,}012 = 12$ V z dostępnych 13,86 V).
- Bez osłabiania pola maksymalna prędkość tego silnika przy 24 V to ok. $13\text{,}86/(4\cdot 0\text{,}012) \approx 289$ rad/s.

## Typowe pułapki

- **Błędny kąt zerowy czujnika** (przesunięcie między enkoderem a osią $d$) — moment mniejszy, prąd większy, a przy 90° błędu silnik nie wytwarza momentu; potrzebna procedura wyrównania (alignment).
- **Zła liczba par biegunów** w przeliczeniu kąta mechanicznego na elektryczny.
- **Pomiar prądu w złym momencie okresu PWM** lub przy krótkim czasie przewodzenia dolnego tranzystora (boczniki w gałęziach dolnych) — przy dużym wypełnieniu trzeba rekonstruować trzeci prąd.
- **Brak ograniczenia wektora napięcia** i anti-windup w regulatorach prądu — przy granicy napięciowej regulatory się nasycają i tracą sterowalność.
- **Osłabianie pola bez ochrony** — przy awarii falownika na dużej prędkości SEM może przekroczyć napięcie obwodu DC (niekontrolowana praca generatorowa).

## Ćwiczenie komputerowe

Transformacje Clarke/Park, SVPWM i pełna pętla FOC (prąd + prędkość) z modelem PMSM w układzie dq:

```python
import numpy as np

# PMSM z magnesami powierzchniowymi (Ld = Lq): model w układzie dq wirnika
p, Rs, Ld, Lq, psi = 4, 0.35, 0.6e-3, 0.6e-3, 0.012   # pary biegunów, Ω, H, H, Wb
J, B, U_dc = 1.5e-5, 5e-6, 24.0

def clarke(ia, ib, ic):
    return (2/3) * (ia - 0.5*ib - 0.5*ic), (1/np.sqrt(3)) * (ib - ic)
def park(al, be, th):
    return al*np.cos(th) + be*np.sin(th), -al*np.sin(th) + be*np.cos(th)
def park_odwr(d, q, th):
    return d*np.cos(th) - q*np.sin(th), d*np.sin(th) + q*np.cos(th)
def svpwm(al, be):
    """Wypełnienia trzech gałęzi falownika: sinus + wstrzyknięcie składowej wspólnej (metoda min-max)."""
    ua, ub, uc = al, -0.5*al + np.sqrt(3)/2*be, -0.5*al - np.sqrt(3)/2*be
    u0 = -(max(ua, ub, uc) + min(ua, ub, uc)) / 2
    return [np.clip(0.5 + (u + u0) / U_dc, 0, 1) for u in (ua, ub, uc)]

# sprawdzenie transformacji: symetryczne prądy 3-fazowe 5 A zsynchronizowane z wirnikiem -> stałe id, iq
th = 1.234
ia, ib, ic = [5*np.cos(th + np.pi/2 - k*2*np.pi/3) for k in range(3)]
print("Clarke+Park prądów 5 A przesuniętych o 90° względem strumienia: id = %.3f A, iq = %.3f A" % tuple(abs(x) if abs(x) < 1e-9 else x for x in park(*clarke(ia, ib, ic), th)))
print(f"maks. amplituda napięcia fazowego: SPWM {U_dc/2:.2f} V, SVPWM {U_dc/np.sqrt(3):.2f} V "
      f"(+{(2/np.sqrt(3)-1)*100:.1f}%)")

# Sterowanie polowo zorientowane: PI dla id (zadane 0) i iq (moment), regulator prędkości PI, falownik uśredniony
dt, T_kon = 50e-6, 0.20                       # okres regulacji = okres PWM 20 kHz
wc = 2*np.pi*800
Kp, Ki = Ld*wc, Rs*wc
Kt = 1.5 * p * psi                             # stała momentu, N·m/A
wcw = 2*np.pi*30                              # pasmo pętli prędkości 30 Hz
Kpw = J * wcw / Kt; Kiw = Kpw * wcw / 5
id_ = iq = w = th_m = ci_d = ci_q = ci_w = 0.0
log = []
for n in range(int(T_kon/dt)):
    t = n*dt
    w_zad = 250.0 if t > 0.005 else 0.0        # rad/s mechanicznie (ok. 2387 obr/min)
    T_obc = 0.05 if t > 0.07 else 0.0
    th_e = p * th_m
    # regulator prędkości -> iq_zad (ograniczenie 10 A)
    e_w = w_zad - w
    iq_zad = np.clip(Kpw*e_w + ci_w, -10, 10)
    if abs(iq_zad) < 10: ci_w += Kiw*e_w*dt
    # regulatory prądu z odsprzężeniem członów krzyżowych
    we = p * w
    ud = Kp*(0 - id_) + ci_d - we*Lq*iq
    uq = Kp*(iq_zad - iq) + ci_q + we*(Ld*id_ + psi)
    ci_d += Ki*(0 - id_)*dt; ci_q += Ki*(iq_zad - iq)*dt
    # ograniczenie wektora napięcia do okręgu SVPWM
    um = np.hypot(ud, uq); umax = U_dc/np.sqrt(3)
    if um > umax: ud, uq = ud*umax/um, uq*umax/um
    da, db, dc = svpwm(*park_odwr(ud, uq, th_e))
    # napięcia fazowe z wypełnień (falownik idealny, uśredniony w okresie PWM) -> z powrotem do dq
    va, vb, vc = (U_dc*d for d in (da, db, dc))
    vn = (va + vb + vc)/3
    vd, vq = park(*clarke(va - vn, vb - vn, vc - vn), th_e)
    # model PMSM w dq
    id_ += dt*(vd - Rs*id_ + we*Lq*iq)/Ld
    iq += dt*(vq - Rs*iq - we*(Ld*id_ + psi))/Lq
    Te = 1.5*p*(psi*iq + (Ld - Lq)*id_*iq)
    w += dt*(Te - B*w - T_obc)/J
    th_m += dt*w
    log.append((t, w, id_, iq, Te, max(da, db, dc)))
log = np.array(log)
t, W, ID, IQ, TE = log[:, 0], log[:, 1], log[:, 2], log[:, 3], log[:, 4]
print(f"rozpędzanie do 250 rad/s: czas do 90% {t[np.argmax(W > 225)]*1e3 - 5:.1f} ms; "
      f"największa wartość bezwzględna id w całym przebiegu {np.abs(ID).max():.3f} A")
print(f"po skoku obciążenia 0,05 N·m: iq = {IQ[-1]:.2f} A (teoria (T+Bω)/(1,5·p·ψ) = {(0.05 + B*W[-1])/(1.5*p*psi):.2f} A), "
      f"prędkość {W[-1]:.1f} rad/s, maks. wypełnienie {log[:, 5].max():.2f}")
```

Rozszerzenia: dodaj błąd kąta czujnika 30° i porównaj prąd potrzebny do tego samego momentu; zadaj 350 rad/s i zaimplementuj osłabianie pola (regulator $i_d$ sterowany nasyceniem napięcia); dla IPMSM ($L_q = 2L_d$) znajdź numerycznie podział prądu MTPA; dodaj prosty obserwator SEM w układzie αβ i porównaj estymowany kąt z rzeczywistym.

## Zadania

1. PMSM z magnesami powierzchniowymi: $p = 4$, $\psi_m = 0\text{,}012$ Wb, $i_q = 5$ A. Ile wynosi moment?
2. Prądy faz w chwili pomiaru: $i_a = 10$ A, $i_b = i_c = -5$ A. Oblicz $i_\alpha$, $i_\beta$, a następnie $i_d$, $i_q$ dla $\theta_e = 90°$.
3. Dlaczego dla silnika z magnesami powierzchniowymi zadaje się $i_d = 0$?
4. O ile procent SVPWM zwiększa wykorzystanie napięcia obwodu DC względem modulacji sinusoidalnej?
5. Silnik z przykładu zasilono z 48 V. Jaka jest maksymalna prędkość bez osłabiania pola (pomijając spadki na rezystancji)?

<details>
<summary>Odpowiedzi</summary>

1. $T = 1\text{,}5\cdot 4\cdot 0\text{,}012\cdot 5 = 0\text{,}36$ N·m
2. $i_\alpha = \frac{2}{3}(10 + 2\text{,}5 + 2\text{,}5) = 10$ A, $i_\beta = 0$; dla $\theta_e = 90°$: $i_d = 0$, $i_q = -10$ A
3. Przy $L_d = L_q$ składnik reluktancyjny znika i moment zależy tylko od $i_q$; każdy prąd $i_d \ne 0$ zwiększa straty w miedzi bez wzrostu momentu (wyjątek — osłabianie pola przy dużych prędkościach)
4. O $2/\sqrt{3} - 1 \approx 15\text{,}5\%$
5. $\omega_e = (48/\sqrt{3})/0\text{,}012 \approx 2309$ rad/s, mechanicznie $\omega_m = 577$ rad/s ≈ 5510 obr/min
</details>

## Źródła

- [SimpleFOC — teoria FOC i modulacji (SinePWM, SVPWM)](https://docs.simplefoc.com/foc_theory)
- [Microchip AN1292 — Sensorless FOC for PMSM Using a PLL Estimator and Field Weakening (PDF)](https://www.microchip.com/content/dam/mchp/documents/OTH/ApplicationNotes/ApplicationNotes/01292A.pdf)
- [MIT 6.685 Electric Machines — maszyny synchroniczne z magnesami trwałymi](https://ocw.mit.edu/courses/6-685-electric-machines-fall-2013)
- [10.06 Przestrzeń stanów](../10-automatyka/06-przestrzen-stanow.md) — obserwatory stanu
