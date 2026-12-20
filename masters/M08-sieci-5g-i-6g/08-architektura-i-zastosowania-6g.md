# M08.08 — 6G: architektura, sieci niezaziemne i harmonogram standaryzacji

> ścieżka magisterska (II stopień)

## Po co to jest

O tym, jak będzie wyglądać 6G, decydują teraz prace w ITU-R i 3GPP. Inżynier, który za kilka lat będzie projektował urządzenia, sieci prywatne czy aplikacje dla 6G, powinien rozumieć, co w nowej generacji jest kontynuacją 5G, co jest naprawdę nowe (łączność satelitarna zintegrowana z siecią naziemną, AI jako element architektury, sensoryka, efektywność energetyczna) i jak przebiega droga od badań do specyfikacji. Ten temat zbiera te zagadnienia i liczy podstawowe parametry łączy satelitarnych, które w 6G stają się częścią sieci komórkowej.

## Teoria w pigułce

### Harmonogram (stan na koniec 2026 r.)

- **ITU-R:** zalecenie M.2160 (ramy IMT-2030) — listopad 2023; wymagania techniczne i metodyka oceny — 2026; zgłaszanie kandydackich technologii radiowych i ich ocena — kolejne lata, specyfikacje IMT-2030 około 2030 r.
- **3GPP:** Release 20 łączy ostatni etap 5G-Advanced z **badaniami 6G** (scenariusze i wymagania — raport TR 38.914 zatwierdzony w czerwcu 2026; badanie interfejsu radiowego 6G i architektury systemu). W czerwcu 2026 uzgodniono harmonogram Release 21 — pierwszego wydania ze specyfikacjami 6G: zatwierdzenie zakresu prac normatywnych (work item 6G Radio) w marcu 2027, zamrożenie funkcjonalne warstwy fizycznej we wrześniu 2028 i protokołów w grudniu 2028, końcowe zamrożenie ASN.1 w marcu 2029. Badania Release 20 mają zakończyć się w czerwcu 2027.
- **Wczesne uzgodnienia interfejsu radiowego** (badanie Rel-20): CP-OFDM i DFT-s-OFDM jako przebiegi bazowe, ramka oparta na slotach i skalowalna numerologia jak w NR, LDPC dla danych i kody polarne dla sterowania (z nowym grafem bazowym LDPC dla dużych przepływności), nowe widmo w okolicy 7 GHz, kanały do 400 MHz.

### Architektura

- **Ewolucja rdzenia** opartego na usługach; dyskutowane: uproszczenie protokołów, natywna obsługa AI (zbieranie danych, cykl życia modeli, „AI jako usługa” sieci), ekspozycja sensoryki, łączność z dostępem nie-3GPP (Wi-Fi) w ramach jednej architektury.
- **Migracja z 5G:** współdzielenie widma między NR i 6G na tej samej nośnej (podobnie jak DSS między LTE i NR), praca w trybie wspólnym z rdzeniem 5G w pierwszej fazie.
- **Efektywność energetyczna** jako wymaganie projektowe: usypianie nośnych, anten i całych stacji przy małym ruchu, minimalizacja stale nadawanych sygnałów, sprzęt o dużej sprawności.
- **Bezpieczeństwo:** kryptografia postkwantowa ([28.04](../../modules/28-bezpieczenstwo-i-kryptografia/04-kryptografia-asymetryczna.md)), ochrona modeli i danych AI, bezpieczeństwo otwartych interfejsów.

### Sieci niezaziemne (NTN)

Od Release 17 NR obsługuje łączność przez satelity (NR-NTN, IoT-NTN); w 6G sieć naziemna i satelitarna mają być jednym systemem.

- **Orbity:** LEO (300–1500 km — małe opóźnienie, szybki ruch, potrzeba wielu satelitów), MEO, GEO (35 786 km — stałe położenie, opóźnienie w obie strony ok. 0,5 s).
- **Ładunek przezroczysty** (satelita przekazuje sygnał do bramy naziemnej — gNB na Ziemi) lub **regeneracyjny** (gNB na satelicie, łącza między satelitami).
- **Wyzwania warstwy fizycznej:** Doppler do kilkudziesięciu kHz w paśmie S i jego szybkie zmiany — UE kompensuje go z własnej pozycji GNSS i efemeryd satelity; duże i zmienne opóźnienie — wyprzedzenie czasowe, dłuższe okna HARQ lub HARQ wyłączany; częste przełączenia między wiązkami i satelitami; budżet łącza zwykłego telefonu (antena ~0 dBi).
- **Bezpośrednio do urządzenia** (direct-to-device): satelity z dużymi szykami antenowymi (dziesiątki m²) obsługują zwykłe telefony w pasmach komórkowych — wiadomości, a coraz częściej transmisja danych.

