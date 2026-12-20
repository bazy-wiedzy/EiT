# M07.03 — Efekt Dopplera, MTI i przetwarzanie impulsowo-dopplerowskie

> ścieżka magisterska (II stopień)

## Po co to jest

Echo samolotu jest często tysiące razy słabsze niż echo ziemi, budynków, morza czy deszczu (clutter) w tej samej komórce odległości. Odróżnia je jedno: prędkość. Radar mierzy przesunięcie dopplerowskie fazy z impulsu na impuls i oddziela poruszające się cele od nieruchomego tła — od prostych filtrów MTI po pełne przetwarzanie impulsowo-dopplerowskie z FFT. Wybór częstotliwości powtarzania impulsów (PRF) decyduje przy tym o niejednoznacznościach odległości i prędkości — to jeden z centralnych kompromisów w projektowaniu radaru.

## Teoria w pigułce

### Przesunięcie dopplerowskie

Dla celu zbliżającego się z prędkością radialną $v$: $f_d = 2v/\lambda$ (10 GHz, 30 m/s → 2 kHz). W radarze impulsowym faza echa zmienia się z impulsu na impuls o $4\pi v T_r/\lambda$ — próbki „wolnego czasu” (slow time) z kolejnych impulsów dla jednej komórki odległości tworzą sygnał o częstotliwości $f_d$ próbkowany z częstotliwością PRF.

### Niejednoznaczności

- Odległość jednoznaczna: $R_u = c/(2\,\mathrm{PRF})$ — echa spoza $R_u$ pojawiają się jako bliższe („drugi obieg”).
- Prędkość jednoznaczna: $\lvert v\rvert < \lambda\,\mathrm{PRF}/4$ (twierdzenie o próbkowaniu dla zespolonego $f_d$); **prędkości ślepe** $v = k\lambda\,\mathrm{PRF}/2$ — cel wygląda na nieruchomy i jest usuwany razem z clutterem.
- Iloczyn $R_u v_u = c\lambda/8$ nie zależy od PRF — nie da się mieć obu dużych. Stąd tryby: niski PRF (jednoznaczna odległość — radary dozorowania), wysoki PRF (jednoznaczna prędkość — radary pokładowe), średni PRF (obie niejednoznaczne, rozstrzygane kilkoma PRF).

### MTI

Filtr górnoprzepustowy w wolnym czasie usuwa składową stałą: dwuimpulsowy $y_n = x_n - x_{n-1}$ ($\lvert H\rvert = 2\lvert\sin(\pi f_d/\mathrm{PRF})\rvert$), trzyimpulsowy $[1, -2, 1]$ (głębszy i szerszy „notch”). Miara jakości: współczynnik poprawy (improvement factor) — wzrost stosunku cel/clutter. Ograniczają go rozrzut prędkości clutteru (wiatr, fale, ruch anteny) i niestabilność fazy nadajnika/oscylatora.

### Przetwarzanie impulsowo-dopplerowskie

Dla każdej komórki odległości FFT z $N$ impulsów (z oknem — clutter jest bardzo silny i jego listki boczne zasłaniają cele) → **mapa odległość–Doppler**. Rozdzielczość prędkości $\lambda/(2NT_r)$, zysk koherentny $N$. Detekcja (CFAR, [05](05-detekcja-cfar-i-sledzenie.md)) poza strefą clutteru. Rozstrzyganie niejednoznaczności: kilka PRF (zestawy np. 3 z 8), chińskie twierdzenie o resztach lub przeszukiwanie spójnych hipotez.

## Przykład rozwiązany

Radar 3 GHz ($\lambda = 0\text{,}1$ m):

| PRF | Zasięg jednoznaczny | Prędkość jednoznaczna | Pierwsza prędkość ślepa |
|---|---|---|---|
| 300 Hz | 500 km | ±7,5 m/s | 15 m/s |
| 1 kHz | 150 km | ±25 m/s | 50 m/s |
| 3 kHz | 50 km | ±75 m/s | 150 m/s |
| 30 kHz | 5 km | ±750 m/s | 1500 m/s |

