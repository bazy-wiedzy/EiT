# M10.01 — Podstawy MEMS: skalowanie, struktury i przetwarzanie elektromechaniczne

> ścieżka magisterska (II stopień)

## Po co to jest

Mikrosystemy elektromechaniczne (MEMS) są w każdym telefonie (akcelerometry, żyroskopy, magnetometry, mikrofony, czujniki ciśnienia, filtry radiowe BAW), samochodzie (poduszki powietrzne, stabilizacja toru jazdy, ciśnienie w oponach), dronie, zegarku i projektorze. To elektronika, w której ruchome mikrostruktury krzemowe zamieniają wielkości mechaniczne na elektryczne i odwrotnie. Projektowanie i stosowanie czujników MEMS wymaga zrozumienia, jak zmieniają się prawa fizyki przy zmniejszaniu wymiarów, i jak powstają te struktury — korzystając z technologii z modułu [23](../../modules/23-technologia-mikroelektroniczna/).

## Teoria w pigułce

### Skalowanie

Przy zmniejszeniu wymiaru liniowego $L$ razy: masa i siły bezwładności maleją jak $L^3$, siły powierzchniowe (tarcie, adhezja, napięcie powierzchniowe, siły elektrostatyczne przy stałym natężeniu pola) jak $L^2$, sprężystość jak $L$. Stosunek powierzchni do objętości rośnie jak $1/L$. Skutki: mikrostruktury są sztywne i lekkie (rezonanse w kHz–MHz), tłumienie powietrzem i adhezja (stiction) dominują nad bezwładnością, a siły elektrostatyczne wystarczają do napędu.

### Struktury mechaniczne

- **Belka wspornikowa:** sztywność $k = 3EI/L^3$, $I = wt^3/12$; pierwszy mod $f_0 = \frac{1\text{,}875^2}{2\pi}\sqrt{\frac{EI}{\rho AL^4}}$. Krzem: $E \approx 130$–190 GPa (zależnie od kierunku krystalograficznego; polikrzem ok. 160 GPa), $\rho = 2330$ kg/m³.
- Sprężyny składane (folded), membrany, masy sejsmiczne z otworami (dla trawienia i tłumienia), struktury grzebieniowe.
- **Układ masa–sprężyna–tłumik:** $m\ddot x + b\dot x + kx = F$, $\omega_0 = \sqrt{k/m}$, dobroć $Q = m\omega_0/b$ — tłumienie gazowe (ściskanie warstwy gazu, squeeze film) w czujnikach przyspieszenia, próżnia w żyroskopach i rezonatorach (Q do 10⁴–10⁶).

### Przetwarzanie elektromechaniczne

- **Pojemnościowe:** $C = \varepsilon_0A/g$; zmiana szczeliny (płytki równoległe — czułe, nieliniowe) lub powierzchni zachodzenia (grzebień — liniowe). Odczyt różnicowy $C_1 - C_2$.
- **Siła elektrostatyczna:** $F = \frac{\varepsilon_0AV^2}{2g^2}$ (płytki) — przy płytkach na sprężynie istnieje **napięcie przyciągnięcia (pull-in)** $V_{PI} = \sqrt{\frac{8kg_0^3}{27\varepsilon_0A}}$, powyżej którego płytka gwałtownie się przykleja (stabilne ugięcie tylko do $g_0/3$); grzebień: $F = n\varepsilon_0hV^2/d$, niezależna od przesunięcia.
- **Piezorezystancyjne** (zmiana rezystancji krzemu pod naprężeniem — czujniki ciśnienia, [04](04-czujniki-cisnienia-i-mikrofony.md)), **piezoelektryczne** (AlN, PZT — mikrofony, PMUT, filtry BAW), **magnetyczne** (Lorentz, Hall, AMR/TMR — magnetometry), **termiczne** (akcelerometry z bańką gazu, czujniki przepływu).

### Wytwarzanie

