# M12.02 — Sprzęganie światła: siatki i sprzęgacze krawędziowe

> ścieżka magisterska (II stopień)

## Po co to jest

Mod falowodu krzemowego ma przekrój ok. 0,5 µm, a mod światłowodu jednomodowego — ok. 10 µm. Bez specjalnych struktur między nimi traci się ponad 99% mocy. Sprzęganie światła z włóknem (i z laserem) to jedna z najtrudniejszych i najdroższych części produkcji układów fotonicznych: decyduje o budżecie mocy, kosztach montażu i możliwości testowania na płytce. Ten temat pokazuje dwie podstawowe metody — sprzęgacze siatkowe i krawędziowe — i rachunek strat niedopasowania.

## Teoria w pigułce

### Sprzęgacz siatkowy (*grating coupler*)

- Okresowe nacięcia na powierzchni falowodu rozpraszają światło w górę pod kątem określonym przez **warunek Bragga** (dopasowanie fazy): $n_{otocz}\sin\theta = n_{eff,s} - \lambda/\Lambda$, czyli okres $\Lambda = \lambda/(n_{eff,s} - n_{otocz}\sin\theta)$ — przy 1550 nm i kącie włókna ok. 10° okres to ok. 600–650 nm.
- Włókno stoi nad układem pod niewielkim kątem (unika się kąta 0°, przy którym odbicie wsteczne drugiego rzędu tworzy silne sprzężenie zwrotne).
- Zalety: dowolne miejsce na płytce, **test na płytce** przed cięciem, luźne tolerancje ustawienia (±1–2 µm). Wady: wąskie pasmo (kąt zależy od długości fali — pasmo 1 dB rzędu 30–40 nm), zależność od polaryzacji, typowe straty 2–5 dB (lepsze konstrukcje z apodyzacją, lustrem pod spodem lub warstwą nadpisaną — poniżej 1 dB).
- Sprawność ograniczają: kierunkowość (część światła idzie w dół, do podłoża), dopasowanie profilu wiązki wychodzącej (wykładniczo zanikającej) do gaussowskiego modu włókna, odbicia.

### Sprzęgacz krawędziowy (*edge coupler*)

- Światło wchodzi z boku układu przez wyciętą lub wytrawioną krawędź; **konwerter rozmiaru modu** — zwężający się falowód (*inverse taper*, szerokość końca ok. 150–200 nm), w którym mod „wypływa” do otaczającego tlenku i rozszerza się do kilku mikrometrów, czasem z dodatkowym falowodem z polimeru lub SiN.
- Zalety: szerokie pasmo, mała zależność od polaryzacji, straty poniżej 1–2 dB. Wady: wymaga precyzyjnej krawędzi i ustawienia (tolerancje submikrometrowe przy małych plamkach), testowanie dopiero po cięciu; często włókna o małym polu modu lub soczewki.

### Dopasowanie modów

Sprawność sprzężenia dwóch modów to kwadrat całki nakładania znormalizowanych pól. Dla dwóch kołowych wiązek gaussowskich o promieniach $w_1$, $w_2$ i przesunięciu $x_0$:

$$\eta = \left(\frac{2w_1w_2}{w_1^2 + w_2^2}\right)^2\exp\!\left(-\frac{2x_0^2}{w_1^2 + w_2^2}\right)$$

Dla dopasowanych wiązek ($w_1 = w_2 = w$) przesunięcie o $x_0$ kosztuje $4\text{,}34\cdot x_0^2/w^2$ dB. Do tego dochodzą odbicia Fresnela na granicach ($\approx 3\text{,}5\%$ na granicy szkło–powietrze, ok. 30% na krzem–powietrze bez antyrefleksu), nachylenie kątowe i różnica krzywizny frontów falowych.

### Montaż

Klejenie włókien i matryc włókien (np. w rowkach V), pasywne ustawianie za pomocą znaczników, montaż optyczny w obudowach transceiverów i optyki współpakowanej ([07](07-lacza-optyczne-w-centrach-danych.md)) — rosnąca część kosztu produktu.

## Przykład rozwiązany

Okres sprzęgacza siatkowego przy 1550 nm (włókno w powietrzu): dla $n_{eff}$ siatki 2,6 i kąta 8°, 10°, 12° — 630, 639 i 648 nm; dla $n_{eff}$ 2,8 — 583, 590 i 598 nm. Kąt sprzężenia zmienia się o ok. 0,095° na każdy nanometr długości fali — przy ustalonym ustawieniu włókna pasmo jest ograniczone.

Dopasowanie modu włókna SMF-28 (średnica pola 10,4 µm) do:

| Struktura | Dopasowanie | Strata |
|---|---|---|
| goły falowód 0,5 µm (pole ok. 0,4 µm) | 0,59% | 22,29 dB |
| konwerter modu do ok. 3 µm | 28,37% | 5,47 dB |
| siatka o polu ok. 9,5 µm | 99,19% | 0,04 dB |

Tolerancja ustawienia przy dopasowanych wiązkach: przesunięcie włókna o 1 µm — 0,16 dB, o 2 µm — 0,64 dB, o 3 µm — 1,45 dB.

## Typowe pułapki

