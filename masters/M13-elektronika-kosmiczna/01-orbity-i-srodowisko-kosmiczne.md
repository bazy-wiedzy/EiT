# M13.01 — Orbity i środowisko kosmiczne

> ścieżka magisterska (II stopień)

## Po co to jest

Orbita decyduje o prawie wszystkim, co projektuje elektronik satelity: o liczbie cykli ładowania baterii (zaćmienie co półtorej godziny), o dawce promieniowania (pasy radiacyjne, anomalia południowoatlantycka), o czasie łączności ze stacją (kilka przelotów po kilka minut), o temperaturach i o budżecie łącza. Ten temat daje minimum mechaniki orbitalnej i opis środowiska kosmicznego potrzebny do wszystkich kolejnych rachunków modułu.

## Teoria w pigułce

### Orbita kołowa i prawa Keplera

- Okres $T = 2\pi\sqrt{r^3/\mu}$, prędkość $v = \sqrt{\mu/r}$, gdzie $\mu = 3\text{,}986\cdot 10^{14}$ m³/s², $r = R_Z + h$.
- Klasy orbit: **LEO** (200–2000 km; większość małych satelitów, okres ok. 90–100 min), **MEO** (np. GNSS ok. 20 000 km), **GEO** (35 786 km, okres równy dobie gwiazdowej — satelita wisi nad punktem równika), orbity silnie eliptyczne (Mołnia), orbity wokół Księżyca i punktów Lagrange'a.
- Elementy orbity: półoś wielka, mimośród, nachylenie $i$, rektascensja węzła wstępującego Ω, argument perygeum, anomalia.

### Spłaszczenie Ziemi i orbita heliosynchroniczna

Spłaszczenie (współczynnik $J_2$) powoduje precesję węzła: $\dot{\Omega} = -\frac32 J_2\sqrt{\mu}R_Z^2\,r^{-7/2}\cos i$. Dobierając nachylenie nieco większe od 90° (ok. 97–99° w LEO), uzyskuje się precesję 360° na rok — **orbita heliosynchroniczna**: satelita przelatuje nad danym punktem zawsze o tej samej lokalnej porze, a kąt między płaszczyzną orbity a Słońcem (β) zmienia się niewiele. Orbita „świt–zmierzch” prawie nie ma zaćmień.

### Zaćmienia

Przy kącie β = 0 i cieniu walcowym czas zaćmienia to ułamek $\arcsin(R_Z/r)/\pi$ okresu — w LEO ok. 35 minut na każdej orbicie, czyli ok. 15 cykli ładowania i rozładowania na dobę i ponad 5000 na rok ([04](04-zasilanie-satelity.md)). W GEO zaćmienia występują tylko w okresach równonocy (do ok. 70 minut dziennie).

### Kontakt ze stacją naziemną

Przy minimalnej elewacji ε kąt środkowy Ziemi do krawędzi zasięgu $\lambda = \arccos\!\left(\frac{R_Z\cos\varepsilon}{r}\right) - \varepsilon$, odległość skośna $d = \sqrt{r^2 - R_Z^2\cos^2\varepsilon} - R_Z\sin\varepsilon$. Satelita LEO na orbicie polarnej jest widoczny ze stacji na średnich szerokościach kilka razy na dobę, po kilka minut — to ogranicza ilość danych ([06](06-lacznosc-satelitarna.md)) i możliwość reakcji operatorów ([07](07-komputer-pokladowy-i-oprogramowanie.md)).

### Środowisko kosmiczne

- **Próżnia** — brak konwekcji (ciepło odprowadza tylko przewodzenie i promieniowanie, [05](05-kontrola-termiczna.md)), odgazowywanie materiałów (wymagania TML/CVCM), zimne spawanie styków, wyładowania w zakresie ciśnień pośrednich (efekt Paschena przy starcie).
- **Promieniowanie** ([02](02-promieniowanie-i-jego-skutki.md)) — pasy Van Allena (protony i elektrony uwięzione w polu magnetycznym), anomalia południowoatlantycka (pas protonów schodzi nisko nad Ameryką Południową), promieniowanie kosmiczne (ciężkie jony), cząstki słoneczne podczas rozbłysków.
- **Tlen atomowy** w LEO — erozja polimerów (Kapton) i srebra.
- **Plazma i ładowanie powierzchni**, wyładowania elektrostatyczne (zwłaszcza w GEO).
- **Mikrometeoroidy i śmieci kosmiczne**; wymóg deorbitacji w ciągu kilku lat po zakończeniu misji (np. 5 lat w regulacjach amerykańskiej FCC).
- **Starty**: wibracje losowe, wstrząsy pirotechniczne, przyspieszenia — elektronika musi przejść testy mechaniczne.