## Przykład rozwiązany

Geometria i opóźnienia (opóźnienie RTT oszacowane przy bramie widzianej pod podobną elewacją, satelita przezroczysty):

| Orbita | Elewacja | Odległość | Opóźnienie UE–satelita | RTT ok. |
|---|---|---|---|---|
| LEO 600 km | 90° | 600 km | 2,00 ms | 8,0 ms |
| LEO 600 km | 10° | 1932 km | 6,44 ms | 25,8 ms |
| LEO 1200 km | 10° | 3131 km | 10,44 ms | 41,8 ms |
| GEO | 90° | 35 786 km | 119,37 ms | 477,5 ms |
| GEO | 10° | 40 581 km | 135,36 ms | 541,5 ms |

LEO 600 km: prędkość 7,56 km/s, okres 96,5 min; przy przelocie nad głową satelita jest widoczny powyżej 10° przez 8,5 min. Maksymalny Doppler ±45,4 kHz przy 2 GHz (zmiana do 581 Hz/s) i ±454 kHz przy 20 GHz. Bezpośrednie łącze do telefonu (2 GHz, 5 MHz, 20 W na wiązkę, antena satelity 30 dBi, telefon 0 dBi i NF 7 dB): SNR 16,0 dB w zenicie (pojemność Shannona 26,7 Mb/s na wiązkę) i 10,9 dB przy elewacji 30° (18,7 Mb/s) — dzielone między wszystkich użytkowników wiązki.

## Typowe pułapki

- **Traktowanie wizji badawczych jako postanowień standardu** — przed zamrożeniem Release 21 szczegóły (pasma, funkcje) mogą się jeszcze zmienić; źródłem rozstrzygnięć są dokumenty 3GPP i ITU-R.
- **Zakładanie, że 6G zastąpi 5G od razu** — przez wiele lat obie generacje będą współistnieć, często na tej samej nośnej.
- **Projektowanie protokołu NTN z czasami jak w sieci naziemnej** — timery i HARQ nie przewidziane na setki ms opóźnienia przestają działać.
- **Pomijanie Dopplera i jego zmian w LEO** — synchronizacja częstotliwości odbiornika zawodzi bez kompensacji z pozycji i efemeryd.
- **Liczenie pojemności satelity „na użytkownika”** — kilkadziesiąt Mb/s na wiązkę obejmującą setki km² dzieli się między wszystkich w zasięgu.

## Ćwiczenie komputerowe

Geometria łączy satelitarnych (LEO, GEO), opóźnienia, prędkość orbitalna, Doppler, czas widoczności i budżet łącza bezpośrednio do telefonu:

```python
import numpy as np

c, Re, mu = 299_792_458.0, 6371e3, 3.986004418e14
def odleglosc(h, el_deg):
    """Odległość skośna do satelity na wysokości h przy elewacji el."""
    el = np.radians(el_deg)
    return np.sqrt((Re + h)**2 - (Re*np.cos(el))**2) - Re*np.sin(el)
print("orbita     elewacja  odległość  opóźnienie UE-sat  RTT (UE-sat-brama, dwie strony, przez satelitę przezroczystego)")
for nazwa, h in (("LEO 600 km", 600e3), ("LEO 1200 km", 1200e3), ("GEO", 35786e3)):
    for el in (90, 30, 10):
        d = odleglosc(h, el)
        print(f"{nazwa:11s} {el:5d}°   {d/1e3:8.0f} km   {d/c*1e3:7.2f} ms        ~{4*d/c*1e3:6.1f} ms (brama przy podobnej elewacji)")

# Prędkość orbitalna, Doppler i czas widoczności dla LEO 600 km
h = 600e3
v = np.sqrt(mu / (Re + h))
T_orb = 2*np.pi*(Re + h) / v
print(f"LEO 600 km: prędkość {v/1e3:.2f} km/s, okres orbity {T_orb/60:.1f} min")
# Doppler: składowa radialna prędkości dla przelotu nad głową — numerycznie
kat = np.radians(np.linspace(-25, 25, 20001))            # kąt środkowy wzdłuż orbity
sat = np.c_[(Re + h)*np.sin(kat), (Re + h)*np.cos(kat)]
ue = np.array([0.0, Re])
r = np.linalg.norm(sat - ue, axis=1)
el = np.degrees(np.arcsin((sat[:, 1] - Re) / r))       # elewacja (pion lokalny UE = oś y)
t = kat * (Re + h) / v
vr = np.gradient(r, t)
widoczny = el >= 10
for f in (2e9, 20e9):
    fd = -vr / c * f
    print(f"f = {f/1e9:4.0f} GHz: maks. Doppler ±{np.abs(fd[widoczny]).max()/1e3:5.1f} kHz, "
          f"maks. zmiana {np.abs(np.gradient(fd, t)[widoczny]).max():6.0f} Hz/s")
print(f"czas widoczności powyżej 10° (przelot nad głową): {(t[widoczny].max() - t[widoczny].min())/60:.1f} min")

# Budżet łącza satelita LEO -> zwykły telefon (bezpośrednio do urządzenia), 2 GHz, 5 MHz
f, B = 2e9, 5e6
EIRP_dBW = 10*np.log10(20) + 30.0              # 20 W na wiązkę, antena satelity 30 dBi (duży szyk)
for el in (90, 30):
    d = odleglosc(600e3, el)
    L = 20*np.log10(4*np.pi*d*f/c) + 3.0        # + straty atmosferyczne, polaryzacyjne, wnikania
    G_ue, T_sys = 0.0, 290 * 10**(7/10)          # antena telefonu 0 dBi, NF 7 dB
    C = EIRP_dBW - L + G_ue
    N = 10*np.log10(1.380649e-23 * T_sys * B)
    snr = C - N
    print(f"elewacja {el}°: tłumienie {L:.1f} dB, SNR {snr:.1f} dB -> pojemność Shannona {B*np.log2(1+10**(snr/10))/1e6:.1f} Mb/s na wiązkę")
```

