# 25.06 — Układ wokół przetwornika: sterowanie wejścia, filtr, odniesienie, zegar

## Po co to jest

Przetwornik 16-bitowy w złym otoczeniu zachowuje się jak 10-bitowy. Najczęstsze przyczyny: wzmacniacz, który nie nadąża naładować kondensatora próbkującego, brak filtru antyaliasingowego, szumiące lub „miękkie” napięcie odniesienia, zegar z jitterem i zła masa na płytce. Ten temat zbiera reguły, które decydują, czy tor osiągnie parametry z karty katalogowej przetwornika.

## Teoria w pigułce

### Sterowanie wejścia

- Wejście przetwornika z kondensatorem próbkującym w chwili przełączenia pobiera impuls ładunku (**kickback**). Bezpośrednio przed wejściem stawia się kondensator (zwykle dziesiątki razy większy od próbkującego) — on dostarcza ładunek, a rezystor szeregowy izoluje wzmacniacz od tej pojemności (stabilność).
- Po skoku napięcie musi się ustalić do ½ LSB w czasie próbkowania: potrzeba $(N + 1)\ln 2$ stałych czasowych (12 bitów: 9 τ, 16 bitów: 11,8 τ). Wzmacniacz sterujący musi mieć wystarczające pasmo, szybkość narastania, mały szum i zniekształcenia lepsze niż przetwornik.
- Wejścia różnicowe: sterownik różnicowy (fully differential amplifier) z ustawieniem napięcia wspólnego.

### Filtr antyaliasingowy

Wszystko powyżej $f_s/2$ wraca do pasma ([06.06](../06-sygnaly-i-systemy/06-probkowanie.md)). Filtr musi stłumić sygnały w paśmie „składającym się” na pasmo użyteczne do poziomu poniżej ½ LSB. Nadpróbkowanie (szerokie pasmo przejściowe) zamienia filtr wysokiego rzędu na prosty RC, a resztę robi filtr cyfrowy.

### Napięcie odniesienia

Błędy odniesienia (dryft, szum, rezystancja wyjściowa) przenoszą się wprost na wynik: przetwornik mierzy stosunek wejścia do odniesienia. Zasady: niski szum (szum w paśmie porównywany z LSB), duża pojemność odsprzęgająca blisko przetwornika (SAR pobiera impulsy prądu z odniesienia), pomiar ratiometryczny (czujnik mostkowy zasilany tym samym odniesieniem eliminuje jego dryft).

### Zegar i jitter

Losowa niepewność chwili próbkowania $\sigma_t$ przy sinusie o częstotliwości $f$ daje błąd o wartości skutecznej $2\pi fA\sigma_t/\sqrt2$, czyli

$$\mathrm{SNR}_{jitter} = -20\log_{10}(2\pi f\sigma_t).$$

Ogranicza to nie częstotliwość próbkowania, lecz **częstotliwość sygnału** — kluczowe przy próbkowaniu pasmowym i bezpośrednim próbkowaniu w.cz. Zegar dla szybkich przetworników: oscylator o niskim szumie fazowym, sygnały różnicowe (LVDS, LVPECL), z dala od zakłóceń cyfrowych.

### Płytka i interfejs

Ciągła płaszczyzna masy pod przetwornikiem, rozdzielenie obszarów analogowego i cyfrowego rozmieszczeniem elementów (nie przecięciem masy), krótkie ścieżki odsprzęgające ([16.05](../16-pcb-emc-konstrukcja/05-masa-i-uklady-mieszane.md)). Interfejs cyfrowy: SPI/I²S dla wolnych, LVDS i JESD204B/C (szeregowe łącza wieloGb/s) dla szybkich przetworników.

## Przykład rozwiązany

**Jitter:** próbkowanie 250 MS/s, symulacja z losowym jitterem:

| Sygnał | Jitter | SNR symulacja | wzór |
|---|---|---|---|
| 9,99 MHz | 1 ps | 83,9 dB | 84,0 dB |
| 9,99 MHz | 100 fs | 104,2 dB | 104,0 dB |
| 100,02 MHz | 1 ps | 63,9 dB | 64,0 dB |
| 100,02 MHz | 100 fs | 84,0 dB | 84,0 dB |

Każda dekada częstotliwości sygnału kosztuje 20 dB — przy 100 MHz i 1 ps jitter ogranicza przetwornik do ok. 10 bitów, niezależnie od jego rozdzielczości.

**Ustalanie i kickback:** przy $R = 50$ Ω i $C = 30$ pF ($\tau = 1\text{,}5$ ns) przetwornik 16-bitowy potrzebuje 17,7 ns próbkowania. Kondensator 30 pF dołączany do kondensatora buforowego 2,2 nF, gdy poprzednia próbka była 2,5 V dalej, wywołuje skok 33,6 mV — 441 LSB przetwornika 16-bitowego 5 V. Wzmacniacz z filtrem RC musi go odrobić przed końcem próbkowania.

## Typowe pułapki

- **Wzmacniacz operacyjny bezpośrednio na wejściu przetwornika** bez rezystora i kondensatora — oscylacje lub niepełne ustalenie.
- **Filtr antyaliasingowy „na oko”** — sygnały zakłócające (impulsowe zasilacze, nadajniki) pojawiają się w paśmie jako tony o dziwnych częstotliwościach.
- **Odniesienie z zasilania** (VDD jako referencja) — szum i tętnienia zasilania w wyniku pomiaru.
- **Zegar przetwornika z wyjścia GPIO mikrokontrolera lub FPGA** — jitter kilkudziesięciu ps; przy szybkich sygnałach to dominujący błąd.
- **Przecinanie płaszczyzny masy** pod przetwornikiem — prądy powrotne obiegają szczelinę i indukują zakłócenia.

