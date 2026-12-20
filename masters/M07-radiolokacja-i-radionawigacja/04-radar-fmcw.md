# M07.04 — Radar FMCW: odległość, prędkość i mapa odległość–Doppler

> ścieżka magisterska (II stopień)

## Po co to jest

Radar z falą ciągłą modulowaną częstotliwościowo (FMCW) zdominował zastosowania krótkiego i średniego zasięgu: samochodowe radary 77 GHz (adaptacyjny tempomat, awaryjne hamowanie, martwe pole), czujniki obecności i gestów 60 GHz, poziomomierze, radary przemysłowe i drony. Jednoukładowe radary CMOS z kilkoma nadajnikami i odbiornikami kosztują dziś kilkanaście dolarów. Przetwarzanie sprowadza się do dwóch FFT — a zrozumienie ich parametrów pozwala dobrać przebieg do zadania.

## Teoria w pigułce

### Zasada działania

Nadajnik wysyła chirp o nachyleniu $S = B/T_c$ (np. 30 MHz/µs). Echo z odległości $R$ wraca opóźnione o $\tau = 2R/c$; mieszanie z sygnałem nadawanym daje sygnał pośredni (IF) o **częstotliwości różnicowej**

$$f_b = S\tau = \frac{2SR}{c}$$

i fazie $4\pi R/\lambda$. Odległość wyznacza się z FFT próbek jednego chirpu („szybki czas”).

- Rozdzielczość odległości: $\Delta R = c/(2B)$, gdzie $B$ — pasmo przemiatane w czasie próbkowania (4 GHz → 3,75 cm).
- Zasięg maksymalny wynika z pasma IF i częstotliwości próbkowania: $R_{max} = f_s c/(2S)$ dla próbkowania zespolonego (I/Q), połowa tego dla rzeczywistego.
- Bliskie echa mają małe $f_b$ — filtr górnoprzepustowy IF tłumi przenikanie nadajnik–odbiornik i bardzo silne bliskie odbicia.

### Prędkość

Między kolejnymi chirpami (okres $T_c$) faza echa celu poruszającego się z prędkością $v$ zmienia się o $\Delta\varphi = 4\pi vT_c/\lambda$. FFT po $N_c$ chirpach (dla każdego prążka odległości) daje prędkość:

- prędkość maksymalna $\lvert v\rvert < \lambda/(4T_c)$ (77 GHz, 60 µs → 16,2 m/s; krótsze chirpy dla szybkich celów),
- rozdzielczość $\Delta v = \lambda/(2N_cT_c)$.

Wynik dwóch FFT to **mapa odległość–Doppler**; dalej detekcja CFAR ([05](05-detekcja-cfar-i-sledzenie.md)), kąt z szyku anten ([06](06-kat-przybycia-i-radar-mimo.md)) i chmura punktów dla śledzenia lub klasyfikacji.

### Praktyka

- Liniowość chirpu (syntezator PLL z modulacją, [25.08](../../modules/25-przetworniki-ac-ca-pll/08-synteza-czestotliwosci.md)) — nieliniowość rozmywa prążki odległości.
- Szum fazowy jest w dużej mierze skorelowany między nadajnikiem a odbiornikiem dla bliskich celów (efekt korelacji odległości), ale silne bliskie odbicia (zderzak, radom) podnoszą poziom szumu dla dalszych celów.
- Interferencje między radarami samochodowymi — losowe przesunięcia parametrów chirpu, wykrywanie i wycinanie zakłóconych próbek.
- Przepisy: 76–77 GHz (daleki zasięg) i 77–81 GHz (krótki zasięg) w motoryzacji, 57–64 GHz dla czujników.

## Przykład rozwiązany

Radar 77 GHz: $S = 30$ MHz/µs, $f_s = 10$ MHz (próbkowanie zespolone), 512 próbek na chirp, 128 chirpów co 60 µs.

- Pasmo efektywne $30\cdot 10^{12}\cdot 51\text{,}2\cdot 10^{-6} = 1\text{,}536$ GHz → rozdzielczość 9,8 cm; zasięg maks. 50,0 m.
- Prędkość maks. ±16,23 m/s, rozdzielczość 0,254 m/s.

Cztery cele: (12,0 m; +5 m/s), (12,3 m; +5 m/s), (30 m; −10 m/s), (30 m; +3 m/s). Na mapie odległość–Doppler (okna Hanna w obu wymiarach) wykryto: 12,01 m / +5,07 m/s, 12,30 m / +5,07 m/s, 29,98 m / −10,15 m/s i 29,98 m / +3,04 m/s — cele w tej samej odległości rozdzielone prędkością, cele o tej samej prędkości — odległością. Przy połowie próbek (256, pasmo 0,768 GHz, rozdzielczość 19,5 cm) dwa cele 12,0 i 12,3 m zlewają się w jeden.

## Typowe pułapki

- **Mylenie pasma przemiatanego z pasmem w czasie próbkowania** — rozdzielczość wynika z tej części chirpu, która jest próbkowana.
- **Zbyt długi okres chirpu** — niejednoznaczność prędkości; szybki cel (samochód z naprzeciwka, 2×30 m/s) zawija się w mapie.
- **Ruch celu podczas ramki** (migracja odległości): przy dużej prędkości i dobrej rozdzielczości cel przechodzi przez kilka prążków.
- **Próbkowanie rzeczywiste zamiast zespolonego** — widmo symetryczne, połowa zakresu odległości, zakłócenia lustrzane.
- **Brak okna w FFT odległości** — listki boczne silnego celu zasłaniają słabe cele obok.