Cel 12 m/s, 40 dB słabszy od clutteru (rozrzut prędkości clutteru 0,3 m/s), PRF 1 kHz, 64 impulsy: MTI dwuimpulsowy poprawia stosunek cel/clutter o 29,1 dB, trzyimpulsowy o 56,2 dB. FFT z oknem Blackmana pokazuje cel przy 11,91 m/s, wyraźnie ponad szumem, choć w dziedzinie czasu był 40 dB pod clutterem. Cel 31 m/s przy PRF 1 kHz wygląda na −18,99 m/s, przy 1,3 kHz — 30,98 m/s (zawinięty w przedziale ±32,5 m/s); połączenie obu pomiarów daje 31,00 m/s.

## Typowe pułapki

- **Prędkość ślepa** przy stałym PRF — cel znika z obrazu; stosuje się zmienny PRF (stagger).
- **FFT dopplerowskie bez okna** — listki boczne clutteru ($-13$ dB) zasłaniają cele w całym widmie.
- **Szum fazowy oscylatora** — rozmywa clutter w paśmie Dopplera i ogranicza poprawę MTI niezależnie od algorytmu ([25.07](../../modules/25-przetworniki-ac-ca-pll/07-petla-pll.md)).
- **Ruch własny platformy** (samolot, samochód) — clutter nie jest przy zerowej prędkości, tylko rozciągnięty w paśmie zależnym od kąta; potrzebna kompensacja.
- **Migracja celu między komórkami odległości** w czasie długiego przetwarzania koherentnego — straty całkowania.

## Ćwiczenie komputerowe

Niejednoznaczności PRF, filtry MTI, FFT dopplerowskie z silnym clutterem i rozstrzyganie niejednoznaczności prędkości dwiema PRF:

```python
import numpy as np

rng = np.random.default_rng(3)
c, f0 = 3e8, 3e9
lam = c / f0
def parametry(PRF):
    return c/(2*PRF), lam*PRF/4, lam*PRF/2      # zasięg jednoznaczny, prędkość jednoznaczna ±, prędkość ślepa
for PRF in (300, 1000, 3000, 30000):
    R, v, vb = parametry(PRF)
    print(f"PRF = {PRF:6d} Hz: zasięg jednoznaczny {R/1e3:6.1f} km, prędkość jednoznaczna ±{v:6.1f} m/s, pierwsza ślepa {vb:6.1f} m/s")

def wolny_czas(PRF, N, v_cel, A_cel=1.0, clutter_dB=40.0, sv=0.3):
    """Próbki z kolejnych impulsów dla jednej komórki odległości: echo stałe (clutter) + cel + szum."""
    n = np.arange(N)
    fd = 2*v_cel/lam
    cel = A_cel*np.exp(2j*np.pi*fd*n/PRF)
    # clutter: suma wielu rozpraszaczy o małym rozrzucie prędkości (wiatr, kołysanie)
    vk = sv*rng.standard_normal(200)
    cl = (10**(clutter_dB/20)/np.sqrt(200))*np.exp(2j*np.pi*np.outer(n, 2*vk/lam)/PRF + 2j*np.pi*rng.random(200)).sum(1)
    sz = (rng.standard_normal(N) + 1j*rng.standard_normal(N))/np.sqrt(2)*0.1
    return cel, cl, sz

PRF, N = 1000, 64
cel, cl, sz = wolny_czas(PRF, N, v_cel=12.0)
x = cel + cl + sz
for nazwa, h in (("MTI 2-impulsowy [1, -1]", [1, -1]), ("MTI 3-impulsowy [1, -2, 1]", [1, -2, 1])):
    y_c = np.convolve(cl, h, "valid"); y_t = np.convolve(cel, h, "valid")
    pop = 10*np.log10(np.mean(np.abs(y_t)**2)/np.mean(np.abs(y_c)**2)) - 10*np.log10(np.mean(np.abs(cel)**2)/np.mean(np.abs(cl)**2))
    print(f"{nazwa}: poprawa stosunku cel/zakłócenia {pop:5.1f} dB")

# Przetwarzanie dopplerowskie: FFT po impulsach z oknem
okno = np.blackman(N)
X = np.fft.fftshift(np.fft.fft(x*okno, 256))
v_os = np.fft.fftshift(np.fft.fftfreq(256, 1/PRF))*lam/2
moc = 20*np.log10(np.abs(X)/np.abs(X).max())
maska = np.abs(v_os) > 3.5                     # pomijamy listek główny clutteru wokół zera (okno Blackmana: ±3 binów)
k = np.argmax(np.where(maska, moc, -300))
print(f"Doppler FFT (okno Blackmana): cel przy v = {v_os[k]:.2f} m/s, prążek {moc[k]:.1f} dB względem szczytu clutteru — wyraźnie ponad szumem, choć cel jest 40 dB słabszy od clutteru")

# Cel szybszy niż prędkość jednoznaczna i rozstrzyganie niejednoznaczności dwiema PRF
v_true = 31.0
pomiary = {}
for PRF_i in (1000, 1300):
    cel, cl, sz = wolny_czas(PRF_i, N, v_true, clutter_dB=0)
    X = np.fft.fftshift(np.fft.fft((cel + sz)*okno, 1024))
    v_os = np.fft.fftshift(np.fft.fftfreq(1024, 1/PRF_i))*lam/2
    pomiary[PRF_i] = v_os[np.argmax(np.abs(X))]
    print(f"PRF {PRF_i} Hz: zmierzona prędkość (zawinięta) {pomiary[PRF_i]:6.2f} m/s")
kand = np.arange(-80, 80, 0.05)
def blad(v):
    return sum(abs((v - vm + lam*P/4) % (lam*P/2) - lam*P/4) for P, vm in pomiary.items())
v_est = kand[np.argmin([blad(v) for v in kand])]
print(f"prędkość odtworzona z dwóch PRF: {v_est:.2f} m/s (prawdziwa {v_true} m/s)")
```

