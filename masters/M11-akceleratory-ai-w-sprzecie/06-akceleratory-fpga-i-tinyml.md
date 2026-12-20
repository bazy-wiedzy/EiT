# M11.06 — Akceleratory na FPGA i TinyML

> ścieżka magisterska (II stopień)

## Po co to jest

Nie każda aplikacja AI działa w centrum danych. Kamera przemysłowa, czujnik drgań, słuchawka z wykrywaniem słów kluczowych czy dron potrzebują wnioskowania lokalnie — z małym opóźnieniem, w budżecie miliwatów lub watów. Układy FPGA pozwalają zbudować akcelerator dopasowany do konkretnej sieci (z niestandardową precyzją i potokiem warstw), a mikrokontrolery z rozszerzeniami DSP i małymi jednostkami NPU uruchamiają sieci na bateriach (TinyML). Ten temat pokazuje, jak dobiera się równoległość i jak szacuje się czas wnioskowania na tych platformach.

## Teoria w pigułce

### FPGA

- Zasoby: bloki **DSP** (mnożarka z akumulatorem, np. 18×27 bitów — jedna lub dwie MAC INT8 na takt, w nowszych rodzinach więcej), **BRAM/URAM** (pamięć na wagi i aktywacje), LUT (logika, mnożarki o bardzo małej precyzji — 1–4 bity), sieć połączeń; zegary typowo 200–500 MHz.
- **Architektury**:
  - **potokowa (dataflow)** — każda warstwa ma własny moduł, warstwy połączone strumieniami FIFO; wszystkie wagi na układzie, bardzo małe opóźnienie i duża przepustowość dla małych sieci; równoległość każdego modułu (np. PE × SIMD w FINN) dobiera się tak, by etapy miały podobną przepustowość — najwolniejszy etap wyznacza tempo (*initiation interval*);
  - **wspólny procesor macierzowy** (overlay) — jedna tablica MAC i bufory, warstwy wykonywane kolejno z instrukcji; elastyczny (różne sieci bez resyntezy), wagi w DRAM.
- **Narzędzia**: HLS (C++ → RTL: Vitis HLS, Intel HLS), FINN (sieci skwantyzowane do kilku bitów), hls4ml (sieci dla fizyki wysokich energii z opóźnieniami w ns–µs), Vitis AI / OpenVINO (gotowe procesory DPU).
- Zalety: deterministyczne opóźnienie, niestandardowa precyzja, integracja z interfejsami (kamery, ADC — [17](../../modules/17-fpga-hdl/)). Wady: niższy zegar i gęstość niż ASIC, długie czasy syntezy, trudniejsze programowanie.

### TinyML

- **Mikrokontrolery** Cortex-M z instrukcjami SIMD/DSP (M4, M7: operacje na parach 16-bitowych), Cortex-M55/M85 z rozszerzeniem wektorowym **Helium (MVE)**, małe jednostki NPU (np. Ethos-U55/U65 — 32–256 MAC na takt) i układy z akceleratorami w czujnikach.
- **Oprogramowanie**: TensorFlow Lite for Microcontrollers (interpreter bez dynamicznej alokacji, arena pamięci), **CMSIS-NN** (zoptymalizowane jądra INT8/INT16), kompilatory sieci (TVM, kompilator Vela dla Ethos-U), narzędzia producentów (STM32Cube.AI, eIQ).
- **Ograniczenia**: RAM (dziesiątki–setki kB na aktywacje — szczytowe zużycie pamięci przez warstwę decyduje), flash na wagi (setki kB – kilka MB), energia (wnioskowanie w miliwatach przez milisekundy, reszta czasu w uśpieniu — [M10.08](../M10-mems-i-czujniki-inteligentne/08-czujniki-inteligentne-i-tinyml.md)).
- Typowe zadania: wykrywanie słów kluczowych, klasyfikacja drgań i anomalii, gesty z IMU, proste widzenie (wykrywanie osoby).

### Szacowanie czasu

$t \approx \text{MAC}/(f\cdot\text{MAC na takt}\cdot\text{wykorzystanie})$ plus narzut warstw nieobliczeniowych i transferów; na MCU wykorzystanie jądra splotu to zwykle kilkadziesiąt procent teoretycznej przepustowości SIMD.

## Przykład rozwiązany

Sieć splotowa do klasyfikacji obrazów 32 × 32 (4 sploty 3×3 i warstwa FC, łącznie ok. 24,5 mln MAC) na FPGA z budżetem 1024 MAC na takt przy 200 MHz. Potok z równoległością (potęgi dwójki) przydzielaną najwolniejszym etapom:

| Warstwa | MAC | Równoległość | Takty na obraz |
|---|---|---|---|
| conv1 3×3, 32×32×3 → 32 | 0,88 M | 32 | 27 648 |
| conv2 3×3, 32×32×32 → 32 | 9,44 M | 512 | 18 432 |
| conv3 3×3, 16×16×32 → 64 | 4,72 M | 128 | 36 864 |
| conv4 3×3, 16×16×64 → 64 | 9,44 M | 256 | 36 864 |
| FC 4096 → 10 | 0,04 M | 2 | 20 480 |

Najwolniejszy etap: 36 864 takty → 5425 obrazów/s, opóźnienie ok. 0,70 ms, wykorzystanie MAC 72% (ograniczenie do potęg dwójki nie pozwala idealnie wyrównać etapów). Wspólna tablica 32 × 32 wykonująca warstwy po kolei ma wykorzystanie 9,4% w conv1 (tylko 3 kanały wejściowe) i 31,2% w FC (10 wyjść), a 100% w pozostałych — razem 32 384 takty, 6176 obrazów/s. Żadna architektura nie wygrywa zawsze: potok trzyma wszystkie wagi na układzie i przetwarza strumień, tablica wspólna lepiej wykorzystuje zasoby przy nierównych warstwach i obsługuje różne sieci.

TinyML: sieć do słów kluczowych (DS-CNN, ok. 2,7 mln MAC) — Cortex-M4 80 MHz (ok. 0,5 MAC/takt) 67,50 ms; Cortex-M7 480 MHz (ok. 1 MAC/takt) 5,62 ms; Cortex-M55 z Ethos-U55 (128 MAC/takt, 60% wykorzystania, 250 MHz) 0,14 ms.

## Typowe pułapki

- **Niezrównoważony potok** — jeden wolny etap marnuje zasoby wszystkich pozostałych.
- **Wagi nie mieszczą się w BRAM** — potok bez wag na układzie traci główną zaletę; trzeba zmniejszyć precyzję lub zmienić architekturę.
- **Szczytowe zużycie RAM aktywacji na MCU** — model mieszczący się we flash może nie zmieścić się w arenie RAM; liczy się największa para wejście/wyjście warstwy.
- **Operacje nieobsługiwane przez NPU** — wykonane na CPU niweczą przyspieszenie; sprawdza się raport kompilatora.
- **Pomijanie przetwarzania wstępnego** (np. MFCC dla dźwięku) — bywa porównywalne z samą siecią.

## Ćwiczenie komputerowe

Przydział równoległości w potokowym akceleratorze na FPGA, porównanie z wspólną tablicą MAC i czas wnioskowania sieci na mikrokontrolerach:

```python
import numpy as np

# Akcelerator potokowy (styl FINN): każda warstwa ma własny moduł z PE×SIMD równoległymi MAC na takt
warstwy = [("conv1 3×3, 32×32×3→32", 32*32*32*3*9), ("conv2 3×3, 32×32×32→32", 32*32*32*32*9),
           ("conv3 3×3, 16×16×32→64", 16*16*64*32*9), ("conv4 3×3, 16×16×64→64", 16*16*64*64*9),
           ("fc 4096→10", 4096*10)]
f_clk, budzet = 200e6, 1024                                # takt 200 MHz, budżet 1024 MAC/takt (DSP + LUT)
def rozdziel(budzet):
    """Przydział równoległości (potęgi 2): zaczynając od 1, podwajaj najwolniejszy etap, dopóki starcza budżetu."""
    mac = np.array([m for _, m in warstwy], float)
    p = np.ones(len(mac))
    while True:
        i = np.argmax(mac/p)
        if p.sum() + p[i] > budzet:
            return p
        p[i] *= 2
p = rozdziel(budzet)
cykle = np.array([m for _, m in warstwy])/p
for (n, m), pi, c in zip(warstwy, p, cykle):
    print(f"{n:26s}: {m/1e6:6.2f} M MAC, równoległość {int(pi):4d} MAC/takt, {c:8.0f} taktów na obraz")
ii = cykle.max()
print(f"etap najwolniejszy: {ii:.0f} taktów -> przepustowość {f_clk/ii:.0f} obrazów/s, "
      f"opóźnienie ok. {cykle.sum()/f_clk*1e3:.2f} ms, wykorzystanie MAC {sum(m for _, m in warstwy)/(p.sum()*ii)*100:.0f} %")
# Ta sama sieć na jednym wspólnym module: tablica 32×32 (kanały wejściowe × wyjściowe), warstwa po warstwie
ksztalty = [(3, 32), (32, 32), (32, 64), (64, 64), (4096, 10)]   # (Cin lub wejścia, Cout lub wyjścia)
c_wsp = 0
for (n, m), (ci, co) in zip(warstwy, ksztalty):
    u = (ci/(np.ceil(ci/32)*32))*(co/(np.ceil(co/32)*32))  # niedopełnienie tablicy przy małej liczbie kanałów
    c_wsp += m/(1024*u)
    print(f"  wspólna tablica 32×32, {n:26s}: wykorzystanie {u*100:5.1f} %")
print(f"jeden wspólny moduł 1024 MAC: {c_wsp:.0f} taktów na obraz -> {f_clk/c_wsp:.0f} obrazów/s (bez potokowania)")

# TinyML: sieć do rozpoznawania słów kluczowych (DS-CNN, ok. 2,7 M MAC) na mikrokontrolerach
mac_kws = 2.7e6
for nazwa, f, mac_takt in [("Cortex-M4 80 MHz (CMSIS-NN, ok. 0,5 MAC/takt INT8)", 80e6, 0.5),
                           ("Cortex-M7 480 MHz (ok. 1 MAC/takt)", 480e6, 1.0),
                           ("Cortex-M55 + Ethos-U55 (128 MAC/takt, 250 MHz)", 250e6, 128*0.6)]:
    t = mac_kws/(f*mac_takt)
    print(f"{nazwa:52s}: {t*1e3:7.2f} ms na wnioskowanie")
```