- **Mikroobróbka objętościowa** (bulk): trawienie anizotropowe krzemu (KOH — ściany pod kątem 54,7°), głębokie trawienie reaktywne jonowe DRIE (proces Boscha) — membrany, wnęki, przelotki.
- **Mikroobróbka powierzchniowa:** naprzemienne warstwy strukturalne (polikrzem) i protekcyjne (tlenek), uwalnianie struktur przez wytrawienie warstwy protekcyjnej (HF w fazie gazowej — unika przyklejenia).
- SOI, łączenie płytek (bonding), hermetyczne zamknięcie w próżni lub gazie, integracja z układem ASIC (w jednym układzie lub dwa układy w obudowie). Obudowa wpływa na naprężenia i dryf — część czujnika.

## Przykład rozwiązany

Belki z polikrzemu: 200×20×2 µm — $f_0$ = 66,9 kHz, $k$ = 0,800 N/m; 100×20×2 µm — 267,7 kHz, 6,4 N/m (skrócenie o połowę: $f_0$ ×4, $k$ ×8); 500×50×5 µm — 26,8 kHz, 2,0 N/m.

Płytki 100×100 µm, szczelina 2 µm, sprężyna 1 N/m: $C_0$ = 44,3 fF, napięcie pull-in 5,17 V. Ugięcie: 46,4 nm przy 2 V, 224,8 nm przy 4 V, 560,8 nm przy 5,12 V (blisko granicy $g_0/3$ = 0,67 µm), pojemność rośnie odpowiednio do 45,32; 49,87 i 61,52 fF. Grzebień 100 palców (2 µm grubości, szczelina 2 µm): 0,885 nN/V², przy 10 V — 88,5 nN.

## Typowe pułapki

- **Przenoszenie intuicji makroskopowej** — w mikroskali tłumienie powietrza i siły adhezji często przeważają nad bezwładnością.
- **Praca aktuatora płytkowego blisko pull-in** — małe zakłócenie napięcia i struktura się przykleja (często nieodwracalnie).
- **Pomijanie naprężeń wewnętrznych warstw** i naprężeń od obudowy — wygięcie struktur, dryf zera z temperaturą.
- **Napięcie pomiarowe w odczycie pojemnościowym** — samo pobudzenie wytwarza siłę elektrostatyczną (sprężyna elektrostatyczna obniża częstotliwość rezonansu).
- **Ignorowanie wstrząsów** — upadek telefonu to tysiące g; struktury potrzebują ograniczników ruchu.

## Ćwiczenie komputerowe

Skalowanie, częstotliwość rezonansowa i sztywność belek, kondensator płaski z napięciem pull-in i siła grzebienia:

```python
import numpy as np

eps0 = 8.854e-12
# 1) Skalowanie: zmniejszenie wymiaru L razy — siły objętościowe (ciężar, bezwładność) ~ L^3, powierzchniowe ~ L^2
for L in (1e-2, 1e-3, 1e-4, 1e-5):
    print(f"wymiar {L*1e6:8.0f} µm: stosunek powierzchni do objętości {6/L:9.0f} 1/m")

# 2) Belka wspornikowa z krzemu polikrystalicznego: częstotliwość rezonansowa pierwszego modu
E, rho = 160e9, 2330.0
def f_belki(L, w, t):
    I = w * t**3 / 12
    A = w * t
    return (1.875**2 / (2*np.pi)) * np.sqrt(E * I / (rho * A * L**4))
for L, w, t in ((200e-6, 20e-6, 2e-6), (100e-6, 20e-6, 2e-6), (500e-6, 50e-6, 5e-6)):
    k = 3 * E * (w * t**3 / 12) / L**3
    print(f"belka {L*1e6:.0f}×{w*1e6:.0f}×{t*1e6:.0f} µm: f0 = {f_belki(L, w, t)/1e3:7.1f} kHz, sztywność k = {k:.3f} N/m")

# 3) Kondensator płaski i siła elektrostatyczna; napięcie przyciągnięcia (pull-in) aktuatora
A, g0, k = (100e-6)**2, 2e-6, 1.0
C0 = eps0 * A / g0
V_pi = np.sqrt(8 * k * g0**3 / (27 * eps0 * A))
print(f"płytki 100×100 µm, szczelina 2 µm: C0 = {C0*1e15:.1f} fF, napięcie pull-in (k = 1 N/m) {V_pi:.2f} V, "
      f"stabilne ugięcie maks. g0/3 = {g0/3*1e6:.2f} µm")
for V in (2.0, 4.0, V_pi*0.99):
    # położenie równowagi: k x = eps0 A V^2 / (2 (g0 - x)^2) — rozwiązanie numeryczne (najmniejszy pierwiastek)
    x = np.linspace(0, g0/3, 200001)
    r = k*x - eps0*A*V**2 / (2*(g0 - x)**2)
    i = np.flatnonzero(np.diff(np.sign(r)))[0]
    print(f"V = {V:5.2f} V: ugięcie {x[i]*1e9:6.1f} nm, pojemność {eps0*A/(g0 - x[i])*1e15:6.2f} fF")
# 4) Grzebień (comb drive): siła niezależna od przesunięcia
n, h, d = 100, 2e-6, 2e-6
print(f"grzebień {n} palców, grubość {h*1e6:.0f} µm, szczelina {d*1e6:.0f} µm: F/V² = {n*eps0*h/d*1e9:.3f} nN/V², przy 10 V {n*eps0*h/d*100*1e9:.1f} nN")
```

