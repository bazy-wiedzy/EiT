# M09.02 — Wzmacniacz biopotencjałów i zakłócenia sieciowe

> ścieżka magisterska (II stopień)

## Po co to jest

Sygnał EKG o amplitudzie 1 mV trzeba zmierzyć w obecności napięcia wspólnego 50 Hz rzędu dziesiątek miliwoltów (a z kablem zasilacza obok — nawet woltów), offsetu elektrod setek miliwoltów i ruchu pacjenta. Klasyczna odpowiedź to wzmacniacz instrumentalny o dużym CMRR, napęd prawej nogi (RLD), ekranowanie i odpowiednia filtracja — tyle że jakość odrzucenia zakłóceń decyduje częściej niedopasowanie impedancji elektrod niż sam wzmacniacz. Temat rozwija wzmacniacze różnicowe z [04](../../modules/04-uklady-analogowe/) i szum z [21](../../modules/21-procesy-losowe-szum/).

## Teoria w pigułce

### Skąd się bierze 50 Hz

Ciało pacjenta jest sprzężone pojemnościowo z przewodami sieci (pojedyncze pF) i z ziemią (100–300 pF). Prąd przesunięcia $I_d = 2\pi fC_{bs}U$ (ułamki µA) płynie przez elektrodę odniesienia do masy wzmacniacza i wytwarza na jej impedancji **napięcie wspólne** $V_{cm} = I_dZ_{RL}$. Dodatkowo pole magnetyczne indukuje napięcie w pętli tworzonej przez przewody elektrod (stąd skręcanie przewodów).

### Przemiana zakłócenia wspólnego w różnicowe

- **Skończone CMRR wzmacniacza:** $V_{dm} = V_{cm}/\mathrm{CMRR}$ (wzmacniacze instrumentalne 100–120 dB przy 50 Hz).
- **Niedopasowanie impedancji elektrod** $\Delta Z$ wobec impedancji wspólnej wejść $Z_{cm}$ (pojemność wejść do masy): dzielniki napięcia na dwóch wejściach są różne, więc
  $$V_{dm} \approx V_{cm}\frac{\Delta Z}{Z_{cm}}$$
  Przy $Z_{cm}$ = 10 pF (318 MΩ przy 50 Hz) i $\Delta Z$ = 20 kΩ to −84 dB — często gorzej niż CMRR samego wzmacniacza. Dlatego wysoka impedancja wspólna wejść (ekranowanie aktywne, małe pojemności) jest równie ważna jak CMRR.

### Napęd prawej nogi (RLD)

Wzmacniacz odwracający mierzy napięcie wspólne z wejść i podaje je w przeciwfazie na elektrodę odniesienia — pętla sprzężenia zwrotnego zmniejsza $V_{cm}$ o czynnik $(1 + G)$. Ograniczenia: stabilność pętli (pojemności kabli), prąd wyjściowy ograniczony rezystorem (bezpieczeństwo pacjenta, [08](08-bezpieczenstwo-elektryczne-i-normy.md)), nasycenie przy dużych zakłóceniach. W układach scalonych EKG (np. ADS129x, AFE do urządzeń noszonych) RLD jest zintegrowany.

### Architektura toru

1. Ochrona wejść (defibrylacja do 5 kV, wyładowania ESD) — rezystory szeregowe, ograniczniki, z uwzględnieniem szumu termicznego rezystorów.
2. Filtr RFI (różnicowy i wspólny, dopasowane elementy).
3. Wzmacniacz instrumentalny o umiarkowanym wzmocnieniu (offset elektrod!), następnie usuwanie składowej stałej (filtr górnoprzepustowy lub serwopętla), dalsze wzmocnienie i filtr antyaliasingowy — albo bezpośrednio przetwornik Σ-Δ o dużej rozdzielczości z PGA.
4. Filtracja cyfrowa: górnoprzepustowa (0,05 Hz dla EKG diagnostycznego — dłuższy czas ustalania, 0,5 Hz dla monitorowania — zniekształca odcinek ST), filtr notch 50 Hz lub adaptacyjne usuwanie zakłóceń (LMS z sygnałem odniesienia sieci, [M01.06](../M01-estymacja-detekcja-filtracja/06-filtry-adaptacyjne.md)), dolnoprzepustowa 40/150 Hz.
5. Wykrywanie odłączenia elektrod (lead-off: mały prąd stały lub zmienny i pomiar napięcia/impedancji).

### Szum

Szum wejściowy wzmacniacza (napięciowy i prądowy × impedancja elektrod), szum termiczny elektrod i rezystorów ochronnych, szum 1/f (wzmacniacze z modulacją chopper). Wymaganie norm EKG: szum ≲ 30 µV międzyszczytowo w paśmie 0,05–150 Hz.

## Przykład rozwiązany