- **Kąt włókna lub długość fali inna niż w projekcie siatki** — przesunięcie charakterystyki sprawności o dziesiątki nanometrów.
- **Zła polaryzacja** — sprzęgacz siatkowy dla TE prawie nie przenosi TM; potrzebny kontroler polaryzacji lub siatki dwuwymiarowe.
- **Odbicia wsteczne** do lasera — niestabilność i szum; stosuje się kąty, antyrefleksy, izolatory.
- **Ignorowanie montażu** w budżecie i koszcie — laboratoryjny pomiar ze stolikami precyzyjnymi to nie produkcja.

## Ćwiczenie komputerowe

Okres sprzęgacza siatkowego z warunku Bragga, zależność kąta od długości fali, dopasowanie modów gaussowskich i tolerancja ustawienia włókna:

```python
import numpy as np

lam = 1.55e-6
# Sprzęgacz siatkowy: warunek Bragga  Λ = λ / (n_eff,siatki − n_otocz·sin θ)
for neff_g in (2.6, 2.8):
    for th in (8, 10, 12):
        L = lam/(neff_g - 1.0*np.sin(np.radians(th)))
        print(f"n_eff siatki {neff_g}, kąt włókna {th:2d}° (w powietrzu): okres Λ = {L*1e9:.0f} nm")
# Nachylenie widmowe: dθ/dλ — dlaczego sprzęgacz siatkowy jest wąskopasmowy
neff_g, th = 2.7, np.radians(10)
L = lam/(neff_g - np.sin(th))
dth = 1/(L*np.cos(th))                                     # z różniczkowania sin θ = n_eff − λ/Λ (bez dyspersji n_eff)
print(f"zmiana kąta z długością fali: {np.degrees(dth)*1e-9:.3f}°/nm")
# Sprawność sprzężenia dwóch wiązek gaussowskich: przesunięcie poprzeczne x0, różne promienie w1, w2
def eta_gauss(w1, w2, x0=0.0):
    return (2*w1*w2/(w1**2 + w2**2))**2*np.exp(-2*x0**2/(w1**2 + w2**2))
w_wl = 10.4e-6/2                                           # włókno SMF-28: średnica pola modu 10,4 µm
for opis, w2 in [("goły falowód 0,5 µm (pole ok. 0,4 µm)", 0.2e-6), ("konwerter modu do 3 µm", 1.5e-6),
                 ("siatka dopasowana (pole ok. 9,5 µm)", 4.75e-6)]:
    eta = eta_gauss(w_wl, w2)                              # wiązki kołowe (wzór dla dwóch wymiarów)
    print(f"{opis:40s}: dopasowanie modów {eta*100:6.2f} % ({-10*np.log10(eta):.2f} dB)")
for x0 in (0, 1e-6, 2e-6, 3e-6):
    e = eta_gauss(w_wl, w_wl, x0)
    print(f"przesunięcie włókna o {x0*1e6:.0f} µm: strata {abs(10*np.log10(e)):.2f} dB")
```

Rozszerzenia: dodaj dopasowanie wiązki eliptycznej (różne promienie w osiach x i y — iloczyn dwóch czynników jednowymiarowych $2w_1w_2/(w_1^2 + w_2^2)$); policz wpływ nachylenia kątowego włókna o 1°; zaprojektuj okres siatki dla pasma O (1310 nm) i porównaj.

## Zadania

1. Siatka o $n_{eff}$ = 2,7 ma sprzęgać przy 1550 nm pod kątem 8° w powietrzu. Jaki okres?
2. Ile wynosi strata Fresnela na granicy krzem–powietrze ($n$ = 3,48) przy padaniu prostopadłym?
3. Dwie wiązki gaussowskie o promieniach 5 µm i 2,5 µm. Ile wynosi strata niedopasowania?
4. Dlaczego sprzęgacze siatkowe ułatwiają testowanie na płytce?
5. Na czym polega konwerter rozmiaru modu z odwróconym zwężeniem?

<details>
<summary>Odpowiedzi</summary>

1. $\Lambda = 1\text{,}55/(2\text{,}7 - \sin 8°) = 1\text{,}55/2\text{,}561 \approx 605$ nm
2. $R = ((3\text{,}48 - 1)/(3\text{,}48 + 1))^2 \approx 0\text{,}306$ — ok. 31% (ok. 1,6 dB)
3. $(2\cdot 5\cdot 2\text{,}5/(25 + 6\text{,}25))^2 = 0\text{,}64$ → ok. 1,9 dB
4. Światło wchodzi i wychodzi z góry, w dowolnym miejscu płytki — sonda z włóknami może mierzyć układy przed cięciem płytki, bez przygotowania krawędzi
5. Falowód zwęża się do bardzo małej szerokości (ok. 150–200 nm); mod przestaje mieścić się w krzemie i rozszerza się w otaczającym tlenku do kilku mikrometrów, co lepiej pasuje do modu włókna lub falowodu pośredniego
</details>

## Źródła

- [D. Thomson i in. — Roadmap on silicon photonics (J. Opt. 2016, PDF)](https://optoelectronics.ece.ucsb.edu/sites/default/files/2017-06/Thomson16jo.pdf) — sprzęganie i obudowy
- [SiEPIC EBeam PDK (GitHub)](https://github.com/siepic/SiEPIC_EBeam_PDK) — gotowe sprzęgacze siatkowe w bibliotece
- [22.06 Światłowody i łącze optyczne](../../modules/22-optoelektronika-fotonika/06-swiatlowody-i-lacze-optyczne.md)