## Przykład rozwiązany

| Wysokość | Okres | Prędkość | Najdłuższe zaćmienie (β = 0) |
|---|---|---|---|
| 400 km | 92,4 min | 7,67 km/s | 39,0% orbity (36,0 min) |
| 550 km | 95,5 min | 7,59 km/s | 37,2% (35,6 min) |
| 800 km | 100,7 min | 7,46 km/s | 34,8% (35,1 min) |
| 35 786 km (GEO) | 1435,7 min | 3,07 km/s | 4,8% (69,3 min) |

Orbita heliosynchroniczna wymaga nachylenia 97,02° na 400 km, 97,58° na 550 km i 98,59° na 800 km.

Kontakt z orbity 550 km: przy minimalnej elewacji 0° odległość skośna 2704 km i najdłuższy przelot 12,2 min, przy 5° — 2205 km i 9,8 min, przy 10° — 1815 km i 7,9 min, przy 20° — 1294 km i 5,4 min. Symulacja doby dla stacji na 52° N (orbita 97,6°, elewacja > 10°) daje 5 przelotów i łącznie ok. 26 minut kontaktu — zaledwie 1,8% doby.

## Typowe pułapki

- **Zakładanie stałej łączności** — satelita LEO przez ponad 95% czasu jest poza zasięgiem własnej stacji; musi działać autonomicznie.
- **Pomijanie zmienności kąta β** — długość zaćmień i oświetlenie paneli zmieniają się w ciągu roku; trzeba policzyć przypadki skrajne.
- **Ignorowanie anomalii południowoatlantyckiej** — większość upsetów w LEO zdarza się podczas jej przelotów.
- **Materiały „ziemskie”** — elektrolity, niektóre tworzywa i kleje odgazowują i zanieczyszczają optykę.

## Ćwiczenie komputerowe

Parametry orbit kołowych, zaćmienia, nachylenie orbity heliosynchronicznej, geometria kontaktu i symulacja przelotów nad stacją przez dobę:

```python
import numpy as np

mu, Re = 3.986004e14, 6371e3          # parametr grawitacyjny Ziemi [m³/s²], średni promień [m]
J2, w_ss = 1.08263e-3, 2*np.pi/(365.2422*86400)   # spłaszczenie, wymagana precesja węzła (1 obrót na rok)

# Okres, prędkość i zaćmienie (orbita kołowa, Słońce w płaszczyźnie orbity: β = 0, cień walcowy)
for h_km in (400, 550, 800, 35786):
    r = Re + h_km*1e3
    T = 2*np.pi*np.sqrt(r**3/mu)
    v = np.sqrt(mu/r)
    f_ec = np.arcsin(Re/r)/np.pi
    print(f"h = {h_km:5d} km: okres {T/60:7.1f} min, prędkość {v/1e3:5.2f} km/s, "
          f"zaćmienie do {f_ec*100:4.1f} % orbity ({f_ec*T/60:5.1f} min)")

# Orbita heliosynchroniczna: nachylenie, przy którym precesja węzła J2 = 360°/rok
for h_km in (400, 550, 800):
    r = Re + h_km*1e3
    cos_i = -w_ss/(1.5*J2*np.sqrt(mu)*Re**2*r**-3.5)
    print(f"orbita heliosynchroniczna h = {h_km} km: nachylenie {np.degrees(np.arccos(cos_i)):.2f}°")

# Kontakt ze stacją naziemną (minimalna elewacja ε): kąt środkowy, odległość skośna, najdłuższy przelot
h = 550e3; r = Re + h; T = 2*np.pi*np.sqrt(r**3/mu)
for eps_deg in (0, 5, 10, 20):
    eps = np.radians(eps_deg)
    lam = np.arccos(Re*np.cos(eps)/r) - eps          # kąt środkowy Ziemi do krawędzi zasięgu
    d = np.sqrt(r**2 - (Re*np.cos(eps))**2) - Re*np.sin(eps)
    t_max = 2*lam/(2*np.pi)*T
    print(f"550 km, elewacja min. {eps_deg:2d}°: odległość skośna {d/1e3:6.0f} km, najdłuższy przelot {t_max/60:4.1f} min")

# Liczba i łączny czas przelotów nad stacją na 52° szerokości (symulacja jednej doby, orbita 97,6°)
inc, lat_gs = np.radians(97.6), np.radians(52.0)
we = 7.2921e-5
t = np.arange(0, 86400, 5.0)
n = 2*np.pi/T
u = n*t                                       # argument szerokości
Omega = w_ss*t                               # precesja (pomijalna w dobie)
x = np.cos(u)*np.cos(Omega) - np.sin(u)*np.cos(inc)*np.sin(Omega)
y = np.cos(u)*np.sin(Omega) + np.sin(u)*np.cos(inc)*np.cos(Omega)
z = np.sin(u)*np.sin(inc)
sat = r*np.vstack([x, y, z])
th = we*t + np.radians(17.0)                  # stacja obraca się z Ziemią (długość 17° E)
gs = Re*np.vstack([np.cos(lat_gs)*np.cos(th), np.cos(lat_gs)*np.sin(th), np.full_like(t, np.sin(lat_gs))])
rel = sat - gs
el = np.degrees(np.arcsin(np.sum(rel*gs, 0)/(np.linalg.norm(rel, axis=0)*Re)))
vis = el > 10
starts = np.flatnonzero(np.diff(vis.astype(int)) == 1)
print(f"stacja 52° N, elewacja > 10°: {len(starts)} przelotów na dobę, łącznie {vis.sum()*5/60:.0f} min kontaktu")
```