Pojemność ciało–sieć 3 pF przy 230 V, 50 Hz → prąd przesunięcia 0,22 µA. Elektroda odniesienia 50 kΩ, niedopasowanie elektrod 20 kΩ, pojemność wspólna wejść 10 pF, CMRR wzmacniacza 100 dB:

| Konfiguracja | Napięcie wspólne | Zakłócenie z niedopasowania | Zakłócenie z CMRR |
|---|---|---|---|
| elektroda RL do masy | 10,84 mV | 0,68 µV | 0,108 µV |
| RLD, wzmocnienie 100 | 0,107 mV | 0,01 µV | 0,001 µV |

Niedopasowanie impedancji daje sześć razy większe zakłócenie niż CMRR wzmacniacza; RLD zmniejsza oba ok. 100-krotnie.

Filtracja cyfrowa EKG zakłóconego 50 Hz (0,3 mV) i oddechem (0,5 mV), notch Q = 30 + górnoprzepustowy 0,5 Hz: przy filtracji jednokierunkowej RMS błędu kształtu 86,2 µV (zniekształcenia fazowe), przy zerofazowej (`filtfilt`, możliwej tylko offline) 19,8 µV. Zniekształcenie odcinka ST przez filtr górnoprzepustowy 1. rzędu: −2,5 µV przy 0,05 Hz, −24,8 µV przy 0,5 Hz, −52,3 µV przy 1,5 Hz — dlatego EKG diagnostyczne wymaga 0,05 Hz.

## Typowe pułapki

- **Skupienie się wyłącznie na CMRR układu scalonego** — niedopasowanie impedancji elektrod i pojemności kabli dominuje.
- **Filtr RFI z elementów o tolerancji 10%** na wejściu różnicowym — przemienia zakłócenia wspólne w różnicowe.
- **Filtr notch 50 Hz w EKG diagnostycznym bez zastanowienia** — dzwonienie i zniekształcenie zespołów QRS; lepsze filtry adaptacyjne lub usuwanie zakłóceń w dziedzinie czasu.
- **Filtr górnoprzepustowy 0,5 Hz w aparacie do analizy ST** — fałszywe obniżenia/uniesienia odcinka.
- **RLD bez ograniczenia prądu** — w razie uszkodzenia prąd przez pacjenta przekracza normy.

## Ćwiczenie komputerowe

Zakłócenia sieciowe: prąd przesunięcia, przemiana wspólne→różnicowe, efekt RLD; filtracja cyfrowa EKG i wpływ filtru górnoprzepustowego na odcinek ST:

```python
import numpy as np
from scipy import signal

# 1) Sprzężenie z siecią 50 Hz: prąd przesunięcia przez pojemność ciało–sieć wpływa do masy wzmacniacza
f, U_sieci, C_bs = 50.0, 230.0, 3e-12
I_d = 2*np.pi*f*C_bs*U_sieci
print(f"prąd przesunięcia ciało–sieć: {I_d*1e6:.2f} µA")
Z_rl = 50e3                                    # impedancja elektrody odniesienia (prawa noga)
Z_cm = 1/(2*np.pi*f*10e-12)                    # impedancja wspólna wejść wzmacniacza (10 pF)
dZ = 20e3                                      # niedopasowanie impedancji elektrod pomiarowych
for nazwa, G_rld in (("elektroda RL do masy", 0), ("napęd prawej nogi (RLD), G = 100", 100)):
    V_cm = I_d * Z_rl / (1 + G_rld)
    V_dm_imp = V_cm * dZ / Z_cm                # przemiana wspólne -> różnicowe przez niedopasowanie impedancji
    V_dm_amp = V_cm / 10**(100/20)             # skończone CMRR wzmacniacza 100 dB
    print(f"{nazwa:34s}: napięcie wspólne {V_cm*1e3:7.3f} mV, zakłócenie różnicowe: z niedopasowania "
          f"{V_dm_imp*1e6:6.2f} µV, z CMRR wzmacniacza {V_dm_amp*1e6:6.3f} µV")

# 2) Filtracja cyfrowa: syntetyczne EKG + 50 Hz + dryf linii izoelektrycznej
fs = 500
t = np.arange(0, 10, 1/fs)
def ekg_wzor(tt):
    """Jedno uderzenie jako suma funkcji Gaussa (P, Q, R, S, T) — amplituda w mV."""
    fale = [(0.12, -0.25, 0.025), (-0.10, -0.04, 0.010), (1.2, 0.0, 0.010), (-0.25, 0.04, 0.010), (0.30, 0.25, 0.040)]
    return sum(a*np.exp(-(tt - m)**2/(2*s**2)) for a, m, s in fale)
ekg = sum(ekg_wzor(t - tb) for tb in np.arange(0.5, 10, 0.8))      # 75 uderzeń/min
zakl = ekg + 0.3*np.sin(2*np.pi*50*t) + 0.5*np.sin(2*np.pi*0.25*t)  # 50 Hz 0,3 mV + oddech 0,5 mV
b_n, a_n = signal.iirnotch(50, Q=30, fs=fs)
b_h, a_h = signal.butter(2, 0.5, "highpass", fs=fs)
for nazwa, y in (("jednokierunkowo (lfilter)", signal.lfilter(b_h, a_h, signal.lfilter(b_n, a_n, zakl))),
                 ("dwukierunkowo, zerofazowo (filtfilt)", signal.filtfilt(b_h, a_h, signal.filtfilt(b_n, a_n, zakl)))):
    sl = slice(2*fs, 9*fs)
    blad = y[sl] - ekg[sl] + np.mean(ekg[sl])
    lagi = np.arange(-50, 51)
    kor = [np.dot(y[2*fs+l:9*fs+l] - y[sl].mean(), ekg[sl] - ekg[sl].mean()) for l in lagi]
    przes = lagi[int(np.argmax(kor))] / fs * 1e3            # opóźnienie z korelacji wzajemnej
    print(f"{nazwa:38s}: RMS błędu {np.std(blad)*1e3:5.1f} µV, opóźnienie sygnału {przes:+5.1f} ms")
# filtr górnoprzepustowy 0,5 Hz vs 0,05 Hz a odcinek ST
def st(y):   # poziom odcinka ST (80–120 ms po R) względem odcinka PR (80–120 ms przed R), uderzenie przy 8,5 s
    return y[(t > 8.58) & (t < 8.62)].mean() - y[(t > 8.38) & (t < 8.42)].mean()
for fc in (0.05, 0.5, 1.5):
    b, a = signal.butter(1, fc, "highpass", fs=fs)
    print(f"górnoprzepustowy 1. rzędu {fc:4.2f} Hz: zniekształcenie odcinka ST {(st(signal.lfilter(b, a, ekg)) - st(ekg))*1e3:+6.1f} µV")
```

