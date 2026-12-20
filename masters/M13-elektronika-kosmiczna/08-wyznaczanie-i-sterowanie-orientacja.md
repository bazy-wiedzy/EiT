# M13.08 — Wyznaczanie i sterowanie orientacją

> ścieżka magisterska (II stopień)

## Po co to jest

Prawie każda misja wymaga, żeby satelita był skierowany w określoną stronę: panele na Słońce, antena na stację, kamera na cel. Podsystem ADCS (*attitude determination and control*) najpierw wyhamowuje obroty po wyrzuceniu z wyrzutni, potem wyznacza orientację z czujników i utrzymuje ją elementami wykonawczymi wbrew momentom zakłócającym. Ten temat łączy automatykę ([10](../../modules/10-automatyka/)) i fuzję czujników ([M10.07](../M10-mems-i-czujniki-inteligentne/07-fuzja-danych-imu.md)) z fizyką ruchu obrotowego w kosmosie.

## Teoria w pigułce

### Dynamika i kinematyka

Równania Eulera dla bryły sztywnej $I\dot{\omega} + \omega\times I\omega = \tau$; orientację opisuje się kwaternionem lub macierzą kierunkową ($\dot{C} = -[\omega\times]C$). Bez momentów zewnętrznych zachowany jest moment pędu — obrót wokół osi pośredniego momentu bezwładności jest niestabilny, a w obecności rozpraszania energii trwały jest obrót wokół osi największego momentu.

### Czujniki

- **Magnetometr** — tani, wektor pola Ziemi (model IGRF); dokładność rzędu stopni (zakłócenia od prądów w satelicie).
- **Czujniki Słońca** — zgrubne (fotodiody na ścianach) i precyzyjne (ułamki stopnia); nie działają w cieniu.
- **Żyroskopy MEMS** ([M10.03](../M10-mems-i-czujniki-inteligentne/03-zyroskop-mems.md)) — prędkość kątowa, dryf biasu.
- **Gwiazdowy czujnik orientacji** (*star tracker*) — kamera z katalogiem gwiazd; dokładność rzędu sekund kątowych, ale wrażliwy na olśnienie i obroty.
- **GNSS** — położenie i czas (a z kilku anten także orientacja).
- Wyznaczanie: metody statyczne z dwóch wektorów (TRIAD, QUEST — problem Wahby) i filtry (rozszerzony filtr Kalmana z kwaternionem, MEKF).

### Elementy wykonawcze

- **Cewki magnetyczne** (*magnetorquers*) — dipol $m$ w polu $B$ daje moment $\tau = m\times B$; brak części ruchomych, ale moment tylko prostopadły do pola i mały (rzędu µN·m).
- **Koła reakcyjne** — wymiana momentu pędu z satelitą, precyzyjne sterowanie; gromadzą moment pędu od zakłóceń świeckich i wymagają **odciążania** (cewkami lub silnikami).
- **Żyroskopy momentowe** (CMG) — duże momenty w dużych satelitach.
- **Silniki** — duże momenty i manewry orbitalne.

### Algorytmy

- **Detumbling B-dot**: $m = -k\,\dot{B}$ (pochodna pola w układzie satelity) — rozprasza energię obrotu, bo moment $k(\omega\times B)\times B$ jest zawsze przeciwny do składowej prędkości prostopadłej do pola; prosty, odporny, wymaga tylko magnetometru. Prędkość końcowa ok. dwukrotności prędkości orbitalnej (pole w układzie inercjalnym obraca się dwa razy na orbitę).
- **Stabilizacja**: regulator PD na błędzie kwaternionu z kołami reakcyjnymi, sterowanie magnetyczne odciążaniem, stabilizacja pasywna (gradient grawitacji z wysięgnikiem, magnesy stałe z histerezą).

### Momenty zakłócające

Gradient grawitacji $\tau = \frac{3\mu}{2r^3}\lvert I_z - I_y\rvert\sin 2\theta$, aerodynamiczny (zależny od gęstości atmosfery — różnice o rząd wielkości z aktywnością Słońca), ciśnienie promieniowania słonecznego ($4\text{,}56\,\mu\text{N/m}^2$), resztkowy dipol magnetyczny satelity (prądy w pętlach, materiały magnetyczne).

## Przykład rozwiązany

Detumbling satelity 3U (4 kg, $I$ = diag(0,042; 0,042; 0,0067) kg·m²) z początkową prędkością 14,1 °/s, cewkami 0,2 A·m² i wzmocnieniem $k = 4\cdot 10^4$: po pół orbity prędkość spada do 1,15 °/s, po jednej orbicie do 0,26 °/s, po 1,5 orbity do 0,15 °/s; dalej utrzymuje się ok. 0,11–0,13 °/s, czyli ok. dwukrotności prędkości orbitalnej (0,063 °/s).

