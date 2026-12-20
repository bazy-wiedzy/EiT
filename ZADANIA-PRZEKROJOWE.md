# Zadania przekrojowe

Zadania łączące kilka modułów — takie, jakie pojawiają się w projektach i na rozmowach rekrutacyjnych: od czujnika przez przetwornik i przetwarzanie sygnałów po łącze radiowe, zasilanie i bezpieczeństwo. Każde zadanie ma podane moduły, których dotyczy, i pełne rozwiązanie pod `<details>`. Najpierw policz samodzielnie, potem sprawdź (wyniki można zweryfikować krótkim skryptem w Pythonie).

## 1. Termometr z czujnikiem Pt100

**Moduły:** [01](modules/01-teoria-obwodow/), [04](modules/04-uklady-analogowe/), [08](modules/08-miernictwo/), [25](modules/25-przetworniki-ac-ca-pll/)

Czujnik Pt100 ($R = 100\,\Omega\cdot(1 + 3\text{,}85\cdot 10^{-3}\,T)$) pracuje w mostku zasilanym 2,5 V: w jednej gałęzi rezystor 1 kΩ i Pt100, w drugiej 1 kΩ i 100 Ω. Napięcie mostka wzmacnia wzmacniacz instrumentalny, a mierzy przetwornik 16-bitowy o zakresie 2,048 V (unipolarny). Zakres pomiaru 0–100 °C ma odpowiadać 2,0 V na wyjściu wzmacniacza.

a) Oblicz napięcie mostka przy 100 °C i wymagane wzmocnienie. b) Jaka jest rozdzielczość pomiaru w °C? c) Jaka moc wydziela się w czujniku (samonagrzewanie)?

<details>
<summary>Rozwiązanie</summary>

a) Przy 100 °C: $R = 138\text{,}5\,\Omega$; $U = 2\text{,}5\cdot\big(\frac{138\text{,}5}{1138\text{,}5} - \frac{100}{1100}\big) \approx 76\text{,}9$ mV; wzmocnienie $G = 2\text{,}0/0\text{,}0769 \approx 26$.

b) LSB $= 2\text{,}048/65536 \approx 31\text{,}25$ µV na wyjściu; czułość mostka przy niskich temperaturach ok. 0,795 mV/°C, po wzmocnieniu ok. 20,7 mV/°C → rozdzielczość ok. 0,0015 °C (w praktyce ograniczają ją szum, dryf wzmacniacza i nieliniowość mostka, a nie przetwornik).

c) Prąd ok. $2\text{,}5/1100 \approx 2\text{,}27$ mA, moc ok. 0,52 mW — przy rezystancji cieplnej czujnika rzędu 0,1–0,5 °C/mW daje to błąd 0,05–0,25 °C; lepiej zasilać mostek mniejszym napięciem lub impulsowo.
</details>

## 2. Zasięg łącza LoRa

**Moduły:** [11](modules/11-pole-em-linie-anteny/), [12](modules/12-technika-wcz-rf/), [13](modules/13-telekomunikacja/)

Nadajnik 868 MHz o mocy 14 dBm, anteny 2 dBi po obu stronach, czułość odbiornika −137 dBm (duży współczynnik rozpraszania). Wymagany zapas na zaniki i przeszkody: 20 dB. Oblicz zasięg w wolnej przestrzeni i skomentuj wynik.

<details>
<summary>Rozwiązanie</summary>

Dopuszczalne tłumienie ścieżki: $14 + 2 + 2 - (-137) - 20 = 135$ dB. Z $\mathrm{FSPL} = 20\lg(4\pi d/\lambda)$, $\lambda = 0\text{,}345$ m: $d \approx 155$ km. To wartość dla idealnej propagacji w wolnej przestrzeni (np. balon, góra–góra); w terenie zabudowanym tłumienie rośnie z wykładnikiem 3–4 i realny zasięg to kilka km w mieście i kilkanaście–kilkadziesiąt km w terenie otwartym z anteną wysoko. Zadanie pokazuje, że budżet łącza trzeba łączyć z modelem propagacji.
</details>

## 3. Czas pracy czujnika IoT na baterii

**Moduły:** [09](modules/09-mikrokontrolery-embedded/), [15](modules/15-energoelektronika-zasilanie/), [M10](masters/M10-mems-i-czujniki-inteligentne/)

Węzeł pomiarowy: mikrokontroler śpi z prądem 3 µA, przez 0,1% czasu jest aktywny (10 mA), a raz na minutę nadaje przez 50 ms z prądem 40 mA. Zasilanie z dwóch baterii AA (2400 mAh, pomijamy samorozładowanie i straty przetwornicy). Oblicz średni prąd i czas pracy.

<details>
<summary>Rozwiązanie</summary>

$\bar I = 3\,\mu\text{A}\cdot 0\text{,}999 + 10\,\text{mA}\cdot 0\text{,}001 + 40\,\text{mA}\cdot 0\text{,}05/60 \approx 3 + 10 + 33\text{,}3 = 46\text{,}3$ µA. Czas pracy $2400\,\text{mAh}/46\text{,}3\,\mu\text{A} \approx 51\,800$ h ≈ 5,9 roku. Dominuje transmisja radiowa — najwięcej daje jej rzadsze wykonywanie i krótszy czas nadawania; w praktyce ogranicza też samorozładowanie baterii i spadek pojemności w niskiej temperaturze.
</details>

## 4. Filtr antyaliasingowy

