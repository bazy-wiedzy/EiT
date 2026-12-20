# L06 — PWM jako przetwornik C/A i szum przetwornika A/C

> Laboratorium domowe · moduły [09 Mikrokontrolery](../modules/09-mikrokontrolery-embedded/) i [25 Przetworniki A/C–C/A](../modules/25-przetworniki-ac-ca-pll/)

## Cel

Zrobić przetwornik C/A z wyjścia PWM i filtru RC, zmierzyć tętnienia i czas ustalania, a następnie scharakteryzować szum wbudowanego przetwornika A/C (histogram, efektywna rozdzielczość, wpływ uśredniania).

## Potrzebne wyposażenie

- mikrokontroler z timerem PWM i A/C (np. STM32 z zegarem 64 MHz),
- rezystory 10 kΩ, kondensatory 100 nF (2 szt.), wzmacniacz operacyjny jako bufor między sekcjami RC (opcjonalnie),
- oscyloskop, multimetr.

## Przebieg

1. Skonfiguruj PWM 10-bitowe (zegar 64 MHz → 62,5 kHz). Ustaw wypełnienie 50%.
2. Dołącz filtr RC (10 kΩ, 100 nF) i zmierz oscyloskopem (sprzężenie AC) tętnienia międzyszczytowe. Dodaj drugą sekcję RC za buforem i powtórz.
3. Zmień skokowo wypełnienie z 0 na 50% i zmierz czas ustalania wyjścia do 1 LSB (3,2 mV).
4. Odczytaj wyjście filtru przetwornikiem A/C 10 000 razy; zrób histogram kodów i policz odchylenie standardowe.
5. Uśredniaj po 4, 16 i 64 próbki i sprawdź, czy szum maleje jak $1/\sqrt{N}$.
6. Zmierz charakterystykę przejściową C/A: 32 wartości wypełnienia → napięcie (multimetr), policz nieliniowość.

## Czego się spodziewać

```python
import numpy as np

# PWM z mikrokontrolera jako przetwornik C/A: zegar 64 MHz, filtr RC, pomiar wyjściowym A/C
fclk = 64e6
for bity in (8, 10, 12):
    print(f"PWM {bity}-bitowe: częstotliwość {fclk/2**bity/1e3:7.1f} kHz, krok {3.3/2**bity*1e3:.2f} mV")
# Tętnienia po filtrze RC 1. i 2. rzędu przy PWM 10-bitowym (62,5 kHz), wypełnienie 50 %, R = 10 kΩ, C = 100 nF
fp, R, C, U = fclk/1024, 10e3, 100e-9, 3.3
tau = R*C
D = 0.5
fc = 1/(2*np.pi*tau)
# symulacja: dwie identyczne sekcje RC (druga za wtórnikiem), krok czasu 1/64 okresu PWM
dt = 1/fp/64
t = np.arange(0, 0.05, dt)
pwm = U*((np.arange(t.size) % 64) < 64*D)   # indeksy całkowite — bez błędów zaokrągleń
y1 = np.zeros_like(t); y2 = np.zeros_like(t)
for k in range(1, t.size):
    y1[k] = y1[k-1] + dt/tau*(pwm[k-1] - y1[k-1])
    y2[k] = y2[k-1] + dt/tau*(y1[k-1] - y2[k-1])
ost = t > 0.04
print(f"filtr RC: f_c = {fc:.0f} Hz; tętnienia po 1 sekcji {np.ptp(y1[ost])*1e3:.1f} mV p-p "
      f"(wzór D(1−D)U/(f·RC): {U*D*(1 - D)/(fp*tau)*1e3:.1f} mV), po 2 sekcjach {np.ptp(y2[ost])*1e3:.3f} mV p-p")
print(f"czas ustalania 1 sekcji do 1 LSB (10 bitów): {tau*np.log(1024)*1e3:.1f} ms")

# Szum A/C: histogram stałego napięcia, ENOB z odchylenia standardowego
rng = np.random.default_rng(6)
lsb = 3.3/4096
kody = np.round((1.65 + rng.normal(0, 1.2e-3, 10000))/lsb).astype(int)
sigma = kody.std()
print(f"12-bitowy A/C, szum 1,2 mV RMS: odch. std. {sigma:.2f} LSB, liczba różnych kodów {len(np.unique(kody))}, "
      f"efektywna rozdzielczość szumowa {12 - np.log2(sigma*np.sqrt(12)):.1f} bitu")
for N in (4, 16, 64):
    sr = kody[:10000//N*N].reshape(-1, N).mean(1)
    print(f"uśrednianie {N:2d} próbek: odch. std. {sr.std():.2f} LSB")
```

PWM 8-, 10- i 12-bitowe przy zegarze 64 MHz ma częstotliwości 250 kHz, 62,5 kHz i 15,6 kHz — większa rozdzielczość to niższa częstotliwość PWM i trudniejsza filtracja. Filtr RC o $f_c$ = 159 Hz zostawia przy 50% wypełnienia ok. 13,2 mV tętnień (zgodnie ze wzorem $D(1 - D)U/(f\,RC)$), dwie sekcje — ok. 0,026 mV; czas ustalania jednej sekcji do 1 LSB to ok. 6,9 ms. A/C z szumem 1,2 mV RMS daje odchylenie ok. 1,5 LSB i kilkanaście różnych kodów; uśrednianie 4, 16 i 64 próbek zmniejsza je do ok. 0,77, 0,38 i 0,21 LSB.

## Pytania kontrolne

1. Dlaczego tętnienia PWM są największe przy wypełnieniu 50%?
2. Jaki jest kompromis między stałą czasową filtru a czasem ustalania?
3. Dlaczego uśrednianie przestaje pomagać, gdy szum jest mniejszy niż ok. 0,5 LSB?
4. Skąd mogą pochodzić „zakazane” kody (brakujące wartości) w histogramie?

<details>
<summary>Odpowiedzi</summary>

1. Tętnienia są proporcjonalne do $D(1 - D)$, które ma maksimum przy $D$ = 0,5
2. Większa stała czasowa lepiej tłumi tętnienia, ale wolniej reaguje na zmiany; filtr wyższego rzędu daje lepsze tłumienie przy tym samym czasie ustalania
3. Bez szumu (ditheru) wszystkie próbki dają ten sam kod — kwantyzacja staje się błędem systematycznym, którego uśrednianie nie usuwa
4. Z nieliniowości różniczkowej przetwornika (DNL bliskie −1 LSB) — niektóre kody mają bardzo wąskie przedziały
</details>

## Powiązane tematy

- [09.03](../modules/09-mikrokontrolery-embedded/03-timery-i-pwm.md) Timery i PWM
- [09.04](../modules/09-mikrokontrolery-embedded/04-adc-dac-dma.md) Przetwornik A/C, C/A i DMA
- [25.01](../modules/25-przetworniki-ac-ca-pll/01-parametry-przetwornikow.md) Parametry przetworników
- [21.07](../modules/21-procesy-losowe-szum/07-szum-w-systemach-cyfrowych.md) Szum w systemach cyfrowych
