# M12.06 — Lasery, integracja i budżet łącza

> ścieżka magisterska (II stopień)

## Po co to jest

Krzem ma przerwę skośną i nie świeci wydajnie — źródło światła trzeba dostarczyć z materiałów III-V (InP, GaAs). Sposób integracji lasera to jedna z najważniejszych decyzji architektonicznych fotoniki krzemowej: wpływa na koszt, niezawodność, sprawność i odporność na temperaturę. Ten temat opisuje metody integracji i składa wszystkie elementy z tematów 01–05 w budżet mocy łącza oraz budżet energii na bit — dwie liczby, którymi porównuje się transceivery.

## Teoria w pigułce

### Źródła światła dla fotoniki krzemowej

- **Laser zewnętrzny** (*external laser source*, ELS) — oddzielny moduł laserów DFB doprowadza światło włóknem do układu; laser można wymienić i trzymać z dala od gorącego układu (ważne w optyce współpakowanej, [07](07-lacza-optyczne-w-centrach-danych.md)); kosztem dodatkowych sprzęgnięć.
- **Montaż hybrydowy** (*flip-chip*, mikrooptyka) — gotowy laser InP przyklejony lub przylutowany do układu krzemowego; wymaga precyzyjnego ustawienia.
- **Integracja heterogeniczna** — warstwy III-V łączone z płytką SOI (*wafer bonding*) i obrabiane litograficznie; światło przechodzi do falowodu krzemowego przez zwężenia. Lasery DFB, DBR i strojone z pierścieniami w rezonatorze; skalowalność i wiele kanałów na jednym układzie.
- **Epitaksja bezpośrednia** III-V na krzemie (lasery z kropkami kwantowymi, mniej wrażliwe na defekty) — kierunek badań i wczesnej produkcji.
- **Grzebienie częstotliwości** (*comb lasers*, mikropierścienie SiN, lasery z blokadą modów) — wiele długości fali z jednego źródła do gęstego WDM.

### Budżet mocy łącza

Moc lasera minus kolejne straty (sprzężenie lasera, rozdzielanie, modulator, multiplekser, sprzężenie z włóknem, złącza, włókno, demultiplekser, detektor) daje moc na odbiorniku; po przeliczeniu na OMA (zależnie od wygaszenia ER: $OMA = 2P_{śr}\frac{ER - 1}{ER + 1}$) porównuje się ją z czułością odbiornika ([05](05-fotodetektory-i-odbiorniki.md)). Różnica to **zapas** — musi pokryć starzenie, temperaturę, rozrzut produkcyjny i kary (zwykle co najmniej 2–3 dB).

### Budżet energii na bit

$E_b = P_{całk}/R_b$ — suma: laser (moc elektryczna = moc optyczna / sprawność ściany, *wall-plug efficiency* 10–20% razem z chłodzeniem), sterownik modulatora, TIA i odbiornik, strojenie termiczne pierścieni, SerDes i DSP. W transceiverach z DSP to ok. 10–15 pJ/bit; w łączach liniowych i optyce współpakowanej cel to kilka pJ/bit, a w przyszłych optycznych I/O — poniżej 1 pJ/bit.

### Strojenie i stabilizacja

Rozrzut produkcyjny przesuwa rezonanse pierścieni losowo o ułamek lub całość FSR; strojenie grzejnikiem (ok. 0,1–0,3 nm/mW) kosztuje moc. Sprytne przydzielanie kanałów (pierścień może się dostroić do najbliższego rezonansu dowolnego rzędu, a kanały można przypisać pierścieniom elastycznie) znacząco zmniejsza potrzebny zakres. Pętle sterowania z monitorowaniem mocy (fotodiody kontrolne) utrzymują punkt pracy przy zmianach temperatury.

## Przykład rozwiązany

Budżet łącza 2 km CWDM z modulatorem MZ:

| Element | Strata | Moc po elemencie |
|---|---|---|
| laser | — | 12,0 dBm |
| sprzężenie lasera do układu | 1,5 dB | 10,5 dBm |
| rozdział i falowody | 1,0 dB | 9,5 dBm |
| modulator MZ | 4,0 dB | 5,5 dBm |
| multiplekser CWDM | 2,0 dB | 3,5 dBm |
| sprzężenie układ–włókno (siatka) | 2,0 dB | 1,5 dBm |
| złącza (2×) | 1,0 dB | 0,5 dBm |
| włókno 2 km × 0,4 dB/km | 0,8 dB | −0,3 dBm |
| demultiplekser | 2,0 dB | −2,3 dBm |
| sprzężenie włókno–fotodioda | 1,0 dB | −3,3 dBm |

Moc średnia −3,3 dBm, OMA przy wygaszeniu 4 dB: −3,9 dBm; czułość odbiornika PAM4 z FEC −11,8 dBm ([05](05-fotodetektory-i-odbiorniki.md)) → zapas 7,9 dB.

Energia na bit: laser (16 mW optycznie przy 15% sprawności) 1,00 pJ/bit, sterownik modulatora 1,41, TIA i odbiornik 0,75, strojenie termiczne 0,19, DSP 5,65 pJ/bit; razem 9,0 pJ/bit, a bez DSP (łącze liniowe lub CPO) — 3,4 pJ/bit. DSP to ponad 60% energii.

Strojenie pierścieni (rozrzut σ = 1 nm, 0,25 nm/mW, FSR 10 nm): przy strojeniu do ustalonego kanału średnio 19,9 mW na pierścień, przy elastycznym przydziale 4 kanałów — średnio 5,0 mW.

## Typowe pułapki

- **Brak zapasu na starzenie i temperaturę** — łącze działa w laboratorium, a po roku w szafie przestaje.
- **Energia lasera liczona optycznie** — sprawność ściany kilkanaście procent zwiększa ją kilkukrotnie.
- **Laser przy gorącym układzie** — sprawność i długość fali lasera silnie zależą od temperatury; to argument za laserem zewnętrznym.
- **Odbicia wsteczne do lasera** bez izolatora — szum i niestabilność; izolatory na krzemie są trudne, stąd projekty tolerujące odbicia.

## Ćwiczenie komputerowe

Budżet mocy łącza z zapasem, budżet energii na bit z DSP i bez oraz Monte Carlo mocy strojenia pierścieni przy ustalonym i elastycznym przydziale kanałów:

```python
import numpy as np

# Budżet mocy łącza 4 × 100G PAM4 (CWDM, 1271–1331 nm), laser zewnętrzny, 2 km jednomodowego włókna
dBm = lambda mW: 10*np.log10(mW)
P_las = 16.0                                               # mW na kanał (laser zewnętrzny, ELS)
straty = {"sprzężenie lasera do PIC": 1.5, "rozdział i falowody": 1.0, "modulator MZ (strata wtrąceniowa)": 4.0,
          "multiplekser CWDM": 2.0, "sprzężenie PIC–włókno (siatka)": 2.0, "złącza (2×)": 1.0, "włókno 2 km × 0,4 dB/km": 0.8,
          "demultiplekser": 2.0, "sprzężenie włókno–fotodioda": 1.0}
P = dBm(P_las)
print(f"moc lasera {P:.1f} dBm")
for n, s in straty.items():
    P -= s
    print(f"  − {s:3.1f} dB {n:36s} -> {P:6.1f} dBm")
ER_dB = 4.0                                                # współczynnik ekstynkcji modulatora
ER = 10**(ER_dB/10)
P_sr = 10**(P/10)
OMA = 2*P_sr*(ER - 1)/(ER + 1)
czul = -11.8                                               # wymagane OMA PAM4 z FEC (z tematu 05)
print(f"moc średnia {P:.1f} dBm, OMA przy ER {ER_dB} dB: {dBm(OMA):.1f} dBm, czułość {czul} dBm -> zapas {dBm(OMA) - czul:.1f} dB")
# Energia na bit (orientacyjnie): laser (sprawność elektryczno-optyczna 15 %), sterownik, TIA, strojenie, DSP
bit = 106.25e9
E = {"laser (16 mW optycznie, 15 % sprawności)": 16e-3/0.15/bit, "sterownik modulatora": 0.15/bit,
     "TIA i odbiornik": 0.08/bit, "strojenie termiczne": 0.02/bit, "DSP (przy wtyczce z DSP)": 0.6/bit}
for n, e in E.items():
    print(f"{n:42s}: {e*1e12:5.2f} pJ/bit")
print(f"razem z DSP: {sum(E.values())*1e12:.1f} pJ/bit; bez DSP (łącze liniowe lub CPO): "
      f"{(sum(E.values()) - E['DSP (przy wtyczce z DSP)'])*1e12:.1f} pJ/bit")
# Strojenie pierścieni: rozrzut produkcyjny rezonansów σ = 1 nm, sprawność grzejnika 0,25 nm/mW, FSR 10 nm;
# grzanie przesuwa rezonans tylko ku dłuższym falom
rng = np.random.default_rng(6)
odch = rng.normal(0, 1.0, 10000)                           # rezonans względem docelowego kanału [nm]
FSR, eta_h = 10.0, 0.25
przes_1 = (-odch) % FSR                                     # do własnego kanału (najbliższy rząd w górę)
kanaly = np.arange(4)*FSR/4                                 # 4 kanały co 2,5 nm; pierścień może przejąć dowolny kanał
przes_4 = np.min([(k - odch) % FSR for k in kanaly], axis=0)
print(f"strojenie do ustalonego kanału: średnio {przes_1.mean()/eta_h:.1f} mW na pierścień")
print(f"z elastycznym przydziałem 4 kanałów do pierścieni: średnio {przes_4.mean()/eta_h:.1f} mW na pierścień")
```