**Moduły:** [06](modules/06-sygnaly-i-systemy/), [07](modules/07-cps-dsp/), [25](modules/25-przetworniki-ac-ca-pll/)

Przetwornik audio 16-bitowy próbkuje z częstotliwością 48 kHz. W sygnale wejściowym jest zakłócenie 40 kHz o poziomie −60 dBFS. a) Na jakiej częstotliwości pojawi się po próbkowaniu? b) Jakiego rzędu filtr Butterwortha o częstotliwości granicznej 20 kHz zepchnie je poniżej poziomu szumu kwantyzacji (ok. −96 dBFS)?

<details>
<summary>Rozwiązanie</summary>

a) $48 - 40 = 8$ kHz — w środku pasma akustycznego.

b) Potrzebne tłumienie przy 40 kHz: $96 - 60 = 36$ dB. Butterworth: $10\lg(1 + (f/f_c)^{2n})$ przy $f/f_c = 2$ daje 36,1 dB dla $n = 6$. Dlatego w praktyce stosuje się nadpróbkowanie (Σ-Δ, filtracja cyfrowa decymacyjna) zamiast analogowych filtrów wysokiego rzędu.
</details>

## 5. Regulator temperatury pieca

**Moduły:** [10](modules/10-automatyka/), [20](modules/20-metody-numeryczne/)

Obiekt cieplny ma transmitancję $G(s) = \frac{2e^{-10s}}{100s + 1}$ (wzmocnienie 2 °C/%, stała czasowa 100 s, opóźnienie 10 s). Dobierz nastawy regulatora PI regułą SIMC (Skogestad) z $\tau_c$ równym opóźnieniu.

<details>
<summary>Rozwiązanie</summary>

SIMC: $K_c = \frac{T}{K(\tau_c + L)} = \frac{100}{2\cdot 20} = 2\text{,}5$ %/°C, $T_i = \min(T, 4(\tau_c + L)) = \min(100, 80) = 80$ s. Sprawdzenie symulacją (np. `scipy.signal` z aproksymacją Padégo opóźnienia) pokazuje przeregulowanie kilka procent i czas ustalania rzędu kilkudziesięciu sekund.
</details>

## 6. Syntezator częstotliwości

**Moduły:** [25](modules/25-przetworniki-ac-ca-pll/), [12](modules/12-technika-wcz-rf/)

Radiotelefon pracuje w paśmie 430–440 MHz z kanałami co 25 kHz. Oscylator odniesienia ma 10 MHz. Zaprojektuj syntezator PLL z całkowitym dzielnikiem: podaj dzielnik odniesienia R i zakres dzielnika N. Jakie jest ograniczenie takiej konstrukcji?

<details>
<summary>Rozwiązanie</summary>

Częstotliwość porównania równa odstępowi kanałów: $R = 10\text{ MHz}/25\text{ kHz} = 400$; $N = f/25\text{ kHz}$ od 17 200 do 17 600. Ograniczenie: niska częstotliwość porównania wymusza wąskie pasmo pętli (wolne przestrajanie) i podnosi szum fazowy w paśmie pętli ($20\lg N \approx 85$ dB podbicia szumu detektora); rozwiązaniem jest syntezator z dzielnikiem ułamkowym (fractional-N) i wyższą częstotliwością porównania.
</details>

## 7. Przepływność Wi-Fi

**Moduły:** [13](modules/13-telekomunikacja/), [14](modules/14-sieci-telekomunikacyjne/)

Kanał 20 MHz, FFT 64 punkty (odstęp 312,5 kHz, symbol 3,2 µs), prefiks cykliczny 0,8 µs, 52 podnośne z danymi, modulacja 64QAM, kod o sprawności 3/4, jeden strumień. Oblicz przepływność w warstwie fizycznej.

<details>
<summary>Rozwiązanie</summary>

Bity na symbol OFDM: $52\cdot 6\cdot 3/4 = 234$; czas symbolu z CP: 4 µs; przepływność $234/4\,\mu\text{s} = 58\text{,}5$ Mb/s. Przepływność dostępna dla aplikacji jest wyraźnie niższa (preambuły, nagłówki, potwierdzenia, odstępy międzyramkowe, rywalizacja o kanał CSMA/CA).
</details>

## 8. Ścieżka mikropaskowa i niedopasowanie

**Moduły:** [11](modules/11-pole-em-linie-anteny/), [16](modules/16-pcb-emc-konstrukcja/)

a) Oszacuj szerokość ścieżki mikropaskowej 50 Ω na laminacie FR4 ($\varepsilon_r = 4\text{,}4$, grubość 1,6 mm). b) Linię 50 Ω obciążono anteną 75 Ω. Oblicz współczynnik odbicia, tłumienność odbiciową, WFS i straty niedopasowania.

<details>
<summary>Rozwiązanie</summary>

a) Ze wzorów Hammersteda–Jensena: $w \approx 3\text{,}1$ mm, $\varepsilon_{eff} \approx 3\text{,}33$ (na cienkim laminacie 4-warstwowym ścieżka byłaby kilka razy węższa).

b) $\Gamma = (75 - 50)/(75 + 50) = 0\text{,}2$; RL $= -20\lg 0\text{,}2 \approx 14$ dB; WFS $= 1\text{,}5$; straty niedopasowania $-10\lg(1 - 0\text{,}04) \approx 0\text{,}18$ dB.
</details>

