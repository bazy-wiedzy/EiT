# 32.01 — Zasoby energii słonecznej: geometria, promieniowanie, uzysk

## Po co to jest

Zanim dobierze się moduły i falownik, trzeba wiedzieć, ile energii słonecznej dociera do płaszczyzny modułów w danym miejscu, jak rozkłada się w ciągu dnia i roku i jak zależy od nachylenia i orientacji dachu. To decyduje o uzysku, opłacalności i doborze magazynu. Ten temat buduje model od położenia Słońca do rocznego uzysku w kWh na kWp — tego samego rzędu obliczeń wykonują narzędzia takie jak PVGIS.

## Teoria w pigułce

### Promieniowanie poza atmosferą i w atmosferze

- **Stała słoneczna** ok. 1361 W/m² (zmienia się o ±3,3% w ciągu roku przez eliptyczność orbity).
- Atmosfera osłabia promieniowanie zależnie od drogi optycznej — **masy powietrza** $AM \approx 1/\cos z$ (dokładniej wzór Kastena–Younga przy dużych kątach zenitalnych $z$). Widmo wzorcowe AM1,5 i natężenie 1000 W/m² to **warunki STC**, w których podaje się moc modułów.
- Składowe: **bezpośrednia** (DNI — na płaszczyznę prostopadłą do promieni), **rozproszona** (DHI — z całego nieba), **odbita** od podłoża (albedo $\rho \approx 0\text{,}2$, śnieg do 0,8). Na płaszczyźnie poziomej: $GHI = DNI\cos z + DHI$.
- W Polsce roczne nasłonecznienie poziome to ok. 1000–1150 kWh/m², z czego ok. połowa to promieniowanie rozproszone; ok. 75% energii przypada na kwiecień–wrzesień.

### Geometria Słońca

- Deklinacja $\delta \approx 23\text{,}45°\sin\bigl(2\pi(284 + n)/365\bigr)$, kąt godzinny $\omega = 15°(t_{sł} - 12)$ (czas słoneczny).
- Kąt zenitalny: $\cos z = \sin\varphi\sin\delta + \cos\varphi\cos\delta\cos\omega$ ($\varphi$ — szerokość geograficzna).
- Kąt padania na płaszczyznę o nachyleniu $\beta$ i azymucie $\gamma$: $\cos\theta = \cos z\cos\beta + \sin z\sin\beta\cos(a_s - \gamma)$, gdzie $a_s$ to azymut Słońca.

### Promieniowanie na płaszczyznę nachyloną (model izotropowy)

$$G_{POA} = DNI\cos\theta + DHI\,\frac{1 + \cos\beta}{2} + \rho\,GHI\,\frac{1 - \cos\beta}{2}$$

Dokładniejsze modele (Perez, Hay–Davies) uwzględniają jaśniejszy obszar wokół Słońca i horyzontu. Pomiary zwykle dają tylko GHI — rozdział na DNI i DHI wykonuje się korelacjami ze współczynnika przejrzystości $k_t = GHI/G_{0h}$ (np. Erbs).

### Uzysk instalacji

- **Uzysk właściwy** $Y_f$ [kWh/kWp] — energia AC na kWp mocy STC; w Polsce ok. 900–1100 kWh/kWp.
- **Współczynnik wydajności** (*performance ratio*) $PR = Y_f/Y_r$, gdzie $Y_r = H_{POA}/1\,\text{kW/m}^2$ — straty temperaturowe, okablowania, niedopasowania, falownika, zabrudzeń, śniegu, zacienień; typowo 0,80–0,90.
- **Optymalne nachylenie** w Polsce ok. 35–40° na południe; odchylenie o ±20° od optimum lub orientacja wschód–zachód obniża uzysk roczny umiarkowanie, ale zmienia profil dobowy (wschód–zachód: płaski, dłuższy — korzystny dla autokonsumpcji).
- Zacienienie od kominów, drzew i sąsiednich rzędów modułów — analiza horyzontu i odstępów między rzędami (cień przy najniższym Słońcu zimą).

## Przykład rozwiązany

Model dla Warszawy (52,2° N): położenie Słońca co 15 minut, model nieba bezchmurnego (Meinel), dni pogodne i pochmurne dobrane tak, by odtworzyć typowe miesięczne sumy nasłonecznienia (od 15 kWh/m² w grudniu do 160 kWh/m² w lipcu). Roczne nasłonecznienie poziome 1030 kWh/m², udział promieniowania rozproszonego 52%.

