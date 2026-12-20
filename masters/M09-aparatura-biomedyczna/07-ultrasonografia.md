# M09.07 — Ultrasonografia: fizyka, przetworniki i kształtowanie wiązki

> ścieżka magisterska (II stopień)

## Po co to jest

Ultrasonografia jest najczęściej stosowaną metodą obrazowania medycznego: bezpieczna (brak promieniowania jonizującego), tania, działająca w czasie rzeczywistym, coraz częściej w postaci kieszonkowych głowic podłączanych do telefonu. Z punktu widzenia elektronika to system bardzo bliski radarowi ([M07](../M07-radiolokacja-i-radionawigacja/)) i szykom antenowym ([M02.04](../M02-mimo-i-kodowanie/04-szyki-i-ksztaltowanie-wiazki.md)): nadajnik impulsów wysokiego napięcia, szyk przetworników piezoelektrycznych, wielokanałowy tor odbiorczy ze wzmocnieniem zależnym od czasu i cyfrowe kształtowanie wiązki.

## Teoria w pigułce

### Fizyka

- Prędkość dźwięku w tkance miękkiej ok. 1540 m/s (przyjmowana w aparatach), w kości ok. 4000 m/s, w powietrzu 343 m/s.
- **Impedancja akustyczna** $Z = \rho c$ (MRayl). Odbicie mocy na granicy: $R = \big(\frac{Z_2 - Z_1}{Z_2 + Z_1}\big)^2$ — granice tkanek miękkich odbijają ułamki procenta (obrazowanie możliwe w głąb), kość ok. 40%, powietrze prawie 100% (stąd żel sprzęgający i niemożność obrazowania przez płuca i jelita z gazem).
- **Tłumienie** ok. 0,5 dB/(cm·MHz) w tkance miękkiej — kompromis: wyższa częstotliwość daje lepszą rozdzielczość, ale mniejszą głębokość (2–5 MHz — jama brzuszna, serce; 7–15 MHz — tarczyca, naczynia, mięśnie; > 20 MHz — skóra, oko).
- Rozpraszanie na strukturach mniejszych niż długość fali daje **plamkowanie** (speckle) — ziarnistą teksturę obrazu.

### Rozdzielczość

- **Osiowa:** połowa długości przestrzennej impulsu ($c\tau/2$) — impulsy 1–3 okresów, szerokopasmowe przetworniki.
- **Poprzeczna:** szerokość wiązki w ognisku ≈ $\lambda z/D$ (głębokość/apertura) — ogniskowanie elektroniczne zmienne z głębokością, większa apertura.
- **Elewacyjna:** szerokość w kierunku prostopadłym do płaszczyzny obrazu (soczewka akustyczna; szyki 1,5D/2D).

### System

1. Przetworniki piezoelektryczne (PZT, kompozyty, single-crystal) lub mikromechaniczne CMUT/PMUT; warstwy dopasowujące impedancję (ćwierćfalowe) i podkład tłumiący.
2. Nadajniki impulsowe ±50–100 V, przełączniki T/R chroniące odbiornik.
3. Tor odbiorczy na każdy kanał: LNA, **TGC** (wzmocnienie rosnące z czasem kompensujące tłumienie), filtr antyaliasingowy, przetwornik A/C 12–14 bit, 40–80 MS/s (zintegrowane wielokanałowe AFE).
4. **Kształtowanie wiązki delay-and-sum:** opóźnienia kanałów dopasowane do odległości od punktu ogniskowania do każdego elementu, sumowanie (dynamiczne ogniskowanie w odbiorze), **apodyzacja** (okna) — niższe listki boczne kosztem szerszego listka głównego; nowe tryby: nadawanie falą płaską i ogniskowanie syntetyczne (obrazowanie bardzo szybkie, tysiące klatek/s).
5. Detekcja obwiedni (sygnał analityczny), kompresja logarytmiczna dynamiki, konwersja skanowania → obraz B-mode; tryby dopplerowskie ([06](06-pomiar-cisnienia-krwi.md)), elastografia.

### Bezpieczeństwo

Wskaźnik mechaniczny MI (kawitacja) i termiczny TI (nagrzewanie) wyświetlane na ekranie; zasada ALARA — najmniejsza moc i czas wystarczające do diagnozy.

## Przykład rozwiązany