Rozszerzenia: zastąp filtr notch adaptacyjnym filtrem LMS z odniesieniem 50 Hz (sinus i kosinus) i porównaj zniekształcenia QRS; dodaj harmoniczne 150 i 250 Hz; zasymuluj pętlę RLD z pojemnością kabla 200 pF i sprawdź stabilność (zapas fazy) dla różnych wzmocnień.

## Zadania

1. Oblicz prąd przesunięcia przy pojemności ciało–sieć 5 pF, 230 V, 50 Hz i napięcie wspólne na elektrodzie odniesienia 100 kΩ.
2. Impedancja wspólna wejść odpowiada 10 pF. Jakie zakłócenie różnicowe powstanie przy $V_{cm}$ = 10 mV i niedopasowaniu impedancji elektrod 20 kΩ?
3. O ile decybeli RLD o wzmocnieniu 50 zmniejsza napięcie wspólne?
4. Dlaczego w EKG diagnostycznym stosuje się filtr górnoprzepustowy 0,05 Hz, a nie 0,5 Hz?
5. Wymień trzy sposoby ograniczenia zakłóceń sieciowych w torze EKG.

<details>
<summary>Odpowiedzi</summary>

1. $I_d = 2\pi\cdot 50\cdot 5\cdot 10^{-12}\cdot 230 \approx 0\text{,}36$ µA; $V_{cm} \approx 36$ mV
2. $Z_{cm} = 1/(2\pi\cdot 50\cdot 10^{-11}) \approx 318$ MΩ; $V_{dm} \approx 10\text{ mV}\cdot 20\text{ k}/318\text{ M} \approx 0\text{,}63$ µV
3. $20\lg(1 + 50) \approx 34$ dB
4. Filtr 0,5 Hz zniekształca wolne składowe EKG — zwłaszcza odcinek ST (istotny w diagnostyce niedokrwienia); 0,05 Hz (lub zerofazowy filtr o wyższej granicy) zachowuje jego poziom
5. Na przykład: napęd prawej nogi; wysoka impedancja wspólna wejść i ekranowanie aktywne przewodów; skręcanie przewodów i krótkie pętle; wzmacniacz o dużym CMRR; dopasowanie elementów filtru RFI; zasilanie bateryjne i izolacja; filtracja cyfrowa (adaptacyjna)
</details>

## Źródła

- [TI SBAA188 — Improving Common-Mode Rejection Using the Right-Leg Drive Amplifier](https://www.ti.com/lit/pdf/sbaa188)
- [TI SBAA160 — sygnał EKG: offset elektrod, zakłócenia wspólne, sprzężenie AC/DC](https://www.ti.com/lit/pdf/sbaa160)
- [MIT HST.582J Biomedical Signal and Image Processing — filtracja cyfrowa sygnałów biomedycznych](https://ocw.mit.edu/courses/hst-582j-biomedical-signal-and-image-processing-spring-2007/)
- J. G. Webster (red.) — *Medical Instrumentation: Application and Design* (książka płatna)
