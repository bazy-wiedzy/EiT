# M12.07 — Łącza optyczne w centrach danych

> ścieżka magisterska (II stopień)

## Po co to jest

Największym rynkiem fotoniki krzemowej są dziś łącza w centrach danych, a zwłaszcza w klastrach AI, gdzie dziesiątki tysięcy akceleratorów wymieniają dane z przepływnościami terabitów na sekundę. Kable miedziane przy 200 Gb/s na tor sięgają już tylko metrów, a moc samej optyki w dużym klastrze liczy się w megawatach. Ten temat pokazuje architekturę transceiverów wtykowych, łącza liniowe bez DSP i optykę współpakowaną (CPO) oraz rachunek, który uzasadnia przejście od miedzi do światła coraz bliżej układu.

## Teoria w pigułce

### Architektura sieci

Sieci *leaf–spine* (Clos) w centrach danych; w klastrach AI oddzielne sieci: *scale-up* (akceleratory w obrębie szafy lub kilku szaf — bardzo duża przepływność, małe opóźnienie, dziś głównie miedź) i *scale-out* (między szafami — optyka). Przełączniki o pojemności 51,2 i 102,4 Tb/s z SerDes 112 i 224 Gb/s na tor.

### Transceivery wtykowe

- Formaty obudów QSFP-DD i OSFP; nazwy według liczby torów i zasięgu: **DR** (500 m, jednomodowe, równoległe włókna), **FR** (2 km, CWDM w jednym włóknie), **LR** (10 km), **SR** (wielomodowe, VCSEL, dziesiątki metrów).
- Standardy Ethernetu 800G i 1,6T z torami 200 Gb/s — IEEE P802.3dj; specyfikacje OIF i MSA dla interfejsów elektrycznych i modułów.
- Wewnątrz: DSP (retimer — wyrównanie kanału elektrycznego, FEC, PAM4), sterowniki, lasery (EML lub fotonika krzemowa z laserem CW), odbiorniki z TIA. Fotonika krzemowa dominuje w modułach DR jednomodowych.

### Łącza liniowe (LPO, LRO)

Moduły bez DSP (*linear pluggable optics*) — wyrównanie kanału wykonuje SerDes przełącznika; mniejsza moc i opóźnienie, kosztem trudniejszej interoperacyjności i krótszego zasięgu. Warianty pośrednie (*linear receive optics*) z DSP tylko po stronie nadawczej.

### Optyka współpakowana (CPO)

Silniki optyczne umieszczone na wspólnym podłożu z układem przełącznika lub akceleratora — ścieżka elektryczna skraca się z kilkudziesięciu centymetrów (płytka, złącze, moduł) do milimetrów, więc odpada DSP, a SerDes może być prostszy. Zwykle z laserem zewnętrznym ([06](06-lasery-integracja-i-budzet-lacza.md)). Wyzwania: niezawodność i serwisowalność (awaria optyki w obudowie przełącznika), montaż włókien, testowanie, chłodzenie, ekosystem. W 2026 roku pierwsze przełączniki z CPO są wdrażane w sieciach klastrów AI, a kolejnym krokiem są **optyczne I/O** bezpośrednio w akceleratorach (gęste WDM z mikropierścieniami, energia poniżej pJ/bit).

### Dlaczego optyka

Tłumienie kabla miedzianego rośnie z częstotliwością (efekt naskórkowy i straty dielektryczne), więc przy podwajaniu szybkości toru zasięg miedzi spada. Optyka ma straty praktycznie niezależne od przepływności w zakresie metrów–kilometrów; jej koszt to energia konwersji i cena modułów — stąd nacisk na pJ/bit.

## Przykład rozwiązany

Przepływność na linii (z narzutem FEC):

| Moduł | Tory × szybkość × bity | Przepływność |
|---|---|---|
| 400G-DR4 | 4 × 53,12 GBd × 2 b | 425 Gb/s |
| 800G-DR8 | 8 × 53,12 GBd × 2 b | 850 Gb/s |
| 800G-DR4 | 4 × 106,25 GBd × 2 b | 850 Gb/s |
| 1.6T-DR8 | 8 × 106,25 GBd × 2 b | 1700 Gb/s |
| 3.2T-DR8 (kolejna generacja) | 8 × 212,5 GBd × 2 b | 3400 Gb/s |

Moc optyki przełącznika 102,4 Tb/s: wtyczki z DSP (15 pJ/bit) — 1536 W, wtyczki liniowe (8 pJ/bit) — 819 W, CPO (5 pJ/bit) — 512 W, przyszłe optyczne I/O (1 pJ/bit) — 102 W.

Klaster 100 000 akceleratorów po 6,4 Tb/s (licząc oba końce łącza): przy 15 pJ/bit optyka pobiera ok. 19,2 MW, przy 5 pJ/bit — 6,4 MW.

Zasięg kabla miedzianego (założenia orientacyjne: budżet strat kanału 30 dB, z czego 16 dB zużywają ścieżki i złącza, tłumienie kabla 4 dB/m przy 26,6 GHz i 7 dB/m przy 53 GHz): przy 112 Gb/s PAM4 na tor ok. 3,5 m, przy 224 Gb/s — ok. 2,0 m. Dłuższe połączenia wymagają aktywnych kabli lub optyki.

## Typowe pułapki

