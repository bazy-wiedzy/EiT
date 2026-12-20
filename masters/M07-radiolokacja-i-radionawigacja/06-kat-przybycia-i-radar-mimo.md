# M07.06 — Kąt przybycia, radar MIMO i szyki wirtualne

> ścieżka magisterska (II stopień)

## Po co to jest

Odległość i prędkość to dopiero dwa wymiary; do zbudowania obrazu otoczenia radar musi znać kierunek. Klasyczne radary obracają wąską wiązkę anteny lub stosują monoimpuls; nowoczesne — szyki z cyfrowym kształtowaniem wiązki i **MIMO**: kilka nadajników z ortogonalnymi przebiegami i kilka odbiorników tworzy wirtualny szyk o liczbie elementów równej iloczynowi. Radar samochodowy z 3 nadajnikami i 4 odbiornikami ma 12-elementowy szyk wirtualny, a „radary obrazujące 4D” — setki elementów. Ten temat korzysta z teorii szyków z [M02.04](../M02-mimo-i-kodowanie/04-szyki-i-ksztaltowanie-wiazki.md).

## Teoria w pigułce

### Pomiar kąta w szyku

Dla szyku liniowego o rozstawie $d$ fala z kierunku $\theta$ daje różnicę faz między sąsiednimi elementami $\Delta\varphi = 2\pi d\sin\theta/\lambda$. Przy $d = \lambda/2$ zakres jednoznaczny to ±90°. Estymacja kąta:

- **FFT kątowe / Bartlett** (kształtowanie wiązki): $P(\theta) = \lvert a^H(\theta)x\rvert^2$; rozdzielczość ok. $2/N$ radianów przy osi (szerokość wiązki $\approx \lambda/(Nd)$), poszerza się jak $1/\cos\theta$ przy dużych kątach.
- **Metody podprzestrzeniowe** (MUSIC, ESPRIT): rozkład macierzy kowariancji $R = E[xx^H]$ na podprzestrzeń sygnałów i szumu; $P_{MU}(\theta) = 1/\lVert E_n^H a(\theta)\rVert^2$. Rozdzielczość lepsza niż szerokość wiązki przy dobrym SNR i wielu migawkach, ale wymaga znajomości liczby źródeł i nieskorelowanych sygnałów (echa koherentne — wygładzanie przestrzenne).
- **Monoimpuls** (radary śledzące): stosunek sygnału różnicowego do sumacyjnego dwóch połówek anteny daje kąt w obrębie wiązki z jednego impulsu.

### Radar MIMO

$M$ nadajników nadaje przebiegi rozróżnialne w odbiorniku (podział czasu — TDM, kodowanie fazy między chirpami — BPM/DDM, różne częstotliwości). Każda para nadajnik–odbiornik daje kanał z fazą zależną od sumy położeń: wirtualny element w $x_{tx} + x_{rx}$. Przy nadajnikach co $N_{rx}\lambda/2$ i odbiornikach co $\lambda/2$ powstaje wypełniony szyk $M N_{rx}$ elementów — apertura większa niż fizyczna liczba anten.

- W trybie TDM ruch celu między kolejnymi nadajnikami wprowadza dodatkowe przesunięcie fazy — konieczna **kompensacja ruchu** z estymaty Dopplera.
- Szyki dwuwymiarowe (elewacja + azymut) → radar „4D” (odległość, prędkość, azymut, elewacja).
- Kalibracja: różnice faz i amplitud kanałów, sprzężenia wzajemne anten — mierzone na reflektorze narożnym.

## Przykład rozwiązany

Trzy nadajniki co 2λ, cztery odbiorniki co λ/2 → 12 elementów wirtualnych co λ/2 (apertura 6λ). Rozdzielczość przy osi ok. 9,5° (z samymi 4 odbiornikami — 28,6°). Dwa cele w tej samej komórce odległość–Doppler, kąty ±5°, 64 migawki, SNR 10 dB:

- Bartlett na 12 elementach: maksima przy −5,0° i 5,0°;
- Bartlett na 4 odbiornikach: maksima przy 0,1° i 47,6° (listek boczny) — cele nierozróżnione;
- wartości własne kowariancji 14,02; 10,65; 0,17; 0,14… → dwa źródła; MUSIC: −5,0° i 5,0°.

Cele 0° i 3° (poniżej szerokości wiązki): Bartlett daje jedno maksimum przy 1,6° (drugie przy 15,8° to listek boczny), MUSIC — −0,3° i 3,1°.

## Typowe pułapki

- **Rozstaw większy niż λ/2** — listki siatkowe (grating lobes): cel pojawia się w kilku kierunkach naraz.
- **Brak kompensacji ruchu w MIMO-TDM** — błędy kąta proporcjonalne do prędkości celu.
- **MUSIC z błędną liczbą źródeł** lub dla ech koherentnych (wielodrogowość) — fałszywe lub brakujące maksima.
- **Kanały niekalibrowane** — kilka stopni błędu fazy daje błędy kąta i podniesione listki boczne.
- **Rozdzielczość mylona z dokładnością** — pojedynczy cel o dobrym SNR można zlokalizować z dokładnością dużo lepszą niż szerokość wiązki (interpolacja szczytu), ale dwóch bliskich celów — nie.

## Ćwiczenie komputerowe

Szyk wirtualny radaru MIMO, kształtowanie wiązki (Bartlett) i MUSIC dla dwóch bliskich celów:

```python
import numpy as np

rng = np.random.default_rng(6)
# Radar MIMO: 3 anteny nadawcze co 2λ i 4 odbiorcze co λ/2 -> wirtualny szyk 12 elementów co λ/2
tx = np.array([0, 2, 4]) * 1.0                 # położenia w długościach fali
rx = np.array([0, 0.5, 1.0, 1.5])
wirt = (tx[:, None] + rx[None, :]).ravel()
print(f"pozycje wirtualne [λ]: {wirt}")
Nv = len(wirt)
print(f"apertura wirtualna {wirt.max() + 0.5:.1f} λ, rozdzielczość kątowa przy osi ~ 2/N rad = {np.degrees(2/Nv):.1f}°; "
      f"ze samymi 4 antenami odbiorczymi {np.degrees(2/4):.1f}°")

def wektor(theta_deg, poz=wirt):
    return np.exp(2j*np.pi*poz*np.sin(np.radians(theta_deg)))

# dwa cele w tej samej komórce odległość–prędkość, kąty -5° i +5°, 64 migawki (chirpy), SNR 10 dB
katy, K = (-5.0, 5.0), 64
A = np.stack([wektor(t) for t in katy], axis=1)
S = (rng.standard_normal((2, K)) + 1j*rng.standard_normal((2, K))) / np.sqrt(2)
X = A @ S + np.sqrt(0.1/2) * (rng.standard_normal((Nv, K)) + 1j*rng.standard_normal((Nv, K)))
siatka = np.arange(-60, 60.01, 0.1)
Av = np.stack([wektor(t) for t in siatka], axis=1)

def piki(widmo, n=2):
    i = [k for k in range(1, len(widmo)-1) if widmo[k] > widmo[k-1] and widmo[k] >= widmo[k+1]]
    i = sorted(i, key=lambda k: -widmo[k])[:n]
    return sorted(float(round(siatka[k], 1)) for k in i)

# 1) kształtowanie wiązki (FFT kątowe / Bartlett)
P_bf = np.mean(np.abs(Av.conj().T @ X)**2, axis=1)
print(f"Bartlett (12 elementów): największe maksima przy {piki(P_bf)}°")
P_bf4 = np.mean(np.abs(Av[:4].conj().T @ X[:4])**2, axis=1)
print(f"Bartlett (tylko 4 anteny RX): największe maksima przy {piki(P_bf4)}° — cele nierozróżnione")
# 2) MUSIC: podprzestrzeń szumu macierzy kowariancji
Rxx = X @ X.conj().T / K
w, V = np.linalg.eigh(Rxx)
En = V[:, :-2]                                  # wektory własne odpowiadające najmniejszym wartościom
P_mu = 1 / np.sum(np.abs(En.conj().T @ Av)**2, axis=0)
print(f"wartości własne (malejąco): {np.round(w[::-1][:4], 2)} -> 2 źródła")
print(f"MUSIC (12 elementów): maksima przy {piki(P_mu)}°")
# 3) cele 3° od siebie
A2 = np.stack([wektor(t) for t in (0.0, 3.0)], axis=1)
X2 = A2 @ S + np.sqrt(0.1/2) * (rng.standard_normal((Nv, K)) + 1j*rng.standard_normal((Nv, K)))
w2, V2 = np.linalg.eigh(X2 @ X2.conj().T / K)
P_bf2 = np.mean(np.abs(Av.conj().T @ X2)**2, axis=1)
P_mu2 = 1 / np.sum(np.abs(V2[:, :-2].conj().T @ Av)**2, axis=0)
print(f"cele 0° i 3°: Bartlett {piki(P_bf2)}°, MUSIC {piki(P_mu2)}°")
```

