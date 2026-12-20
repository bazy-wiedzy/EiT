# 27 — Przetwarzanie obrazu, wideo i kompresja

## Cel modułu

Rozumieć obraz i dźwięk jako sygnały do przetwarzania i kompresji: reprezentować kolor (YCbCr, gamma, podpróbkowanie chrominancji), filtrować obraz i wykrywać krawędzie, segmentować i mierzyć obiekty (progowanie, morfologia), znać zasadę kodowania transformatowego (DCT, JPEG), kodowania entropijnego (Huffman, kodowanie arytmetyczne, serie), kompresji wideo z kompensacją ruchu (H.264, HEVC, AV1) i kodeków audio (MDCT, przydział bitów, psychoakustyka) — oraz dostarczania mediów przez strumień transportowy MPEG-TS, DVB i strumieniowanie adaptacyjne. To odpowiednik przedmiotów specjalności multimedialnej i telewizyjnej.

## Wymagania wstępne

- [06 Sygnały i systemy](../06-sygnaly-i-systemy/) i [07 Cyfrowe przetwarzanie sygnałów](../07-cps-dsp/) — splot, FFT, filtry FIR, próbkowanie.
- [13.01 Teoria informacji](../13-telekomunikacja/01-teoria-informacji.md) — entropia.
- [19.02 Python naukowy](../19-programowanie/02-python-naukowy.md) — numpy, scipy.
- [24.02 Słuch i psychoakustyka](../24-elektroakustyka/02-sluch-i-psychoakustyka.md) — dla tematu 07.

## Tematy

| # | Temat | Czas (od zera / odświeżenie) |
|---|---|---|
| 01 | [Obraz cyfrowy, kolor i przestrzenie barw](01-obraz-cyfrowy-i-kolor.md) | 5 h / 2 h |
| 02 | [Filtracja obrazu: splot, wygładzanie, krawędzie](02-filtracja-obrazu.md) | 6 h / 2 h |
| 03 | [Segmentacja, morfologia i pomiary obiektów](03-segmentacja-i-morfologia.md) | 6 h / 2 h |
| 04 | [Transformaty i kompresja obrazu (DCT, JPEG)](04-transformaty-i-kompresja-obrazu.md) | 7 h / 2 h |
| 05 | [Kodowanie entropijne: Huffman, kodowanie arytmetyczne, serie](05-kodowanie-entropijne.md) | 5 h / 2 h |
| 06 | [Kompresja wideo: predykcja ruchu i kodeki](06-kompresja-wideo.md) | 7 h / 3 h |
| 07 | [Kodeki audio: MDCT, przydział bitów i psychoakustyka](07-kodeki-audio.md) | 6 h / 2 h |
| 08 | [Telewizja cyfrowa i strumieniowanie](08-telewizja-cyfrowa-i-strumieniowanie.md) | 5 h / 2 h |

## Test wejściowy (diagnoza)

Około 40 minut.

1. Ile wynosi entropia rzutu uczciwą monetą, a ile ośmiościenną kostką?
2. Jak działa filtr FIR i jak oblicza się splot dwóch ciągów?
3. Co pokazuje widmo amplitudowe sygnału i jak zmienia się po filtrze dolnoprzepustowym?
4. Co to jest częstotliwość Nyquista i co się dzieje z sygnałem powyżej niej przy próbkowaniu?
5. Ile bajtów zajmuje obraz 640 × 480 w odcieniach szarości po 8 bitów?
6. Co to jest efekt maskowania w słuchu?

<details>
<summary>Odpowiedzi</summary>

1. 1 bit i 3 bity
2. Wyjście to suma ważona bieżącej i poprzednich próbek wejścia; splot $y[n] = \sum_k h[k]x[n - k]$
3. Udział poszczególnych częstotliwości; po filtrze dolnoprzepustowym składowe powyżej częstotliwości granicznej są stłumione
4. Połowa częstotliwości próbkowania; składowe powyżej niej „składają się” do pasma podstawowego jako aliasy
5. $640\cdot 480 = 307\,200$ B (300 kB)
6. Głośny dźwięk czyni niesłyszalnymi cichsze dźwięki o zbliżonej częstotliwości (i występujące tuż przed/po nim)

