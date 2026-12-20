# M09.03 — Przetwarzanie EKG: wykrywanie QRS i zmienność rytmu serca

> ścieżka magisterska (II stopień)

## Po co to jest

Monitor pacjenta, Holter, defibrylator automatyczny, opaska sportowa i smartwatch muszą w czasie rzeczywistym i niezawodnie znaleźć każde uderzenie serca — w obecności szumu mięśniowego, ruchu, dryfu i różnych kształtów zespołów. Na wykrytych uderzeniach opiera się tętno, rozpoznawanie arytmii i analiza zmienności rytmu serca (HRV), która mówi o stanie autonomicznego układu nerwowego. Klasyczny algorytm Pana–Tompkinsa (1985) jest nadal punktem odniesienia i dobrym przykładem łączenia filtracji, nieliniowości i adaptacyjnych progów.

## Teoria w pigułce

### Morfologia EKG

Fala P (depolaryzacja przedsionków), zespół QRS (depolaryzacja komór, 80–120 ms, największa energia w paśmie ok. 5–15 Hz), fala T (repolaryzacja komór); odstępy PR, QT (zależny od tętna — korekcja QTc), odcinek ST (niedokrwienie). Tętno 60–100/min w spoczynku.

### Algorytm Pana–Tompkinsa

1. Filtr pasmowoprzepustowy 5–15 Hz — wydobywa QRS, tłumi fale P i T, dryf i zakłócenia sieciowe.
2. Pochodna — podkreśla strome zbocza QRS.
3. Podniesienie do kwadratu — wszystkie wartości dodatnie, nieliniowe wzmocnienie dużych nachyleń.
4. Całkowanie w ruchomym oknie ok. 150 ms (szerokość QRS) — jeden garb na uderzenie.
5. Adaptacyjne progi: średnie poziomy szczytów sygnału (SPKI) i szumu (NPKI) aktualizowane wykładniczo; próg = NPKI + 0,25·(SPKI − NPKI); okres refrakcji 200 ms; przeszukiwanie wstecz przy zbyt długim odstępie RR.
6. Dokładna lokalizacja R w sygnale filtrowanym.

Ocena detektora wg zaleceń (AAMI): czułość $TP/(TP + FN)$ i dodatnia wartość predykcyjna $TP/(TP + FP)$ w tolerancji rzędu 75 ms (okno ok. 150 ms), na bazach z adnotacjami (MIT-BIH Arrhythmia Database w PhysioNet: 48 półgodzinnych zapisów, 360 Hz).

### Zmienność rytmu serca (HRV)

- Dziedzina czasu: SDNN (odchylenie standardowe odstępów NN — ogólna zmienność), RMSSD (pierwiastek ze średniej kwadratów różnic kolejnych odstępów — aktywność przywspółczulna), pNN50.
- Dziedzina częstotliwości (odstępy RR interpolowane na równomierną siatkę, np. 4 Hz, lub periodogram Lomba): LF 0,04–0,15 Hz, HF 0,15–0,4 Hz (oddechowa arytmia zatokowa).
- Warunek: tylko odstępy NN między uderzeniami zatokowymi; artefakty i błędne detekcje silnie zawyżają SDNN i RMSSD — konieczna ocena jakości sygnału i odrzucanie odcinków.

### Dalej

Klasyfikacja uderzeń (normalne, przedwczesne komorowe — szerokie QRS, przedsionkowe), wykrywanie migotania przedsionków (nieregularność RR, brak fal P), dziś często sieci konwolucyjne trenowane na dużych bazach — z obowiązkową walidacją kliniczną i oceną zgodności (wyrób medyczny, [08](08-bezpieczenstwo-elektryczne-i-normy.md)).

## Przykład rozwiązany

Syntetyczne EKG (2 minuty, 360 Hz, tętno ok. 71/min z oddechową zmiennością RR 0,25 Hz), dryf, szum i zakłócenie mięśniowe w 60–70 s:

- 141 uderzeń, wykryto 158: czułość 99,29%, dodatnia wartość predykcyjna 88,61% — fałszywe detekcje pochodzą z odcinka z zakłóceniem mięśniowym; poza nim błąd położenia R wynosi ułamki ms.
- HRV ze wszystkich odstępów: tętno 74,1/min, SDNN 126,5 ms, RMSSD 89,5 ms — fałszywie zawyżone.
- Wskaźnik jakości (energia 20–40 Hz w oknach 2 s) oznaczył okna 60–70 s jako zakłócone; HRV z odcinków dobrej jakości: tętno 70,7/min, SDNN 40,5 ms, RMSSD 52,2 ms (prawdziwe: 70,7/min, 41,5 ms, 53,6 ms). Szczyt widma HRV przy 0,250 Hz — częstotliwość oddechu.

