# Ściąga: M10 MEMS i czujniki inteligentne

> Najważniejsze wzory modułu [M10](../masters/M10-mems-i-czujniki-inteligentne/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Podstawy MEMS ([M10.01](../masters/M10-mems-i-czujniki-inteligentne/01-podstawy-mems.md))

- Belka wspornikowa $k = \frac{Ewt^3}{4L^3}$; częstotliwość rezonansowa $f_0 = \frac{1}{2\pi}\sqrt{k/m}$
- Kondensator grzebieniowy: $C = \frac{N\varepsilon_0 hl}{g}$; siła elektrostatyczna $F = \frac12\frac{dC}{dx}U^2$
- Zjawisko przyciągnięcia (pull-in) płyt: $U_{PI} = \sqrt{\frac{8kg_0^3}{27\varepsilon_0A}}$

## Akcelerometr ([M10.02](../masters/M10-mems-i-czujniki-inteligentne/02-akcelerometr-pojemnosciowy.md))

- Przemieszczenie $x = \frac{ma}{k} = \frac{a}{\omega_0^2}$; czułość maleje z kwadratem częstotliwości rezonansowej
- Szum termomechaniczny (Brown) $a_n = \sqrt{\frac{4kT\omega_0}{mQ}}$ [m/s²/√Hz]
- Pojemność różnicowa $\Delta C \approx 2C_0\frac{x}{g}$

## Żyroskop ([M10.03](../masters/M10-mems-i-czujniki-inteligentne/03-zyroskop-mems.md))

- Siła Coriolisa $\mathbf{F} = -2m\boldsymbol\Omega\times\mathbf{v}$; amplituda w osi czułości ∝ $\Omega\,x_{drive}\omega_d/\omega_s^2$ (przy dużym odstrojeniu)
- Kompromis: dopasowanie częstotliwości (czułość) a pasmo i stabilność

## Ciśnienie i mikrofony ([M10.04](../masters/M10-mems-i-czujniki-inteligentne/04-czujniki-cisnienia-i-mikrofony.md))

- Membrana kwadratowa: ugięcie ∝ $\frac{pa^4}{Et^3}$; piezorezystor $\frac{\Delta R}{R} = \pi_l\sigma_l + \pi_t\sigma_t$
- Mikrofon MEMS: czułość dBFS/Pa (cyfrowy) lub dBV/Pa; SNR typowo 60–70 dB(A)

## Odczyt i kalibracja ([M10.05](../masters/M10-mems-i-czujniki-inteligentne/05-odczyt-i-kalibracja-czujnikow.md))

- Model $\mathbf{y} = S(\mathbf{a} + \mathbf{b})$ (skala, niewspółosiowość, bias); kalibracja 6-pozycyjna akcelerometru
- Kompensacja temperatury wielomianem

## Wariancja Allana ([M10.06](../masters/M10-mems-i-czujniki-inteligentne/06-wariancja-allana.md))

- $\sigma^2(\tau) = \frac12\langle(\bar y_{k+1} - \bar y_k)^2\rangle$
- Nachylenie −1/2: błądzenie kątowe ARW ($\sigma$ przy $\tau = 1$ s); 0: niestabilność biasu ($\sigma_{min}/0\text{,}664$); +1/2: błądzenie prędkości kątowej

## Fuzja IMU ([M10.07](../masters/M10-mems-i-czujniki-inteligentne/07-fuzja-danych-imu.md))

- Filtr komplementarny $\theta = \alpha(\theta + \omega\Delta t) + (1 - \alpha)\theta_{acc}$, $\tau = \frac{\alpha\Delta t}{1 - \alpha}$
- Kąty z akcelerometru: $\phi = \text{atan2}(a_y, a_z)$, $\theta = \text{atan2}(-a_x, \sqrt{a_y^2 + a_z^2})$
- Kwaternion: $\dot{\mathbf{q}} = \frac12\mathbf{q}\otimes(0, \boldsymbol\omega)$

## TinyML ([M10.08](../masters/M10-mems-i-czujniki-inteligentne/08-czujniki-inteligentne-i-tinyml.md))

- Cechy w oknie (RMS, widmo), mały model int8; energia na wnioskowanie ∝ liczba MAC × energia MAC
