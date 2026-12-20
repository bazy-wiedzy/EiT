# M09.01 — Biopotencjały i elektrody

> ścieżka magisterska (II stopień)

## Po co to jest

Elektrokardiograf, elektroencefalograf, elektromiograf, opaska sportowa z pomiarem tętna, smartwatch z EKG, interfejs mózg–komputer — wszystkie mierzą napięcia rzędu mikro- i miliwoltów powstające w ciele, przez styk, którego jakość zmienia się z każdym ruchem. Zanim zaprojektuje się wzmacniacz ([02](02-wzmacniacz-biopotencjalow.md)), trzeba wiedzieć, skąd te sygnały pochodzą, jakie mają amplitudy i pasma oraz co dzieje się na granicy metal–elektrolit–skóra. Moduł zakłada znajomość wzmacniaczy z [04](../../modules/04-uklady-analogowe/) i przetworników z [25](../../modules/25-przetworniki-ac-ca-pll/).

## Teoria w pigułce

### Pochodzenie biopotencjałów

Błona komórkowa utrzymuje różnicę stężeń jonów (Na⁺, K⁺, Cl⁻) — potencjał spoczynkowy ok. −70…−90 mV (równanie Nernsta dla pojedynczego jonu, Goldmana–Hodgkina–Katza dla wielu). Pobudzenie komórek mięśniowych i nerwowych (potencjał czynnościowy) rozprzestrzenia się falą depolaryzacji; suma milionów źródeł prądowych w przewodzącym ośrodku ciała daje na skórze potencjały powierzchniowe:

| Sygnał | Amplituda | Pasmo | Uwagi |
|---|---|---|---|
| EKG (serce) | 0,5–4 mV | 0,05–150 Hz (diagnostyczne), 0,5–40 Hz (monitorowanie) | odprowadzenia kończynowe i przedsercowe |
| EEG (mózg) | 5–300 µV | 0,5–100 Hz | rytmy delta, theta, alfa, beta, gamma |
| EMG powierzchniowe (mięśnie) | 0,05–5 mV | 10–500 Hz | zależne od siły skurczu |
| EOG (ruchy gałek ocznych) | 0,05–3,5 mV | 0–50 Hz | składowa stała |

### Elektroda i skóra

- Na granicy metal–elektrolit powstaje **potencjał półogniwa** (Ag/AgCl ok. 0,22 V względem elektrody wodorowej). Dwie elektrody nigdy nie mają identycznego potencjału — różnica (do ±300 mV wg norm EKG) pojawia się na wejściu jako napięcie stałe i dryfuje.
- **Elektrody niepolaryzowalne** (Ag/AgCl) — prąd przepływa przez reakcję chemiczną, potencjał stabilny, małe artefakty ruchowe; **polaryzowalne** (stal, złoto, elektrody suche) — sprzężenie głównie pojemnościowe, większy szum i dryf.
- **Model zastępczy:** potencjał półogniwa + rezystancja szeregowa (żel, tkanki głębokie) + równoległe $R_d \parallel C_d$ (warstwa podwójna, naskórek). Impedancja: od kΩ (Ag/AgCl z żelem) po MΩ (elektrody suche) przy niskich częstotliwościach; elektrody pojemnościowe (przez odzież) — setki MΩ i więcej.
- **Artefakty ruchowe:** ruch zmienia rozkład ładunku w warstwie podwójnej i ucisk naskórka — skoki potencjału o mV w paśmie sygnału; ogranicza je żel, mocowanie, przygotowanie skóry, a w elektronice — wysoka impedancja wejściowa i dopasowanie.

### Konsekwencje dla toru pomiarowego