## Ćwiczenie komputerowe

Jitter zegara, czas ustalania i skok napięcia od ładunku kondensatora próbkującego:

```python
import numpy as np

rng = np.random.default_rng(6)

# 1) Jitter zegara próbkującego ogranicza SNR: SNR = -20 log10(2 pi f sigma_t)
fs, N = 250e6, 2**14
n = np.arange(N)
for f_in in (10e6, 100e6):
    M = int(round(f_in / fs * N)) | 1
    f = M * fs / N
    for sigma in (1e-12, 100e-15):
        t = n / fs + sigma * rng.standard_normal(N)
        y = np.sin(2 * np.pi * f * t)
        Y = np.abs(np.fft.rfft(y))**2
        snr = 10 * np.log10(Y[M] / (Y.sum() - Y[M]))
        print(f"f_we = {f / 1e6:6.2f} MHz, jitter {sigma * 1e15:5.0f} fs rms: SNR {snr:5.1f} dB"
              f" (wzór {-20 * np.log10(2 * np.pi * f * sigma):5.1f} dB)")

# 2) Ustalanie napięcia na kondensatorze próbkującym: ile stałych czasowych na N bitów?
for bity in (12, 16, 18):
    k = (bity + 1) * np.log(2)                 # błąd < 1/2 LSB po skoku pełnego zakresu
    print(f"{bity} bitów: potrzeba {k:.1f} tau; przy R = 50 Ohm, C = 30 pF (tau = 1,5 ns) -> {k * 1.5:.1f} ns próbkowania")

# 3) Ładunek „odrzutu” (kickback) z kondensatora: kondensator buforowy przed wejściem
C_s, C_buf = 30e-12, 2.2e-9
U_skok = 2.5                                   # najgorszy przypadek: poprzednia próbka na drugim końcu zakresu
dU = U_skok * C_s / (C_s + C_buf)
print(f"skok na kondensatorze buforowym {C_buf * 1e9:.1f} nF po dołączeniu {C_s * 1e12:.0f} pF: {dU * 1e3:.1f} mV"
      f" = {dU / (5 / 2**16):.0f} LSB przetwornika 16-bitowego 5 V — musi go odrobić wzmacniacz/filtr RC")
```

Rozszerzenia: zasymuluj filtr RC + kondensator buforowy + model kondensatora próbkującego (przełączany co próbkę) i znajdź najmniejszy czas próbkowania dla błędu < ½ LSB; dodaj jitter o widmie kolorowym (szum fazowy oscylatora) i porównaj z jitterem białym.

## Zadania

1. Jaki jitter zegara jest dopuszczalny, by przetwornik 14-bitowy (SNR ok. 86 dB) zachował swój SNR dla sygnału 70 MHz?
2. Przetwornik próbkuje 100 kS/s, pasmo użyteczne do 20 kHz. Jaki rząd filtru Butterwortha (częstotliwość graniczna 20 kHz) stłumi o 72 dB sygnał, który składa się na 20 kHz (czyli 80 kHz)?
3. Ile stałych czasowych potrzeba na ustalenie skoku pełnego zakresu z dokładnością ½ LSB w przetworniku 16-bitowym?
4. Dlaczego pomiar mostka tensometrycznego zasilanego z tego samego napięcia co odniesienie przetwornika nie zależy od dryftu odniesienia?
5. Dlaczego szum zegara jest groźniejszy w odbiorniku z bezpośrednim próbkowaniem w.cz. niż w przetworniku audio?

<details>
<summary>Odpowiedzi</summary>

1. $\sigma_t = 10^{-86/20}/(2\pi\cdot 70\cdot 10^6) \approx 114$ fs
2. Spadek 20 dB/dekadę na rząd: $20n\log_{10}4 \geq 72$ → $n \geq 5\text{,}98$, czyli 6. rząd; z nadpróbkowaniem (np. 1 MS/s) wystarczy prosty filtr RC i filtr cyfrowy
3. $(16 + 1)\ln 2 = 11\text{,}8$ stałych czasowych
4. Napięcie wyjściowe mostka jest proporcjonalne do napięcia zasilania mostka, a przetwornik mierzy stosunek wejścia do odniesienia — zmiana napięcia skraca się (pomiar ratiometryczny)
5. SNR od jittera zależy od częstotliwości sygnału: przy setkach MHz – GHz te same femtosekundy jittera dają o 60–80 dB większy błąd niż przy 20 kHz
</details>

## Źródła

- [Analog Devices — The Data Conversion Handbook (darmowe rozdziały PDF)](https://www.analog.com/en/resources/technical-books/data-conversion-handbook.html) — rozdz. 6 (współpraca z przetwornikami), 7 (układy wspierające: odniesienia, zegary) i 9 (techniki konstrukcji płytek)
- [Analog Devices MT-229 — SNR przetwornika](https://www.analog.com/MT-229)
- [16.05 Masa i układy mieszane](../16-pcb-emc-konstrukcja/05-masa-i-uklady-mieszane.md)
- [08.06 Czujniki i tor pomiarowy](../08-miernictwo/06-czujniki-i-tor-pomiarowy.md)