Rozszerzenia: zwiększ rozstaw odbiorników do λ i pokaż listki siatkowe; dodaj ruch celu między slotami TDM i błąd kąta, a następnie kompensację fazy z estymowanej prędkości; zaimplementuj ESPRIT i porównaj błąd RMS kąta z MUSIC i z granicą Craméra–Rao w funkcji SNR.

## Zadania

1. Radar ma 2 nadajniki i 4 odbiorniki. Ile elementów ma szyk wirtualny i jak rozmieścić nadajniki, aby był wypełniony (odbiorniki co λ/2)?
2. Jaka jest przybliżona rozdzielczość kątowa szyku 16 elementów co λ/2 przy osi i przy kącie 60°?
3. Różnica faz między sąsiednimi elementami (rozstaw λ/2) wynosi 60°. Z jakiego kierunku przychodzi fala?
4. Dlaczego MUSIC może rozdzielić cele bliższe niż szerokość wiązki?
5. Co się stanie, gdy rozstaw elementów wyniesie λ?

<details>
<summary>Odpowiedzi</summary>

1. 8 elementów; nadajniki odległe o $4\cdot\lambda/2 = 2\lambda$
2. Przy osi ok. $2/16$ rad ≈ 7,2°; przy 60° ok. $7\text{,}2°/\cos 60° \approx 14\text{,}3°$
3. $\Delta\varphi = \pi\sin\theta$ → $\sin\theta = 1/3$, $\theta \approx 19\text{,}5°$
4. Nie korzysta z kształtu wiązki, lecz z ortogonalności wektorów sterujących źródeł do podprzestrzeni szumu estymowanej z wielu migawek; przy dobrym SNR i dostatecznej liczbie migawek zera $\lVert E_n^Ha(\theta)\rVert$ wypadają dokładnie przy kątach źródeł
5. Pojawią się listki siatkowe: fala z kąta $\theta$ i z kąta o $\sin\theta' = \sin\theta \pm 1$ daje te same różnice faz — kąt jest niejednoznaczny (cel widoczny w kilku kierunkach)
</details>

## Źródła

- [TI — The fundamentals of millimeter wave radar sensors (PDF)](https://www.ti.com/lit/pdf/spyy005) — pomiar kąta i szyki wirtualne MIMO
- [M02.04 Szyki i kształtowanie wiązki](../M02-mimo-i-kodowanie/04-szyki-i-ksztaltowanie-wiazki.md)
- [MIT RES.LL-001 Introduction to Radar Systems — Antennas, Tracking (monoimpuls)](https://ocw.mit.edu/courses/res-ll-001-introduction-to-radar-systems-spring-2007/)
- H. L. Van Trees — *Optimum Array Processing* (książka płatna)