## 9. Stabilizator liniowy czy przetwornica

**Moduły:** [15](modules/15-energoelektronika-zasilanie/), [16](modules/16-pcb-emc-konstrukcja/)

Układ potrzebuje 3,3 V przy 300 mA z zasilania 5 V. Rezystancja cieplna obudowy do otoczenia 50 K/W, temperatura otoczenia 40 °C. Porównaj temperaturę złącza dla stabilizatora LDO i przetwornicy buck o sprawności 90%.

<details>
<summary>Rozwiązanie</summary>

LDO: $P = (5 - 3\text{,}3)\cdot 0\text{,}3 = 0\text{,}51$ W, $T_j = 40 + 0\text{,}51\cdot 50 \approx 65\text{,}5$ °C. Buck: straty $P = 3\text{,}3\cdot 0\text{,}3\cdot(1/0\text{,}9 - 1) \approx 0\text{,}11$ W, $T_j \approx 45\text{,}5$ °C. LDO jest prostszy i cichy (brak tętnień przełączania), przetwornica oszczędza energię i ciepło — wybór zależy od wrażliwości obciążenia na zakłócenia i budżetu energii.
</details>

## 10. Modulator PWM w FPGA

**Moduły:** [05](modules/05-technika-cyfrowa/), [17](modules/17-fpga-hdl/), [15](modules/15-energoelektronika-zasilanie/)

Zegar FPGA ma 50 MHz. Jaką częstotliwość PWM uzyska prosty licznik 10-bitowy, a jaką 8-bitowy? Co zrobić, aby mieć 10-bitową rozdzielczość przy 200 kHz?

<details>
<summary>Rozwiązanie</summary>

10 bitów: $50\text{ MHz}/1024 \approx 48\text{,}8$ kHz; 8 bitów: ok. 195 kHz. Dla 10 bitów przy 200 kHz potrzeba zegara ok. 205 MHz (PLL w FPGA) albo technik zwiększania rozdzielczości: modulacji delta-sigma wypełnienia (dithering między sąsiednimi wartościami), opóźnień w liniach opóźniających wyjścia (high-resolution PWM) lub obu zboczy zegara.
</details>

## 11. Współczynnik szumów odbiornika

**Moduły:** [12](modules/12-technika-wcz-rf/), [21](modules/21-procesy-losowe-szum/)

Odbiornik: LNA (NF 1 dB, zysk 20 dB), mieszacz pasywny (NF 10 dB, zysk −7 dB), wzmacniacz p.cz. (NF 3 dB). Oblicz wypadkowy współczynnik szumów. Jak zmieniłby się, gdyby LNA usunąć?

<details>
<summary>Rozwiązanie</summary>

Wzór Friisa (wartości liniowe): $F = F_1 + \frac{F_2 - 1}{G_1} + \frac{F_3 - 1}{G_1G_2} = 1\text{,}259 + \frac{9}{100} + \frac{0\text{,}995}{100\cdot 0\text{,}2} \approx 1\text{,}40$, czyli NF ≈ 1,46 dB. Bez LNA: $F = 10 + 0\text{,}995/0\text{,}2 \approx 15$, NF ≈ 11,8 dB — o ponad 10 dB gorzej; pierwszy stopień decyduje o czułości.
</details>

## 12. BPSK z kodem Hamminga

**Moduły:** [13](modules/13-telekomunikacja/), [21](modules/21-procesy-losowe-szum/)

a) Oblicz BER modulacji BPSK w kanale AWGN przy $E_b/N_0 = 6$ dB. b) Te same dane zakodowano kodem Hamminga (7,4) korygującym 1 błąd przy tej samej energii na bit informacyjny. Oszacuj BER po dekodowaniu.

<details>
<summary>Rozwiązanie</summary>

a) $P_b = Q(\sqrt{2E_b/N_0}) = \frac{1}{2}\mathrm{erfc}(\sqrt{3\text{,}98}) \approx 2\text{,}4\cdot 10^{-3}$.

b) Energia na bit kodowy maleje do $4/7$: $E_c/N_0 \approx 3\text{,}57$ dB, $p \approx 1\text{,}65\cdot 10^{-2}$; błąd po dekodowaniu powstaje przy ≥ 2 błędach w bloku: $P_b \approx \sum_{k\ge 2}\binom{7}{k}p^k(1-p)^{7-k}\frac{k}{7} \approx 1\text{,}6\cdot 10^{-3}$ — zysk niewielki; prosty kod krótkiego bloku daje mały zysk kodowy, nowoczesne kody (LDPC, polarne — [M02](masters/M02-mimo-i-kodowanie/)) dają kilka dB.
</details>

## 13. Kompresja dźwięku

**Moduły:** [24](modules/24-elektroakustyka/), [27](modules/27-obraz-wideo-kompresja/)

Ile wynosi przepływność dźwięku PCM 44,1 kHz, 16 bitów, stereo? Jaki stopień kompresji daje plik 128 kb/s?

<details>
<summary>Rozwiązanie</summary>

$44\,100\cdot 16\cdot 2 = 1411\text{,}2$ kb/s; stopień kompresji $1411\text{,}2/128 \approx 11$. Kodeki perceptualne usuwają składowe maskowane przez psychoakustykę (zjawiska maskowania w dziedzinie częstotliwości i czasu).
</details>

## 14. Napęd BLDC

**Moduły:** [29](modules/29-napedy-elektryczne/), [15](modules/15-energoelektronika-zasilanie/)