## Typowe pułapki

- **Stały próg** zamiast adaptacyjnego — zmiany amplitudy (oddech, pozycja) powodują pominięcia lub fałszywe detekcje.
- **Wysokie fale T** (hiperkaliemia, niektóre odprowadzenia) wykrywane jako QRS — podwójne zliczanie tętna.
- **Liczenie HRV z nieoczyszczonych odstępów** — jedna fałszywa detekcja zmienia RMSSD o dziesiątki procent.
- **Filtrowanie zerofazowe (`filtfilt`) w systemie czasu rzeczywistego** — niemożliwe przyczynowo; algorytm musi uwzględniać opóźnienie filtrów.
- **Ocena algorytmu na danych treningowych** — wyniki zawyżone; potrzebne niezależne bazy i podział według pacjentów.

## Ćwiczenie komputerowe

Detektor QRS Pana–Tompkinsa, ocena czułości i PPV, wskaźnik jakości sygnału i HRV w dziedzinie czasu i częstotliwości:

```python
import numpy as np
from scipy import signal

rng = np.random.default_rng(3)
fs = 360
def ekg_wzor(tt, amp_r=1.2):
    fale = [(0.12, -0.25, 0.025), (-0.10, -0.04, 0.010), (amp_r, 0.0, 0.010), (-0.25, 0.04, 0.010), (0.30, 0.25, 0.040)]
    return sum(a*np.exp(-(tt - m)**2/(2*s**2)) for a, m, s in fale)
# 2 minuty rytmu z oddechową zmiennością RR (arytmia zatokowa) i losowymi fluktuacjami
rr = []
tb = 0.6
while tb < 120:
    rr_i = 0.85 + 0.05*np.sin(2*np.pi*0.25*tb) + 0.02*rng.standard_normal()
    rr.append(tb); tb += rr_i
R_prawda = np.array(rr)
t = np.arange(0, 120, 1/fs)
ekg = sum(ekg_wzor(t - r, 1.2*(1 + 0.1*rng.standard_normal())) for r in R_prawda)
ekg += 0.4*np.sin(2*np.pi*0.3*t) + 0.05*rng.standard_normal(len(t))           # dryf + szum
bz, az = signal.butter(2, [5, 40], "bandpass", fs=fs)
ekg += 0.8*signal.lfilter(bz, az, rng.standard_normal(len(t))) * ((t > 60) & (t < 70))   # zakłócenie mięśniowe 60–70 s

# Pan–Tompkins: pasmowo-przepustowy 5–15 Hz, pochodna, kwadrat, całkowanie w oknie 150 ms, adaptacyjny próg
b, a = signal.butter(2, [5, 15], "bandpass", fs=fs)
x = signal.filtfilt(b, a, ekg)
d = np.convolve(x, np.array([1, 2, 0, -2, -1]) * fs / 8, "same")
y = np.convolve(d**2, np.ones(int(0.15*fs)) / int(0.15*fs), "same")
spki, npki, wykryte = y[:2*fs].max()*0.25, y[:2*fs].mean(), []
refrakcja = int(0.2*fs)
piki, _ = signal.find_peaks(y, distance=refrakcja)
for p in piki:
    prog = npki + 0.25*(spki - npki)
    if y[p] > prog:
        okno = slice(max(p - int(0.1*fs), 0), p + int(0.1*fs))
        wykryte.append(okno.start + np.argmax(np.abs(x[okno])))   # dokładne położenie R w sygnale filtrowanym
        spki = 0.125*y[p] + 0.875*spki
    else:
        npki = 0.125*y[p] + 0.875*npki
wykryte = np.array(sorted(set(wykryte))) / fs
# ocena: zgodność w tolerancji 75 ms (jak w zaleceniach do oceny detektorów)
tp = sum(np.any(np.abs(wykryte - r) < 0.075) for r in R_prawda)
fp = len(wykryte) - sum(np.any(np.abs(R_prawda - w) < 0.075) for w in wykryte)
print(f"uderzeń {len(R_prawda)}, wykrytych {len(wykryte)}: czułość {tp/len(R_prawda)*100:.2f}%, "
      f"dodatnia wartość predykcyjna {(len(wykryte)-fp)/len(wykryte)*100:.2f}%")
odch = [np.min(np.abs(wykryte - r)) for r in R_prawda]
print(f"błąd położenia R: średnio {np.mean(odch)*1e3:.1f} ms, maks. {np.max(odch)*1e3:.1f} ms")
# HRV z wykrytych uderzeń
RR = np.diff(wykryte) * 1e3
RR = RR[(RR > 300) & (RR < 2000)]
print(f"wszystkie RR: tętno {60000/RR.mean():.1f} /min, SDNN {np.std(RR):.1f} ms, RMSSD {np.sqrt(np.mean(np.diff(RR)**2)):.1f} ms")
# wskaźnik jakości sygnału: energia 20–40 Hz (mięśnie) w oknach 2 s względem mediany
bq, aq = signal.butter(2, [20, 40], "bandpass", fs=fs)
hf = signal.filtfilt(bq, aq, ekg)**2
okna = hf[:len(hf)//(2*fs)*2*fs].reshape(-1, 2*fs).mean(1)
zle = okna > 4*np.median(okna)
print(f"okna 2 s oznaczone jako zakłócone: {[f'{2*i}-{2*i+2} s' for i in np.flatnonzero(zle)]}")
dobre = ~zle[np.minimum((wykryte // 2).astype(int), len(zle) - 1)]
RRg = (np.diff(wykryte) * 1e3)[dobre[1:] & dobre[:-1]]
print(f"tylko odcinki dobrej jakości: tętno {60000/RRg.mean():.1f} /min, SDNN {np.std(RRg):.1f} ms, "
      f"RMSSD {np.sqrt(np.mean(np.diff(RRg)**2)):.1f} ms")
RRp = np.diff(R_prawda) * 1e3
print(f"(prawdziwe: tętno {60000/RRp.mean():.1f} /min, SDNN {np.std(RRp):.1f} ms, RMSSD {np.sqrt(np.mean(np.diff(RRp)**2)):.1f} ms)")
# widmo HRV: składowa oddechowa (HF) przy 0,25 Hz
t_rr = wykryte[1:][dobre[1:] & dobre[:-1]]
ti = np.arange(t_rr[0], t_rr[-1], 0.25)
rr_i = np.interp(ti, t_rr, RRg)
f_w, P = signal.welch(rr_i - rr_i.mean(), fs=4, nperseg=256)
print(f"szczyt widma HRV przy {f_w[np.argmax(P)]:.3f} Hz (oddech 0,25 Hz)")
```