| Nachylenie (południe) | 0° | 15° | 30° | 35° | 40° | 45° | 60° | 90° |
|---|---|---|---|---|---|---|---|---|
| $H_{POA}$ [kWh/m²] | 1030 | 1131 | 1183 | 1188 | 1187 | 1180 | 1124 | 872 |

Optimum wypada przy 37°, a maksimum jest płaskie — między 30° a 45° różnica to ok. 1%. Przy 35° orientacja wschodnia lub zachodnia daje 957 kWh/m² (81% południa), południowo-wschodnia 1122 kWh/m² (94%). Z $PR = 0\text{,}85$ instalacja 35°/południe daje ok. 1010 kWh/kWp rocznie — zgodnie z typowymi wynikami PVGIS dla centralnej Polski.

## Typowe pułapki

- **Mylenie mocy szczytowej (kWp) z energią (kWh)** — kWp to moc w STC, które rzadko występują; energię daje dopiero nasłonecznienie i PR.
- **Uśrednianie promieniowania przed liczeniem kąta padania** — nieliniowość (cos θ, rozdział na składowe) wymaga obliczeń w krokach godzinowych lub krótszych.
- **Czas zegarowy zamiast słonecznego** — w Polsce przesunięcie sięga ponad 1,5 h latem (czas letni i długość geograficzna).
- **Zakładanie, że strome nachylenie zawsze szkodzi** — zimą i przy śniegu (samooczyszczanie) bywa korzystne, a w instalacjach z magazynem liczy się też profil, nie tylko suma roczna.
- **Pomijanie zacienienia od rzędów modułów na dachu płaskim** — zimą cienie są wielokrotnie dłuższe od wysokości przeszkody.

## Ćwiczenie komputerowe

Położenie Słońca, rozdział promieniowania, promieniowanie na płaszczyznę nachyloną dla różnych nachyleń i orientacji, roczny uzysk:

```python
import numpy as np

lat = np.radians(52.2)                                     # Warszawa
dni_mies = np.array([31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31])
GHI_mies = np.array([20, 35, 75, 115, 150, 155, 160, 135, 90, 55, 25, 15], float)  # typowe nasłonecznienie [kWh/m²]
dzien = np.arange(365)
miesiac = np.repeat(np.arange(12), dni_mies)
godz = np.arange(0, 24, 0.25) + 0.125                      # czas słoneczny, krok 15 min
D, H = np.meshgrid(dzien, godz, indexing="ij")
delta = np.radians(23.45) * np.sin(2*np.pi*(284 + D + 1)/365)     # deklinacja
omega = np.radians(15*(H - 12))                                    # kąt godzinny
cos_z = np.sin(lat)*np.sin(delta) + np.cos(lat)*np.cos(delta)*np.cos(omega)
cos_z = np.clip(cos_z, 0, 1)
z = np.arccos(cos_z)
az = np.arctan2(np.sin(omega), np.cos(omega)*np.sin(lat) - np.tan(delta)*np.cos(lat))   # azymut od południa (+ na zachód)
G0 = 1361*(1 + 0.033*np.cos(2*np.pi*(D + 1)/365))
AM = np.where(cos_z > 0.01, 1/(cos_z + 0.50572*(96.07995 - np.degrees(z))**-1.6364), np.inf)  # Kasten–Young
DNI_cs = np.where(cos_z > 0.01, G0*0.7**(AM**0.678), 0.0)                      # Meinel
GHI_cs = DNI_cs*cos_z/0.8                                                                   # pogodnie: ok. 20 % rozproszonego
# zachmurzenie: każdy dzień jest pogodny (model nieba bezchmurnego) albo pochmurny (40 % i samo promieniowanie
# rozproszone); udział dni pogodnych dobrany tak, by odtworzyć typowe sumy miesięczne
rng = np.random.default_rng(1)
dt = 0.25
k = GHI_mies / np.array([GHI_cs[miesiac == m].sum()*dt/1000 for m in range(12)])
F_POCH = 0.4                                               # dzień pochmurny: 40 % promieniowania dnia pogodnego
p_pog = np.clip((k - F_POCH)/(1 - F_POCH), 0, 1)
pogodny = np.zeros(365, bool)
for m in range(12):
    idx = np.where(miesiac == m)[0]
    n = int(round(p_pog[m]*len(idx)))
    pogodny[rng.choice(idx, n, replace=False)] = True
skala = np.array([GHI_mies[m] / (GHI_cs[miesiac == m].sum()*dt/1000 *
                  (pogodny[miesiac == m].mean() + F_POCH*(1 - pogodny[miesiac == m].mean()))) for m in range(12)])
f = np.where(pogodny, 1.0, F_POCH) * skala[miesiac]
GHI = GHI_cs * f[:, None]
DHI = np.where(pogodny[:, None], 0.2*GHI_cs*skala[miesiac][:, None], GHI)   # pochmurno: całe promieniowanie rozproszone
DNI = np.where(pogodny[:, None], DNI_cs*skala[miesiac][:, None], 0.0)
print(f"roczne nasłonecznienie poziome: {GHI.sum()*dt/1000:.0f} kWh/m², udział rozproszonego {DHI.sum()/GHI.sum()*100:.0f} %")
def poa(beta_deg, gamma_deg, rho=0.2):
    b, g = np.radians(beta_deg), np.radians(gamma_deg)
    cos_t = np.cos(z)*np.cos(b) + np.sin(z)*np.sin(b)*np.cos(az - g)
    E = DNI*np.clip(cos_t, 0, None) + DHI*(1 + np.cos(b))/2 + rho*GHI*(1 - np.cos(b))/2
    return E.sum()*dt/1000
for beta in (0, 15, 30, 35, 40, 45, 60, 90):
    print(f"nachylenie {beta:2d}°, południe: {poa(beta, 0):6.0f} kWh/m²")
best = max(range(0, 91), key=lambda b: poa(b, 0))
print(f"optymalne nachylenie: {best}°")
for nazwa, g in [("wschód", -90), ("zachód", 90), ("południowy wschód", -45)]:
    print(f"35°, {nazwa}: {poa(35, g):6.0f} kWh/m² ({poa(35, g)/poa(35, 0)*100:.0f} % południa)")
PR = 0.85
print(f"uzysk instalacji 35°/południe przy PR = {PR}: {poa(35, 0)*PR:.0f} kWh/kWp rocznie")
```