Wentylator wymaga 0,2 N·m przy 3000 obr/min. Silnik BLDC z falownikiem ma łączną sprawność 85%, zasilanie 24 V. Oblicz moc mechaniczną i średni prąd z zasilacza.

<details>
<summary>Rozwiązanie</summary>

$P = T\omega = 0\text{,}2\cdot 314\text{,}16 \approx 62\text{,}8$ W; prąd $62\text{,}8/(0\text{,}85\cdot 24) \approx 3\text{,}08$ A. Przy obniżeniu prędkości do 2000 obr/min moment wentylatora maleje z kwadratem prędkości, a moc z sześcianem — ok. 18,6 W mechanicznie.
</details>

## 15. Radar FMCW i przetwornik

**Moduły:** [M07](masters/M07-radiolokacja-i-radionawigacja/), [25](modules/25-przetworniki-ac-ca-pll/)

Radar FMCW ma nachylenie chirpu 30 MHz/µs i ma wykrywać obiekty do 100 m. Jaka jest maksymalna częstotliwość różnicowa i wymagana częstotliwość próbkowania przy próbkowaniu zespolonym (I/Q) i rzeczywistym?

<details>
<summary>Rozwiązanie</summary>

$f_b = 2SR/c = 2\cdot 30\cdot 10^{12}\cdot 100/3\cdot 10^8 = 20$ MHz. Próbkowanie zespolone: co najmniej 20 MS/s na kanał I i Q; rzeczywiste: co najmniej 40 MS/s (z zapasem na filtr antyaliasingowy — więcej). Alternatywa: mniejsze nachylenie chirpu kosztem rozdzielczości lub dłuższego chirpu.
</details>

## 16. Szyfrowanie ramek w sieci LPWAN

**Moduły:** [28](modules/28-bezpieczenstwo-i-kryptografia/), [13](modules/13-telekomunikacja/)

Czujnik wysyła 12 bajtów danych. Każdą ramkę zabezpieczono AES-GCM z 12-bajtowym nonce przesyłanym jawnie i 16-bajtowym znacznikiem. Ile razy wydłuża się ramka (bez nagłówków protokołu) i jak można zmniejszyć narzut?

<details>
<summary>Rozwiązanie</summary>

$(12 + 12 + 16)/12 \approx 3\text{,}3$ razy — czas nadawania i energia rosną proporcjonalnie. Zmniejszenie narzutu: nonce wyprowadzany z licznika ramek znanego obu stronom (przesyłane tylko kilka najmłodszych bitów), skrócony znacznik (np. 4–8 B) z kontrolą liczby prób i licznikami świeżości, tryb CCM jak w LoRaWAN (MIC 4 B); zawsze z gwarancją niepowtarzalności nonce.
</details>

## 17. Dryf nawigacji inercjalnej

**Moduły:** [M10](masters/M10-mems-i-czujniki-inteligentne/), [M07](masters/M07-radiolokacja-i-radionawigacja/)

Akcelerometr ma nieskompensowane przesunięcie zera 10 mg. Jaki błąd położenia narośnie po podwójnym całkowaniu po 1 s, 10 s i 60 s? Co z tego wynika dla nawigacji bez GNSS?

<details>
<summary>Rozwiązanie</summary>

$\Delta x = \frac{1}{2}bt^2$, $b = 0\text{,}0981$ m/s²: 0,049 m po 1 s, 4,9 m po 10 s, 177 m po 60 s. Dochodzą błędy orientacji (źle odjęta grawitacja — 1° błędu pochylenia to ok. 17 mg). Czysta nawigacja inercjalna z MEMS jest użyteczna tylko przez sekundy; konieczna fuzja z GNSS, odometrią, krokami lub aktualizacjami zerowej prędkości.
</details>

## 18. Przetwornik w elektrokardiografie

**Moduły:** [M09](masters/M09-aparatura-biomedyczna/), [25](modules/25-przetworniki-ac-ca-pll/)

Tor EKG jest sprzężony stałoprądowo: musi objąć offset elektrod ±300 mV z rozdzielczością 0,5 µV. Ile bitów efektywnych potrzeba i jaki zakres dynamiki to oznacza? Jaki przetwornik wybrać?

<details>
<summary>Rozwiązanie</summary>

$\log_2(0\text{,}6/0\text{,}5\cdot 10^{-6}) \approx 20\text{,}2$ bitu, zakres dynamiki ok. 121,6 dB. Przetwornik Σ-Δ 24-bitowy (ENOB ok. 20–21 bitów w paśmie EKG przy niskiej częstotliwości wyjściowej), często zintegrowany z PGA, RLD i wykrywaniem odłączenia elektrod w układzie AFE do EKG.
</details>

## 19. Przepływność TCP

**Moduły:** [14](modules/14-sieci-telekomunikacyjne/)

Okno odbiorcze TCP ma 64 KiB, opóźnienie RTT 50 ms. a) Jaka jest maksymalna przepływność jednego połączenia? b) Jakie okno jest potrzebne, aby wykorzystać łącze 1 Gb/s przy tym RTT?

<details>
<summary>Rozwiązanie</summary>

a) $65\,536\cdot 8/0\text{,}05 \approx 10\text{,}5$ Mb/s — niezależnie od przepustowości łącza. b) Iloczyn przepustowości i opóźnienia: $10^9\cdot 0\text{,}05/8 = 6\text{,}25$ MB — wymaga skalowania okna (opcja window scaling) i odpowiednich buforów.
</details>

