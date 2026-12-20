# M13.04 — Zasilanie satelity

> ścieżka magisterska (II stopień)

## Po co to jest

Podsystem zasilania (EPS) jest najczęstszą przyczyną utraty małych satelitów, zaraz obok łączności. Satelita musi wytworzyć energię z paneli w ciągu ok. 60 minut nasłonecznienia, przetrwać 35 minut zaćmienia na baterii, i robić to ponad 5000 razy w roku, przy degradacji ogniw i baterii, temperaturach od −40 do +80 °C i bez możliwości naprawy. Ten temat pokazuje bilans mocy, dobór paneli i baterii oraz architektury EPS.

## Teoria w pigułce

### Architektura EPS

- **Źródło**: ogniwa trójzłączowe GaInP/GaAs/Ge (sprawność ok. 28–32% w AM0, 1361 W/m²), panele na ścianach lub rozkładane; w większych satelitach — panele obracane (SADA).
- **Regulacja mocy paneli**: **DET** (*direct energy transfer* — panele połączone z magistralą przez przełączniki bocznikujące nadmiar; prostota, wysoka sprawność przy stałej temperaturze) albo **MPPT** (przetwornica śledząca punkt mocy maksymalnej — więcej energii, gdy temperatura i oświetlenie paneli się zmieniają, zwłaszcza po wyjściu z cienia, gdy zimne panele mają wysokie napięcie).
- **Magistrala**: nieregulowana (napięcie baterii) lub regulowana (np. 28 V w dużych satelitach, 3,3/5/12 V w CubeSatach).
- **Bateria**: ogniwa litowo-jonowe (18650 i podobne, ogniwa pryzmatyczne), z ograniczeniem głębokości rozładowania (DoD) dla dużej liczby cykli, grzałka utrzymująca temperaturę ładowania powyżej 0 °C.
- **Dystrybucja**: przełączniki z ograniczeniem prądu dla każdego odbiornika (ochrona przed SEL i zwarciami, [03](03-projektowanie-odporne-na-promieniowanie.md)), pomiar prądów i napięć w telemetrii, wyłączniki rozruchowe (CubeSat musi być wyłączony w wyrzutni — *deployment switches* i *remove-before-flight*).

### Bilans mocy

Wymagana moc paneli w nasłonecznieniu (podejście SMAD):

$$P_{sa} = \frac{P_e T_e / X_e + P_d T_d / X_d}{T_d}$$

$P_e$, $P_d$ — moc odbiorników w zaćmieniu i nasłonecznieniu, $T_e$, $T_d$ — czasy, $X_e$, $X_d$ — sprawności dróg energii (przez baterię i bezpośrednio). Moc ogniwa na koniec misji (EOL) uwzględnia temperaturę (ok. −0,2%/K dla mocy ogniw trójzłączowych), degradację radiacyjną (DD, [02](02-promieniowanie-i-jego-skutki.md)), straty montażu i cosinus kąta padania.

