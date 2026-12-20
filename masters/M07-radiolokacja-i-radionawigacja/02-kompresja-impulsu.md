# M07.02 — Kompresja impulsu i funkcja nieoznaczoności

> ścieżka magisterska (II stopień)

## Po co to jest

Radar potrzebuje jednocześnie dużej energii impulsu (zasięg) i dobrej rozdzielczości odległościowej (rozróżnienie bliskich celów). Krótki impuls daje rozdzielczość, ale przy ograniczonej mocy szczytowej nadajnika — małą energię. Kompresja impulsu rozwiązuje ten konflikt: nadaje się długi impuls z modulacją (najczęściej liniową częstotliwości — chirp), a filtr dopasowany w odbiorniku „ściska” go do szerokości $1/B$. Tak działają radary meteorologiczne, lotnicze, satelitarne SAR i półprzewodnikowe nadajniki o niewielkiej mocy szczytowej.

## Teoria w pigułce

### Rozdzielczość odległościowa

Dwa cele są rozróżnialne, gdy ich echa po filtracji nie nachodzą na siebie: $\Delta R = c/(2B)$, gdzie $B$ — pasmo sygnału. Dla impulsu prostokątnego bez modulacji $B \approx 1/\tau$, więc $\Delta R = c\tau/2$ (1 µs → 150 m).

### Filtr dopasowany

Odpowiedź impulsowa $h(t) = s^*(-t)$ maksymalizuje SNR na wyjściu: $\mathrm{SNR}_{max} = 2E/N_0$ ([M01.01](../M01-estymacja-detekcja-filtracja/01-teoria-detekcji.md)). Wyjście to korelacja odebranego sygnału z wzorcem — realizowana szybko przez FFT (splot kołowy z dopełnieniem zerami).

### Chirp LFM

$s(t) = \exp\big(j\pi (B/\tau) t^2\big)$, $|t| \le \tau/2$. Po filtrze dopasowanym: listek główny o szerokości ok. $1/B$, **współczynnik kompresji** $B\tau$ (iloczyn czas–pasmo, typowo 100–10 000), zysk SNR względem szumu w paśmie $B$ równy $B\tau$. Listki boczne odpowiedzi ($\sin x/x$) — ok. −13,3 dB: słaby cel obok silnego ginie. **Okienkowanie** (Hamming, Taylor, Chebyshev) obniża listki do −35…−45 dB kosztem poszerzenia listka głównego (ok. 1,5×) i straty SNR (ok. 1–1,5 dB — filtr nie jest już dokładnie dopasowany).

Inne przebiegi: kody fazowe (Barkera — listki $1/N$, maks. $N = 13$; sekwencje polifazowe Franka, P4), nieliniowa modulacja częstotliwości (niskie listki bez strat okna), przebiegi OFDM (radar zintegrowany z łącznością — [M08.07](../M08-sieci-5g-i-6g/07-technologie-radiowe-6g.md)).

### Funkcja nieoznaczoności

$\chi(\tau, f_d) = \int s(t) s^*(t - \tau) e^{j2\pi f_d t}dt$ — odpowiedź filtra dopasowanego na echo przesunięte w czasie o $\tau$ i w częstotliwości o $f_d$. Opisuje rozdzielczość i niejednoznaczności przebiegu w odległości i prędkości. Chirp LFM ma charakterystyczne **sprzężenie odległość–Doppler**: przesunięcie dopplerowskie przesuwa szczyt w czasie o $f_d\tau/B$ — błąd odległości, ale też odporność (cel szybki nie znika). Objętość pod $\lvert\chi\rvert^2$ jest stała — przebiegu nie da się poprawić we wszystkich kierunkach naraz.

## Przykład rozwiązany

Chirp: $\tau = 20$ µs, $B = 10$ MHz, $B\tau = 200$ (zysk kompresji 23 dB). Rozdzielczość: impuls prostokątny 20 µs — 3000 m, chirp — 15 m. Trzy cele: 1500 m, 1530 m (amplituda 0,8) i 1830 m (30 dB słabszy):