Rozszerzenia: wyznacz numerycznie ugięcie w funkcji napięcia aż do pull-in i porównaj z $g_0/3$; dodaj efekt sprężyny elektrostatycznej (zmiana efektywnej sztywności $k_e = k - \varepsilon_0AV^2/g^3$) i oblicz przesunięcie częstotliwości rezonansowej; porównaj czułość pojemnościową płytek i grzebienia dla tej samej powierzchni chipa.

## Zadania

1. Jak zmieni się częstotliwość rezonansowa belki, gdy wszystkie wymiary zmniejszymy dwukrotnie?
2. Oblicz $f_0$ i $k$ belki z polikrzemu 300×20×2 µm.
3. Oblicz napięcie pull-in dla płytek 200×200 µm, szczeliny 3 µm i sprężyny 2 N/m.
4. Dlaczego żyroskopy MEMS zamyka się w próżni, a akcelerometry w gazie?
5. Czym różni się mikroobróbka objętościowa od powierzchniowej?

<details>
<summary>Odpowiedzi</summary>

1. $f_0 \sim t/L^2$ — zmniejszenie wszystkich wymiarów dwukrotnie zwiększa $f_0$ dwukrotnie
2. $f_0 \approx 29\text{,}7$ kHz, $k = 3EI/L^3 \approx 0\text{,}237$ N/m
3. $V_{PI} = \sqrt{8\cdot 2\cdot (3\cdot 10^{-6})^3/(27\varepsilon_0(2\cdot 10^{-4})^2)} \approx 6\text{,}7$ V
4. Żyroskop wykorzystuje rezonans trybu napędu i detekcji — wysoka dobroć (próżnia) daje dużą amplitudę przy małej mocy i dużą czułość; akcelerometr powinien mieć płaską charakterystykę i szybko wygasające drgania (Q ok. 0,5–1), co zapewnia tłumienie gazowe
5. Objętościowa — struktury wytrawiane w głąb podłoża (membrany, wnęki, trawienie KOH, DRIE); powierzchniowa — struktury budowane z cienkich warstw osadzanych na podłożu i uwalnianych przez usunięcie warstw protekcyjnych
</details>

## Źródła

- [MIT 6.777J Design and Fabrication of Microelectromechanical Devices (2007)](https://ocw.mit.edu/courses/6-777j-design-and-fabrication-of-microelectromechanical-devices-spring-2007/) — technologia, mechanika, przetwarzanie pojemnościowe i piezorezystancyjne, szum, sprzężenie zwrotne
- [23 Technologia mikroelektroniczna](../../modules/23-technologia-mikroelektroniczna/) — trawienie, osadzanie, litografia
- S. D. Senturia — *Microsystem Design* (książka płatna)