## 20. Przepływność 5G z TDD

**Moduły:** [M08](masters/M08-sieci-5g-i-6g/)

Nośna NR 100 MHz, odstęp podnośnych 30 kHz (273 PRB), 4 warstwy, 256QAM, narzut 14%. Wzorzec TDD DDDSU, gdzie slot S ma 10 symboli w dół z 14. Oblicz przepływność szczytową w dół z uwzględnieniem TDD.

<details>
<summary>Rozwiązanie</summary>

Ze wzoru TS 38.306 bez TDD: ok. 2,34 Gb/s. Udział łącza w dół we wzorcu: $(3 + 10/14)/5 \approx 0\text{,}743$; przepływność ≈ 1,73 Gb/s. To wartość szczytowa przy idealnym kanale blisko stacji; średnia w komórce jest kilkukrotnie niższa ([M08.03](masters/M08-sieci-5g-i-6g/03-zarzadzanie-zasobami-radiowymi.md)).
</details>

## 21. Szeregowanie zadań w sterowniku silnika

**Moduły:** [26](modules/26-rtos-i-embedded-linux/), [29](modules/29-napedy-elektryczne/), [09](modules/09-mikrokontrolery-embedded/)

Sterownik silnika PMSM na mikrokontrolerze ma cztery zadania okresowe o priorytetach według Rate Monotonic: pętla prądu FOC (okres 100 µs, czas wykonania 40 µs), pętla prędkości (1 ms, 100 µs), obsługa CAN (10 ms, 1 ms) i interfejs użytkownika (100 ms, 5 ms).

a) Oblicz wykorzystanie procesora i porównaj z granicą Liu–Laylanda. b) Wyznacz czasy odpowiedzi zadań. c) Co się stanie, gdy pętlę prądu przeniesie się do przerwania timera z czasem obsługi 40 µs?

<details>
<summary>Rozwiązanie</summary>

a) $U = 0\text{,}4 + 0\text{,}1 + 0\text{,}1 + 0\text{,}05 = 0\text{,}650$; granica dla 4 zadań $4(2^{1/4} - 1) = 0\text{,}757$ — warunek wystarczający spełniony.

b) Analiza czasu odpowiedzi $R_i = C_i + \sum_{j\in hp(i)}\lceil R_i/T_j\rceil C_j$: FOC 0,040 ms, prędkość 0,180 ms, CAN 2,000 ms, interfejs 14,18 ms — wszystkie mieszczą się w terminach.

c) Przerwanie ma priorytet wyższy niż wszystkie zadania RTOS — dla pozostałych zadań nic się nie zmienia (pętla prądu i tak miała najwyższy priorytet), ale znika narzut przełączania kontekstu i jitter planisty; trzeba tylko pilnować, by przerwanie nie korzystało z blokujących funkcji RTOS i było krótkie.
</details>

## 22. Kamera IoT: kompresja i wybór łącza

**Moduły:** [27](modules/27-obraz-wideo-kompresja/), [30](modules/30-sieci-przemyslowe-i-iot/), [13](modules/13-telekomunikacja/)

Czujnik na polu uprawnym robi zdjęcie 640 × 480 co godzinę. Po kompresji JPEG średnio 1,5 bitu na piksel. Do wyboru: LoRa (SF7, 125 kHz, ok. 5,5 kb/s), NB-IoT (ok. 60 kb/s) i LTE-M (ok. 300 kb/s, moc nadawania ok. 0,5 W).

a) Jaki jest rozmiar zdjęcia? b) Ile trwa transmisja każdym łączem? c) Ile energii zużywa wysyłanie zdjęć przez LTE-M na dobę?

<details>
<summary>Rozwiązanie</summary>

a) $640\cdot 480\cdot 1\text{,}5/8 \approx 57\text{,}6$ kB = 56,2 kB (KiB); surowe 8-bitowe zdjęcie w skali szarości — 300 kB.

b) LoRa: ok. 84 s — przy ograniczeniu wypełnienia 1% w paśmie 868 MHz można nadawać ok. 36 s na godzinę, więc LoRa się nie nadaje (to łącze do kilkudziesięciu bajtów); NB-IoT: ok. 7,7 s; LTE-M: ok. 1,5 s.

c) $0\text{,}5\,\text{W}\cdot 1\text{,}5\,\text{s} \approx 0\text{,}77$ J na zdjęcie, 24 zdjęcia ≈ 18,4 J ≈ 1,4 mAh przy 3,6 V na dobę — mniej niż typowy narzut rejestracji w sieci i czuwania modemu; w praktyce dominują stany pośrednie modemu (połączenie, PSM, eDRX), a nie sama transmisja.
</details>

## 23. Obciążenie magistrali CAN w pojeździe

**Moduły:** [31](modules/31-elektronika-samochodowa/), [30](modules/30-sieci-przemyslowe-i-iot/)

Na magistrali nadwozia pracuje: 20 komunikatów 8-bajtowych co 10 ms, 10 komunikatów 8-bajtowych co 20 ms, 30 komunikatów 4-bajtowych co 100 ms i 40 komunikatów 8-bajtowych co 1 s (ramki standardowe, 11-bitowy identyfikator).

a) Ile bitów ma w najgorszym przypadku ramka 8-bajtowa (z bitami wypychanymi)? b) Jakie jest obciążenie magistrali przy 500 kb/s i 250 kb/s? c) Co zrobić, gdy obciążenie jest za duże?