Rozszerzenia: dodaj obrót Ziemi i przelot nie przez zenit (maksymalna elewacja 40°) i porównaj krzywą Dopplera; zaimplementuj kompensację Dopplera w UE z błędem pozycji 100 m i policz resztkowy błąd częstotliwości; policz, ile satelitów LEO 550 km potrzeba do ciągłego pokrycia przy minimalnej elewacji 25° (przybliżenie pokrycia kulistego).

## Zadania

1. Które wydanie 3GPP ma zawierać pierwsze specyfikacje 6G i jakie są jego kluczowe daty?
2. Ile wynosi opóźnienie w obie strony do satelity GEO (UE–satelita–brama i z powrotem) przy elewacji 90°?
3. Satelita LEO porusza się z prędkością 7,56 km/s. Jaki jest maksymalny Doppler w paśmie Ku (12 GHz), jeśli składowa radialna sięga ok. 6 km/s?
4. Czym różni się ładunek przezroczysty od regeneracyjnego?
5. Wymień trzy elementy, które w 6G mają być nowe względem 5G.

<details>
<summary>Odpowiedzi</summary>

1. Release 21: zatwierdzenie prac normatywnych w marcu 2027, zamrożenia funkcjonalne warstwy fizycznej (wrzesień 2028) i protokołów (grudzień 2028), zamrożenie ASN.1 w marcu 2029
2. Ok. $4\cdot 35\,786\text{ km}/c \approx 477$ ms (bez przetwarzania)
3. $f_d = v_r f/c = 6000\cdot 12\cdot 10^9/3\cdot 10^8 = 240$ kHz
4. Przezroczysty — satelita tylko przemienia częstotliwość i wzmacnia sygnał, gNB jest na Ziemi za bramą; regeneracyjny — satelita demoduluje i przetwarza sygnał (część lub całość gNB na pokładzie), może korzystać z łączy między satelitami, mniejsze opóźnienie i niezależność od bram
5. Na przykład: zintegrowana sensoryka i łączność (ISAC); AI jako natywny element interfejsu radiowego i sieci; zintegrowane sieci naziemne i satelitarne; nowe pasmo ok. 7 GHz z bardzo dużymi szykami; efektywność energetyczna i zrównoważony rozwój jako wymaganie projektowe; kryptografia postkwantowa
</details>

## Źródła

- [3GPP — Rel-20 Planning and Progress in TSG SA](https://www.3gpp.org/news-events/3gpp-news/sa-rel20)
- [6G as It Is Actually Being Built: Insights from Early 3GPP Standardization (arXiv, 2026)](https://arxiv.org/abs/2610.05694)
- [A Tale of Two Mobile Generations: 5G-Advanced and 6G in 3GPP Release 20 (arXiv, 2025)](https://arxiv.org/abs/2506.11828)
- [ITU-R M.2160 — IMT-2030 Framework](https://www.itu.int/rec/R-REC-M.2160-0-202311-I/en)
- [ITU-R WP 5D — IMT-2030](https://www.itu.int/en/ITU-R/study-groups/rsg5/rwp5d/imt-2030/pages/default.aspx)