Odbicie mocy na granicach: tkanka miękka → tłuszcz 0,690%, → mięsień 0,044%, → kość 42,8%, → powietrze 99,9%; żel → tkanka 0,173%. Głębokość obrazowania przy 60 dB dopuszczalnego tłumienia (w obie strony): 2,5 MHz — 24 cm, 3,5 MHz — 17,1 cm, 7,5 MHz — 8 cm, 12 MHz — 5 cm (długość fali odpowiednio 0,62; 0,44; 0,21; 0,13 mm).

Kształtowanie wiązki: szyk 64 elementów co λ/2 przy 5 MHz (apertura 9,9 mm), dwa punkty rozpraszające 2 mm od siebie na głębokości 40 mm, teoretyczna rozdzielczość poprzeczna 1,25 mm. Bez apodyzacji: dwa maksima przy ±1,1 mm, dolina między nimi −4,9 dB, najwyższy listek boczny −17,2 dB. Z apodyzacją Hanna: listki boczne −34,3 dB, ale wiązka jest szersza i punkty zlewają się w jedno maksimum (dolina 0 dB). To ten sam kompromis co przy oknach w kompresji impulsu radaru ([M07.02](../M07-radiolokacja-i-radionawigacja/02-kompresja-impulsu.md)).

## Typowe pułapki

- **Założenie stałej prędkości dźwięku** — w tłuszczu (ok. 1450 m/s) i mięśniach obraz jest geometrycznie zniekształcony, ognisko rozmyte.
- **Brak TGC** — głębokie struktury niewidoczne, płytkie przesterowane.
- **Rozstaw elementów większy niż λ/2** w szykach z odchylaniem wiązki — listki siatkowe i artefakty.
- **Artefakty pogłosu i cienia akustycznego** interpretowane jako struktury anatomiczne.
- **Nadmierna moc** — przekroczenie MI/TI, zwłaszcza w położnictwie i okulistyce.

## Ćwiczenie komputerowe

Współczynniki odbicia, głębokość obrazowania a częstotliwość, kształtowanie wiązki delay-and-sum z apodyzacją:

```python
import numpy as np

rng = np.random.default_rng(7)
# 1) Odbicie na granicach tkanek: R = ((Z2 - Z1)/(Z2 + Z1))^2, impedancje akustyczne [MRayl]
Z = {"powietrze": 0.0004, "tłuszcz": 1.38, "woda": 1.48, "tkanka miękka": 1.63, "mięsień": 1.70, "kość": 7.8, "żel": 1.5}
for a, b in (("tkanka miękka", "tłuszcz"), ("tkanka miękka", "mięsień"), ("tkanka miękka", "kość"),
             ("tkanka miękka", "powietrze"), ("żel", "tkanka miękka")):
    R = ((Z[b] - Z[a]) / (Z[b] + Z[a]))**2
    print(f"{a} -> {b}: odbija się {R*100:7.3f}% mocy")
# 2) Tłumienie 0,5 dB/(cm·MHz) i zasięg obrazowania przy dynamice 60 dB (droga w obie strony)
for f in (2.5, 3.5, 7.5, 12.0):
    zasieg = 60 / (2 * 0.5 * f)
    lam = 1540 / (f*1e6)
    print(f"{f:4.1f} MHz: λ = {lam*1e3:.2f} mm, rozdzielczość osiowa (impuls 2 okresy) {lam*1e3:.2f} mm, "
          f"głębokość przy 60 dB tłumienia {zasieg:4.1f} cm")

# 3) Kształtowanie wiązki delay-and-sum: szyk 64 elementów co λ/2 przy 5 MHz, dwa punkty rozpraszające na 40 mm
c, f0, fs = 1540.0, 5e6, 50e6
lam = c/f0
M = 64
x_el = (np.arange(M) - (M-1)/2) * lam/2
cele = [(-1.0e-3, 40e-3), (1.0e-3, 40e-3)]                  # dwa punkty 2 mm od siebie
t = np.arange(0, 70e-6, 1/fs)
def impuls(tt): return np.sin(2*np.pi*f0*tt) * np.exp(-((tt - 0.4e-6)/0.2e-6)**2)
rf = np.zeros((M, len(t)))
for xc, zc in cele:
    for m in range(M):
        tau = (zc + np.hypot(x_el[m] - xc, zc)) / c       # nadawanie falą płaską, powrót do elementu m
        rf[m] += impuls(t - tau)
rf += 0.02*rng.standard_normal(rf.shape)
from scipy.signal import hilbert
rf_a = hilbert(rf, axis=1)                       # sygnał analityczny -> obwiednia po sumowaniu
def das(x, z, apod):
    tau = (z + np.hypot(x_el - x, z)) / c
    probki = np.array([np.interp(tau[m] + 0.4e-6, t, rf_a[m].real) + 1j*np.interp(tau[m] + 0.4e-6, t, rf_a[m].imag) for m in range(M)])
    return np.sum(apod * probki)
xs = np.arange(-5e-3, 5e-3, 0.05e-3)
for nazwa, apod in (("bez apodyzacji", np.ones(M)), ("apodyzacja Hanna", np.hanning(M))):
    prof = np.abs(np.array([das(x, 40e-3, apod) for x in xs]))
    prof_db = 20*np.log10(prof / prof.max())
    piki = [float(round(xs[i]*1e3, 2)) for i in range(1, len(xs)-1) if prof_db[i] > -6 and prof[i] >= prof[i-1] and prof[i] > prof[i+1]]
    dol = prof_db[np.argmin(np.abs(xs))]          # poziom między celami (x = 0)
    lb = max(prof_db[i] for i in range(1, len(xs)-1) if abs(xs[i]) > 2.5e-3 and prof[i] >= prof[i-1] and prof[i] > prof[i+1])
    print(f"{nazwa:18s}: dolina między celami {dol:5.1f} dB, najwyższy listek boczny {lb:5.1f} dB; maksima powyżej -6 dB przy x = {piki} mm")
D = M * lam/2
print(f"apertura {D*1e3:.1f} mm, teoretyczna rozdzielczość poprzeczna λz/D = {lam*40e-3/D*1e3:.2f} mm")
```