- **Impedancja wejściowa** wzmacniacza musi być wielokrotnie większa od impedancji elektrod (dla suchych i pojemnościowych — rzędu GΩ–TΩ, wzmacniacze z bootstrappingiem i ekranowaniem aktywnym).
- **Zakres dynamiki:** offset ±300 mV i rozdzielczość ok. 1 µV to ok. 116 dB — tradycyjnie sprzężenie zmiennoprądowe (filtr górnoprzepustowy przed dużym wzmocnieniem), dziś często sprzężenie stałoprądowe z przetwornikiem 24-bit Σ-Δ i usuwaniem offsetu cyfrowo.
- **Próbkowanie:** co najmniej 2,5–5 razy górna granica pasma, w EKG diagnostycznym 500–1000 Hz (wykrywanie impulsów stymulatora wymaga jeszcze szybszego toru).

## Przykład rozwiązany

Moduł impedancji elektrod (model z ćwiczenia):

| Elektroda | 0,5 Hz | 10 Hz | 50 Hz | 1 kHz |
|---|---|---|---|---|
| Ag/AgCl z żelem | 20,2 kΩ | 20,2 kΩ | 19,3 kΩ | 3,2 kΩ |
| sucha | 2,0 MΩ | 1,69 MΩ | 607 kΩ | 31,8 kΩ |
| pojemnościowa przez odzież | 6,4 TΩ | 318 GΩ | 63,7 GΩ | 3,2 GΩ |

Przy wzmacniaczu o impedancji wejściowej 10 MΩ elektroda Ag/AgCl przenosi 99,60% sygnału 10 Hz, sucha — 76,96%, pojemnościowa — 1,57%; przy 1 GΩ odpowiednio 100%, 99,71% i 84,34%. Dynamika przy sprzężeniu stałoprądowym: 116 dB, czyli ok. 19,2 bitu.

## Typowe pułapki

- **Wzmacniacz o impedancji 1–10 MΩ z elektrodami suchymi** — sygnał tłumiony i podatny na zakłócenia przez niedopasowanie impedancji ([02](02-wzmacniacz-biopotencjalow.md)).
- **Duże wzmocnienie przed usunięciem offsetu elektrod** — nasycenie toru przy offsecie setek mV.
- **Mieszanie elektrod z różnych metali** — duży i niestabilny potencjał różnicowy.
- **Zbyt niska częstotliwość próbkowania dla EMG** (np. 250 Hz) — aliasing składowych do 500 Hz.
- **Pomijanie czasu stabilizacji elektrod** — potencjał półogniwa dryfuje przez minuty po założeniu.

## Ćwiczenie komputerowe

Impedancja modelu elektroda–skóra, tłumienie sygnału na dzielniku z impedancją wejściową wzmacniacza i wymagany zakres dynamiki:

```python
import numpy as np

# Model elektroda–skóra: E_hc (potencjał półogniwa) + R_s szeregowo + (R_d || C_d)
def impedancja(f, Rs, Rd, Cd):
    w = 2*np.pi*f
    return Rs + Rd / (1 + 1j*w*Rd*Cd)
elektrody = {"Ag/AgCl z żelem": (200.0, 20e3, 50e-9), "sucha (metal na skórze)": (500.0, 2e6, 5e-9),
             "pojemnościowa przez odzież": (0.0, 1e12, 50e-12)}
for nazwa, (Rs, Rd, Cd) in elektrody.items():
    Z = [abs(impedancja(f, Rs, Rd, Cd)) for f in (0.5, 10, 50, 1000)]
    print(f"{nazwa:28s}: |Z| przy 0,5 Hz {Z[0]/1e3:9.1f} kΩ, 10 Hz {Z[1]/1e3:9.1f} kΩ, 50 Hz {Z[2]/1e3:8.1f} kΩ, 1 kHz {Z[3]/1e3:7.1f} kΩ")

# Dzielnik napięcia: impedancja elektrody vs impedancja wejściowa wzmacniacza (różnicowa)
for nazwa, (Rs, Rd, Cd) in elektrody.items():
    Ze = impedancja(10.0, Rs, Rd, Cd)
    for Zin in (1e7, 1e9, 1e12):
        tl = abs(Zin / (Zin + 2*Ze))
        print(f"{nazwa:28s}, Z_we = {Zin:.0e} Ω: przenoszony sygnał 10 Hz {tl*100:6.2f}%")

# Zakres dynamiki: offset półogniw do ±300 mV, rozdzielczość ok. 1 µV
bity = np.log2(0.6 / 1e-6)
print(f"wymagana dynamika przy sprzężeniu stałoprądowym: {20*np.log10(0.6/1e-6):.0f} dB -> ok. {bity:.1f} bitu (przetwornik 24-bit Σ-Δ)")
sygnaly = {"EKG": (0.5e-3, 4e-3, 0.05, 150), "EEG": (5e-6, 300e-6, 0.5, 100), "EMG powierzchniowe": (50e-6, 5e-3, 10, 500),
           "EOG": (50e-6, 3.5e-3, 0, 50)}
for n, (amin, amax, fl, fh) in sygnaly.items():
    print(f"{n:20s}: amplituda {amin*1e6:7.0f}–{amax*1e6:5.0f} µV, pasmo {fl}–{fh} Hz, "
          f"minimalne fs (×2,5 górnej granicy) {2.5*fh:.0f} Hz")
```

