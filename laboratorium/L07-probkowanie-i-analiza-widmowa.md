# L07 — Próbkowanie, aliasing i analiza widmowa kartą dźwiękową

> Laboratorium domowe · moduły [06 Sygnały i systemy](../modules/06-sygnaly-i-systemy/) i [07 CPS / DSP](../modules/07-cps-dsp/)

## Cel

Użyć karty dźwiękowej (lub A/C mikrokontrolera) jako przyrządu do analizy widmowej: zaobserwować aliasing, wpływ okien czasowych i zmierzyć zniekształcenia harmoniczne generatora lub wzmacniacza.

## Potrzebne wyposażenie

- komputer z wejściem liniowym (lub zewnętrzny interfejs audio USB 48 kHz / 16–24 bity),
- generator sygnału (może być drugi komputer, telefon z aplikacją generatora albo mikrokontroler z C/A),
- Python z numpy/scipy i biblioteką do nagrywania dźwięku (np. `sounddevice`) lub program Audacity do zapisu WAV.

## Bezpieczeństwo

Wejście liniowe przyjmuje zwykle do ok. 1–2 V szczytowo; nie podłączaj wyjść głośnikowych wzmacniaczy mocy ani napięć sieciowych. W razie wątpliwości użyj dzielnika rezystorowego.

## Przebieg

1. Nagraj sinus 1 kHz (8192 próbek przy 48 kHz) i policz FFT z oknem prostokątnym, Hanna i Blackmana. Porównaj poziom tła i widoczność harmonicznych.
2. Zmieniaj częstotliwość generatora powyżej 24 kHz (jeśli generator pozwala) — zaobserwuj, czy pojawiają się tony aliasów i jak tłumi je filtr antyaliasingowy karty.
3. Zmierz H2, H3 i THD generatora; potem przepuść sygnał przez wzmacniacz z [L04](L04-wzmacniacz-tranzystorowy.md) lub [L05](L05-wzmacniacz-operacyjny-i-filtr-aktywny.md) i porównaj zniekształcenia.
4. Zmierz charakterystykę częstotliwościową filtru z L05, podając szum biały lub przemiatany sinus i dzieląc widmo wyjścia przez widmo wejścia.

## Czego się spodziewać

```python
import numpy as np
rng = np.random.default_rng(7)

# Karta dźwiękowa (48 kHz, 16 bitów) lub A/C mikrokontrolera jako przyrząd do analizy widmowej
fs, N = 48000, 8192
print(f"rozdzielczość FFT: {fs/N:.2f} Hz, czas rejestracji {N/fs*1e3:.0f} ms")
# Aliasing: gdzie pojawią się tony powyżej fs/2 (gdyby nie filtr antyaliasingowy)
for f in (1000, 23000, 30000, 47000, 50000):
    fa = abs(f - fs*round(f/fs))
    print(f"ton {f:5d} Hz -> widoczny przy {fa:5.0f} Hz")

# Pomiar zniekształceń generatora: sygnał 1 kHz z 2. i 3. harmoniczną −60 i −70 dBc, szum 16-bitowy
t = np.arange(N)/fs
f0 = 1000.0
x = 0.5*np.sin(2*np.pi*f0*t) + 0.5e-3*np.sin(2*np.pi*2*f0*t) + 0.5*10**(-70/20)*np.sin(2*np.pi*3*f0*t)
x = np.round(x*32767 + rng.normal(0, 0.5, N))/32767
for nazwa, w in [("prostokątne", np.ones(N)), ("Hann", np.hanning(N)), ("Blackman", np.blackman(N))]:
    X = np.abs(np.fft.rfft(x*w))/np.sum(w)*2
    f = np.fft.rfftfreq(N, 1/fs)
    def pik(fc):
        k = np.argmin(abs(f - fc)); return X[max(k-3, 0):k+4].max()
    h1, h2, h3 = pik(f0), pik(2*f0), pik(3*f0)
    podl = np.median(20*np.log10(X[(f > 5000) & (f < 20000)]/h1))
    print(f"okno {nazwa:15s}: H2 {20*np.log10(h2/h1):6.1f} dBc, H3 {20*np.log10(h3/h1):6.1f} dBc, "
          f"poziom tła {podl:6.1f} dBc/prążek")
print(f"THD z H2 i H3: {20*np.log10(np.sqrt(1e-6 + 10**(-7))):.1f} dB ({100*np.sqrt(1e-6 + 1e-7):.3f} %)")
```

Rozdzielczość FFT przy 8192 próbkach to 5,86 Hz. Bez filtru antyaliasingowego ton 30 kHz pojawiłby się przy 18 kHz, 47 kHz — przy 1 kHz, a 50 kHz — przy 2 kHz. Ton 1 kHz nie trafia dokładnie w prążek, więc okno prostokątne rozmywa jego energię: harmoniczne −60 i −70 dBc wyglądają jak ok. −55 i −59 dBc, a tło jest na poziomie ok. −76 dBc. Okna Hanna i Blackmana pokazują poprawnie H2 ≈ −60 dBc i H3 ≈ −69 do −70 dBc przy tle ok. −121 dBc na prążek. THD z tych dwóch harmonicznych: ok. −59,6 dB (0,105%).

## Pytania kontrolne

1. Dlaczego karta dźwiękowa ma filtr antyaliasingowy i gdzie leży jego pasmo przejściowe?
2. Jak zmieni się rozdzielczość i poziom tła, gdy zwiększysz liczbę próbek 4 razy?
3. Kiedy okno prostokątne jest najlepszym wyborem?
4. Jak odróżnić harmoniczną pochodzącą z generatora od harmonicznej z karty dźwiękowej?

<details>
<summary>Odpowiedzi</summary>

1. Żeby składowe powyżej $f_s/2$ nie składały się do pasma akustycznego; w przetwornikach sigma-delta filtr cyfrowy ma pasmo przejściowe tuż poniżej $f_s/2$ (ok. 20–24 kHz przy 48 kHz)
2. Rozdzielczość poprawi się 4 razy (1,46 Hz), a poziom tła na prążek obniży się o ok. 6 dB (szum rozkłada się na 4 razy więcej prążków)
3. Gdy sygnał jest okresowy w oknie (całkowita liczba okresów) lub dla sygnałów przejściowych krótszych niż okno — wtedy nie ma przecieku, a rozdzielczość jest najlepsza
4. Połączyć wyjście karty bezpośrednio z wejściem (pętla) i zmierzyć zniekształcenia własne; albo zmieniać poziom sygnału — zniekształcenia różnych stopni zmieniają się inaczej z amplitudą
</details>

## Powiązane tematy

- [06.06](../modules/06-sygnaly-i-systemy/06-probkowanie.md) Próbkowanie i rekonstrukcja
- [07.02](../modules/07-cps-dsp/02-dft-i-fft.md) DFT i FFT
- [07.03](../modules/07-cps-dsp/03-okna-i-analiza-widmowa.md) Okna czasowe i analiza widmowa
- [24.07](../modules/24-elektroakustyka/07-audio-cyfrowe.md) Audio cyfrowe
