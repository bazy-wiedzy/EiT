# M14.06 — Odczyt i wzmacniacze kwantowe

> ścieżka magisterska (II stopień)

## Po co to jest

Pomiar kubitu musi być szybki (szybszy niż $T_1$ i krótki w porównaniu z cyklem korekcji błędów), dokładny (błąd rzędu $10^{-3}$) i nie może niszczyć kubitów obok. Sygnał to kilka fotonów mikrofalowych — moc rzędu $10^{-17}$ W. Odczyt jest więc zadaniem z teorii detekcji w szumie, z odbiornikiem, którego pierwszy stopień działa na granicy wyznaczonej przez mechanikę kwantową. Ten temat łączy cQED z klasycznym rachunkiem SNR i błędu decyzji.

## Teoria w pigułce

### Odczyt dyspersyjny

- Rezonator odczytu (ok. 7 GHz) jest odstrojony od kubitu; jego częstotliwość przesuwa się o $\pm\chi$ zależnie od stanu kubitu ($\chi \approx g^2\alpha/(\Delta(\Delta + \alpha))$ dla transmonu).
- Impuls próbkujący przy częstotliwości rezonatora wraca z różną fazą (i amplitudą) dla $\lvert 0\rangle$ i $\lvert 1\rangle$ — po demodulacji IQ i całkowaniu przez czas τ dwa stany tworzą dwie chmury punktów w płaszczyźnie IQ.
- Optimum: $2\chi \approx \kappa$ (największa odległość chmur dla danej liczby fotonów). Liczba fotonów ograniczona (krytyczna liczba fotonów $(\Delta/2g)^2$ — powyżej przybliżenie dyspersyjne się psuje i pojawiają się przejścia niepożądane).

### Błąd odczytu

- **SNR** = odległość chmur / szerokość chmury; rośnie z $\sqrt{\tau}$ i maleje z pierwiastkiem temperatury szumowej toru. Błąd przypisania dla gaussowskich chmur z progiem w połowie: $P_e = \frac12\text{erfc}\!\left(\frac{SNR}{2\sqrt2}\right)$.
- **Relaksacja w trakcie pomiaru** — kubit w $\lvert 1\rangle$ może spaść do $\lvert 0\rangle$; błąd ok. $\tau/(2T_1)$ — kompromis: dłuższy pomiar to lepszy SNR, ale więcej relaksacji.
- Inne błędy: populacja termiczna (przygotowanie stanu), przejścia indukowane pomiarem, przesłuch między rezonatorami multipleksowanymi.

### Wzmacniacze parametryczne

- **JPA** (*Josephson parametric amplifier*) — rezonator z nieliniowością Josephsona pompowany silnym sygnałem; wzmocnienie ok. 20 dB w paśmie kilkudziesięciu MHz, szum bliski granicy kwantowej.
- **TWPA** (*travelling-wave parametric amplifier*) — linia transmisyjna z setkami złączy; pasmo kilku GHz (jeden wzmacniacz na wiele kubitów multipleksowanych), wzmocnienie ok. 20 dB.
- **Granica kwantowa**: wzmacniacz nieczuły na fazę dodaje co najmniej pół fotonu szumu ($T_n \ge hf/(2k)$); wzmacniacz czuły na fazę może wzmacniać jedną kwadraturę bez dodanego szumu.
- Wpływ na system: z JPA lub TWPA odczyt trwa setki ns zamiast mikrosekund.

### Przetwarzanie

Demodulacja cyfrowa (mnożenie przez sinus i kosinus częstotliwości pośredniej, całkowanie z optymalnym filtrem dopasowanym — wagi zależne od czasu), klasyfikacja (próg, a przy wielu poziomach lub przesłuchu — klasyfikatory uczone), decyzja w czasie rzeczywistym dla operacji warunkowych i aktywnego resetu.

## Przykład rozwiązany