## Ćwiczenie komputerowe

Synteza sygnału IF dla kilku celów, dwie FFT, mapa odległość–Doppler i wykrywanie maksimów:

```python
import numpy as np

rng = np.random.default_rng(4)
c, f0 = 3e8, 77e9
lam = c / f0
S, Tc, fs, Ns, Nc = 30e12, 60e-6, 10e6, 512, 128   # nachylenie 30 MHz/µs, okres chirpu, próbkowanie IF, próbki, chirpy
B = S * Ns / fs                                    # pasmo wykorzystane w czasie próbkowania
print(f"pasmo efektywne {B/1e9:.3f} GHz -> rozdzielczość odległości c/(2B) = {c/(2*B)*100:.1f} cm")
print(f"zasięg maks. (IF zespolone, fs) = fs·c/(2S) = {fs*c/(2*S):.1f} m")
print(f"prędkość maks. ±λ/(4Tc) = ±{lam/(4*Tc):.2f} m/s, rozdzielczość prędkości λ/(2·Nc·Tc) = {lam/(2*Nc*Tc):.3f} m/s")

cele = [(12.0, 5.0, 1.0), (12.3, 5.0, 0.5), (30.0, -10.0, 0.3), (30.0, 3.0, 0.3)]   # (R [m], v [m/s], amplituda)
t = np.arange(Ns) / fs
n = np.arange(Nc)[:, None]
IF = np.zeros((Nc, Ns), complex)
for R, v, A in cele:
    R_n = R + v * n * Tc                           # odległość w chwili kolejnego chirpu
    fb = S * 2 * R_n / c                           # częstotliwość różnicowa (beat)
    IF += A * np.exp(1j * (2*np.pi*fb*t + 4*np.pi*R_n/lam))
IF += 0.05 * (rng.standard_normal(IF.shape) + 1j*rng.standard_normal(IF.shape))

# FFT po próbkach (odległość), potem po chirpach (Doppler) — mapa odległość–prędkość
RD = np.fft.fftshift(np.fft.fft(np.fft.fft(IF * np.hanning(Ns), axis=1) * np.hanning(Nc)[:, None], axis=0), axes=0)
P = 20*np.log10(np.abs(RD) / np.abs(RD).max())
r_os = np.arange(Ns) * fs / Ns * c / (2*S)
v_os = np.fft.fftshift(np.fft.fftfreq(Nc, Tc)) * lam / 2
# lokalne maksima powyżej -25 dB
piki = []
for i in range(1, Nc-1):
    for j in range(1, Ns-1):
        if P[i, j] > -25 and P[i, j] == P[i-1:i+2, j-1:j+2].max():
            piki.append((r_os[j], v_os[i], P[i, j]))
for r, v, p in sorted(piki):
    print(f"wykryto: R = {r:6.2f} m, v = {v:+6.2f} m/s, poziom {p:6.1f} dB")
```

Rozszerzenia: narysuj mapę (`plt.imshow` w osiach metry/m·s⁻¹); dodaj cel 25 m/s i zaobserwuj zawinięcie prędkości, a następnie skróć okres chirpu; dodaj nieliniowość chirpu (składnik kwadratowy częstotliwości) i zmierz poszerzenie prążka; zasymuluj interferencję drugiego radaru o innym nachyleniu.

## Zadania

1. Radar ma nachylenie 20 MHz/µs. Jaka będzie częstotliwość różnicowa dla celu w odległości 50 m?
2. Jaka jest rozdzielczość odległościowa przy paśmie 4 GHz?
3. Radar 77 GHz ma okres chirpu 50 µs. Jaka jest maksymalna jednoznaczna prędkość?
4. Jak zwiększyć rozdzielczość prędkości bez zmiany pasma i okresu chirpu? Jaki jest koszt?
5. Dlaczego radar FMCW potrzebuje filtru górnoprzepustowego w torze IF?

<details>
<summary>Odpowiedzi</summary>

1. $f_b = 2SR/c = 2\cdot 20\cdot 10^{12}\cdot 50/3\cdot 10^8 \approx 6\text{,}67$ MHz
2. $c/(2B) = 3\text{,}75$ cm
3. $\lambda/(4T_c) = 3\text{,}9\text{ mm}/(4\cdot 50\,\mu\text{s}) \approx 19\text{,}5$ m/s
4. Zwiększyć liczbę chirpów w ramce $N_c$ (dłuższy czas obserwacji); koszt — dłuższa ramka (opóźnienie, rzadsza aktualizacja), więcej pamięci, większa migracja celu
5. Bardzo bliskie echa i przenikanie nadajnika do odbiornika dają silne sygnały o niskich częstotliwościach różnicowych; filtr je tłumi i wyrównuje spadek mocy echa z odległością ($R^4$), zmniejszając wymagany zakres dynamiki przetwornika A/C
</details>

## Źródła

- [TI — The fundamentals of millimeter wave radar sensors (PDF)](https://www.ti.com/lit/pdf/spyy005) — FMCW: odległość, prędkość, kąt
- [TI — mmWave Fundamentals: Range, Velocity and Angle (SSZT906)](https://www.ti.com/lit/pdf/sszt906)
- [MIT RES.LL-003 Build a Small Radar System](https://ocw.mit.edu/courses/res-ll-003-build-a-small-radar-system-capable-of-sensing-range-doppler-and-synthetic-aperture-radar-imaging-january-iap-2011/) — budowa radaru FMCW 2,4 GHz z pomiarem odległości, Dopplera i obrazowaniem SAR