Rozszerzenia: dodaj szum fazowy oscylatora (losowa faza ze spektrum $1/f^2$) i zobacz, jak ogranicza poprawę MTI; zbuduj mapę odległość–Doppler dla 100 komórek odległości z clutterem w pierwszych 30; zaimplementuj rozstrzyganie niejednoznaczności dla trzech PRF z regułą „M z N”.

## Zadania

1. Radar 10 GHz, cel zbliża się z prędkością 30 m/s. Ile wynosi przesunięcie dopplerowskie?
2. Ten radar pracuje z PRF 2 kHz. Jaki ma zasięg jednoznaczny i prędkość jednoznaczną?
3. Dlaczego radary pokładowe myśliwców często pracują z wysokim PRF?
4. Jaka jest charakterystyka amplitudowa dwuimpulsowego filtra MTI i gdzie ma zera?
5. Co ogranicza współczynnik poprawy MTI w praktyce?

<details>
<summary>Odpowiedzi</summary>

1. $f_d = 2v/\lambda = 60/0\text{,}03 = 2$ kHz
2. $R_u = c/(2\,\mathrm{PRF}) = 75$ km; $v_u = \pm\lambda\,\mathrm{PRF}/4 = \pm 15$ m/s
3. Szybkie cele i własny ruch platformy dają duże przesunięcia dopplerowskie; wysoki PRF zapewnia jednoznaczną prędkość i oddziela cele od rozległego clutteru ziemi w dziedzinie Dopplera (kosztem niejednoznacznej odległości)
4. $\lvert H(f)\rvert = 2\lvert\sin(\pi f/\mathrm{PRF})\rvert$; zera przy $f = k\cdot\mathrm{PRF}$ — dla zerowej prędkości i prędkości ślepych
5. Rozrzut prędkości clutteru (wiatr, ruch anteny, fale), niestabilność fazy i częstotliwości nadajnika i oscylatora, jitter czasowy, kwantyzacja i nieliniowości odbiornika
</details>

## Źródła

- [MIT RES.LL-001 Introduction to Radar Systems — Doppler i MTI](https://ocw.mit.edu/courses/res-ll-001-introduction-to-radar-systems-spring-2007/)
- [TI — The fundamentals of millimeter wave radar sensors (PDF)](https://www.ti.com/lit/pdf/spyy005) — prędkość i jej pomiar fazą między chirpami
- M. A. Richards — *Fundamentals of Radar Signal Processing* (książka płatna)