Rozszerzenia: pobierz z PVGIS godzinowe dane dla swojej lokalizacji (plik CSV) i porównaj z modelem; dodaj model Pereza (lub użyj biblioteki pvlib); policz minimalny odstęp rzędów modułów na dachu płaskim, przy którym 21 grudnia o 10:00–14:00 nie ma zacienienia.

## Zadania

1. Oblicz kąt zenitalny Słońca w południe słoneczne 21 czerwca i 21 grudnia w Warszawie (52,2° N).
2. Moduł nachylony pod kątem 35° na południe. Ile wynosi udział promieniowania rozproszonego „widzianego” przez moduł w modelu izotropowym?
3. Instalacja 8 kWp wyprodukowała 7600 kWh, a nasłonecznienie na płaszczyznę modułów wyniosło 1150 kWh/m². Ile wynosi PR?
4. Dlaczego instalacja wschód–zachód może być korzystniejsza dla domu bez magazynu, mimo mniejszego uzysku rocznego?
5. Co oznacza warunek STC i dlaczego moc w STC rzadko jest osiągana w praktyce?

<details>
<summary>Odpowiedzi</summary>

1. Czerwiec: $z = \varphi - \delta = 52\text{,}2° - 23\text{,}45° = 28\text{,}75°$ (Słońce 61,25° nad horyzontem); grudzień: $z = 52\text{,}2° + 23\text{,}45° = 75\text{,}65°$ (14,35° nad horyzontem)
2. $(1 + \cos 35°)/2 \approx 0\text{,}91$ — 91% promieniowania rozproszonego z poziomu
3. $Y_f = 7600/8 = 950$ kWh/kWp, $Y_r = 1150$ h, $PR = 950/1150 \approx 0\text{,}83$
4. Produkcja rozkłada się na rano i popołudnie, zgodniej z zużyciem domu — większa autokonsumpcja i mniej energii oddawanej w południe, gdy jej wartość rynkowa jest najniższa
5. 1000 W/m², temperatura ogniwa 25 °C, widmo AM1,5; w słońcu przy 1000 W/m² ogniwa nagrzewają się do 50–60 °C (moc spada o ok. 0,3–0,4%/K), a natężenie 1000 W/m² na płaszczyźnie modułu występuje w Polsce rzadko
</details>

## Źródła

- [PVEducation — Properties of sunlight](https://pveducation.org/pvcdrom/welcome-to-pvcdrom)
- [PVGIS (JRC)](https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis_en) i [podręcznik użytkownika](https://joint-research-centre.ec.europa.eu/pvgis/docs/usermanual_en)
- [A. Smets i in. — Solar Energy (TU Delft, PDF)](https://courses.edx.org/c4x/DelftX/ET.3034TU/asset/solar_energy_v1.1.pdf) — rozdziały o promieniowaniu i systemach
- [11.08 Propagacja i budżet łącza](../11-pole-em-linie-anteny/08-propagacja-i-budzet-lacza.md) — fale elektromagnetyczne w atmosferze
