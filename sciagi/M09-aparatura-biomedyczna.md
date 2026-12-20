# Ściąga: M09 Aparatura biomedyczna

> Najważniejsze wzory modułu [M09](../masters/M09-aparatura-biomedyczna/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Biopotencjały ([M09.01](../masters/M09-aparatura-biomedyczna/01-biopotencjaly-i-elektrody.md))

- Amplitudy: EKG ok. 1 mV, EEG 10–100 µV, EMG do kilku mV; pasma: EKG 0,05–150 Hz (diagnostyczne), EEG 0,5–70 Hz
- Potencjał półogniwa elektrody Ag/AgCl ok. 220 mV; niedopasowanie impedancji elektrod zamienia zakłócenie wspólne na różnicowe

## Wzmacniacz biopotencjałów ([M09.02](../masters/M09-aparatura-biomedyczna/02-wzmacniacz-biopotencjalow.md))

- Zakłócenie z niedopasowania: $U_d = U_{cm}\frac{\Delta Z}{Z_{we,cm}}$
- Wzmacniacz pomiarowy $G = 1 + \frac{2R}{R_G}$; CMRR > 100 dB; obwód prawej nogi zmniejsza $U_{cm}$ o wzmocnienie pętli
- Filtr górnoprzepustowy przed dużym wzmocnieniem (składowa stała elektrod do ±300 mV)

## EKG ([M09.03](../masters/M09-aparatura-biomedyczna/03-przetwarzanie-ekg.md))

- Pan–Tompkins: pasmo 5–15 Hz → pochodna → kwadrat → całkowanie w oknie ok. 150 ms → próg adaptacyjny
- Tętno $HR = 60/RR$ [s]; HRV: SDNN, RMSSD, LF (0,04–0,15 Hz), HF (0,15–0,4 Hz)

## EEG i EMG ([M09.04](../masters/M09-aparatura-biomedyczna/04-eeg-i-emg.md))

- Pasma EEG: delta < 4, theta 4–8, alfa 8–13, beta 13–30, gamma > 30 Hz
- Uśrednianie $N$ odpowiedzi wywołanych: SNR rośnie $\sqrt N$ razy
- EMG: obwiednia RMS w oknie, częstotliwość medianowa (zmęczenie)

## Pulsoksymetria ([M09.05](../masters/M09-aparatura-biomedyczna/05-pulsoksymetria-i-fotopletyzmografia.md))

- $R = \frac{AC_{660}/DC_{660}}{AC_{940}/DC_{940}}$; $SpO_2 \approx 110 - 25R$ (przybliżenie empiryczne, kalibracja)
- Prawo Beera–Lamberta $I = I_0e^{-\varepsilon cl}$

## Ciśnienie i przepływ ([M09.06](../masters/M09-aparatura-biomedyczna/06-pomiar-cisnienia-krwi.md))

- Metoda oscylometryczna: ciśnienie średnie przy maksimum oscylacji; skurczowe/rozkurczowe ze współczynników
- Przepływ dopplerowski $v = \frac{cf_D}{2f_0\cos\theta}$

## Ultrasonografia ([M09.07](../masters/M09-aparatura-biomedyczna/07-ultrasonografia.md))

- $c \approx 1540$ m/s w tkance; rozdzielczość osiowa $\approx \frac{c\,\tau}{2}$; tłumienie ok. 0,5 dB/(cm·MHz)
- Opóźnienia ogniskowania $\tau_n = \frac{\sqrt{x_n^2 + F^2} - F}{c}$
- Impedancja akustyczna $Z = \rho c$; odbicie $R = \left(\frac{Z_2 - Z_1}{Z_2 + Z_1}\right)^2$

## Bezpieczeństwo ([M09.08](../masters/M09-aparatura-biomedyczna/08-bezpieczenstwo-elektryczne-i-normy.md))

- IEC 60601-1: części typu B, BF, CF; prąd upływu pacjenta typu CF w stanie normalnym ≤ 10 µA
- Mikroporażenie — prądy rzędu dziesiątek µA bezpośrednio do serca; izolacja galwaniczna części aplikacyjnej