Momenty zakłócające na 550 km: aerodynamiczny $1\text{,}9\cdot 10^{-9}$ N·m przy gęstości $5\cdot 10^{-14}$ kg/m³ i $1\text{,}9\cdot 10^{-8}$ N·m przy $5\cdot 10^{-13}$ kg/m³ (aktywne Słońce), gradient grawitacji $2\text{,}2\cdot 10^{-8}$ N·m (odchylenie 10°), ciśnienie promieniowania $4\text{,}4\cdot 10^{-9}$ N·m, resztkowy dipol 0,001 A·m² — do $4\text{,}9\cdot 10^{-8}$ N·m.

Przy najgorszym przypadku składowych świeckich (aerodynamika przy aktywnym Słońcu i ciśnienie promieniowania) koło reakcyjne gromadzi 134 µN·m·s na orbitę — koło o pojemności 1,5 mN·m·s nasyci się po ok. 11 orbitach bez odciążania magnetycznego.

## Typowe pułapki

- **Niestabilna integracja numeryczna** — jawny schemat Eulera dla równań Eulera bryły sztywnej sztucznie zwiększa energię obrotu i daje fałszywą niestabilność; potrzebny RK4 lub schemat zachowawczy.
- **Magnetometr obok cewek** — pomiar w trakcie działania cewek jest zakłócony; stosuje się przeplot czasowy (pomiar, potem sterowanie).
- **Pomijanie nasycenia kół** — bez odciążania satelita traci zdolność sterowania po kilku–kilkunastu orbitach.
- **Złe znaki i układy współrzędnych** — najczęstszy błąd w oprogramowaniu ADCS; konieczne testy z rzeczywistą orientacją czujników (np. na stole obrotowym, w klatce Helmholtza).

## Ćwiczenie komputerowe

Symulacja detumblingu algorytmem B-dot (dipolowy model pola, propagacja orientacji macierzą kierunkową, równania Eulera całkowane RK4), momenty zakłócające i kumulacja momentu pędu w kole reakcyjnym:

```python
import numpy as np
mu, Re = 3.986004e14, 6371e3
r = Re + 550e3
n = np.sqrt(mu/r**3); T = 2*np.pi/n
I = np.diag([0.042, 0.042, 0.0067])   # 3U, 4 kg [kg·m²]
Iinv = np.linalg.inv(I)

def B_inercjalne(t, inc=np.radians(97.6)):
    """Pole dipola (oś dipola = oś Ziemi, bez obrotu Ziemi) w położeniu satelity na orbicie kołowej."""
    u = n*t
    p = r*np.array([np.cos(u), np.sin(u)*np.cos(inc), np.sin(u)*np.sin(inc)])
    m_hat = np.array([0, 0, -1.0])
    rh = p/np.linalg.norm(p)
    return 3.12e-5*(Re/r)**3*(3*np.dot(m_hat, rh)*rh - m_hat)
def obrot(C, w, dt):
    """Macierz kierunkowa C (inercjalny -> ciało): dC/dt = −[ω×]C, krok dokładny (wzór Rodriguesa)."""
    th = np.linalg.norm(w)*dt
    if th < 1e-12: return C
    k = w/np.linalg.norm(w)
    K = np.array([[0, -k[2], k[1]], [k[2], 0, -k[0]], [-k[1], k[0], 0]])
    R = np.eye(3) - np.sin(th)*K + (1 - np.cos(th))*K @ K     # obrót układu ciała o −θ
    C = R @ C
    u, _, vt = np.linalg.svd(C)                                # ortonormalizacja
    return u @ vt

# 1) Detumbling algorytmem B-dot: m = −k·dB/dt (pomiar magnetometrem), cewki maks. 0,2 A·m² na oś
C = np.eye(3); w = np.radians([8.0, -6.0, 10.0])   # po odłączeniu od wyrzutni
k, m_max, dt = 4e4, 0.2, 0.5
B_prev = C @ B_inercjalne(0)
zapis = []
for i in range(int(4*T/dt)):
    t = i*dt
    Bb = C @ B_inercjalne(t)
    m = np.clip(-k*(Bb - B_prev)/dt, -m_max, m_max)
    B_prev = Bb
    tau = np.cross(m, Bb)
    f = lambda w_: Iinv @ (tau - np.cross(w_, I @ w_))      # równania Eulera, krok RK4 (Euler jawny jest niestabilny)
    k1 = f(w); k2 = f(w + dt/2*k1); k3 = f(w + dt/2*k2); k4 = f(w + dt*k3)
    w = w + dt/6*(k1 + 2*k2 + 2*k3 + k4)
    C = obrot(C, w, dt)
    if i % int(T/2/dt) == 0: zapis.append((t, np.degrees(np.linalg.norm(w))))
for t, wn in zapis:
    print(f"t = {t/T:4.2f} orbity: prędkość kątowa {wn:6.2f} °/s")

# 2) Momenty zakłócające na 550 km (rzędy wielkości; gęstość atmosfery silnie zależy od aktywności Słońca)
dIz = abs(I[0, 0] - I[2, 2])
tau_gg = 3*mu/(2*r**3)*dIz*np.sin(np.radians(2*10))       # odchylenie 10° od osi lokalnej pionowej
v = np.sqrt(mu/r)
for rho in (5e-14, 5e-13):
    tau_aero = 0.5*rho*v**2*2.2*0.03*0.02                  # Cd 2,2, pole 0,03 m², ramię 2 cm
    print(f"gęstość {rho:.0e} kg/m³: moment aerodynamiczny {tau_aero:.1e} N·m")
tau_srp = 4.56e-6*0.03*(1 + 0.6)*0.02                      # ciśnienie promieniowania, odbicie 0,6, ramię 2 cm
tau_mag = 0.001*3.12e-5*(Re/r)**3*2                         # resztkowy dipol 0,001 A·m² (maks., nad biegunem)
print(f"gradient grawitacji {tau_gg:.1e}, ciśnienie promieniowania {tau_srp:.1e}, resztkowy dipol {tau_mag:.1e} N·m")

# 3) Kumulacja momentu pędu w kołach reakcyjnych i odciążanie
tau_sum = 0.5*5e-13*v**2*2.2*0.03*0.02 + tau_srp   # najgorszy przypadek: aerodynamika + ciśnienie promieniowania
                                                    # (gradient i pole magnetyczne w dużej części uśredniają się po orbicie)
H_orb = tau_sum*T
H_max = 1.5e-3                                             # koło 1,5 mN·m·s
print(f"przyrost momentu pędu: {H_orb*1e6:.1f} µN·m·s na orbitę -> nasycenie koła po ok. {H_max/H_orb:.0f} orbitach "
      f"bez odciążania magnetycznego")
```