Rozszerzenia: zbuduj pełny obraz B-mode (siatka x–z, detekcja obwiedni, kompresja logarytmiczna) z kilkunastu punktów rozpraszających i tła plamkowego (wiele losowych rozpraszaczy); porównaj nadawanie falą płaską z kilkoma kątami (compounding) i jedną falą; dodaj tłumienie zależne od głębokości i kompensację TGC. Profesjonalne symulacje: program Field II lub k-Wave.

## Zadania

1. Jaki ułamek mocy odbija się na granicy tkanka miękka (1,63 MRayl) – tłuszcz (1,38 MRayl)? Ile to dB?
2. Jaka jest maksymalna głębokość obrazowania przy 5 MHz, tłumieniu 0,5 dB/(cm·MHz) i dopuszczalnym tłumieniu 60 dB?
3. Impuls trwa 2 okresy fali 5 MHz. Jaka jest rozdzielczość osiowa?
4. Dlaczego przy badaniu USG stosuje się żel?
5. Na czym polega kompromis przy wyborze apodyzacji szyku?

<details>
<summary>Odpowiedzi</summary>

1. $((1\text{,}63 - 1\text{,}38)/(1\text{,}63 + 1\text{,}38))^2 \approx 0\text{,}0069$, czyli 0,69% (ok. −21,6 dB)
2. $60/(2\cdot 0\text{,}5\cdot 5) = 12$ cm
3. Długość impulsu $2\lambda = 2\cdot 0\text{,}308$ mm; rozdzielczość osiowa $c\tau/2 = \lambda \approx 0\text{,}31$ mm
4. Usuwa warstwę powietrza między głowicą a skórą — na granicy z powietrzem odbija się prawie cała energia (ogromna różnica impedancji akustycznych)
5. Apodyzacja (okno na aperturze) obniża listki boczne (mniej artefaktów od silnych odbić obok), ale poszerza listek główny — pogarsza rozdzielczość poprzeczną; bez apodyzacji rozdzielczość jest najlepsza, ale listki boczne ok. −13 dB
</details>

## Źródła

- [MIT HST.582J Biomedical Signal and Image Processing — obrazowanie medyczne](https://ocw.mit.edu/courses/hst-582j-biomedical-signal-and-image-processing-spring-2007/)
- [M02.04 Szyki i kształtowanie wiązki](../M02-mimo-i-kodowanie/04-szyki-i-ksztaltowanie-wiazki.md) i [M07.02 Kompresja impulsu](../M07-radiolokacja-i-radionawigacja/02-kompresja-impulsu.md)
- T. L. Szabo — *Diagnostic Ultrasound Imaging: Inside Out* (książka płatna)