Rezonator 7 GHz, κ = 4 MHz, χ = 2 MHz (optimum), 5 fotonów, model uproszczony z szumem wyrażonym temperaturą toru:

| Tor | τ = 100 ns | 300 ns | 1000 ns |
|---|---|---|---|
| z JPA (0,22 K) | SNR 3,28, błąd $5\text{,}0\cdot 10^{-2}$ | SNR 5,68, błąd $2\text{,}2\cdot 10^{-3}$ | SNR 10,38, błąd $1\text{,}1\cdot 10^{-7}$ |
| tylko HEMT (4,0 K) | SNR 1,00, błąd 0,31 | SNR 1,74, błąd 0,19 | SNR 3,18, błąd $5\text{,}6\cdot 10^{-2}$ |

Bez wzmacniacza parametrycznego nawet mikrosekunda nie wystarcza do dobrego odczytu.

Monte Carlo z relaksacją ($T_1$ = 100 µs, z JPA, τ = 300 ns): błąd dla $\lvert 0\rangle$ $2\text{,}1\cdot 10^{-3}$, dla $\lvert 1\rangle$ $3\text{,}8\cdot 10^{-3}$, wierność odczytu 0,9971. Sama relaksacja dokłada ok. $\tau/(2T_1) = 1\text{,}5\cdot 10^{-3}$ do błędu stanu $\lvert 1\rangle$ — przy tak długim pomiarze to już porównywalny składnik.

## Typowe pułapki

- **Zbyt wiele fotonów** w rezonatorze dla lepszego SNR — przejścia indukowane pomiarem i wyjście poza przybliżenie dyspersyjne.
- **Brak izolatorów** między wzmacniaczem a kubitem — pompa JPA i szum wzmacniaczy docierają do kubitu.
- **Przesłuch odczytu** przy multipleksacji — za blisko położone rezonatory i niedopasowane filtry demodulacji.
- **Ocena wierności bez uwzględnienia przygotowania stanu** — populacja termiczna wygląda jak błąd odczytu.

## Ćwiczenie komputerowe

SNR i błąd przypisania odczytu dyspersyjnego w funkcji czasu całkowania z wzmacniaczem parametrycznym i bez, oraz Monte Carlo z relaksacją w trakcie pomiaru:

```python
import numpy as np
from scipy.special import erfc
rng = np.random.default_rng(6)
h, kB = 6.62607e-34, 1.380649e-23

# Odczyt dyspersyjny: rezonator przesuwa się o ±χ zależnie od stanu kubitu; mierzymy zespoloną amplitudę (I, Q)
kap, chi = 2*np.pi*4e6, 2*np.pi*2e6        # szerokość rezonatora κ i przesunięcie dyspersyjne χ (optimum 2χ = κ)
f = 7e9
n_fot = 5                                  # średnia liczba fotonów w rezonatorze
# Separacja punktów w płaszczyźnie IQ (w jednostkach pierwiastka liczby fotonów na sekundę)
phi = 2*np.arctan(2*chi/kap)
amp = np.sqrt(kap*n_fot)                   # strumień fotonów wychodzących √(κ n)
sep = 2*amp*np.sin(phi/2)                  # odległość punktów |0> i |1>
for nazwa, Tsys in [("z JPA (0,22 K)", 0.224), ("tylko HEMT (4,0 K)", 4.012)]:
    n_szum = kB*Tsys/(h*f) + 0.5           # szum w fotonach na mod
    for tau in (100e-9, 300e-9, 1e-6):
        snr = sep*np.sqrt(tau)/np.sqrt(2*n_szum)    # stosunek odległości do odch. std. po całkowaniu
        P_err = 0.5*erfc(snr/(2*np.sqrt(2)))      # rozkłady gaussowskie, próg w połowie odległości
        print(f"{nazwa:20s} τ = {tau*1e9:5.0f} ns: SNR = {snr:5.2f}, błąd przypisania (bez T1) {P_err:.1e}")

# Monte Carlo z relaksacją w trakcie pomiaru (T1 = 100 µs), z JPA, τ = 300 ns
T1, tau, N = 100e-6, 300e-9, 200000
n_szum = kB*0.224/(h*f) + 0.5
sigma = np.sqrt(2*n_szum/tau)              # odch. std. po całkowaniu (te same jednostki co sep, jak wyżej)
z0, z1 = np.array([-sep/2, 0]), np.array([sep/2, 0])
t_rel = rng.exponential(T1, N)             # moment relaksacji |1> -> |0>
frac = np.clip(t_rel/tau, 0, 1)            # część okna spędzona w |1>
I1 = z0[0] + frac*(z1[0] - z0[0]) + rng.normal(0, sigma, N)
I0 = z0[0] + rng.normal(0, sigma, N)
e0 = np.mean(I0 > 0); e1 = np.mean(I1 < 0)
print(f"Monte Carlo (z JPA, τ = 300 ns, T1 = 100 µs): błąd |0> {e0:.1e}, błąd |1> {e1:.1e}, "
      f"wierność odczytu {1 - (e0 + e1)/2:.4f}; sama relaksacja: τ/(2T1) = {tau/(2*T1):.1e}")
```