Rozszerzenia: dodaj ograniczenie BRAM (wagi INT8 na układzie, np. 4 Mb) i zobacz, które warstwy trzeba przenieść do DRAM; zamień ograniczenie potęg dwójki na dowolne dzielniki wymiarów warstw i porównaj wykorzystanie; uruchom mały model w TensorFlow Lite Micro na płytce z Cortex-M i zmierz czas licznikiem DWT.

## Zadania

1. Układ FPGA ma 900 bloków DSP po 2 MAC INT8 na takt przy 300 MHz. Jaka jest szczytowa wydajność?
2. Potok trzech etapów ma 10 000, 40 000 i 15 000 taktów na obraz. Jaka jest przepustowość przy 250 MHz i który etap trzeba przyspieszyć?
3. Dlaczego pierwsza warstwa splotowa (3 kanały wejściowe) słabo wykorzystuje tablicę MAC zorganizowaną po kanałach?
4. Sieć ma 500 tys. wag INT8 i największą parę aktywacji 120 kB. Czy zmieści się na MCU z 1 MB flash i 256 kB RAM?
5. Kiedy wybrać FPGA zamiast GPU lub NPU do wnioskowania?

<details>
<summary>Odpowiedzi</summary>

1. $900\cdot 2\cdot 2\cdot 300\cdot 10^6 \approx 1\text{,}08$ TOPS
2. Etap 40 000 taktów wyznacza tempo: $250\cdot 10^6/40\,000 = 6250$ obrazów/s; trzeba zwiększyć jego równoległość (np. podwoić — wtedy najwolniejszy będzie etap 20 000 lub 15 000)
3. Tablica przetwarza równolegle np. 32 kanały wejściowe; przy 3 kanałach wykorzystuje się 3/32 jej szerokości — stąd osobne traktowanie pierwszej warstwy (np. rozwinięcie jądra 3×3 w wymiar kanałów)
4. Tak: wagi 500 kB < 1 MB flash, a 120 kB aktywacji plus bufory i stos zwykle mieszczą się w 256 kB RAM (trzeba sprawdzić arenę i pozostałe potrzeby programu)
5. Gdy potrzebne jest deterministyczne, bardzo małe opóźnienie, niestandardowa precyzja lub ścisła integracja z interfejsami (strumień z kamery, ADC), w średnich wolumenach, gdzie ASIC się nie opłaca; GPU i NPU wygrywają gęstością obliczeń i oprogramowaniem dla dużych, zmiennych modeli
</details>

## Źródła

- [V. Sze i in. — Efficient Processing of DNNs (arXiv)](https://arxiv.org/abs/1703.09039) — platformy FPGA i wbudowane
- [TensorFlow Lite for Microcontrollers (GitHub)](https://github.com/tensorflow/tflite-micro)
- [CMSIS-NN (GitHub)](https://github.com/ARM-software/CMSIS-NN)
- [17 FPGA i HDL](../../modules/17-fpga-hdl/) i [M10.08 Czujniki inteligentne i TinyML](../M10-mems-i-czujniki-inteligentne/08-czujniki-inteligentne-i-tinyml.md)
