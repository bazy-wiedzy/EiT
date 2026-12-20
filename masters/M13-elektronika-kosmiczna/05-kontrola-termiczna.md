# M13.05 — Kontrola termiczna

> ścieżka magisterska (II stopień)

## Po co to jest

W próżni nie ma konwekcji: ciepło z elektroniki trzeba doprowadzić przewodzeniem do powierzchni, a potem wypromieniować w przestrzeń. Jednocześnie Słońce grzeje z mocą ok. 1360 W/m², Ziemia odbija część tego światła i świeci w podczerwieni, a w cieniu wszystko szybko stygnie. Temperatury elektroniki, baterii i optyki muszą zostać w dopuszczalnych zakresach przez całą misję. Elektronik musi umieć oszacować temperatury, rozumieć rolę powłok i radiatorów oraz projektować płytki z myślą o odprowadzaniu ciepła bez powietrza.

## Teoria w pigułce

### Bilans cieplny

$$\alpha S A_{s} + \alpha S a F A_{a} + \varepsilon q_{IR} F A_{IR} + Q_{wew} = \varepsilon\sigma A T^4 + m c\frac{dT}{dt}$$

- $S$ — strumień słoneczny (1322–1414 W/m² w ciągu roku), $a$ — albedo Ziemi (ok. 0,25–0,35), $q_{IR}$ — promieniowanie podczerwone Ziemi (ok. 220–260 W/m²), $F$ — współczynnik widzenia Ziemi ($(R_Z/r)^2$ dla płytki skierowanej w nadir), $Q_{wew}$ — moc rozpraszana przez elektronikę.
- **Pochłanialność α** (dla widma słonecznego) i **emisyjność ε** (w podczerwieni) — o temperaturze równowagi w słońcu decyduje stosunek α/ε: czarna farba i ogniwa ok. 1, biała farba ok. 0,2 (chłodna), polerowany metal ok. 3 i więcej (bardzo gorący w słońcu, ale słabo stygnie w cieniu).
- **Przypadki projektowe**: gorący (peryhelium, największe albedo i IR, maksymalna moc wewnętrzna, minimalne zaćmienie) i zimny (aphelium, najdłuższe zaćmienie, tryb bezpieczny z minimalną mocą).

### Środki kontroli

- **Pasywne**: powłoki (farby, taśmy, anodowanie, OSR — lustra optyczne), izolacja wielowarstwowa (MLI), radiatory, przewodzenie przez konstrukcję, przekładki izolujące, rurki cieplne, materiały zmiennofazowe.
- **Aktywne**: grzałki z termostatami lub sterowaniem z komputera (zwłaszcza bateria), żaluzje, pętle cieczowe w dużych satelitach.

### Elektronika w próżni

Ciepło z elementów płynie przez wyprowadzenia, pola miedzi i przelotki do płytki, a z niej przez mocowania do konstrukcji — bez powietrza element mocy na płytce bez ścieżki termicznej przegrzeje się znacznie bardziej niż w laboratorium. Stosuje się grube warstwy miedzi, przelotki termiczne, podkładki termoprzewodzące, ramki odprowadzające ciepło z płytki. Cykle temperaturowe (ok. 15 na dobę) zmęczają połączenia lutowane — ważny dobór materiałów i obudów. Testy: próżnia termiczna (TVAC), cykle termiczne.

### Modele

Model jednowęzłowy (cały satelita jako jedno ciało) daje rząd wielkości; projekt wymaga modelu wielowęzłowego (sieć rezystancji przewodzenia i promieniowania, programy typu ESATAN-TMS lub otwarte narzędzia) skalibrowanego testami.

## Przykład rozwiązany

Sześcian 1U (10 cm) obracający się losowo, gorący przypadek z mocą wewnętrzną 2 W i zimny (równowaga w cieniu, 0,5 W). Współczynnik widzenia Ziemi przez ścianę nadirową na 550 km: 0,847.