Rozszerzenia: wygeneruj sygnał IQ w czasie (rezonator jako filtr pierwszego rzędu odpowiadający na stan kubitu) i zastosuj filtr dopasowany; dodaj trzeci stan $\lvert 2\rangle$ i klasyfikator; znajdź optymalny czas całkowania dla $T_1$ = 50, 100 i 300 µs.

## Zadania

1. SNR = 6. Ile wynosi błąd przypisania przy gaussowskich chmurach i progu w połowie?
2. Ile wynosi granica kwantowa temperatury szumowej przy 7 GHz?
3. Czas pomiaru 500 ns, $T_1$ = 80 µs. Jaki błąd wnosi relaksacja?
4. Dlaczego TWPA jest wygodniejszy od JPA w dużych procesorach?
5. Dlaczego optimum odczytu dyspersyjnego to $2\chi \approx \kappa$?

<details>
<summary>Odpowiedzi</summary>

1. $\frac12\text{erfc}(6/(2\sqrt2)) = \frac12\text{erfc}(2\text{,}12) \approx 1\text{,}4\cdot 10^{-3}$
2. $hf/(2k) = 6\text{,}626\cdot 10^{-34}\cdot 7\cdot 10^9/(2\cdot 1\text{,}381\cdot 10^{-23}) \approx 0\text{,}168$ K
3. $\tau/(2T_1) = 0\text{,}5/160 \approx 3\text{,}1\cdot 10^{-3}$
4. Ma pasmo kilku GHz, więc jeden wzmacniacz obsługuje wiele rezonatorów multipleksowanych częstotliwościowo; JPA ma wąskie pasmo i wymaga strojenia
5. Rozróżnienie stanów zależy od różnicy faz odbicia przy przesunięciu $\pm\chi$; przy $2\chi \ll \kappa$ przesunięcie fazy jest małe, przy $2\chi \gg \kappa$ jeden ze stanów odbija się prawie bez zmiany fazy, a wnęka słabo przyjmuje fotony — dla stałej liczby fotonów odległość punktów jest największa przy $2\chi \approx \kappa$
</details>

## Źródła

- [A. Blais i in. — Circuit Quantum Electrodynamics (arXiv)](https://arxiv.org/abs/2005.12667) — odczyt dyspersyjny i wzmacniacze
- [P. Krantz i in. — A Quantum Engineer's Guide to Superconducting Qubits (arXiv)](https://arxiv.org/abs/1904.06560) — rozdział o odczycie
- [13.05 Detekcja i BER](../../modules/13-telekomunikacja/05-detekcja-i-ber.md)
- [12.06 Wzmacniacze w.cz.](../../modules/12-technika-wcz-rf/06-wzmacniacze-wcz.md)
