# 32.05 — Falowniki sieciowe i wymagania przyłączeniowe

## Po co to jest

Falownik fotowoltaiczny to nie tylko przekształtnik DC/AC: musi zsynchronizować się z siecią, wstrzykiwać prąd sinusoidalny o małej zawartości harmonicznych, wspierać sieć mocą bierną i reakcją na częstotliwość, wyłączyć się przy zaniku sieci (ochrona przed pracą wyspową) i spełnić kodeks sieci. Miliony falowników w sieci niskiego napięcia zmieniły pracę systemu elektroenergetycznego — dlatego wymagania przyłączeniowe są dziś równie ważne jak sprawność.

## Teoria w pigułce

### Budowa

- **Jednostopniowe** (mostek pełny z łańcucha o wysokim napięciu) i **dwustopniowe** (przetwornica podwyższająca z MPPT + falownik z szyną DC ok. 380–800 V).
- **Mostek H** (jednofazowy) lub trójfazowy z modulacją PWM/SVPWM; topologie wielopoziomowe (NPC, T-type) zmniejszają straty i filtr.
- **Filtr wyjściowy** L lub LCL — tłumi harmoniczne przełączania; LCL wymaga tłumienia rezonansu (pasywnego lub aktywnego w regulacji).
- **Beztransformatorowe** falowniki (najczęstsze) mają duże sprawności (97–98,5%), ale wymagają kontroli prądu upływu do ziemi (pojemność modułów względem ziemi) i monitoringu izolacji; transformatorowe — izolacja galwaniczna kosztem sprawności i masy.
- **Hybrydowe** — dodatkowo dwukierunkowa przetwornica do baterii, praca wyspowa (zasilanie awaryjne) po odłączeniu od sieci.

### Synchronizacja (PLL)

Falownik musi znać fazę i częstotliwość napięcia sieci. W układach jednofazowych standardem jest **SOGI-PLL**: uogólniony integrator drugiego rzędu tworzy z napięcia sieci składową w fazie i składową opóźnioną o 90° ($v_\alpha$, $v_\beta$); po transformacji do układu wirującego z estymowanym kątem $\theta$ składowa $v_q \approx \sin(\varphi - \theta)$ jest sygnałem błędu fazy dla regulatora PI, który wyznacza częstotliwość, a jej całka — kąt. W układach trójfazowych — SRF-PLL po transformacji Clarke/Park ([29.06](../29-napedy-elektryczne/06-pmsm-i-sterowanie-wektorowe.md)), z rozszerzeniami odpornymi na asymetrię (DSOGI, DDSRF).

### Regulacja prądu

Falownik pracuje jako źródło prądowe: zadany prąd w fazie z napięciem (moc czynna) i w kwadraturze (moc bierna). Regulator PR (proporcjonalno-rezonansowy) w układzie stacjonarnym lub PI w układzie dq; kompensacja harmonicznych napięcia sieci; zewnętrzna pętla napięcia szyny DC ustala amplitudę prądu (bilans mocy z MPPT). Nowe wymagania przewidują też falowniki **formujące sieć** (*grid-forming*), zachowujące się jak źródło napięcia z wirtualną inercją.

### Wymagania przyłączeniowe

- **NC RfG** — rozporządzenie (UE) 2016/631: klasy modułów wytwórczych A–D zależnie od mocy i napięcia przyłączenia, wymagania szczegółowe ustalają operatorzy krajowi; dla mikroinstalacji stosuje się normę **EN 50549-1**.
- **Zakresy pracy** napięcia i częstotliwości (bez wyłączania), w tym przejście przez krótkotrwałe zapady napięcia (*FRT*) dla większych instalacji.
- **LFSM-O** — przy nadczęstotliwości (powyżej progu ok. 50,2 Hz) ograniczanie mocy czynnej ze statyzmem (np. 2–12%; przykład w obliczeniach: 5%): $\Delta P/P_{ref} = (f - f_1)/(f_n\,s)$.
- **Moc bierna**: tryby $\cos\varphi$ stały, $\cos\varphi(P)$ i **Q(U)** — przy wysokim napięciu falownik pobiera moc bierną, co obniża wzrost napięcia w punkcie przyłączenia; ograniczenie mocy czynnej P(U) jako ostateczność.
- **Ochrona przed pracą wyspową** (zabezpieczenia napięciowe i częstotliwościowe, ROCOF, aktywne metody przesuwania częstotliwości) — falownik nie może zasilać odłączonego fragmentu sieci, bo zagraża ludziom pracującym przy sieci.
- **Jakość energii**: harmoniczne prądu (EN 61000-3-2/-3-12), składowa stała, migotanie.

### Wzrost napięcia

