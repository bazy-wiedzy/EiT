# Ściąga: 13 Telekomunikacja i teoria informacji

> Najważniejsze wzory modułu [13 Telekomunikacja](../modules/13-telekomunikacja/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Teoria informacji ([13.01](../modules/13-telekomunikacja/01-teoria-informacji.md))

- Entropia $H = -\sum p_i\log_2 p_i$; kodowanie źródłowe: średnia długość $\ge H$
- Pojemność kanału AWGN (Shannon) $C = B\log_2(1 + SNR)$
- Granica Shannona $E_b/N_0 \ge \ln 2$ = −1,59 dB

## Modulacje analogowe ([13.02](../modules/13-telekomunikacja/02-modulacje-analogowe.md))

- AM: $s = A[1 + m\cos\omega_mt]\cos\omega_ct$; sprawność mocy maks. 33% przy $m = 1$
- FM: dewiacja $\Delta f$, indeks $\beta = \Delta f/f_m$; pasmo Carsona $B \approx 2(\Delta f + f_m)$

## Transmisja w paśmie podstawowym ([13.03](../modules/13-telekomunikacja/03-pasmo-podstawowe-i-isi.md))

- Kryterium Nyquista: szybkość symboli $R_s \le 2B$; z filtrem podniesionego kosinusa $B = \frac{R_s}{2}(1 + \alpha)$
- Filtr dopasowany $h(t) = s(T - t)$ maksymalizuje SNR: $SNR_{max} = 2E/N_0$

## Modulacje cyfrowe ([13.04](../modules/13-telekomunikacja/04-modulacje-cyfrowe.md)) ([13.05](../modules/13-telekomunikacja/05-detekcja-i-ber.md))

- Przepływność $R_b = R_s\log_2 M$; $E_s/N_0 = (E_b/N_0)\log_2 M$; $SNR = \frac{E_b}{N_0}\frac{R_b}{B}$
- BPSK/QPSK: $BER = Q\left(\sqrt{2E_b/N_0}\right)$; $10^{-6}$ przy ok. 10,5 dB
- M-QAM: $SER \approx 4\left(1 - \frac{1}{\sqrt{M}}\right)Q\left(\sqrt{\frac{3E_s}{(M - 1)N_0}}\right)$
- $Q(x) = \frac12\text{erfc}(x/\sqrt2)$; $Q(4\text{,}75) \approx 10^{-6}$
- EVM [%] ↔ SNR: $SNR \approx -20\log_{10}(EVM)$

## Kodowanie kanałowe ([13.06](../modules/13-telekomunikacja/06-kodowanie-kanalowe.md))

- Kod $(n, k)$: sprawność $k/n$; minimalna odległość $d_{min}$ — poprawia $\lfloor(d_{min} - 1)/2\rfloor$ błędów
- Hamming (7,4): $d_{min} = 3$; Reed-Solomon $(n, k)$: poprawia $(n - k)/2$ symboli
- Zysk kodowania — zmniejszenie wymaganego $E_b/N_0$ przy tym samym BER

## OFDM i wielodostęp ([13.07](../modules/13-telekomunikacja/07-ofdm-i-wielodostep.md))

- Odstęp podnośnych $\Delta f = 1/T_u$; prefiks cykliczny dłuższy niż rozproszenie opóźnień
- Sprawność widmowa z prefiksem: $\frac{T_u}{T_u + T_{CP}}$
- Rozpraszanie widma: zysk przetwarzania $G_p = 10\log_{10}(R_c/R_b)$

## Kanał radiowy ([13.08](../modules/13-telekomunikacja/08-kanal-radiowy-i-systemy.md))

- Pasmo koherencji $B_c \approx 1/(5\sigma_\tau)$; czas koherencji $T_c \approx 0\text{,}423/f_D$
- Doppler $f_D = \frac{v}{c}f_c\cos\theta$
- Zaniki Rayleigha: BER maleje jak $1/(4E_b/N_0)$ (BPSK) — potrzebna dywersyfikacja