<details>
<summary>Rozwiązanie</summary>

a) $47 + 64 + \lfloor(34 + 64 - 1)/4\rfloor = 135$ bitów, czyli 270 µs przy 500 kb/s.

b) Ok. 371 kb/s: przy 500 kb/s obciążenie 74,3% (powyżej typowej granicy projektowej ok. 50–70% — opóźnienia komunikatów o niskim priorytecie rosną), przy 250 kb/s — 149%, czyli niemożliwe.

c) Zmniejszyć częstotliwość mniej ważnych komunikatów, połączyć kilka sygnałów w jedną ramkę, podzielić sieć na dwie magistrale z bramą albo przejść na CAN FD (do 64 B danych i szybsza faza danych) lub Ethernet w architekturze strefowej.
</details>

## 24. Fotowoltaika z magazynem energii w domu

**Moduły:** [32](modules/32-fotowoltaika-i-magazyny-energii/), [15](modules/15-energoelektronika-zasilanie/), [01](modules/01-teoria-obwodow/)

Instalacja 6 kWp daje ok. 1000 kWh/kWp rocznie; dom zużywa 4500 kWh. Bez magazynu bezpośrednio zużywa się 30% produkcji. Dodano magazyn 10 kWh (DoD 90%, sprawność cyklu 92%), który wykonuje ok. 200 pełnych cykli równoważnych rocznie.

a) Oblicz autokonsumpcję i samowystarczalność z magazynem. b) Jaki prąd płynie z falownika 6 kW jednofazowego i trójfazowego? c) Po ilu latach magazyn osiągnie 6000 cykli i co wtedy ograniczy jego życie?

<details>
<summary>Rozwiązanie</summary>

a) Produkcja 6000 kWh, bez magazynu zużywa się 1800 kWh. Magazyn przesuwa ok. $200\cdot 9\cdot 0\text{,}92 \approx 1656$ kWh. Autokonsumpcja $(1800 + 1656)/6000 \approx 58\%$, samowystarczalność $3456/4500 \approx 77\%$ (w praktyce mniej — zimą produkcja nie wystarcza, by magazyn się zapełniał, a latem jest za mały na nadwyżki).

b) Jednofazowo 6000/230 ≈ 26,1 A; trójfazowo $6000/(\sqrt3\cdot 400) \approx 8\text{,}7$ A na fazę.

c) Po ok. 30 latach — wcześniej o życiu ogniw zdecyduje starzenie kalendarzowe (zwykle 10–20 lat), zależne od temperatury i średniego stanu naładowania.
</details>

## 25. Niezawodność sterownika z redundancją

**Moduły:** [33](modules/33-testowanie-i-niezawodnosc/), [31](modules/31-elektronika-samochodowa/)

Kanał sterownika ma intensywności uszkodzeń: mikrokontroler 50 FIT, przetwornica 120 FIT, kondensatory elektrolityczne 200 FIT, złącza 30 FIT, pozostałe elementy 100 FIT.

a) Oblicz MTBF kanału i prawdopodobieństwo przetrwania 10 lat pracy ciągłej. b) Jak zmienia się to dla dwóch kanałów równoległych (wystarczy jeden sprawny)? c) Uwzględnij 5% uszkodzeń o wspólnej przyczynie (model β).

<details>
<summary>Rozwiązanie</summary>

a) $\lambda$ = 500 FIT = $5\cdot 10^{-7}$ 1/h, MTBF = $2\cdot 10^6$ h (ok. 228 lat — to nie jest czas życia, tylko odwrotność intensywności w okresie uszkodzeń losowych); $R(87\,600\,\text{h}) = e^{-0\text{,}0438} \approx 0\text{,}9571$.

b) $1 - (1 - 0\text{,}9571)^2 \approx 0\text{,}99816$ — prawdopodobieństwo awarii spada z 4,3% do 0,18%.

c) $R = e^{-\beta\lambda t}\left[1 - (1 - e^{-(1 - \beta)\lambda t})^2\right] \approx 0\text{,}99615$ — wspólne przyczyny (zasilanie, temperatura, błąd projektowy) podwajają ryzyko awarii; dlatego w systemach bezpieczeństwa stosuje się różnorodność i rozdzielenie kanałów.
</details>

## 26. Bezpieczny rozruch i ochrona urządzenia

**Moduły:** [28](modules/28-bezpieczenstwo-i-kryptografia/), [26](modules/26-rtos-i-embedded-linux/)

Mikrokontroler przy każdym starcie sprawdza skrót SHA-256 obrazu programu 1 MiB i podpis ECDSA P-256 (ok. 30 ms). Urządzenie ma też PIN serwisowy.

a) Ile trwa liczenie skrótu przy 20 MB/s (programowo) i 100 MB/s (akcelerator)? b) Jakie jest prawdopodobieństwo odgadnięcia 4-cyfrowego PIN-u przy blokadzie po 10 próbach? Ile średnio trwa atak na PIN 6-cyfrowy przy jednej próbie na sekundę bez blokady? c) Ile trwałby atak siłowy na klucz 128-bitowy przy $10^{12}$ prób na sekundę?

<details>
<summary>Rozwiązanie</summary>

a) 52,4 ms i 10,5 ms; razem z weryfikacją podpisu rozruch wydłuża się o ok. 40–80 ms.