- **bez okna:** najwyższy listek boczny −13,5 dB; powyżej −35 dB jest 21 maksimów — słaby cel ginie wśród listków bocznych silnych celów;
- **okno Hamminga:** listki boczne −42,7 dB, strata SNR 1,35 dB; powyżej −35 dB tylko trzy maksima: 1499 m, 1529 m i 1832 m.

Zmierzony zysk SNR przy szumie w paśmie próbkowania $f_s = 4B$: z 10,5 dB na próbkę do 39,6 dB po kompresji, czyli liczba próbek impulsu (800, 29,0 dB); w paśmie $B$ odpowiada to $B\tau$.

## Typowe pułapki

- **Splot kołowy FFT bez dopełnienia zerami** — echa z końca okna „zawijają się” na początek.
- **Brak okna przy dużej dynamice celów** — słabe cele ukryte w listkach bocznych silnych.
- **Pomijanie sprzężenia odległość–Doppler chirpu** przy szybkich celach — systematyczny błąd odległości.
- **Strefa martwa**: radar z jedną anteną nie odbiera podczas nadawania długiego impulsu — najbliższe $c\tau/2$ (tu 3 km) nie jest obserwowane; stosuje się krótki impuls do bliskiego zasięgu.
- **Mylenie zysku kompresji z zyskiem SNR przy nadpróbkowaniu** — liczy się pasmo szumu.

## Ćwiczenie komputerowe

Kompresja chirpu LFM filtrem dopasowanym (FFT), rozdzielczość, listki boczne bez okna i z oknem Hamminga:

```python
import numpy as np

rng = np.random.default_rng(2)
c = 3e8
fs, T, B = 40e6, 20e-6, 10e6                   # próbkowanie, czas impulsu, dewiacja chirpu
t = np.arange(int(T*fs)) / fs
chirp = np.exp(1j*np.pi*(B/T)*(t - T/2)**2)    # LFM w paśmie podstawowym
print(f"iloczyn czas-pasmo BT = {B*T:.0f}, zysk kompresji 10log(BT) = {10*np.log10(B*T):.1f} dB")
print(f"rozdzielczość odległości: impuls prostokątny 20 µs -> c·T/2 = {c*T/2:.0f} m; chirp -> c/(2B) = {c/(2*B):.0f} m")

def kompresja(rx, wzorzec):
    n = len(rx) + len(wzorzec) - 1
    N = 1 << int(np.ceil(np.log2(n)))
    return np.fft.ifft(np.fft.fft(rx, N) * np.conj(np.fft.fft(wzorzec, N)))[:len(rx)]

# sygnał odebrany: dwa cele 30 m od siebie (1500 m i 1530 m) i trzeci, 30 dB słabszy, 300 m dalej + szum
n_rx = int(30e-6*fs) + len(chirp)
rx = np.zeros(n_rx, complex)
for R, A in ((1500, 1.0), (1530, 0.8), (1830, 10**(-30/20))):
    d = int(round((2*R/c - 2*1450/c) * fs))     # okno odbioru zaczyna się od 1450 m
    rx[d:d+len(chirp)] += A * chirp
szum = (rng.standard_normal(n_rx) + 1j*rng.standard_normal(n_rx)) / np.sqrt(2) * 0.05
rx_n = rx + szum
odl = 1450 + np.arange(n_rx) / fs * c / 2
for nazwa, okno in (("bez okna", np.ones(len(chirp))), ("okno Hamminga", np.hamming(len(chirp)))):
    y = np.abs(kompresja(rx_n, chirp * okno))
    y_db = 20*np.log10(y / y.max())
    # listki boczne pojedynczego celu (bez szumu)
    ref = np.abs(kompresja(chirp, chirp * okno))
    ref_db = 20*np.log10(ref / ref.max())
    k0 = np.argmax(ref); szer = int((1.5 if nazwa == 'bez okna' else 3.0)*fs/B)   # poza listkiem głównym
    lb = np.r_[ref_db[:max(k0-szer, 0)], ref_db[k0+szer:]].max()
    strata = 20*np.log10(np.abs(np.sum(okno))/np.sqrt(len(okno)*np.sum(okno**2)))
    piki = [round(odl[i]) for i in range(1, n_rx-1) if y_db[i] > -35 and y[i] >= y[i-1] and y[i] > y[i+1]]
    print(f"{nazwa:14s}: najwyższy listek boczny {lb:6.1f} dB, strata SNR {strata:5.2f} dB, "
          f"piki powyżej -35 dB [m]: {piki if len(piki) < 6 else str(len(piki)) + ' pików — cel słaby ginie wśród listków bocznych'}")
# zmierzony zysk kompresji (szum biały w paśmie próbkowania fs = 4B)
sig = 0.3
x = chirp + sig*(rng.standard_normal(len(chirp)) + 1j*rng.standard_normal(len(chirp)))/np.sqrt(2)
y = kompresja(np.r_[x, np.zeros(2000)], chirp)
szum_po = np.std(kompresja(sig*(rng.standard_normal(20000) + 1j*rng.standard_normal(20000))/np.sqrt(2), chirp))
print(f"SNR na próbkę przed kompresją {10*np.log10(1/sig**2):.1f} dB, po kompresji {20*np.log10(np.abs(y).max()/szum_po):.1f} dB "
      f"(zysk = liczba próbek impulsu N = {len(chirp)}: {10*np.log10(len(chirp)):.1f} dB; w paśmie B byłoby to BT)")
```