W długiej linii niskiego napięcia przepływ mocy od prosumenta do transformatora podnosi napięcie: $\Delta U \approx (PR + QX)/U$. Linie nn mają $R > X$, więc moc bierna pomaga tylko częściowo; przy wielu instalacjach na jednym obwodzie napięcie przekracza 253 V (230 V + 10%) i falowniki się wyłączają — to najczęstsza przyczyna „ucieczki” produkcji w słoneczne dni.

## Przykład rozwiązany

SOGI-PLL (próbkowanie 50 kHz, regulator PI z pasmem ok. 20 Hz i tłumieniem ok. 0,7) synchronizujący się z napięciem 230 V: po starcie błąd fazy spada poniżej 1° po 261 ms; po skoku fazy sieci o 20° — po 61 ms; po skoku częstotliwości z 50 do 50,5 Hz estymata ustala się na 50,500 Hz, a błąd fazy nie przekracza 0,87°.

LFSM-O (próg 50,2 Hz, statyzm 5%): przy 50,5 Hz falownik ogranicza moc do 88,0%, przy 51,0 Hz do 68,0%, przy 51,5 Hz do 48,0%.

Przykładowa charakterystyka Q(U) (martwa strefa 0,97–1,03 p.u., pełne $Q_{max} = 0\text{,}44P_n$ przy 0,92 i 1,08 p.u.): przy 1,05 p.u. falownik pobiera $0\text{,}18P_n$ mocy biernej.

Wzrost napięcia w linii nn ($R = 0\text{,}40$ Ω, $X = 0\text{,}15$ Ω, 400 V): eksport 10 kW podnosi napięcie o 10,0 V (2,50%); z poborem 4,4 kvar mocy biernej — o 8,3 V (2,09%); eksport 20 kW — o 20,0 V (5,00%). Moc bierna w sieci nn ogranicza wzrost napięcia tylko o kilkanaście procent, bo $R > X$.

## Typowe pułapki

- **PLL z za szerokim pasmem** — przenosi zniekształcenia i harmoniczne napięcia do prądu; za wąskie — wolno reaguje na skoki fazy.
- **Rezonans filtra LCL bez tłumienia** — oscylacje prądu i wyłączenia przy zmianach impedancji sieci.
- **Ignorowanie prądu upływu falownika beztransformatorowego** — zadziałanie wyłącznika różnicowoprądowego przy wilgoci na modułach.
- **Ustawienia sieciowe falownika dla innego kraju** — inne progi napięcia i częstotliwości niż wymaga operator.
- **Projekt bez analizy wzrostu napięcia** — instalacja na końcu długiej linii wyłącza się w słoneczne południa.

## Ćwiczenie komputerowe

SOGI-PLL synchronizujący się z siecią przy skokach fazy i częstotliwości, charakterystyki LFSM-O i Q(U), wzrost napięcia w linii nn:

```python
import numpy as np

# --- SOGI-PLL: synchronizacja falownika jednofazowego z siecią ---
fs = 50e3
dt = 1/fs
t = np.arange(0, 0.8, dt)
f_siec = np.where(t < 0.4, 50.0, 50.5)                     # skok częstotliwości o 0,5 Hz w chwili 0,4 s
faza = 2*np.pi*np.cumsum(f_siec)*dt + np.where(t >= 0.2, np.radians(20), 0.0)   # skok fazy 20° w 0,2 s
u = 325*np.sin(faza)
k_sogi = 1.41
w_n = 2*np.pi*50
kp, ki = 180.0, 16000.0                                     # PI [rad/s na rad]: pętla ok. 20 Hz, tłumienie ok. 0,7
x1 = x2 = 0.0
theta, w, calka = 0.0, w_n, 0.0
f_est, blad_fazy = [], []
for n in range(len(t)):
    # SOGI: generuje składową w fazie (v_alfa) i w kwadraturze (v_beta)
    e = u[n] - x1
    x1 += w*(k_sogi*e - x2)*dt
    x2 += w*x1*dt                                           # półniejawny Euler (nowe x1) — mniejszy błąd fazy
    v_a, v_b = x1, x2
    amp = np.hypot(v_a, v_b) + 1e-9
    v_q = (v_a*np.cos(theta) + v_b*np.sin(theta)) / amp   # ≈ sin(φ − θ): błąd fazy (v_beta opóźnione o 90°)
    blad_fazy.append(np.angle(np.exp(1j*(faza[n] - theta))))
    calka += ki*v_q*dt
    w = w_n + kp*v_q + calka
    f_est.append(w/(2*np.pi))
    theta = (theta + w*dt) % (2*np.pi)
f_est, blad = np.array(f_est), np.degrees(np.array(blad_fazy))
def czas_ustalenia(t0, prog_deg=1.0):
    m = t >= t0
    zle = np.where(np.abs(blad[m]) > prog_deg)[0]
    return (zle[-1] + 1)*dt if len(zle) else 0.0
print(f"po starcie błąd fazy < 1° po {czas_ustalenia(0.0)*1e3:.0f} ms")
print(f"skok fazy 20°: błąd fazy < 1° po {czas_ustalenia(0.2)*1e3:.0f} ms")
print(f"skok częstotliwości 50 -> 50,5 Hz: estymata (średnia z ostatnich 100 ms) {f_est[t > 0.7].mean():.3f} Hz, maks. błąd fazy po skoku {np.abs(blad[t >= 0.4]).max():.2f}°")

# --- Wymagania sieciowe: ograniczanie mocy przy nadczęstotliwości (LFSM-O) i Q(U) ---
def lfsm_o(f, P, f1=50.2, s=0.05, fn=50.0):
    return P*(1 - max(f - f1, 0)/(fn*s))
for f in (50.0, 50.2, 50.5, 51.0, 51.5):
    print(f"f = {f:.1f} Hz -> moc czynna {lfsm_o(f, 1.0)*100:5.1f} % (statyzm 5 %, próg 50,2 Hz)")
def q_u(U, Qmax=0.44):
    """Przykładowa charakterystyka Q(U): martwa strefa 0,97–1,03 p.u., liniowo do Qmax przy 0,92 i 1,08 p.u."""
    if U < 0.97: return min((0.97 - U)/0.05, 1)*Qmax
    if U > 1.03: return -min((U - 1.03)/0.05, 1)*Qmax
    return 0.0
for U in (0.92, 0.95, 1.00, 1.05, 1.08):
    print(f"U = {U:.2f} p.u. -> Q = {q_u(U):+.2f} Pn (+ oddawanie, − pobór mocy biernej)")
# Wzrost napięcia w punkcie przyłączenia przy eksporcie: ΔU ≈ (P·R + Q·X)/U (linia nn, trzy fazy)
R, X, U = 0.40, 0.15, 400.0
for P, Q in [(10e3, 0), (10e3, -4.4e3), (20e3, 0)]:
    dU = (P*R + Q*X)/U
    print(f"P = {P/1e3:.0f} kW, Q = {Q/1e3:+.1f} kvar: ΔU = {dU:.1f} V ({dU/U*100:.2f} %)")
```

