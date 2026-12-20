# L11 — FPGA: licznik, przycisk i nadajnik UART

> Laboratorium domowe · moduły [17 FPGA i HDL](../modules/17-fpga-hdl/) i [05 Technika cyfrowa](../modules/05-technika-cyfrowa/)

## Cel

Przejść pełny przepływ projektowy na tanim module FPGA: opis w Verilogu, symulacja z testbenchem, synteza, ograniczenia czasowe, programowanie i weryfikacja na sprzęcie — od migającej diody do nadajnika UART wysyłającego licznik naciśnięć przycisku.

## Potrzebne wyposażenie

- moduł FPGA z otwartymi narzędziami (np. z układem Lattice iCE40: Yosys + nextpnr + icestorm; albo Gowin z oficjalnym lub otwartym oprogramowaniem),
- przycisk, dioda LED, konwerter USB–UART (często jest na module),
- Icarus Verilog i GTKWave do symulacji.

## Przebieg

1. Licznik 24–26-bitowy z wyjściem najstarszego bitu na diodę: oblicz potrzebną długość dla częstotliwości zegara modułu, zasymuluj (z krótszym licznikiem!), zaprogramuj.
2. Przycisk: synchronizator z dwóch przerzutników i filtr drgań styków (stan musi być stabilny przez 10 ms). Zlicz naciśnięcia.
3. Nadajnik UART 115 200 b/s (8N1): automat stanów z licznikiem dzielnika, testbench sprawdzający ramkę bit po bicie.
4. Wysyłaj wartość licznika naciśnięć jako tekst po każdej zmianie; odbierz ją w terminalu na komputerze.
5. Przejrzyj raport czasowy: maksymalną częstotliwość i ścieżkę krytyczną; dodaj ograniczenie zegara w pliku ograniczeń.

## Czego się spodziewać

```python
# FPGA: licznik, dzielnik zegara i nadajnik UART na tanim module (np. z układem Lattice iCE40 lub Gowin, zegar 12/27 MHz)
for fclk in (12e6, 27e6, 50e6):
    bity = 0
    while 2**bity < fclk: bity += 1
    print(f"zegar {fclk/1e6:4.0f} MHz: licznik do 1 s potrzebuje {bity} bitów; dioda migająca 1 Hz: przełączanie co {int(fclk/2)} taktów")
# Dzielnik szybkości UART i błąd częstotliwości
for fclk in (12e6, 27e6):
    for baud in (9600, 115200, 1_000_000):
        n = round(fclk/baud)
        err = (fclk/n - baud)/baud*100
        print(f"zegar {fclk/1e6:2.0f} MHz, {baud:7d} b/s: dzielnik {n:5d}, błąd {err:+.3f} % "
              f"{'(OK)' if abs(err) < 2 else '(za duży)'}")
# Antydrgania przycisku: 10 ms przy 12 MHz
print(f"filtr drgań styków 10 ms przy 12 MHz: licznik do {int(12e6*0.01)} ({int(12e6*0.01).bit_length()} bitów)")
```

Przy zegarze 12 MHz licznik do 1 s ma 24 bity, przy 27 MHz — 25, przy 50 MHz — 26. Dzielnik UART dla 115 200 b/s to 104 przy 12 MHz i 234 przy 27 MHz, z błędem szybkości ok. 0,16% — znacznie poniżej dopuszczalnych ok. 2%. Filtr drgań 10 ms przy 12 MHz wymaga licznika do 120 000 (17 bitów).

## Pytania kontrolne

1. Dlaczego sygnału z przycisku nie wolno używać bezpośrednio w logice synchronicznej?
2. Dlaczego w symulacji używa się krótszego licznika niż w sprzęcie?
3. Ile wynosi maksymalny dopuszczalny błąd szybkości UART i od czego zależy?
4. Co oznacza ujemny zapas (slack) w raporcie czasowym?

<details>
<summary>Odpowiedzi</summary>

1. Jest asynchroniczny względem zegara — może zmienić się w oknie setup/hold i wprowadzić przerzutnik w stan metastabilny; dodatkowo drgania styków dają wiele zboczy
2. Symulacja 12 milionów taktów na sekundę czasu rzeczywistego trwałaby długo; parametr długości licznika pozwala sprawdzić logikę w krótkim czasie
3. Ok. 2–5% łącznie po obu stronach; przy próbkowaniu w środku bitu błąd skumulowany do ostatniego bitu ramki (ok. 10 bitów) nie może przekroczyć ok. połowy bitu, a trzeba zostawić zapas na zbocza i niedokładność próbkowania
4. Najdłuższa ścieżka nie mieści się w okresie zegara — projekt może działać niepoprawnie; trzeba obniżyć częstotliwość, dodać potokowanie lub zoptymalizować logikę
</details>

## Powiązane tematy

- [17.03](../modules/17-fpga-hdl/03-symulacja-i-testbench.md) Symulacja i testbenche
- [17.05](../modules/17-fpga-hdl/05-analiza-czasowa.md) Analiza czasowa i potokowanie
- [17.06](../modules/17-fpga-hdl/06-domeny-zegarowe-cdc.md) Domeny zegarowe i reset
- [17.07](../modules/17-fpga-hdl/07-interfejsy-uart-spi-vga.md) Interfejsy: UART, SPI, VGA