Rozszerzenia: dodaj obrót Ziemi i nachylenie osi dipola (lub model IGRF z biblioteki `ppigrf`); zaimplementuj wyznaczanie orientacji metodą TRIAD z wektorów Słońca i pola magnetycznego z szumem; dodaj regulator PD z kołami reakcyjnymi i odciążanie cewkami $m = k(h\times B)/\lvert B\rvert^2$.

## Zadania

1. Cewka o dipolu 0,2 A·m² w polu 30 µT prostopadłym do dipola — jaki moment wytwarza?
2. Dlaczego algorytm B-dot nie wymaga znajomości orientacji?
3. Satelita o $I$ = 0,04 kg·m² obraca się z prędkością 10 °/s. Ile czasu zajmie wyhamowanie stałym momentem 5 µN·m?
4. Co to jest odciążanie kół reakcyjnych i dlaczego jest potrzebne?
5. Wymień dwa czujniki, które pozwalają wyznaczyć pełną orientację w cieniu Ziemi.

<details>
<summary>Odpowiedzi</summary>

1. $\tau = mB = 0\text{,}2\cdot 30\cdot 10^{-6} = 6\,\mu\text{N}\cdot\text{m}$
2. Pochodna pola mierzona w układzie satelity zawiera bezpośrednio informację o obrocie ($\dot{B}_b \approx -\omega\times B_b$); sterowanie wynika z samego pomiaru magnetometru
3. $H = 0\text{,}04\cdot 0\text{,}1745 \approx 6\text{,}98\cdot 10^{-3}$ N·m·s; $t = H/\tau \approx 1396$ s ≈ 23 min
4. Zakłócenia świeckie zwiększają moment pędu kół aż do ich maksymalnej prędkości; odciążanie to wytwarzanie zewnętrznego momentu (cewkami lub silnikami), podczas gdy koła zwalniają, utrzymując orientację
5. Np. gwiazdowy czujnik orientacji (sam daje pełną orientację) albo magnetometr z żyroskopami i filtrem (propagacja orientacji przez cień); czujniki Słońca w cieniu nie działają
</details>

## Źródła

- [MIT 16.851 Satellite Engineering (2003)](https://ocw.mit.edu/courses/16-851-satellite-engineering-fall-2003) — wykład o ADCS
- [NASA — State-of-the-Art of Small Spacecraft Technology](https://www.nasa.gov/smallsat-institute/sst-soa) — rozdział o naprowadzaniu, nawigacji i sterowaniu
- [M10.07 Fuzja danych IMU](../M10-mems-i-czujniki-inteligentne/07-fuzja-danych-imu.md)
- [10.06 Przestrzeń stanów](../../modules/10-automatyka/06-przestrzen-stanow.md)