**Ocena:** 1 — temat 05; 2–4 — tematy 01–02 i 04; 5 — 01; 6 — 07.
</details>

## Projekt modułowy: kamera z detekcją i transmisją obrazu

- [ ] **Akwizycja (tematy 01–02):** obrazy z kamery USB lub modułu kamery (Raspberry Pi); korekcja gamma i balansu bieli; odszumianie.
- [ ] **Analiza (temat 03):** liczenie i pomiar obiektów na scenie (np. elementy na płytce, monety, ziarna) z kalibracją skali; porównanie z pomiarem ręcznym.
- [ ] **Kompresja (tematy 04–05):** własny koder JPEG-podobny (DCT, kwantyzacja, zygzak, RLE, Huffman) z dekoderem; krzywa PSNR w funkcji b/piksel porównana z biblioteką (np. Pillow).
- [ ] **Wideo i transmisja (tematy 06, 08):** kodowanie sekwencji sprzętowym koderem H.264 (np. przez `ffmpeg`), pomiar przepływności przy różnych parametrach GOP; transmisja strumienia (UDP/SRT lub HLS) i pomiar opóźnienia od kamery do ekranu.
- [ ] **Raport:** jakość, przepływność i opóźnienie dla kilku konfiguracji.

## Sprawdzian końcowy modułu

- [ ] Przeliczam RGB ↔ YCbCr, dobieram podpróbkowanie chrominancji, rozumiem korekcję gamma.
- [ ] Projektuję filtry wygładzające i krawędziowe, wybieram między filtrami liniowymi a medianą.
- [ ] Segmentuję obraz (Otsu, korekcja tła, morfologia) i mierzę obiekty.
- [ ] Opisuję schemat JPEG, liczę stopień kompresji i PSNR, rozpoznaję artefakty.
- [ ] Konstruuję kod Huffmana, rozumiem kodowanie arytmetyczne, serie i granicę entropii.
- [ ] Wyjaśniam estymację i kompensację ruchu, typy klatek i strukturę GOP, dobieram kodek.
- [ ] Rozumiem MDCT, przydział bitów i rolę modelu psychoakustycznego w kodekach audio.
- [ ] Analizuję strumień MPEG-TS, znam systemy DVB i strumieniowanie adaptacyjne.

## Główne źródła modułu

| Źródło | Najlepsze do |
|---|---|
| [R. Szeliski — Computer Vision: Algorithms and Applications, wyd. 2 (darmowy PDF do użytku osobistego)](https://szeliski.org/Book) | Powstawanie obrazu, kolor, filtracja, segmentacja, ruch |
| [Stanford EE368 Digital Image Processing — materiały wykładowe](https://web.stanford.edu/class/ee368/handouts.html) | Przetwarzanie i kompresja obrazu, kodowanie wideo |
| [MIT 6.801 Machine Vision (2020)](https://ocw.mit.edu/courses/6-801-machine-vision-fall-2020) | Wizja maszynowa, obrazy binarne, pomiary |
| [ITU-T T.81 — specyfikacja JPEG (PDF)](https://www.w3.org/Graphics/JPEG/itu-t81.pdf) | JPEG od środka: DCT, kwantyzacja, Huffman |
| [D. J. C. MacKay — Information Theory, Inference, and Learning Algorithms](http://www.inference.phy.cam.ac.uk/mackay/itila/) | Kompresja danych i kodowanie entropijne |
| [ITU-T H.222.0 — systemy MPEG-2 (strumień transportowy)](https://www.itu.int/rec/T-REC-H.222.0/en) | MPEG-TS, PES, PSI, PCR |
| R. C. Gonzalez, R. E. Woods — *Digital Image Processing* (płatna) | Klasyczny podręcznik przetwarzania obrazu |
| I. E. Richardson — *The H.264 Advanced Video Compression Standard* (płatna) | Kompresja wideo w szczegółach |