| Pokrycie | α/ε | Gorący przypadek | Zimny (równowaga w cieniu) |
|---|---|---|---|
| ogniwa słoneczne | 1,07 | 37,7 °C | −109,6 °C |
| czarna farba | 1,08 | 38,1 °C | −109,9 °C |
| biała farba | 0,23 | −38,8 °C | −109,9 °C |
| anodowane Al | 0,53 | −1,9 °C | −108,3 °C |
| polerowane Al | 3,00 | 158,8 °C | −30,2 °C |
| MLI (Kapton) | 0,62 | 6,9 °C | −106,6 °C |

Temperatury „zimne” to równowaga przy nieskończenie długim cieniu — w rzeczywistości zaćmienie trwa 35 minut i pojemność cieplna ogranicza spadek. Model przejściowy (1,3 kg, $c$ = 900 J/(kg·K), pokrycie ogniwami, moc 1 W) daje w stanie ustalonym wahania od −12,1 do 12,2 °C na orbicie (24,3 K).

Radiator przy 20 °C ($\varepsilon$ = 0,85, w cieniu, pochłania 80 W/m² z Ziemi): odprowadzenie 20 W wymaga 0,072 m² (725 cm²), 50 W — 0,181 m², 200 W — 0,725 m². Elektronika dużej mocy w kosmosie jest ograniczona powierzchnią radiatorów.

## Typowe pułapki

- **Projektowanie płytki jak dla powietrza** — w próżni nie ma chłodzenia konwekcyjnego; obliczenia z kart katalogowych ($R_{th,JA}$) są nieaktualne.
- **Mylenie α i ε** — biała farba ma niską pochłanialność słoneczną, ale wysoką emisyjność w podczerwieni; dla podczerwieni „biała” powierzchnia jest czarna.
- **Pomijanie degradacji powłok** — promieniowanie UV i tlen atomowy zwiększają α w czasie misji.
- **Bateria bez grzałki** — w zimnym przypadku temperatura spada poniżej dopuszczalnej do ładowania.

## Ćwiczenie komputerowe

Temperatury równowagi dla różnych powłok w przypadkach gorącym i zimnym, przebieg temperatury na orbicie w modelu jednowęzłowym i powierzchnia radiatora:

```python
import numpy as np
sig = 5.670e-8
S_hot, S_cold = 1414.0, 1322.0        # stała słoneczna: peryhelium / aphelium [W/m²]
a_hot, a_cold = 0.35, 0.25            # albedo Ziemi (orientacyjnie)
IR_hot, IR_cold = 261.0, 218.0        # promieniowanie podczerwone Ziemi [W/m²]
Re, h = 6371e3, 550e3
F_nadir = (Re/(Re + h))**2
print(f"współczynnik widzenia Ziemi przez ścianę nadirową na 550 km: {F_nadir:.3f}")

# Sześcian 1U (10 cm): temperatura równowagi w nasłonecznieniu, obrót losowy (średni rzut = A/4)
A = 6*0.1**2
def T_rown(alfa, eps, S, alb, IR, Q_int, slonce=True):
    # słońce: rzut A/4; albedo i IR Ziemi: średnio ok. 1/6 powierzchni widzi Ziemię z F_nadir (uproszczenie)
    Q = Q_int + eps*IR*F_nadir*A/6
    if slonce: Q += alfa*S*A/4 + alfa*S*alb*F_nadir*A/6
    return (Q/(eps*sig*A))**0.25 - 273.15
for nazwa, al, ep in [("ogniwa słoneczne", 0.91, 0.85), ("czarna farba", 0.95, 0.88),
                      ("biała farba", 0.20, 0.88), ("anodowane Al (przezroczyste)", 0.40, 0.75),
                      ("polerowane Al", 0.15, 0.05), ("MLI (warstwa zewn. Kapton)", 0.40, 0.65)]:
    Th = T_rown(al, ep, S_hot, a_hot, IR_hot, 2.0)
    Tc = T_rown(al, ep, S_cold, a_cold, IR_cold, 0.5, slonce=False)
    print(f"{nazwa:28s} α/ε = {al/ep:5.2f}: gorący przypadek {Th:6.1f} °C, zimny (zaćmienie, równowaga) {Tc:6.1f} °C")

# Przebieg temperatury na orbicie (model jednowęzłowy): masa 1,3 kg, c = 900 J/(kg·K), pokrycie ogniwami
m, c = 1.3, 900.0
al, ep = 0.91, 0.85
T_orb, Te = 95.5*60, 35.6*60
dt = 10.0
Tk = 273.15
hist = []
for k in range(int(6*T_orb/dt)):
    t = (k*dt) % T_orb
    slonce = t >= Te
    Q = 1.0 + ep*237*F_nadir*A/6
    if slonce: Q += al*1361*A/4 + al*1361*0.3*F_nadir*A/6
    Tk += dt*(Q - ep*sig*A*Tk**4)/(m*c)
    if k*dt >= 5*T_orb: hist.append(Tk - 273.15)
print(f"1U na orbicie (stan ustalony): od {min(hist):.1f} do {max(hist):.1f} °C, wahanie {max(hist) - min(hist):.1f} K")

# Powierzchnia radiatora dla elektroniki 50 W przy 20 °C (ε = 0,85), radiator w cieniu, absorbuje 80 W/m² z Ziemi
for Q_el in (20, 50, 200):
    q_net = 0.85*sig*(293.15**4) - 80
    print(f"rozpraszana moc {Q_el:3d} W: radiator {Q_el/q_net:.3f} m² ({Q_el/q_net*1e4:.0f} cm²)")
```