b) 10/10 000 = 0,1%; 6 cyfr bez blokady: średnio $5\cdot 10^5$ s ≈ 5,8 dnia — blokada i opóźnienia po błędnych próbach są konieczne.

c) Średnio $2^{127}/10^{12}$ s ≈ $5\text{,}4\cdot 10^{18}$ lat — klucz jest bezpieczny; atakuje się więc implementację (kanały boczne, wstrzykiwanie błędów, wyciek klucza), a nie samą kryptografię.
</details>

## 27. Sieć neuronowa na mikrokontrolerze

**Moduły:** [M11](masters/M11-akceleratory-ai-w-sprzecie/), [M10](masters/M10-mems-i-czujniki-inteligentne/), [09](modules/09-mikrokontrolery-embedded/)

Model rozpoznawania gestów z IMU ma 1 milion wag int8 i wymaga 50 milionów operacji MAC na wnioskowanie.

a) Ile trwa wnioskowanie na Cortex-M4 80 MHz, Cortex-M7 480 MHz (oba ok. 2 MAC na takt z SIMD) i NPU 0,5 TOPS wykorzystanej w 25%? b) Ile energii zużywa wnioskowanie na Cortex-M4 pobierającym 15 mW? c) Czy model zmieści się w pamięci i co ogranicza wydajność?

<details>
<summary>Rozwiązanie</summary>

a) M4: $50\cdot 10^6/(80\cdot 10^6\cdot 2) \approx 312$ ms; M7: ok. 52 ms; NPU: ok. 0,2 ms.

b) $15\,\text{mW}\cdot 0\text{,}312\,\text{s} \approx 4\text{,}7$ mJ — przy jednym wnioskowaniu na sekundę to średnio ok. 4,7 mW, więcej niż sam czujnik.

c) Wagi zajmują ok. 977 kB — muszą być we flash (pamięć RAM mikrokontrolera to zwykle kilkaset kB, potrzebna na aktywacje). Intensywność arytmetyczna ok. 100 operacji na bajt wag jest wysoka, więc na mikrokontrolerze ograniczeniem jest moc obliczeniowa, a przy NPU — szybkość odczytu wag z flash. Mniejszy model (lub kwantyzacja 4-bitowa i przycinanie) jest zwykle lepszym rozwiązaniem niż szybszy procesor.
</details>

## 28. Optyka w klastrze obliczeniowym

**Moduły:** [M12](masters/M12-fotonika-krzemowa/), [M11](masters/M11-akceleratory-ai-w-sprzecie/), [14](modules/14-sieci-telekomunikacyjne/)

Klaster ma 1024 akceleratory, każdy z łączem sieciowym 3,2 Tb/s. Łącza do przełączników są optyczne (moduły 1,6T-DR8, 500 m).

a) Ile modułów potrzeba po stronie akceleratorów? b) Ile mocy pobiera optyka (oba końce łącza) przy 15 pJ/bit (moduły z DSP) i 5 pJ/bit (optyka współpakowana)? c) Ułóż budżet strat łącza: dwa złącza po 0,5 dB, 0,5 km włókna po 0,4 dB/km, dwa połączenia spawane lub panelowe po 0,3 dB.

<details>
<summary>Rozwiązanie</summary>

a) $1024\cdot 3\text{,}2/1\text{,}6 = 2048$ modułów (i tyle samo portów po stronie przełączników).

b) $1024\cdot 3\text{,}2\cdot 10^{12}\cdot 2\cdot 15\cdot 10^{-12} \approx 98$ kW; przy 5 pJ/bit — ok. 33 kW. Różnica 65 kW to dodatkowo chłodzenie — dlatego energia na bit jest kluczowym parametrem.

c) $2\cdot 0\text{,}5 + 0\text{,}5\cdot 0\text{,}4 + 2\cdot 0\text{,}3 = 1\text{,}8$ dB — mało w porównaniu z typowym budżetem kilku dB; w łączach krótkich więcej zjadają kary od dyspersji, odbić i przesłuchów niż samo włókno.
</details>

## 29. CubeSat obserwacyjny: ile zdjęć dziennie?

**Moduły:** [M13](masters/M13-elektronika-kosmiczna/), [13](modules/13-telekomunikacja/), [27](modules/27-obraz-wideo-kompresja/)

Kamera 12 Mpx (4000 × 3000, 12 bitów na piksel) z kompresją 4:1. Satelita ma ok. 26 minut kontaktu dziennie ze stacją (80% czasu użyteczne).

a) Ile zajmuje zdjęcie? b) Ile zdjęć dziennie można pobrać łączem S 2 Mb/s, a ile łączem X 50 Mb/s? c) Co jeszcze ogranicza liczbę zdjęć?

<details>
<summary>Rozwiązanie</summary>

a) $4000\cdot 3000\cdot 12/8/4 = 4\text{,}5$ MB.

b) S: $2\cdot 10^6\cdot 1560\cdot 0\text{,}8/8 \approx 312$ MB → ok. 69 zdjęć; X: ok. 7,8 GB → ok. 1733 zdjęć.

c) Energia (kamera, komputer i nadajnik X pobierają kilka–kilkanaście W), pamięć pokładowa, czas przetwarzania i kompresji na pokładzie, orientacja satelity (nie można jednocześnie fotografować i celować anteną), liczba stacji naziemnych i przydział częstotliwości.
</details>

## 30. Tor odczytu kubitu nadprzewodzącego