Rozszerzenia: policz, jaka strata sprzężenia z włóknem zeruje zapas; zoptymalizuj moc lasera, aby zapas wynosił 3 dB, i policz nową energię na bit; dodaj karę przesłuchu WDM 0,5 dB na kanał sąsiedni.

## Zadania

1. Laser 10 dBm, straty łącznie 14 dB, czułość OMA −12 dBm, wygaszenie 5 dB. Ile wynosi zapas?
2. Dlaczego w optyce współpakowanej często stosuje się laser zewnętrzny?
3. Laser ma 20 mW mocy optycznej i sprawność ściany 12%. Ile energii na bit zużywa przy 400 Gb/s?
4. Na czym polega integracja heterogeniczna?
5. Dlaczego elastyczny przydział kanałów do pierścieni zmniejsza moc strojenia?

<details>
<summary>Odpowiedzi</summary>

1. Moc średnia −4 dBm; ER = 3,16 → OMA = $2\cdot 0\text{,}398\cdot 2\text{,}16/4\text{,}16$ mW ≈ 0,41 mW ≈ −3,8 dBm; zapas ok. 8,2 dB
2. Laser jest wrażliwy na temperaturę i najczęściej ulega awarii; poza gorącym przełącznikiem pracuje chłodniej i można go wymienić bez wymiany całego układu
3. $P_{el}$ = 20/0,12 ≈ 167 mW; 167 mW / 400 Gb/s ≈ 0,42 pJ/bit
4. Warstwy materiału III-V łączy się z płytką krzemową przed obróbką, a lasery definiuje litograficznie razem z falowodami krzemowymi — bez ręcznego ustawiania, dla wielu laserów jednocześnie
5. Pierścień dostraja się tylko do najbliższego rezonansu (dowolnego rzędu) i do jednego z dostępnych kanałów — maksymalne przesunięcie spada z całego FSR do jego ułamka
</details>

## Źródła

- [D. Thomson i in. — Roadmap on silicon photonics (J. Opt. 2016, PDF)](https://optoelectronics.ece.ucsb.edu/sites/default/files/2017-06/Thomson16jo.pdf) — sekcje o źródłach światła i integracji
- [Siemens — Five key trends of co-packaged optics in 2026](https://blogs.sw.siemens.com/semiconductor-packaging/2026/02/05/five-key-trends-of-co-packaged-optics-cpo-in-2026/) — laser zewnętrzny i energia w CPO
- [22.03 Lasery półprzewodnikowe](../../modules/22-optoelektronika-fotonika/03-lasery-polprzewodnikowe.md)
- [11.08 Propagacja i budżet łącza](../../modules/11-pole-em-linie-anteny/08-propagacja-i-budzet-lacza.md)
