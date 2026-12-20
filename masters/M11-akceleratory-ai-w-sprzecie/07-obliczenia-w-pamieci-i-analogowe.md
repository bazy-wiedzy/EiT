# M11.07 — Obliczenia w pamięci i analogowe

> ścieżka magisterska (II stopień)

## Po co to jest

Skoro najdroższe jest przenoszenie wag z pamięci do jednostek obliczeniowych ([04](04-przeplyw-danych-i-hierarchia-pamieci.md)), naturalnym pomysłem jest liczyć tam, gdzie wagi są przechowywane. W **obliczeniach analogowych w pamięci** macierz wag zapisuje się jako przewodności komórek w krzyżownicy, napięcia wejściowe przykłada do wierszy, a prądy kolumn — z praw Ohma i Kirchhoffa — są od razu iloczynami skalarnymi. Tysiące MAC dzieją się „za darmo” w jednym kroku. Cena to szum, rozrzut, dryf i koszt przetworników A/C. Ten temat uczy liczyć te kompromisy.

## Teoria w pigułce

### Krzyżownica

- Waga $w_{ij}$ zapisana jako przewodność $G_{ij}$ (lub różnica dwóch przewodności $G^+ - G^-$ dla znaku); wejście $x_j$ jako napięcie $V_j$ (z DAC) lub szerokość impulsu.
- Prąd kolumny $I_i = \sum_j G_{ij}V_j$ — iloczyn macierz–wektor w jednym kroku dla całej tablicy (np. 256 × 256 = 65 536 MAC).
- Prądy kolumn mierzy się przetwornikami A/C (często po zsumowaniu części wierszy), wyniki częściowe dodaje cyfrowo.

### Technologie komórek

- **Nieulotne**: ReRAM (memrystory), PCM (pamięć zmiennofazowa), Flash/NOR z ładunkiem pływającym, FeFET, MRAM (zwykle binarne). Dają wielopoziomowe przewodności, ale z rozrzutem programowania, szumem odczytu i **dryfem** w czasie (PCM — wolny spadek przewodności).
- **SRAM w pamięci** (cyfrowy lub mieszany) — dojrzała technologia CMOS, mniejsza gęstość, wagi ulotne; ładunkowe sumowanie na kondensatorach daje dobrą liniowość.

### Nieidealności

- **Rozrzut i szum przewodności** (kilka procent), **dryf**, ograniczona liczba poziomów (kilka bitów na komórkę),
- **spadki napięcia na liniach** (IR drop) — zależne od położenia w tablicy, ograniczają jej rozmiar,
- **nieliniowość** komórek i obwodów, **prądy upływu** przez komórki niewybrane (selektory),
- **przetworniki**: rozdzielczość i energia ADC rosną wykładniczo z liczbą bitów (energia ∝ $2^b$ — wskaźnik Waldena, [25](../../modules/25-przetworniki-ac-ca-pll/)); ADC często dominuje energię i powierzchnię układu.
- Remedium: **trening świadomy sprzętu** (szum w przejściu w przód), kalibracja, okresowe przeprogramowanie, rozbicie wag na kilka komórek o różnej wadze bitowej, sumowanie części wierszy przed ADC.

### Energia i zastosowania

Sam iloczyn w tablicy to femtodżule na MAC, ale po doliczeniu ADC, DAC, sterowania, ruchu aktywacji i operacji cyfrowych przewaga nad dobrymi akceleratorami cyfrowymi jest mniejsza niż sugerują deklaracje „1000 TOPS/W”. Najbardziej obiecujące: wnioskowanie z wagami stałymi (wagi programowane raz), małe i średnie modele na krawędzi, sieci odporne na szum. Pokrewne kierunki: obliczenia neuromorficzne (sieci impulsowe — Loihi, SpiNNaker), obliczenia fotoniczne ([M12.08](../M12-fotonika-krzemowa/08-projektowanie-i-obliczenia-fotoniczne.md)).

