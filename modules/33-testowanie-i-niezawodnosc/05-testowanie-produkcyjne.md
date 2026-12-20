# 33.05 — Testowanie produkcyjne: AOI, ICT, test funkcjonalny, uzysk

## Po co to jest

Nawet idealny projekt w produkcji seryjnej daje płytki z wadami: zimne luty, mostki, brakujące lub odwrócone elementy, uszkodzone układy. Zadaniem testów produkcyjnych jest wyłapać je jak najwcześniej i najtaniej, zanim trafią do klienta. Ten temat pokazuje metody testowania zmontowanych płytek, uczy liczyć uzysk, wskaźniki jakości i wadliwość po teście oraz dobierać strategię testów do wolumenu produkcji.

## Teoria w pigułce

### Metody

| Metoda | Co wykrywa | Czego nie wykrywa | Uwagi |
|---|---|---|---|
| **SPI** (inspekcja pasty) | ilość i położenie pasty przed montażem | — | najwcześniejsza i najtańsza kontrola |
| **AOI** (inspekcja optyczna) | brak, przesunięcie, polaryzacja elementów, mostki, kształt menisków | luty pod obudowami (BGA, QFN), wady elektryczne | po lutowaniu, szybka |
| **AXI** (rentgen) | luty BGA/QFN, pustki, mostki pod obudowami | wartości elementów | droga, wolniejsza |
| **ICT** (test w obwodzie, łoże igłowe) | zwarcia, przerwy, wartości R/C/L, diody, obecność i orientacja | funkcję przy pełnej szybkości | przyrząd na zamówienie (tysiące–dziesiątki tysięcy zł), test w sekundach |
| **Latające sondy** (*flying probe*) | jak ICT, bez przyrządu | — | minuty na płytkę, opłacalne przy małych seriach |
| **Boundary scan** (JTAG) | połączenia układów z JTAG, także pod BGA | elementy bez JTAG (częściowo przez sąsiadów) | bez dostępu fizycznego, [06](06-projektowanie-pod-testowalnosc.md) |
| **Test funkcjonalny** (FCT) | czy urządzenie działa zgodnie ze specyfikacją | dokładnej lokalizacji wady | wymaga oprogramowania testowego i przyrządów |

Uzupełniają je programowanie układów, kalibracja, testy końcowe (hi-pot — próba izolacji, EMC wyrywkowo) i wygrzewanie ([08](08-kwalifikacja-spc-i-wygrzewanie.md)).

### Uzysk i wskaźniki

- Przy losowych defektach (rozkład Poissona) z średnią $D$ defektów na płytkę: **uzysk pierwszego przejścia** $Y = e^{-D}$; $D = \sum$ (liczba możliwości × prawdopodobieństwo defektu).
- **DPMO** — defekty na milion możliwości (połączeń, elementów); dobre linie SMT osiągają pojedyncze–kilkadziesiąt ppm na połączenie.
- **Pokrycie testu** (*fault coverage*) $FC$ — odsetek możliwych defektów wykrywanych przez test.
- **Wadliwość po teście** (model Williamsa–Browna): $DL = 1 - Y^{1 - FC}$ — nawet przy dobrym teście przy słabym uzysku do klienta trafia wiele wad.
- Testy w kolejności: każdy wykrywa część pozostałych defektów; kolejność od najtańszego i najwcześniejszego.
- **Reguła dziesiątek**: koszt wykrycia i usunięcia defektu rośnie mniej więcej dziesięciokrotnie na każdym kolejnym etapie (płytka → urządzenie → klient).

### Projektowanie pod produkcję i test (DFM/DFT na poziomie płytki)

Punkty testowe na każdej sieci (średnica ≥ 0,8–1 mm, raster, jedna strona płytki), znaczniki optyczne (fiducials), dostęp do programowania (złącze lub pady), zasilanie testowe, możliwość odłączenia oscylatorów i resetu, wyprowadzenie JTAG, unikanie elementów bez możliwości inspekcji w miejscach krytycznych ([16.08](../16-pcb-emc-konstrukcja/08-produkcja-montaz-uruchamianie.md)).