Rozszerzenia: dodaj pojemność wejściową wzmacniacza (10 pF) i zobacz jej wpływ dla elektrody pojemnościowej; zasymuluj artefakt ruchowy jako skok potencjału półogniwa 5 mV i jego przebieg po filtrze górnoprzepustowym 0,05 i 0,5 Hz; oblicz potencjał Nernsta dla K⁺ (stężenia 140 i 5 mM, 37 °C).

## Zadania

1. Jaką amplitudę i pasmo ma typowy sygnał EKG, a jakie EEG?
2. Dlaczego elektrody Ag/AgCl są lepsze do EKG niż elektrody ze stali nierdzewnej?
3. Elektroda sucha ma impedancję 1,7 MΩ przy 10 Hz. Jaka powinna być impedancja wejściowa wzmacniacza, aby tłumienie sygnału nie przekraczało 1%?
4. Ile bitów efektywnych potrzeba, by przy sprzężeniu stałoprądowym objąć ±300 mV z rozdzielczością 0,5 µV?
5. Oblicz potencjał Nernsta dla jonów K⁺ przy stężeniach 140 mM (wewnątrz) i 5 mM (na zewnątrz) w 37 °C.

<details>
<summary>Odpowiedzi</summary>

1. EKG: 0,5–4 mV, 0,05–150 Hz (diagnostyczne); EEG: 5–300 µV, 0,5–100 Hz
2. Są niepolaryzowalne: stabilny, niski potencjał półogniwa, mniejszy szum i artefakty ruchowe, mała impedancja przy niskich częstotliwościach
3. Dla dwóch elektrod $Z_{we}/(Z_{we} + 2Z_e) \ge 0\text{,}99$ → $Z_{we} \ge 198 Z_e \approx 340$ MΩ (w praktyce ≥ 1 GΩ)
4. $\log_2(0\text{,}6/0\text{,}5\cdot 10^{-6}) \approx 20\text{,}2$ bitu
5. $E = \frac{RT}{F}\ln\frac{[K]_o}{[K]_i} = 26\text{,}7\text{ mV}\cdot\ln(5/140) \approx -89$ mV
</details>

## Źródła

- [MIT HST.582J Biomedical Signal and Image Processing (2007)](https://ocw.mit.edu/courses/hst-582j-biomedical-signal-and-image-processing-spring-2007/) — sygnały biomedyczne, EKG, akwizycja
- [TI SBAA160 — przegląd sygnału EKG i wymagań toru (offset, zakłócenia wspólne)](https://www.ti.com/lit/pdf/sbaa160)
- [04 Układy analogowe](../../modules/04-uklady-analogowe/) i [25 Przetworniki A/C i C/A](../../modules/25-przetworniki-ac-ca-pll/)
- J. G. Webster (red.) — *Medical Instrumentation: Application and Design* (książka płatna)