Rozszerzenia: pobierz zapis 100 lub 105 z MIT-BIH Arrhythmia Database (PhysioNet; pakiet `wfdb`) i oceń detektor względem adnotacji; dodaj przeszukiwanie wstecz (search-back) przy RR > 166% średniej; zaimplementuj wykrywanie migotania przedsionków na podstawie nieregularności RR (np. entropia próbkowa).

## Zadania

1. Dlaczego algorytm Pana–Tompkinsa zaczyna od filtru 5–15 Hz?
2. Po co w algorytmie jest operacja podniesienia do kwadratu i całkowanie w oknie 150 ms?
3. Detektor znalazł 990 z 1000 uderzeń i dał 20 fałszywych detekcji. Oblicz czułość i PPV.
4. Oblicz SDNN i RMSSD dla odstępów RR: 800, 820, 790, 810, 850 ms.
5. Dlaczego składowa HF widma HRV jest związana z oddechem?

<details>
<summary>Odpowiedzi</summary>

1. Energia zespołu QRS skupia się w paśmie ok. 5–15 Hz; filtr tłumi fale P i T (niższe częstotliwości), dryf linii izoelektrycznej, zakłócenia sieciowe i szum mięśniowy (wyższe)
2. Kwadrat daje wartości dodatnie i nieliniowo wzmacnia duże nachylenia (QRS) względem małych (P, T); całkowanie w oknie o szerokości QRS łączy energię zespołu w jeden garb, z którego łatwo wyznaczyć szczyt i porównać z progiem
3. Czułość $990/1000 = 99\%$; PPV $990/1010 \approx 98\text{,}0\%$
4. SDNN ≈ 20,6 ms (odchylenie populacyjne); RMSSD = $\sqrt{(400 + 900 + 400 + 1600)/4} \approx 28\text{,}7$ ms
5. Oddychanie moduluje aktywność nerwu błędnego (arytmia zatokowa oddechowa: przy wdechu tętno rośnie, przy wydechu maleje), co daje składową zmienności RR o częstotliwości oddechu (zwykle 0,15–0,4 Hz)
</details>

## Źródła

- [PhysioNet — MIT-BIH Arrhythmia Database](https://physionet.org/content/mitdb/1.0.0/) — 48 zapisów EKG z adnotacjami uderzeń
- [MIT HST.582J Biomedical Signal and Image Processing — EKG, laboratoria](https://ocw.mit.edu/courses/hst-582j-biomedical-signal-and-image-processing-spring-2007/)
- J. Pan, W. J. Tompkins — „A Real-Time QRS Detection Algorithm”, IEEE Trans. Biomed. Eng., 1985 (artykuł płatny)
- [M01.06 Filtry adaptacyjne](../M01-estymacja-detekcja-filtracja/06-filtry-adaptacyjne.md)