Rozszerzenia: dodaj obrót płaszczyzny orbity względem Słońca i policz długość zaćmienia w funkcji kąta β; uwzględnij spłaszczenie i precesję węzła w symulacji wielodniowej; użyj biblioteki `skyfield` z aktualnymi elementami TLE wybranego satelity i porównaj przewidywane przeloty z własnym modelem.

## Zadania

1. Ile wynosi okres orbity kołowej na wysokości 700 km?
2. Ile cykli ładowania baterii wykona satelita na orbicie 550 km w ciągu 3 lat?
3. Dlaczego orbita heliosynchroniczna ma nachylenie większe niż 90°?
4. Policz odległość skośną z wysokości 550 km przy elewacji 30°.
5. Wymień trzy zjawiska środowiska kosmicznego, które nie występują na Ziemi, i ich skutki dla elektroniki.

<details>
<summary>Odpowiedzi</summary>

1. $r$ = 7071 km; $T = 2\pi\sqrt{(7\text{,}071\cdot 10^6)^3/3\text{,}986\cdot 10^{14}} \approx 5918$ s ≈ 98,6 min
2. Ok. 15,1 orbity na dobę × 365 × 3 ≈ 16 500 cykli
3. Precesja węzła $\dot{\Omega} \propto -\cos i$ musi być dodatnia (zgodna z ruchem Ziemi wokół Słońca), więc $\cos i < 0$
4. $d = \sqrt{6921^2 - (6371\cos 30°)^2} - 6371\sin 30° \approx 4178 - 3186 \approx 993$ km
5. Np. próżnia (brak konwekcji — przegrzewanie, odgazowywanie), promieniowanie jonizujące (degradacja, upsety, zatrzaśnięcia), tlen atomowy (erozja powłok), ładowanie elektrostatyczne (wyładowania), duże wahania temperatury (zmęczenie lutów)
</details>

## Źródła

- [MIT 16.851 Satellite Engineering (2003)](https://ocw.mit.edu/courses/16-851-satellite-engineering-fall-2003) — wykłady o mechanice orbit i środowisku kosmicznym
- [NASA — State-of-the-Art of Small Spacecraft Technology](https://www.nasa.gov/smallsat-institute/sst-soa) — rozdziały o platformach i deorbitacji
- [SPENVIS (ESA)](https://spenvis.oma.be/) — generowanie trajektorii i modele środowiska
- [M07.08 Pozycjonowanie GNSS i radionawigacja](../M07-radiolokacja-i-radionawigacja/08-pozycjonowanie-gnss-i-radionawigacja.md) — orbity satelitów nawigacyjnych
