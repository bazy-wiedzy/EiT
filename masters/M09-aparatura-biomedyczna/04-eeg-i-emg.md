# M09.04 — EEG i EMG: analiza widmowa, potencjały wywołane, obwiednia

> ścieżka magisterska (II stopień)

## Po co to jest

EEG (aktywność elektryczna mózgu) służy do diagnozy padaczki, oceny snu, monitorowania głębokości znieczulenia i w interfejsach mózg–komputer. EMG (aktywność mięśni) — w diagnostyce nerwowo-mięśniowej, rehabilitacji, sterowaniu protezami i ergonomii. Oba sygnały są losowe i słabe — interesujące są nie pojedyncze próbki, lecz rozkład mocy w pasmach, uśrednione odpowiedzi na bodźce i obwiednia aktywności. To praktyczne zastosowanie procesów losowych z [21](../../modules/21-procesy-losowe-szum/) i estymacji widma z [M01](../M01-estymacja-detekcja-filtracja/).

## Teoria w pigułce

### EEG

- Źródło: zsynchronizowane potencjały postsynaptyczne neuronów piramidalnych kory; na skórze głowy 5–300 µV, tłumione przez czaszkę (rozmycie przestrzenne).
- System 10–20 rozmieszczenia elektrod, montaże: referencyjny, dwubiegunowy, ze średnią referencją.
- Rytmy: delta 0,5–4 Hz (sen głęboki), theta 4–8 Hz, alfa 8–13 Hz (czuwanie z zamkniętymi oczami, okolice potyliczne — blokowany otwarciem oczu), beta 13–30 Hz, gamma > 30 Hz. Widmo tła ma charakter $1/f^\alpha$.
- **Estymacja widma:** metoda Welcha (uśrednianie periodogramów z nakładaniem i oknem) — kompromis rozdzielczość–wariancja; moc względna w pasmach, spektrogram dla zmian w czasie.
- **Potencjały wywołane (ERP):** odpowiedź na bodziec (wzrokowy, słuchowy) o amplitudzie kilku µV ukryta w EEG o amplitudzie dziesiątek µV; uśrednianie $N$ prób zsynchronizowanych z bodźcem poprawia SNR $N$-krotnie (10 lg $N$ dB) przy założeniu niezmiennej odpowiedzi i nieskorelowanego szumu. Przykład: P300 (ok. 300 ms po rzadkim bodźcu) — podstawa interfejsów mózg–komputer.
- **Artefakty:** mruganie i ruchy oczu (EOG), mięśnie twarzy (EMG), EKG, sieć, ruch elektrod; usuwanie: regresja, analiza składowych niezależnych (ICA), odrzucanie epok.

### EMG

- Potencjały czynnościowe jednostek motorycznych; EMG powierzchniowe to ich suma — sygnał szumopodobny w paśmie ok. 20–450 Hz, amplituda rośnie z siłą skurczu.
- **Obwiednia:** prostowanie i filtracja dolnoprzepustowa lub RMS w ruchomym oknie (50–200 ms) — miara aktywacji mięśnia, sterowanie protezami (myoelektryczne).
- **Zmęczenie:** spadek częstotliwości medianowej i średniej widma przy długotrwałym skurczu (zwolnienie przewodzenia we włóknach).
- EMG igłowe (diagnostyka) — pojedyncze jednostki motoryczne, pasmo do kilku kHz.

## Przykład rozwiązany

Syntetyczne EEG (tło $1/f^{0\text{,}9}$, 15 µV RMS) z rytmem alfa 10 Hz (12 µV) w sekundach 20–40 (oczy zamknięte). Moc względna (Welch, okno 2 s):

| Stan | delta | theta | alfa | beta |
|---|---|---|---|---|
| oczy otwarte | 84,0% | 8,5% | 3,4% | 4,1% |
| oczy zamknięte | 14,3% | 1,0% | 84,1% | 0,6% |

Potencjał P300 (5 µV, 300 ms) w szumie 20 µV na próbkę: SNR −21,3 dB dla jednej próby, −10,9 dB po 10, −3,9 dB po 50 i +2,0 dB po 200 próbach — zgodnie z teorią (+10 lg $N$); szczyt odpowiedzi odnajduje się w 285 ms po 200 próbach. EMG: obwiednia RMS (okno 100 ms) koreluje z siłą skurczu ze współczynnikiem 0,996; częstotliwość medianowa widma 221 Hz.

## Typowe pułapki

- **Pojedynczy periodogram** zamiast metody Welcha — ogromna wariancja estymaty, fałszywe „szczyty”.
- **Uśrednianie ERP z jitterem czasowym bodźca** (np. opóźnienia ekranu, systemu operacyjnego) — rozmycie i zaniżenie odpowiedzi; potrzebne znaczniki czasu sprzętowe.
- **Interpretacja mocy w paśmie delta bez usunięcia artefaktów ocznych i ruchowych** — EOG ma energię właśnie w niskich częstotliwościach.
- **Częstotliwość próbkowania EMG 500 Hz** — aliasing; potrzeba ≥ 1–2 kHz.
- **Porównywanie bezwzględnej amplitudy EMG między osobami i sesjami** bez normalizacji (np. do maksymalnego skurczu dowolnego).

## Ćwiczenie komputerowe

Moc EEG w pasmach przy otwartych i zamkniętych oczach, uśrednianie potencjału wywołanego P300 i obwiednia EMG:

```python
import numpy as np
from scipy import signal

rng = np.random.default_rng(4)
fs = 256
# 1) EEG: tło 1/f + rytm alfa 10 Hz przy zamkniętych oczach (sekundy 20–40)
N = 60*fs
t = np.arange(N)/fs
biale = rng.standard_normal(N)
F = np.fft.rfftfreq(N, 1/fs); F[0] = 1
tlo = np.fft.irfft(np.fft.rfft(biale) / F**0.9, N)
tlo *= 15e-6 / tlo.std()                        # ok. 15 µV RMS
oczy_zamk = (t >= 20) & (t < 40)
alfa = 12e-6 * np.sin(2*np.pi*10*t + 0.3*np.cumsum(rng.standard_normal(N))/fs) * oczy_zamk
eeg = tlo + alfa + 1e-6*rng.standard_normal(N)
pasma = {"delta 0,5–4": (0.5, 4), "theta 4–8": (4, 8), "alfa 8–13": (8, 13), "beta 13–30": (13, 30)}
for nazwa, sl in (("oczy otwarte (0–20 s)", t < 20), ("oczy zamknięte (20–40 s)", oczy_zamk)):
    f, P = signal.welch(eeg[sl], fs=fs, nperseg=2*fs)
    moc = {k: np.trapezoid(P[(f >= a) & (f < b)], f[(f >= a) & (f < b)]) for k, (a, b) in pasma.items()}
    calk = sum(moc.values())
    print(f"{nazwa:26s}: " + ", ".join(f"{k} {v/calk*100:4.1f}%" for k, v in moc.items()))

# 2) Potencjał wywołany (P300): 5 µV przy 300 ms, ukryty w EEG ~20 µV; uśrednianie N prób
t_e = np.arange(int(0.8*fs))/fs
p300 = 5e-6 * np.exp(-(t_e - 0.3)**2 / (2*0.05**2))
for n in (1, 10, 50, 200):
    proby = p300 + 20e-6 * rng.standard_normal((n, len(t_e)))
    sr = proby.mean(0)
    snr = 10*np.log10(np.sum(p300**2) / np.sum((sr - p300)**2))
    k = np.argmax(signal.savgol_filter(sr, 31, 3))
    print(f"uśrednianie {n:3d} prób: SNR {snr:6.1f} dB (teoria +10lg N = {10*np.log10(np.sum(p300**2)/(len(t_e)*(20e-6)**2/n)):6.1f} dB), "
          f"szczyt przy {t_e[k]*1e3:4.0f} ms")

# 3) EMG powierzchniowe: szum pasmowy modulowany siłą, obwiednia RMS w oknie 100 ms
fs2 = 2000
t2 = np.arange(0, 6, 1/fs2)
sila = np.clip(np.sin(np.pi*t2/3), 0, None)**2   # dwa skurcze
bz, az = signal.butter(4, [20, 450], "bandpass", fs=fs2)
emg = signal.lfilter(bz, az, rng.standard_normal(len(t2))) * (0.05 + sila) * 1e-3
okno = int(0.1*fs2)
rms = np.sqrt(np.convolve(emg**2, np.ones(okno)/okno, "same"))
print(f"korelacja obwiedni RMS EMG z siłą: {np.corrcoef(rms, sila)[0, 1]:.3f}")
f, P = signal.welch(emg, fs=fs2, nperseg=1024)
print(f"częstotliwość medianowa widma EMG: {f[np.searchsorted(np.cumsum(P), np.sum(P)/2)]:.0f} Hz")
```

Rozszerzenia: narysuj spektrogram EEG (`scipy.signal.spectrogram`) i zobacz pojawienie się alfa w 20 s; dodaj artefakt mrugnięcia (impulsy 100 µV, 0,3 s) i usuń go regresją z kanału EOG; zasymuluj zmęczenie mięśnia (liniowe przesunięcie widma EMG w dół) i śledź częstotliwość medianową w oknach 1 s.

## Zadania

1. Wymień rytmy EEG i ich pasma.
2. Ile prób trzeba uśrednić, aby poprawić SNR potencjału wywołanego o 20 dB?
3. Dlaczego rytm alfa jest najlepiej widoczny przy zamkniętych oczach?
4. Jak wyznacza się obwiednię EMG i do czego służy?
5. Jak zmienia się widmo EMG przy zmęczeniu mięśnia?

<details>
<summary>Odpowiedzi</summary>

1. Delta 0,5–4 Hz, theta 4–8 Hz, alfa 8–13 Hz, beta 13–30 Hz, gamma > 30 Hz
2. 100 prób ($10\lg N = 20$ dB)
3. Rytm alfa odzwierciedla zsynchronizowaną aktywność kory wzrokowej w spoczynku; napływ bodźców wzrokowych po otwarciu oczu desynchronizuje ją (blokowanie alfa)
4. Prostowanie (wartość bezwzględna) i filtracja dolnoprzepustowa lub RMS w ruchomym oknie 50–200 ms; jest miarą aktywacji mięśnia — sterowanie protezami, ocena siły i koordynacji, biofeedback
5. Widmo przesuwa się w stronę niższych częstotliwości (spada częstotliwość medianowa i średnia), głównie przez zmniejszenie prędkości przewodzenia we włóknach mięśniowych
</details>

## Źródła

- [MIT HST.582J Biomedical Signal and Image Processing — estymacja widma, rozdzielanie źródeł (PCA/ICA)](https://ocw.mit.edu/courses/hst-582j-biomedical-signal-and-image-processing-spring-2007/)
- [PhysioNet](https://physionet.org/) — otwarte bazy EEG, EMG i innych sygnałów fizjologicznych
- [21 Procesy losowe i szum](../../modules/21-procesy-losowe-szum/)