### Automatyzacja testów funkcjonalnych

Stanowisko: komputer z oprogramowaniem (Python, LabVIEW, TestStand), przyrządy przez SCPI/VISA ([moduł 08](../08-miernictwo/)), przyrząd mocujący z igłami, sekwencja testów z granicami, zapis wyników z numerem seryjnym (śledzenie), statystyka (pierwszy uzysk, rozkłady parametrów — [08](08-kwalifikacja-spc-i-wygrzewanie.md)).

## Przykład rozwiązany

Płytka: 2400 połączeń lutowanych (20 ppm), 450 elementów (50 ppm błędów montażu), płytka PCB (500 ppm): średnio 0,071 defektu na płytkę → uzysk pierwszego przejścia 93,1%, DPMO = 24,9.

Wadliwość u klienta w funkcji pokrycia testu (Williams–Brown): bez testu 68 538 ppm, 70% — 21 075 ppm, 90% — 7075 ppm, 95% — 3544 ppm, 99% — 710 ppm.

Sekwencja testów (AOI 80%, ICT 85% pozostałych, test funkcjonalny 60% pozostałych): po AOI 14 100 ppm wadliwych, po ICT 2128 ppm, po teście funkcjonalnym 852 ppm.

Wybór metody: ICT (przyrząd 60 000 zł, 30 s na płytkę) czy latające sondy (4 min), przy koszcie testera 2 zł/min. Dla 500 płytek: ICT 60 500 zł, latające sondy 4000 zł; dla 5000: 65 000 zł i 40 000 zł; dla 50 000: 110 000 zł i 400 000 zł. Próg opłacalności ICT — ok. 8571 płytek.

## Typowe pułapki

- **Brak punktów testowych** — po zaprojektowaniu płytki dodanie ICT jest niemożliwe lub wymaga nowej wersji.
- **Test funkcjonalny „czy się zapala”** — niskie pokrycie, wady parametryczne (np. zły rezystor w torze pomiarowym) przechodzą.
- **Granice testu ustawione „na oko”** — za szerokie przepuszczają wady, za wąskie odrzucają dobre płytki; granice z rozkładu parametrów i specyfikacji.
- **Brak zapisu wyników z numerami seryjnymi** — przy reklamacji nie da się sprawdzić, jak płytka przeszła test ani wykryć dryfu procesu.
- **Naprawa bez analizy przyczyn** — ta sama wada powtarza się w kolejnych partiach.

## Ćwiczenie komputerowe

Uzysk z modelu Poissona, DPMO, wadliwość po teście (Williams–Brown), sekwencja testów i wybór między ICT a latającymi sondami:

```python
import numpy as np

# Uzysk produkcji: defekty losowe (Poisson): Y = exp(−D), D = Σ możliwości × ppm
poz = {"połączenia lutowane": (2400, 20e-6), "elementy (zły, brak, odwrócony)": (450, 50e-6),
       "płytka PCB": (1, 500e-6)}
D = sum(n*p for n, p in poz.values())
Y = np.exp(-D)
print(f"średnia liczba defektów na płytkę {D:.3f} -> uzysk pierwszego przejścia {Y*100:.1f} %")
dpmo = D/sum(n for n, _ in poz.values())*1e6
print(f"DPMO (defekty na milion możliwości) = {dpmo:.1f}")
# Poziom defektów po teście (Williams–Brown): DL = 1 − Y^(1 − FC)
for FC in (0.0, 0.70, 0.90, 0.95, 0.99):
    DL = 1 - Y**(1 - FC)
    print(f"pokrycie testu {FC*100:3.0f} %: wadliwych płytek u klienta {DL*1e6:8.0f} ppm")
# Strategia: kilka testów w kolejności — każdy wykrywa część pozostałych defektów
etapy = [("AOI (inspekcja optyczna)", 0.80), ("ICT (test w obwodzie)", 0.85), ("test funkcjonalny", 0.60)]
D_left = D
for nazwa, cov in etapy:
    wykryte = D_left*cov
    D_left -= wykryte
    print(f"po etapie {nazwa:28s}: pozostało {D_left:.4f} defektu/płytkę -> {(1 - np.exp(-D_left))*1e6:7.0f} ppm wadliwych")
# Reguła dziesiątek: koszt wykrycia defektu rośnie ~10× na każdym etapie
koszt = {"AOI": 1, "ICT": 3, "test funkcjonalny": 10, "u klienta (reklamacja)": 100}
print("koszt względny wykrycia jednego defektu:", koszt)

# Wybór metody testu elektrycznego: ICT (igłowe łoże, przyrząd ok. 60 000 zł, 30 s) vs latające sondy (0 zł, 4 min)
for wolumen in (500, 5000, 50000):
    k_ict = 60000 + wolumen*0.5*2.0                        # 2 zł za minutę pracy testera
    k_fp = wolumen*4*2.0
    print(f"{wolumen:6d} płytek: ICT {k_ict:8.0f} zł, latające sondy {k_fp:8.0f} zł -> taniej: {'ICT' if k_ict < k_fp else 'latające sondy'}")
print(f"próg opłacalności ICT: {60000/((4 - 0.5)*2.0):.0f} płytek")
```

Rozszerzenia: dodaj koszt każdej metody testu i koszt reklamacji (np. 500 zł za płytkę u klienta) i znajdź strategię o najmniejszym koszcie całkowitym; zasymuluj Monte Carlo partię 1000 płytek z defektami losowymi i porównaj z modelem analitycznym; napisz szkielet sekwencji testu funkcjonalnego w Pythonie z granicami i zapisem wyników do CSV.

## Zadania

1. Płytka ma średnio 0,2 defektu. Ile wynosi uzysk pierwszego przejścia?
2. Uzysk 90%, pokrycie testu 95%. Ile ppm wadliwych płytek trafi do klienta?
3. Dlaczego test funkcjonalny zwykle ma mniejsze pokrycie defektów produkcyjnych niż ICT?
4. Przy jakim wolumenie opłaca się przyrząd ICT za 40 000 zł (test 20 s) zamiast latających sond (3 min), przy koszcie 1,5 zł/min?
5. Wymień trzy zasady projektowania płytki ułatwiające test.

<details>
<summary>Odpowiedzi</summary>

1. $e^{-0\text{,}2} \approx 81\text{,}9\%$
2. $1 - 0\text{,}9^{0\text{,}05} \approx 0\text{,}00525$ → ok. 5250 ppm
3. Sprawdza funkcje, a nie poszczególne elementy i połączenia; wiele defektów (np. brak kondensatora odsprzęgającego, rezystor o złej wartości w nieczułym miejscu, zwarcie nieużywanych pinów) nie wpływa na wynik testowanej funkcji w warunkach testu, a ujawnia się później
4. Różnica czasu 160 s = 2,67 min × 1,5 zł = 4 zł na płytkę; $40\,000/4 = 10\,000$ płytek
5. Punkty testowe na każdej sieci po jednej stronie płytki, znaczniki optyczne, wyprowadzenie JTAG i programowania, możliwość wyłączenia oscylatora/resetu, zachowanie odstępów dla igieł i inspekcji optycznej
</details>

## Źródła

- [TI SCTA028 — wprowadzenie do IEEE 1149.1 (PDF)](https://ti.com/lit/an/scta028/scta028.pdf) — miejsce boundary scan w strategii testów
- [NIST/SEMATECH e-Handbook — spis treści (statystyka procesu)](https://itl.nist.gov/div898/handbook/navi.htm)
- [16.08 Produkcja, montaż, uruchamianie](../16-pcb-emc-konstrukcja/08-produkcja-montaz-uruchamianie.md)
- [08 Miernictwo](../08-miernictwo/) — automatyzacja pomiarów