Dla bryły wypukłej obracającej się losowo średnia powierzchnia rzutu to 1/4 całkowitej powierzchni (twierdzenie Cauchy'ego) — panele na wszystkich ścianach CubeSata dają średnio moc odpowiadającą jednej czwartej ogniw ustawionych prostopadle.

### Bateria i cykle

Energia na zaćmienie $E = P_eT_e/\eta$; pojemność $C = E/DoD$. W LEO przy ok. 5500 cykli na rok DoD utrzymuje się zwykle na poziomie 10–30% — mniejsza głębokość rozładowania wydłuża życie ogniw ([32.06](../../modules/32-fotowoltaika-i-magazyny-energii/06-akumulatory-litowo-jonowe.md)). W GEO (ok. 90 cykli rocznie) dopuszcza się głębsze rozładowania.

## Przykład rozwiązany

Satelita 3U na orbicie 550 km (okres 95,5 min, zaćmienie 35,6 min). Odbiorniki (średnio): komputer 0,4 W, ADCS 1,5 W, odbiornik UHF 0,3 W, nadajnik S (8 W, 10% czasu) 0,8 W, ładunek (5 W, 30% czasu) 1,5 W — razem 4,5 W, w zaćmieniu z grzałką baterii 5,0 W. Przy sprawnościach dróg 0,65 i 0,85 panele muszą dawać 9,9 W w nasłonecznieniu.

Ogniwo trójzłączowe 30,18 cm², 29,5% przy 1361 W/m²: na koniec 5-letniej misji (60 °C, degradacja 2,75%/rok, straty montażu 10%) daje 0,88 W przy padaniu prostopadłym. Panele na wszystkich ścianach przy losowym obrocie wymagałyby 45 ogniw — a ściany 3U mieszczą ok. 32. Panele rozkładane skierowane na Słońce: 13 ogniw. Stąd popularność rozkładanych paneli i stabilizacji orientacji na Słońce.

Bateria: energia zaćmienia 3,1 Wh, 5504 cykle na rok (27 518 w 5 lat). Przy DoD 15% — 20,8 Wh (2 ogniwa 18650 po ok. 11 Wh), przy 20% — 15,6 Wh (2 ogniwa), przy 30% — 10,4 Wh (1 ogniwo), przy 50% — 6,2 Wh.

MPPT a połączenie bezpośrednie z baterią 4,1 V (2 ogniwa w szeregu): przy −20 °C punkt mocy maksymalnej daje 2,80 W przy 5,51 V, a połączenie bezpośrednie — 2,13 W (o 24% mniej); przy 28 °C — 2,49 W wobec 2,13 W; przy 80 °C — 2,17 W wobec 2,12 W. MPPT najbardziej opłaca się przy zimnych panelach.

## Typowe pułapki

- **Bilans tylko dla trybu nominalnego** — trzeba policzyć tryb bezpieczny, detumbling, nadawanie przy najdłuższym zaćmieniu i pierwszą dobę po wyrzuceniu (satelita może się obracać i mieć rozładowaną baterię).
- **Ładowanie zimnej baterii** — poniżej ok. 0 °C ładowanie ogniw litowo-jonowych powoduje osadzanie litu; potrzebna grzałka i blokada ładowania.
- **Brak ochrony przed głębokim rozładowaniem** z możliwością samoczynnego wznowienia — satelita z rozładowaną baterią musi się uruchomić z samych paneli.
- **Pominięcie degradacji** — moc na początek misji (BOL) jest o kilkanaście procent większa niż na koniec.

## Ćwiczenie komputerowe

Bilans mocy satelity 3U, moc ogniwa EOL, liczba ogniw dla paneli na ścianach i rozkładanych, pojemność baterii w funkcji DoD oraz porównanie MPPT z połączeniem bezpośrednim:

```python
import numpy as np

# Satelita 3U na orbicie 550 km: okres i najdłuższe zaćmienie z tematu 01
T, Te = 95.5*60, 35.6*60
Td = T - Te
# Bilans obciążeń (średnie moce w danym trybie) [W]
obciazenia = {"komputer pokładowy": 0.4, "ADCS (koła, czujniki)": 1.5, "radio UHF (odbiór ciągły)": 0.3,
              "nadajnik S (10 % czasu, 8 W)": 0.8, "ładunek (kamera, 30 % czasu, 5 W)": 1.5}
P_sr = sum(obciazenia.values())
P_e = P_sr + 0.5                      # w zaćmieniu dochodzi grzałka 0,5 W
for k, v in obciazenia.items(): print(f"  {k:36s}: {v:4.1f} W")
print(f"średnio w nasłonecznieniu {P_sr:.1f} W, w zaćmieniu {P_e:.1f} W")

# Moc wymagana od paneli (SMAD): energia na zaćmienie przez baterię (sprawność drogi Xe) + bieżące zużycie (Xd)
Xe, Xd = 0.65, 0.85                   # sprawność drogi: panel -> bateria -> obciążenie oraz panel -> obciążenie
P_sa = (P_e*Te/Xe + P_sr*Td/Xd)/Td
print(f"wymagana moc paneli w nasłonecznieniu (średnia po orientacji): {P_sa:.1f} W")

# Ogniwa trójzłączowe: 29,5 % przy 1361 W/m², 28 °C; 30,18 cm² na ogniwo
S, eta, A_c = 1361.0, 0.295, 30.18e-4
temp = 1 - 0.0022*(60 - 28)           # spadek o ok. 0,22 %/K przy 60 °C na orbicie
degr = (1 - 0.0275)**5                # degradacja promieniowaniem 2,75 %/rok przez 5 lat (przykład)
P_cell = S*eta*A_c*temp*degr*0.90     # 0,90 — straty montażu, okablowania, niedopasowania
print(f"moc ogniwa na końcu misji przy padaniu prostopadłym: {P_cell:.2f} W")
# Średni cosinus padania: ściany ciała (orientacja losowa/obracająca się) vs panele rozkładane śledzące Słońce
for nazwa, cos_sr in [("panele na wszystkich ścianach, obrót losowy (średni rzut = 1/4 powierzchni)", 0.25),
                      ("panele rozkładane, orientacja na Słońce", 0.90)]:
    print(f"{nazwa}: potrzeba {np.ceil(P_sa/(P_cell*cos_sr)):.0f} ogniw")
print(f"ściany 3U (6 ścian, ok. 7 ogniw na długą ścianę, 2 na krótką): {4*7 + 2*2} ogniw do dyspozycji")

# Bateria: energia zaćmienia, głębokość rozładowania (DoD) i liczba cykli
E_e = P_e*Te/3600/0.95                # Wh (sprawność rozładowania 95 %)
cykle_rok = 365*86400/T
print(f"energia na zaćmienie: {E_e:.1f} Wh, cykli na rok: {cykle_rok:.0f}, w 5 lat: {cykle_rok*5:.0f}")
for DoD in (0.15, 0.20, 0.30, 0.50):
    print(f"DoD {DoD*100:2.0f} %: pojemność baterii {E_e/DoD:5.1f} Wh "
          f"(ogniwa 18650 po ok. 11 Wh: {np.ceil(E_e/DoD/11):.0f} szt.)")

# Śledzenie punktu mocy maksymalnej (MPPT) vs bezpośrednie połączenie z baterią (DET) — prosty model ogniwa
Isc, Voc, n_s = 0.52, 2.70, 2      # ogniwo trójzłączowe, 2 w szeregu
def prad(V, T_c):
    Voc_T = n_s*(Voc - 0.0062*(T_c - 28))
    return Isc*(1 - np.exp((V - Voc_T)/(0.065*n_s)))
V = np.linspace(0, 6, 3000)
for T_c in (-20, 28, 80):
    P = V*np.clip(prad(V, T_c), 0, None)
    V_bat = 4.1                         # stała napięcia baterii 1S przy bezpośrednim połączeniu
    print(f"T = {T_c:3d} °C: MPP {P.max():.2f} W przy {V[P.argmax()]:.2f} V, "
          f"połączenie bezpośrednie z baterią 4,1 V: {V_bat*max(prad(V_bat, T_c), 0):.2f} W")
```

Rozszerzenia: zasymuluj stan naładowania baterii przez dobę z rzeczywistym przebiegiem mocy paneli (obrót satelity, zaćmienia) i zmiennym obciążeniem; dodaj tryb bezpieczny z wyłączeniem ładunku przy SOC < 40%; policz moc z paneli dla orientacji „nadir” zamiast „na Słońce”.

## Zadania

1. Odbiorniki pobierają 8 W stale, zaćmienie 35 min, okres 95 min, $X_e$ = 0,6, $X_d$ = 0,8. Jaka moc paneli jest potrzebna?
2. Dlaczego ogniwo zimne po wyjściu z cienia ma większe napięcie i jak to wykorzystuje MPPT?
3. Satelita 1U (6 ścian 10 × 10 cm) obraca się losowo. Jaka średnia powierzchnia jest oświetlona prostopadle?
4. Bateria 20 Wh, zaćmienie pobiera 4 Wh. Ile wynosi DoD i liczba cykli w ciągu 2 lat na orbicie 95 min?
5. Do czego służą przełączniki rozruchowe w CubeSacie?

<details>
<summary>Odpowiedzi</summary>

1. $(8\cdot 35/0\text{,}6 + 8\cdot 60/0\text{,}8)/60 = (466\text{,}7 + 600)/60 \approx 17\text{,}8$ W
2. Napięcie obwodu otwartego maleje z temperaturą (ok. −6 mV/K na ogniwo trójzłączowe); MPPT przesuwa punkt pracy do wyższego napięcia i odbiera dodatkową moc, zamiast „przyciskać” panel do napięcia baterii
3. 1/4 z 600 cm² = 150 cm²
4. DoD = 20%; ok. 15,2 cykli na dobę × 730 ≈ 11 100 cykli
5. Utrzymują satelitę wyłączonym w wyrzutni (wymóg bezpieczeństwa i nadawania — brak emisji przed wyrzuceniem); po wyrzuceniu zwalniają się i włączają zasilanie, zwykle z odliczaniem przed rozłożeniem anten i pierwszym nadawaniem
</details>

## Źródła

- [NASA — State-of-the-Art of Small Spacecraft Technology](https://www.nasa.gov/smallsat-institute/sst-soa) — rozdział o zasilaniu
- [MIT 16.851 Satellite Engineering (2003)](https://ocw.mit.edu/courses/16-851-satellite-engineering-fall-2003) — wykład o systemach zasilania
- [CubeSat Design Specification Rev. 14.1 (PDF)](https://www.nasa.gov/wp-content/uploads/2018/01/cubesatdesignspecificationrev14_12022-02-09.pdf) — wymagania dotyczące wyłączników i baterii
- [32.04 MPPT i przetwornice PV](../../modules/32-fotowoltaika-i-magazyny-energii/04-mppt-i-przetwornice-pv.md)
- [15.08 Baterie i falowniki](../../modules/15-energoelektronika-zasilanie/08-baterie-i-falowniki.md)