Rozszerzenia: dodaj do napięcia sieci 5% piątej harmonicznej i porównaj błąd fazy dla różnych nastaw PLL; zbuduj regulator prądu PR i model filtra L, sprawdź THD prądu; zaimplementuj aktywną metodę wykrywania pracy wyspowej (przesuwanie częstotliwości, *Sandia frequency shift*) na modelu obciążenia RLC.

## Zadania

1. Dlaczego falownik sieciowy jest zwykle sterowany jako źródło prądowe?
2. Przy jakiej częstotliwości falownik ze statyzmem 4% i progiem 50,2 Hz zredukuje moc o połowę?
3. Instalacja 15 kW oddaje moc przez linię o $R = 0\text{,}3$ Ω (400 V, trzy fazy). O ile wzrośnie napięcie bez mocy biernej?
4. Po co falownikowi ochrona przed pracą wyspową?
5. Czym różni się falownik formujący sieć od nadążającego?

<details>
<summary>Odpowiedzi</summary>

1. Sieć narzuca napięcie; falownik kontroluje moc przez prąd wstrzykiwany w fazie (moc czynna) i w kwadraturze (moc bierna), a regulacja prądu daje też naturalne ograniczenie prądu przy zwarciach
2. $0\text{,}5 = (f - 50\text{,}2)/(50\cdot 0\text{,}04)$ → $f = 51\text{,}2$ Hz
3. $\Delta U = 15\,000\cdot 0\text{,}3/400 = 11\text{,}25$ V (ok. 2,8%)
4. Odłączony fragment sieci zasilany przez falowniki zagraża monterom (linia pozostaje pod napięciem), może mieć złe napięcie i częstotliwość, a ponowne załączenie niezsynchronizowanej wyspy uszkadza urządzenia
5. Nadążający (*grid-following*) mierzy fazę sieci przez PLL i wstrzykuje prąd; formujący (*grid-forming*) sam wytwarza napięcie o określonej amplitudzie i częstotliwości (jak generator synchroniczny), może pracować w sieci bez innych źródeł i wnosi inercję
</details>

## Źródła

- [Rozporządzenie (UE) 2016/631 — NC RfG (EUR-Lex, PDF)](https://eur-lex.europa.eu/eli/reg/2016/631/2016-04-27/eng/pdf)
- [A. Smets i in. — Solar Energy (TU Delft, PDF)](https://courses.edx.org/c4x/DelftX/ET.3034TU/asset/solar_energy_v1.1.pdf) — falowniki i przyłączenie
- [15.08 Baterie i falowniki](../15-energoelektronika-zasilanie/08-baterie-i-falowniki.md)
- [10.05 Regulatory PID](../10-automatyka/05-regulatory-pid.md)