Rozszerzenia: zbuduj model trzywęzłowy (konstrukcja, płytka elektroniki, bateria) z przewodnościami i promieniowaniem między węzłami; dodaj grzałkę baterii z termostatem i policz energię grzania na orbitę; zbadaj wpływ kąta β na zakres temperatur.

## Zadania

1. Płyta o $\alpha$ = 0,9 i $\varepsilon$ = 0,9 jest oświetlona prostopadle z jednej strony (1361 W/m²) i promieniuje obiema stronami. Jaka jest temperatura równowagi?
2. Dlaczego polerowane aluminium w słońcu nagrzewa się bardziej niż czarna farba?
3. Ile mocy wypromieniowuje 0,1 m² radiatora o $\varepsilon$ = 0,85 przy 300 K w zimną przestrzeń?
4. Po co stosuje się MLI?
5. Jak zmienić płytkę z przetwornicą 5 W, by działała w próżni?

<details>
<summary>Odpowiedzi</summary>

1. $0\text{,}9\cdot 1361 = 2\cdot 0\text{,}9\cdot\sigma T^4$ → $T = (1361/(2\sigma))^{1/4} \approx 331$ K ≈ 58 °C
2. Ma bardzo małą emisyjność (ok. 0,05), więc przy niewielkiej pochłanialności (0,15) i tak ma α/ε ≈ 3 — słabo oddaje ciepło promieniowaniem
3. $0\text{,}85\cdot 5\text{,}67\cdot 10^{-8}\cdot 300^4\cdot 0\text{,}1 \approx 39$ W
4. Izolacja wielowarstwowa (kilkanaście warstw metalizowanej folii z przekładkami) bardzo silnie ogranicza wymianę ciepła przez promieniowanie — izoluje elementy od Słońca, Ziemi i zimnej przestrzeni
5. Np. pola miedzi i przelotki termiczne pod elementami mocy, grube warstwy miedzi, podkładka termoprzewodząca między płytką a konstrukcją lub ramką, mocowanie przy elementach mocy, sprawdzenie temperatur w teście próżniowym
</details>

## Źródła

- [MIT 16.851 Satellite Engineering (2003)](https://ocw.mit.edu/courses/16-851-satellite-engineering-fall-2003) — wykład o systemach kontroli termicznej
- [NASA — State-of-the-Art of Small Spacecraft Technology](https://www.nasa.gov/smallsat-institute/sst-soa) — rozdział o kontroli termicznej
- [15.07 Termika, płytka, EMI](../../modules/15-energoelektronika-zasilanie/07-termika-plytka-emi.md)
- [16 PCB, EMC i konstrukcja](../../modules/16-pcb-emc-konstrukcja/)
