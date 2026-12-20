# 32.06 — Akumulatory litowo-jonowe: chemie, model, starzenie

## Po co to jest

Akumulatory litowo-jonowe zasilają telefony, samochody elektryczne i domowe magazyny energii. Inżynier elektronik musi umieć przewidzieć, ile energii odda ogniwo przy danym prądzie i temperaturze, jak zmienia się jego napięcie, skąd biorą się straty i ciepło i co skraca jego życie. Ten temat daje model ogniwa w postaci obwodu zastępczego — tego samego, którego używa BMS ([07](07-systemy-zarzadzania-baterii-bms.md)) — i reguły dotyczące starzenia.

## Teoria w pigułce

### Zasada działania i chemie

Jony litu przemieszczają się przez elektrolit między anodą (zwykle grafit, czasem z krzemem; LTO w zastosowaniach szybkich) a katodą, a elektrony płyną obwodem zewnętrznym. Chemię nazywa się zwykle od katody:

| Chemia | Napięcie nominalne | Gęstość energii | Trwałość | Uwagi |
|---|---|---|---|---|
| NMC / NCA | 3,6–3,7 V | wysoka | średnia | samochody, elektronika; bardziej wrażliwe termicznie |
| LFP (LiFePO₄) | 3,2 V | niższa | wysoka (kilka tys. cykli) | magazyny stacjonarne, coraz częściej samochody; bezpieczniejsze, bez kobaltu |
| LTO (anoda tytanianowa) | 2,4 V | niska | bardzo wysoka | szybkie ładowanie, niskie temperatury |
| Sodowo-jonowe | ok. 3,1 V | niższa od LFP | dobra | bez litu, tańsze surowce, rozwijające się |

### Parametry

- **Pojemność** $Q$ [Ah] i energia $E = Q\cdot U_{śr}$; **współczynnik C**: prąd 1C rozładowuje ogniwo w godzinę.
- **Stan naładowania** SOC (0–100%), **głębokość rozładowania** DoD = 1 − SOC (dla cyklu: zakres pracy), **stan zdrowia** SOH (pojemność obecna / początkowa; koniec życia często przy 70–80%).
- **Napięcie w funkcji SOC** (OCV — napięcie obwodu otwartego po odpoczynku): NMC ma charakterystykę pochyloną (ok. 3,0–4,2 V), LFP bardzo płaską (ok. 3,2–3,35 V w szerokim zakresie) z histerezą — trudniej ocenić SOC z napięcia.
- Okno pracy: ładowanie CC-CV (prąd stały do napięcia granicznego, np. 4,2 V dla NMC lub 3,65 V dla LFP, potem stałe napięcie z malejącym prądem); ładowanie poniżej 0 °C grozi osadzaniem metalicznego litu (*lithium plating*).

### Model zastępczy Thevenina

$$v = OCV(SOC, T) - i R_0 - v_1, \qquad \frac{dv_1}{dt} = \frac{i}{C_1} - \frac{v_1}{R_1C_1}, \qquad \frac{dSOC}{dt} = -\frac{i}{3600\,Q}$$

- $R_0$ — rezystancja omowa (elektrolit, połączenia), natychmiastowy spadek napięcia.
- $R_1C_1$ (czasem dwie gałęzie RC) — procesy przenoszenia ładunku i dyfuzji, stałe czasowe od sekund do minut.
- Parametry zależą od SOC, temperatury (rezystancja rośnie kilkakrotnie w mrozie) i starzenia; identyfikuje się je z testu impulsowego (HPPC): skok napięcia przy skoku prądu daje $R_0$, relaksacja — $R_1$ i $\tau = R_1C_1$.
- Straty cieplne $\approx i^2(R_0 + R_1)$ w stanie ustalonym; przy wyższym prądzie mniejsza dostępna pojemność (wcześniej osiąga się napięcie odcięcia).

### Starzenie

- **Kalendarzowe** — narastanie warstwy SEI na anodzie, przyspieszane wysoką temperaturą i wysokim SOC w czasie przechowywania.
- **Cykliczne** — zależy od DoD, prądu, temperatury i napięcia ładowania; płytkie cykle w środkowym zakresie SOC znacznie wydłużają życie (według Battery University dla ogniw kobaltowych: ok. 300–500 cykli przy 100% DoD, 1200–1500 przy 50%, 2000–2500 przy 25%, 3750–4700 przy 10%), a obniżenie napięcia ładowania o 0,1 V na ogniwo mniej więcej podwaja liczbę cykli.
- Objawy: spadek pojemności, wzrost rezystancji (mniejsza moc), większe samorozładowanie.
- **Bezpieczeństwo**: przeładowanie, nadmierne rozładowanie (rozpuszczanie miedzi kolektora), zwarcie wewnętrzne, przegrzanie mogą wywołać **niekontrolowany wzrost temperatury** (*thermal runaway*); LFP jest pod tym względem bezpieczniejszy od NMC. Transport i projekt pakietów regulują normy (UN 38.3, IEC 62619 dla zastosowań przemysłowych i stacjonarnych).