Rozszerzenia: oblicz i narysuj funkcję nieoznaczoności chirpu i kodu Barkera 13 (mapa $\lvert\chi(\tau, f_d)\rvert$); dodaj przesunięcie dopplerowskie 50 kHz i zmierz przesunięcie szczytu; porównaj okna Hamminga, Taylora (`scipy.signal.windows.taylor`) i Chebysheva pod względem listków i straty SNR.

## Zadania

1. Jaka jest rozdzielczość odległościowa sygnału o paśmie 50 MHz?
2. Chirp ma czas trwania 10 µs i pasmo 50 MHz. Ile wynosi współczynnik kompresji i zysk SNR?
3. Dlaczego okno obniżające listki boczne zmniejsza SNR?
4. Radar z jedną anteną nadaje impuls 100 µs. Jaka jest jego strefa martwa?
5. Co opisuje funkcja nieoznaczoności i dlaczego nie można zaprojektować przebiegu idealnego we wszystkich kierunkach?

<details>
<summary>Odpowiedzi</summary>

1. $c/(2B) = 3$ m
2. $B\tau = 500$, zysk ok. 27 dB
3. Okno sprawia, że filtr nie jest już dopasowany do sygnału — rezygnuje się z części SNR (zwykle 1–1,5 dB) w zamian za niższe listki boczne
4. $c\tau/2 = 15$ km
5. Odpowiedź filtra dopasowanego w funkcji przesunięcia czasowego i dopplerowskiego — rozdzielczość i niejednoznaczności w odległości i prędkości; objętość pod $\lvert\chi\rvert^2$ jest stała (równa energii do kwadratu), więc zawężenie szczytu w jednym kierunku przesuwa energię gdzie indziej
</details>

## Źródła

- [MIT RES.LL-001 Introduction to Radar Systems — Detection of Targets in Noise and Pulse Compression](https://ocw.mit.edu/courses/res-ll-001-introduction-to-radar-systems-spring-2007/)
- [MIT RES.LL-003 Build a Small Radar System](https://ocw.mit.edu/courses/res-ll-003-build-a-small-radar-system-capable-of-sensing-range-doppler-and-synthetic-aperture-radar-imaging-january-iap-2011/)
- [07 CPS / DSP](../../modules/07-cps-dsp/) — FFT, okna, splot szybki
- M. A. Richards — *Fundamentals of Radar Signal Processing* (książka płatna)