**Moduły:** [M14](masters/M14-technika-kwantowa/), [12](modules/12-technika-wcz-rf/), [21](modules/21-procesy-losowe-szum/)

Odczyt kubitu odbywa się przy 7 GHz. Tor: kwantowo ograniczony wzmacniacz parametryczny (20 dB) przy 10 mK, potem wzmacniacz HEMT o temperaturze szumowej 2,5 K.

a) Ile wynosi granica kwantowa temperatury szumowej? b) Policz temperaturę szumową toru z JPA i bez niego. c) Odczyt z JPA trwa 300 ns. Ile musiałby trwać bez JPA przy tym samym SNR i jaki byłby błąd od relaksacji przy $T_1$ = 100 µs?

<details>
<summary>Rozwiązanie</summary>

a) $hf/(2k) \approx 168$ mK.

b) Z JPA: $0\text{,}168 + 2\text{,}5/100 \approx 0\text{,}193$ K; bez JPA: 2,5 K — ok. 13 razy więcej.

c) Czas pomiaru dla stałego SNR rośnie proporcjonalnie do temperatury szumowej: ok. 3,9 µs; błąd od relaksacji $\tau/(2T_1) \approx 1\text{,}9\%$ — za dużo dla korekcji błędów, stąd wzmacniacze parametryczne są koniecznością.
</details>

## 31. Radar samochodowy i transmisja listy obiektów

**Moduły:** [M07](masters/M07-radiolokacja-i-radionawigacja/), [31](modules/31-elektronika-samochodowa/)

Radar FMCW 77 GHz używa przemiatania 1 GHz i co 50 ms wysyła listę do 64 obiektów po 16 bajtów magistralą CAN FD (faza arbitrażu 500 kb/s, faza danych 2 Mb/s).

a) Jaka jest rozdzielczość odległości? b) Jaka przepływność jest potrzebna? c) Jaką część magistrali zajmie radar, jeśli ramka 64 B trwa ok. 367 µs?

<details>
<summary>Rozwiązanie</summary>

a) $c/(2B) = 15$ cm.

b) $64\cdot 16 = 1024$ B co 50 ms → ok. 164 kb/s — klasyczny CAN 500 kb/s byłby zajęty w ponad 1/3 przez sam radar (z narzutem ramek 8-bajtowych — więcej).

c) 16 ramek po 64 B: $16\cdot 367\,\mu\text{s}/50\,\text{ms} \approx 11\text{,}7\%$ — akceptowalne; przy kilku radarach i kamerach stosuje się Automotive Ethernet.
</details>

## 32. Orientacja satelity w cieniu Ziemi

**Moduły:** [M13](masters/M13-elektronika-kosmiczna/), [M10](masters/M10-mems-i-czujniki-inteligentne/), [M01](masters/M01-estymacja-detekcja-filtracja/)

W cieniu (35,6 min) satelita traci czujnik Słońca i propaguje orientację żyroskopem MEMS o błądzeniu kątowym 0,15 °/√h i niestabilności biasu 3 °/h.

a) Jaki błąd wnosi błądzenie kątowe? b) Jaki błąd daje niekompensowany bias 3 °/h, a jaki bias po kalibracji w filtrze Kalmana do 0,3 °/h? c) Co z tego wynika dla projektu ADCS?

<details>
<summary>Rozwiązanie</summary>

a) $0\text{,}15\cdot\sqrt{0\text{,}593} \approx 0\text{,}12°$.

b) $3\cdot 0\text{,}593 \approx 1\text{,}8°$; po kalibracji ok. 0,18°.

c) Dominuje bias, a nie szum — filtr Kalmana estymujący bias żyroskopu w nasłonecznieniu (z czujników Słońca i magnetometru) jest ważniejszy niż lepszy (droższy) żyroskop; dla dokładności ułamków stopnia w cieniu potrzebny jest gwiazdowy czujnik orientacji.
</details>

## 33. Bezprzewodowy holter EKG

**Moduły:** [M09](masters/M09-aparatura-biomedyczna/), [30](modules/30-sieci-przemyslowe-i-iot/), [25](modules/25-przetworniki-ac-ca-pll/)

Rejestrator EKG próbkuje 3 odprowadzenia z częstotliwością 250 Hz i rozdzielczością 12 bitów, przesyła dane przez BLE. Średni pobór: układ analogowy 0,3 mA, radio BLE 0,12 mA, mikrokontroler 0,05 mA.

a) Jaka przepływność jest potrzebna? b) Ile czasu wytrzyma bateria CR2032 (220 mAh), a ile akumulator 150 mAh? c) Jak wydłużyć czas pracy?

<details>
<summary>Rozwiązanie</summary>

a) $3\cdot 250\cdot 12 = 9$ kb/s — bez problemu mieści się w BLE (setki kb/s), ale ramki trzeba buforować i wysyłać paczkami.

b) Średni prąd 0,47 mA: CR2032 ok. 468 h (19,5 dnia, w praktyce mniej — bateria pastylkowa źle znosi impulsy prądu radia), akumulator 150 mAh — ok. 13 dni.

c) Zapisywać do pamięci flash i wysyłać rzadko większe porcje (radio pracuje krócej), kompresować bezstratnie (różnice próbek), wysyłać tylko zdarzenia wykryte na urządzeniu (QRS, arytmie), zmniejszyć prąd układu analogowego (nowoczesne AFE poniżej 0,1 mA na kanał).
</details>