## Przykład rozwiązany

Krzywe OCV (modele analityczne): NMC od 3,000 V (0%) przez 3,726 V (50%) do 4,200 V (100%); LFP od 2,500 V przez 3,250 V (50%) do 3,650 V. Nachylenie przy 50% SOC: NMC 5,6 mV na 1% SOC, LFP tylko 1,0 mV/% — błąd pomiaru napięcia 10 mV to 1,8% SOC dla NMC i aż 10,0% dla LFP.

Ogniwo NMC 5 Ah z $R_0 = 20$ mΩ, $R_1 = 15$ mΩ, $C_1 = 2000$ F (rozładowanie do 3,0 V):

| Prąd | Pojemność oddana | Energia | Czas | Średnie napięcie |
|---|---|---|---|---|
| 0,5 C (2,5 A) | 4,96 Ah (99%) | 18,1 Wh | 119 min | 3,648 V |
| 1 C (5 A) | 4,91 Ah (98%) | 17,5 Wh | 59 min | 3,567 V |
| 2 C (10 A) | 4,75 Ah (95%) | 16,2 Wh | 28 min | 3,410 V |
| 3 C (15 A) | 4,23 Ah (85%) | 13,9 Wh | 17 min | 3,275 V |

Straty cieplne przy 1 C to ok. 0,88 W na ogniwo — w pakiecie 100 ogniw prawie 90 W ciepła do odprowadzenia.

Trwałość a głębokość cykli (środki przedziałów z Battery University): 400 cykli przy 100% DoD, 1350 przy 50%, 2250 przy 25%, 4225 przy 10%. W przeliczeniu na pełne cykle równoważne (przepływ energii): 400, 675, 562 i 422 — najwięcej energii w życiu ogniwa daje praca w umiarkowanym zakresie, a nie najpłytsze cykle.

## Typowe pułapki

- **Ocena SOC ogniwa LFP z napięcia pod obciążeniem** — płaska krzywa i spadek na rezystancji dają błąd dziesiątek procent.
- **Ładowanie w mrozie** — osadzanie litu trwale uszkadza ogniwo i zwiększa ryzyko zwarcia wewnętrznego.
- **Przechowywanie w 100% SOC i wysokiej temperaturze** — szybkie starzenie kalendarzowe; magazynuje się przy 30–60% SOC.
- **Liczenie pojemności przy 1 C dla zastosowań z dużym prądem** — przy 3 C w mrozie dostępna pojemność bywa o połowę mniejsza.
- **Pomijanie rezystancji połączeń w pakiecie** — śruby i zgrzewy dokładają miliomy porównywalne z ogniwem, nierównomiernie grzejąc ogniwa.

## Ćwiczenie komputerowe

Krzywe OCV ogniw NMC i LFP, czułość estymacji SOC z napięcia, model Thevenina przy różnych prądach, błąd zliczania ładunku i trwałość w funkcji DoD:

```python
import numpy as np

def ocv_nmc(s):
    return 3.0 + 0.45*(1 - np.exp(-25*s)) + 0.55*s + 0.2*s**8
def ocv_lfp(s):
    return 2.5 + 0.7*(1 - np.exp(-30*s)) + 0.1*s + 0.35*s**30
for s in (0.0, 0.1, 0.5, 0.9, 1.0):
    print(f"SOC {s*100:3.0f} %: OCV NMC {ocv_nmc(s):.3f} V, LFP {ocv_lfp(s):.3f} V")
# Czułość estymacji SOC z napięcia spoczynkowego: błąd pomiaru 10 mV
ds = 1e-4
for nazwa, f in [("NMC", ocv_nmc), ("LFP", ocv_lfp)]:
    nach = (f(0.5 + ds) - f(0.5 - ds))/(2*ds)
    print(f"{nazwa}: nachylenie OCV przy 50 % = {nach*1e3/100:.1f} mV/%SOC -> błąd 10 mV = {0.010/nach*100:.1f} % SOC")

# Model zastępczy Thevenina: OCV(SOC) + R0 + (R1 || C1); ogniwo 5 Ah
Q, R0, R1, C1 = 5.0, 0.020, 0.015, 2000.0
def rozladuj(I, f_ocv=ocv_nmc, V_min=3.0, dt=1.0):
    s, v1, t, Ah, Wh = 1.0, 0.0, 0.0, 0.0, 0.0
    while True:
        V = f_ocv(s) - I*R0 - v1
        if V <= V_min or s <= 0:
            return Ah, Wh, t
        s -= I*dt/3600/Q
        v1 += dt*(I/C1 - v1/(R1*C1))
        Ah += I*dt/3600; Wh += V*I*dt/3600; t += dt
for C in (0.5, 1, 2, 3):
    Ah, Wh, t = rozladuj(C*Q)
    print(f"rozładowanie {C} C ({C*Q:.1f} A): {Ah:.2f} Ah ({Ah/Q*100:.0f} %), {Wh:.1f} Wh, czas {t/60:.0f} min, "
          f"średnie napięcie {Wh/Ah:.3f} V")
P_strat = (Q*R0 + Q*R1)*Q                                  # straty przy 1 C w stanie ustalonym
print(f"straty cieplne przy 1 C: {P_strat:.2f} W na ogniwo")

# Zliczanie ładunku z błędem przesunięcia czujnika prądu
for off in (0.020, 0.002):
    print(f"przesunięcie czujnika {off*1e3:.0f} mA: błąd SOC {off*24/Q*100:.1f} % na dobę")

# Trwałość a głębokość rozładowania (wartości orientacyjne dla ogniw kobaltowych, Battery University BU-808)
dod = np.array([1.0, 0.5, 0.25, 0.10])
cykle = np.array([400, 1350, 2250, 4225])                  # środki przedziałów z tabeli
for d, c in zip(dod, cykle):
    print(f"DoD {d*100:3.0f} %: ok. {c:4d} cykli -> przepływ energii {c*d:5.0f} pełnych cykli równoważnych")
```

Rozszerzenia: dodaj zależność $R_0$ od temperatury (np. podwojenie co 15 K w dół) i policz pojemność przy −10 °C; zasymuluj test HPPC i zidentyfikuj $R_0$, $R_1$, $C_1$ z odpowiedzi napięciowej; dodaj drugą gałąź RC i porównaj dopasowanie do relaksacji.

## Zadania

1. Ogniwo 3,6 V, 50 Ah. Ile energii przechowuje i ile wynosi prąd 0,2 C?
2. Ogniwo ma $R_0 = 2$ mΩ. Jaki jest natychmiastowy spadek napięcia przy skoku prądu 100 A i jaka moc strat?
3. Dlaczego estymacja SOC z napięcia działa dobrze dla NMC, a słabo dla LFP?
4. Wymień dwa czynniki przyspieszające starzenie kalendarzowe.
5. Co oznacza SOH = 80% i dlaczego to typowa granica końca życia w samochodzie?

<details>
<summary>Odpowiedzi</summary>

1. 180 Wh; 10 A
2. 0,2 V; $100^2\cdot 0\text{,}002 = 20$ W
3. NMC ma wyraźne nachylenie OCV(SOC) (kilka mV na procent), więc napięcie po odpoczynku jednoznacznie wskazuje SOC; LFP ma płaską krzywą (ok. 1 mV/%) z histerezą, więc błędy pomiaru i polaryzacji dają duże błędy SOC
4. Wysoka temperatura i wysoki SOC w czasie przechowywania (także długi czas)
5. Pojemność spadła do 80% początkowej (zwykle też wzrosła rezystancja); dla pojazdu oznacza to wyraźnie mniejszy zasięg i moc — bateria może dalej pracować w zastosowaniu stacjonarnym („drugie życie”)
</details>

## Źródła

- [Battery University — BU-808: How to prolong lithium-based batteries](https://batteryuniversity.com/article/bu-808-how-to-prolong-lithium-based-batteries)
- [G. Plett — The role of battery management in electric vehicles (PDF)](https://aspire.usu.edu/wp-content/uploads/2024/07/ASPIRE_ETS_S24_ver1-1.pdf) — modele zastępcze ogniw
- [UTK ECE 482 — Introduction to battery modeling (PDF)](https://web.eecs.utk.edu/~dcostine/ECE482/recordings/BatteryModeling.pdf)
- [15.08 Baterie i falowniki](../15-energoelektronika-zasilanie/08-baterie-i-falowniki.md)