- **Porównanie pJ/bit z różnych zakresów** — niektóre dane obejmują tylko moduł, inne SerDes, laser zewnętrzny i chłodzenie.
- **Mylenie przepływności na linii z przepływnością danych** — narzut FEC i kodowania to kilka procent.
- **Ignorowanie serwisowalności CPO** — wymiana uszkodzonego modułu wtykowego trwa minuty; uszkodzona optyka współpakowana może wymagać wymiany całego przełącznika (stąd lasery zewnętrzne i redundancja).
- **Przekonanie, że optyka wyprze miedź wszędzie** — w obrębie szafy miedź wciąż wygrywa ceną i niezawodnością, dopóki pozwala na to zasięg.

## Ćwiczenie komputerowe

Przepływności transceiverów, moc optyki przełącznika i klastra przy różnych technologiach oraz zasięg kabla miedzianego:

```python
import numpy as np

# Transceivery w centrach danych: przepływność = liczba torów × szybkość symboli × bity na symbol (po narzucie FEC)
for nazwa, tory, gbd, bity in [("400G-DR4", 4, 53.125, 2), ("800G-DR8", 8, 53.125, 2), ("800G-DR4", 4, 106.25, 2),
                               ("1.6T-DR8", 8, 106.25, 2), ("3.2T-DR8 (kolejna generacja)", 8, 212.5, 2)]:
    surowa = tory*gbd*bity
    print(f"{nazwa:28s}: {tory} tory × {gbd:6.2f} GBd × {bity} b = {surowa:6.0f} Gb/s na linii (z narzutem FEC)")
# Przełącznik 102,4 Tb/s: moc optyki przy różnych technologiach
B = 102.4e12
for nazwa, pJ in [("wtyczki z DSP", 15.0), ("wtyczki liniowe (LPO, bez DSP)", 8.0), ("optyka współpakowana (CPO)", 5.0),
                  ("przyszłe CPO / optyczne I/O", 1.0)]:
    print(f"{nazwa:32s}: {pJ:4.1f} pJ/bit -> {B*pJ*1e-12:6.0f} W na przełącznik 102,4 Tb/s")
# Klaster: 100 000 akceleratorów, każdy z 8 × 800G łącz (6,4 Tb/s), dwa końce łącza
N, bw = 100_000, 6.4e12
for pJ in (15.0, 5.0):
    P = N*bw*pJ*1e-12*2
    print(f"klaster {N} akceleratorów, {pJ} pJ/bit na końcu łącza: optyka ok. {P/1e6:.1f} MW")
# Zasięg kabla miedzianego (założenia orientacyjne): budżet strat kanału SerDes 30 dB, z czego ok. 16 dB zużywają
# ścieżki PCB i złącza po obu stronach; tłumienie kabla twinax ok. 4 dB/m przy 26,6 GHz i 7 dB/m przy 53 GHz
for nazwa, dBm_ in [("112 Gb/s PAM4 na tor (Nyquist 26,6 GHz)", 4.0), ("224 Gb/s PAM4 na tor (Nyquist 53 GHz)", 7.0)]:
    print(f"{nazwa}: zasięg kabla miedzianego ok. {(30 - 16)/dBm_:.1f} m — dalej potrzebna optyka")
```

Rozszerzenia: policz koszt energii optyki klastra w ciągu roku przy cenie 0,1 USD/kWh i PUE 1,3; dodaj tłumienie kabla proporcjonalne do $\sqrt f$ (naskórkowość) i $f$ (dielektryk) i wyznacz zasięg dla 448 Gb/s na tor; porównaj gęstość brzegową (Tb/s na mm krawędzi układu) SerDes elektrycznych i optycznych I/O z WDM.

## Zadania

1. Moduł 1,6T-DR8 pobiera 25 W. Ile to pJ/bit (przepływność danych 1,6 Tb/s)?
2. Dlaczego zasięg miedzi maleje przy przejściu ze 112 na 224 Gb/s na tor?
3. Czym różni się moduł liniowy (LPO) od modułu z DSP?
4. Wymień dwa główne wyzwania optyki współpakowanej.
5. Przełącznik 51,2 Tb/s z wtyczkami 15 pJ/bit — ile mocy pobiera optyka? Ile oszczędza CPO z 5 pJ/bit?

<details>
<summary>Odpowiedzi</summary>

1. 25 W / 1,6 Tb/s ≈ 15,6 pJ/bit
2. Częstotliwość Nyquista się podwaja, a tłumienie kabla rośnie z częstotliwością; przy stałym budżecie strat kanału dopuszczalna długość kabla spada
3. Moduł liniowy nie ma DSP ani retimera — tylko liniowe sterowniki i TIA; wyrównanie kanału wykonuje SerDes układu hosta, co zmniejsza moc i opóźnienie, ale utrudnia interoperacyjność i diagnostykę
4. Np. niezawodność i serwisowalność, montaż i ustawianie włókien, chłodzenie lasera, testowanie przed montażem, standaryzacja ekosystemu
5. 51,2 Tb/s × 15 pJ = 768 W; z CPO 256 W — oszczędność 512 W
</details>

## Źródła

- [IEEE P802.3dj — 200 Gb/s, 400 Gb/s, 800 Gb/s i 1,6 Tb/s Ethernet](https://grouper.ieee.org/groups/802/3/dj/index.html) — standard torów 200 Gb/s
- [Siemens — Five key trends of co-packaged optics in 2026](https://blogs.sw.siemens.com/semiconductor-packaging/2026/02/05/five-key-trends-of-co-packaged-optics-cpo-in-2026/) — stan wdrożeń CPO
- [M11.05 GPU i rdzenie tensorowe](../M11-akceleratory-ai-w-sprzecie/05-gpu-i-rdzenie-tensorowe.md) — łącza między akceleratorami
- [14 Sieci telekomunikacyjne](../../modules/14-sieci-telekomunikacyjne/)