## Przykład rozwiązany

Krzyżownica dla macierzy 256 × 1024 (sumowanie po 256 wierszy przed ADC, DAC 8-bitowy). SNR wyniku iloczynu macierz–wektor:

| Rozrzut przewodności | ADC 4 b | ADC 6 b | ADC 8 b |
|---|---|---|---|
| 0% | 18,5 dB | 29,5 dB | 33,7 dB |
| 2% | 18,3 dB | 28,6 dB | 30,8 dB |
| 5% | 17,9 dB | 25,4 dB | 25,4 dB |
| 10% | 16,2 dB | 20,3 dB | 20,4 dB |

Przy rozrzucie 5% i więcej lepszy ADC nic nie daje — dominuje rozrzut komórek; przy idealnych komórkach DAC 6-bitowy (zamiast 8) ogranicza SNR do 28,6 dB. Precyzja odpowiada ok. 4–5 bitom efektywnym — wystarczająco dla wielu sieci po treningu świadomym sprzętu, ale nie dla wszystkich warstw.

Energia (wskaźnik Waldena 20 fJ na krok konwersji, komórka ok. 1 fJ na MAC): ADC 6 b na 256 wierszy — ok. 6,0 fJ/MAC (333 TOPS/W samego rdzenia analogowego), ADC 8 b — 21,0 fJ/MAC (95 TOPS/W), ADC 8 b na 64 wiersze — 81,0 fJ/MAC (25 TOPS/W). Bez DAC, sterowania i części cyfrowej — rzeczywiste układy osiągają mniej.

## Typowe pułapki

- **Porównywanie TOPS/W samej tablicy z całym układem cyfrowym** — liczy się energia całego wnioskowania, z przetwornikami i ruchem danych.
- **Ignorowanie dryfu** — dokładność sieci spada z czasem po zaprogramowaniu wag.
- **Duże tablice bez uwzględnienia spadków napięcia** na liniach — błąd zależny od położenia wiersza i kolumny.
- **Trening sieci bez modelu sprzętu** — sieć wytrenowana w FP32 zwykle traci dużo dokładności na analogowym sprzęcie.
- **Zbyt dokładny ADC** — gdy rozrzut komórek dominuje, dodatkowe bity ADC kosztują energię bez poprawy wyniku.

## Ćwiczenie komputerowe

Model krzyżownicy z rozrzutem przewodności, kwantyzacją DAC i ADC; SNR iloczynu macierz–wektor i szacunek energii na MAC:

```python
import numpy as np
rng = np.random.default_rng(7)

def mvm_analogowe(W, x, sigma_g=0.0, bity_dac=8, bity_adc=8, wiersze=256):
    """Krzyżownica: wagi jako różnica przewodności (G+ − G−), wejścia jako napięcia z DAC,
    prądy kolumn sumowane w kawałkach po 'wiersze' wierszy i odczytywane przez ADC."""
    qd = 2**(bity_dac - 1) - 1
    xs = np.round(x/np.max(np.abs(x))*qd)/qd*np.max(np.abs(x))            # DAC
    Gw = W*(1 + sigma_g*rng.normal(0, 1, W.shape))                         # rozrzut programowania przewodności
    y = np.zeros(W.shape[0])
    for k in range(0, W.shape[1], wiersze):
        czesc = Gw[:, k:k+wiersze] @ xs[k:k+wiersze]                       # prawo Ohma + Kirchhoffa
        zakres = 3*np.sqrt(wiersze)*np.std(W)*np.std(x)                    # zakres ADC dobrany do ±3σ sumy
        qa = 2**(bity_adc - 1) - 1
        y += np.clip(np.round(czesc/zakres*qa), -qa, qa)/qa*zakres         # ADC z obcięciem
    return y
def snr(y, yh):
    return 10*np.log10(np.sum(y**2)/np.sum((y - yh)**2))
W = rng.normal(0, 1, (256, 1024)); x = rng.normal(0, 1, 1024)
y = W @ x
print("SNR wyniku MVM 256×1024 [dB]:")
for sg in (0.0, 0.02, 0.05, 0.10):
    wyn = [snr(y, mvm_analogowe(W, x, sg, 8, b)) for b in (4, 6, 8)]
    print(f"  rozrzut przewodności {sg*100:4.0f} %: ADC 4 b {wyn[0]:5.1f}, 6 b {wyn[1]:5.1f}, 8 b {wyn[2]:5.1f}")
print(f"  bez rozrzutu, DAC 6 b zamiast 8 b, ADC 8 b: {snr(y, mvm_analogowe(W, x, 0.0, 6, 8)):.1f} dB")
# Energia na MAC: ADC dominuje. Walden FOM ≈ 20 fJ/krok konwersji; jedna konwersja na kolumnę na kawałek wierszy
FOM = 20e-15
for b, wiersze in [(6, 256), (8, 256), (8, 64)]:
    E_adc = FOM*2**b/wiersze                                # energia ADC rozłożona na MAC kolumny
    E_kom = 1e-15                                           # energia samej komórki i linii (rząd fJ)
    print(f"ADC {b} b, {wiersze} wierszy na konwersję: ok. {(E_adc + E_kom)*1e15:.1f} fJ/MAC -> "
          f"{2/(E_adc + E_kom)/1e12:.0f} TOPS/W (bez DAC, sterowania i pamięci cyfrowej)")
```

Rozszerzenia: dodaj spadki napięcia na liniach (rezystancja linii między komórkami) i sprawdź błąd w funkcji rozmiaru tablicy; dodaj dryf przewodności $G(t) = G_0 (t/t_0)^{-\nu}$ z $\nu$ = 0,05 i kompensację globalnym współczynnikiem; przetestuj małą sieć z biblioteką IBM aihwkit i trening świadomy szumu.

## Zadania

1. Krzyżownica 128 × 128: ile MAC wykonuje w jednym kroku odczytu?
2. Dlaczego wagi ze znakiem zapisuje się jako różnicę dwóch przewodności?
3. ADC 8 b z FOM 30 fJ/krok obsługuje kolumnę, w której sumuje się 128 wierszy. Ile energii ADC przypada na MAC?
4. Dlaczego przy dużym rozrzucie komórek zwiększanie rozdzielczości ADC nie poprawia wyniku?
5. Jakie są główne źródła błędów obliczeń analogowych w pamięci?

<details>
<summary>Odpowiedzi</summary>

1. 16 384 MAC
2. Przewodność jest zawsze dodatnia; różnica $G^+ - G^-$ (dwie komórki, dwie kolumny lub różnicowy odczyt) pozwala reprezentować wagi ujemne i dodatnie
3. $30\,\text{fJ}\cdot 256/128 = 60$ fJ na MAC
4. Błąd wyniku jest sumą błędu komórek i błędu kwantyzacji ADC; gdy błąd komórek jest znacznie większy, zmniejszanie kroku ADC zmniejsza tylko mniejszy składnik — SNR nasyca się na poziomie wyznaczonym przez komórki
5. Rozrzut i szum programowania przewodności, dryf, nieliniowość komórek, spadki napięcia na liniach, prądy upływu, ograniczona rozdzielczość DAC i ADC, szum termiczny i zmiany temperatury
</details>

## Źródła

- [IBM Analog Hardware Acceleration Kit (GitHub)](https://github.com/IBM/aihwkit)
- [M. Le Gallo i in. — Using the IBM Analog In-Memory Hardware Acceleration Kit (arXiv)](https://arxiv.org/pdf/2307.09357)
- [MIT 6.5930/1 — opis kursu (memrystory, obliczenia optyczne)](https://csg.csail.mit.edu/6.5930/info.html)
- [25 Przetworniki A/C, C/A i PLL](../../modules/25-przetworniki-ac-ca-pll/)
