# M13.02 — Promieniowanie i jego skutki w elektronice

> ścieżka magisterska (II stopień)

## Po co to jest

Promieniowanie jonizujące jest główną przyczyną awarii elektroniki w kosmosie. Część skutków narasta powoli (dryf progów tranzystorów, wzrost prądów upływu), część jest nagła i losowa (przekłamanie bitu, zatrzaśnięcie tyrystorowe, przebicie tranzystora mocy). Projektant musi wiedzieć, jakie zjawiska grożą jego układom, jak czytać wyniki testów radiacyjnych i jak z modeli środowiska oszacować dawkę i częstość zdarzeń. Ten temat daje to słownictwo i rachunek; techniki obrony są w [03](03-projektowanie-odporne-na-promieniowanie.md).

## Teoria w pigułce

### Źródła

- **Pasy radiacyjne** — protony (do setek MeV, wewnętrzny pas) i elektrony (do kilku MeV, głównie pas zewnętrzny) uwięzione w polu magnetycznym Ziemi; w LEO dominuje przelot przez anomalię południowoatlantycką i strefy podbiegunowe.
- **Galaktyczne promieniowanie kosmiczne** — ciężkie jony o ogromnych energiach (nie da się ich osłonić), źródło zdarzeń pojedynczych; strumień anty-skorelowany z aktywnością Słońca.
- **Cząstki słoneczne** — protony i jony z rozbłysków i koronalnych wyrzutów masy; krótkie, ale intensywne.

### Skutki

- **Całkowita dawka jonizująca (TID)** — ładunek gromadzący się w tlenkach i na granicach Si/SiO₂: przesunięcie napięcia progowego MOSFET, wzrost prądów upływu (zwłaszcza w izolacji bocznej), spadek wzmocnienia tranzystorów bipolarnych (efekt ELDRS — większa degradacja przy małej mocy dawki). Jednostka: rad(Si) lub Gy (1 Gy = 100 rad). Typowe COTS wytrzymują od kilku do kilkudziesięciu krad, elementy utwardzone — 100 krad do 1 Mrad.
- **Uszkodzenia przemieszczeniowe (DD, TNID)** — wybijanie atomów z sieci przez protony i neutrony: spadek czasu życia nośników; groźne dla ogniw słonecznych, transoptorów, diod LED, czujników obrazu (gorące piksele, CTE w CCD).
- **Zdarzenia pojedyncze (SEE)** — skutek przejścia jednej cząstki:
  - nieniszczące: **SEU** (przekłamanie bitu), **MBU/MCU** (kilka bitów naraz), **SET** (impuls zakłócający w układzie kombinacyjnym lub analogowym), **SEFI** (zawieszenie układu, np. utrata konfiguracji);
  - niszczące: **SEL** (zatrzaśnięcie pasożytniczej struktury tyrystorowej w CMOS — duży prąd, przegrzanie), **SEB** (przebicie tranzystora mocy), **SEGR** (przebicie tlenku bramki).
- **LET** (*linear energy transfer*) — energia oddana na jednostkę drogi, w MeV·cm²/mg; ładunek zdeponowany w krzemie ok. 10 fC/µm na 1 MeV·cm²/mg. Wrażliwość układu opisuje **przekrój czynny** σ(LET) [cm² na bit lub urządzenie] — zwykle krzywa Weibulla z progiem $L_0$ i nasyceniem $\sigma_{sat}$.

### Szacowanie

- **Dawka**: modele środowiska (AE9/AP9, AE8/AP8, modele cząstek słonecznych) + transport przez osłonę → krzywa dawka–głębokość (dawka za kulą aluminium o grubości $t$). Narzędzia: SPENVIS, OMERE. Dawka za kilkoma mm Al spada szybko (elektrony), potem wolno (protony). Margines projektowy RDM (*radiation design margin*) — zwykle co najmniej 2.
- **Częstość SEE**: całka przekroju czynnego po widmie LET (model prostopadłościanu, RPP) dla ciężkich jonów oraz przekrój protonowy × strumień protonów (dla układów o niskim progu LET protony też wywołują SEU przez reakcje jądrowe). Wynik: zdarzenia na bit na dobę — dla nowoczesnych pamięci w LEO zwykle $10^{-8}$–$10^{-6}$.
- **Testy**: ciężkie jony (akceleratory, np. RADEF, HIF, TAMU), protony (cyklotrony), TID (źródło Co-60), lasery impulsowe do lokalizacji wrażliwych węzłów. Testuje się konkretną partię produkcyjną — COTS mogą się zmieniać między partiami.

## Przykład rozwiązany

Wyniki (syntetycznego) testu pamięci 4 Mbit ciężkimi jonami przy fluencji $10^7$ jonów/cm²: przy LET 1,5 — 1625 zdarzeń ($\sigma = 3\text{,}87\cdot 10^{-11}$ cm²/bit), przy LET 12 — 140 235 zdarzeń ($3\text{,}34\cdot 10^{-9}$), przy LET 80 — 418 978 zdarzeń ($9\text{,}99\cdot 10^{-9}$). Dopasowanie krzywej Weibulla odtwarza parametry: $\sigma_{sat} = 9\text{,}99\cdot 10^{-9}$ cm²/bit, próg $L_0$ = 0,98 MeV·cm²/mg, $W$ = 20,0, $s$ = 1,50.

Planowanie testu — fluencja potrzebna do zebrania 100 zdarzeń (niepewność statystyczna ok. 10%) dla 4 Mbit: przy $\sigma = 10^{-8}$ cm²/bit — $2\text{,}4\cdot 10^3$ jonów/cm², przy $10^{-10}$ — $2\text{,}4\cdot 10^5$, przy $10^{-12}$ — $2\text{,}4\cdot 10^7$.

Dawka całkowita dla misji 5-letniej z założoną krzywą dawka–głębokość (kształt typowy dla LEO; rzeczywiste wartości trzeba wziąć z SPENVIS) i marginesem 2:

| Osłona Al | Dawka na rok | 5 lat | Wymagana odporność (RDM 2) |
|---|---|---|---|
| 0,5 mm | 8,59 krad | 43,0 krad | 85,9 krad |
| 1 mm | 3,04 krad | 15,2 krad | 30,4 krad |
| 2 mm | 1,26 krad | 6,3 krad | 12,6 krad |
| 3 mm | 1,03 krad | 5,2 krad | 10,3 krad |
| 5 mm | 0,82 krad | 4,1 krad | 8,2 krad |
| 10 mm | 0,53 krad | 2,6 krad | 5,3 krad |

Element o odporności 10 krad wymaga 3,3 mm Al, 20 krad — 1,3 mm, 100 krad — 0,4 mm. Powyżej kilku milimetrów osłona daje coraz mniej, bo zostają przenikliwe protony. Osłona punktowa (płytka 2 mm nad układem 20 × 20 mm) waży ok. 3 g, a osłona całej skrzynki 10 cm o tej grubości — ok. 324 g; płytka osłania jednak tylko z jednej strony.

## Typowe pułapki

- **Przenoszenie wyników testów na inną partię** lub inną wersję układu — COTS zmieniają proces bez ostrzeżenia.
- **Pomijanie SEL** — zatrzaśnięcie może zniszczyć układ w milisekundy; samo SEU-odporne oprogramowanie go nie zatrzyma.
- **Testy TID przy dużej mocy dawki** dla układów bipolarnych — efekt ELDRS zaniża degradację.
- **Osłona jako lekarstwo na wszystko** — ciężkich jonów galaktycznych nie da się osłonić; na SEE pomaga tylko projekt układu i systemu.

## Ćwiczenie komputerowe

Dopasowanie krzywej Weibulla do wyników testu, planowanie fluencji, dawka całkowita za osłoną z marginesem i masa osłony:

```python
import numpy as np
from scipy.optimize import curve_fit
rng = np.random.default_rng(2)

# 1) Przekrój czynny SEU w funkcji LET — dopasowanie krzywej Weibulla do (syntetycznych) wyników testu ciężkimi jonami
def weibull(L, sat, L0, W, s):
    return np.where(L > L0, sat*(1 - np.exp(-((np.maximum(L - L0, 0))/W)**s)), 0.0)
LET = np.array([1.5, 3, 5, 8, 12, 20, 30, 45, 60, 80])                 # MeV·cm²/mg
prawdziwe = (1e-8, 1.0, 20.0, 1.5)                                     # cm²/bit, próg, szerokość, kształt
fluencja, bity = 1e7, 4*2**20                                          # jony/cm², bity w teście (4 Mbit)
N = rng.poisson(weibull(LET, *prawdziwe)*fluencja*bity)                # zliczone zdarzenia
sigma = N/(fluencja*bity)
# dopasowanie w jednostkach 1e-8 cm²/bit (bez skalowania optymalizator nie rusza się z punktu startowego)
p, _ = curve_fit(lambda L, a, L0, W, s: weibull(L, a, L0, W, s), LET, sigma/1e-8,
                 p0=(0.5, 0.8, 15, 1.2), bounds=([0.01, 0, 1, 0.5], [100, 1.4, 100, 5]))
p[0] *= 1e-8
for L, n, s in zip(LET, N, sigma):
    print(f"LET {L:5.1f}: zdarzeń {n:6d}, σ = {s:.2e} cm²/bit")
print(f"dopasowanie Weibulla: σ_sat = {p[0]:.2e} cm²/bit, próg L0 = {p[1]:.2f}, W = {p[2]:.1f}, s = {p[3]:.2f}")

# 2) Planowanie testu: fluencja potrzebna, by przy danym σ zobaczyć 100 zdarzeń (niepewność ok. 10 %)
for s in (1e-8, 1e-10, 1e-12):
    print(f"σ = {s:.0e} cm²/bit, 4 Mbit: fluencja dla 100 zdarzeń {100/(s*bity):.1e} jonów/cm²")

# 3) Dawka całkowita (TID) za osłoną — ZAŁOŻONA krzywa dawka–głębokość (kształt typowy dla LEO,
#    elektrony pasów zanikają szybko, protony wolno); rzeczywiste wartości trzeba wziąć z SPENVIS/OMERE
def dawka_rok(t_mm):                  # krad(Si)/rok za kulą aluminium o grubości t
    return 30*np.exp(-t_mm/0.35) + 1.2*np.exp(-t_mm/6.0) + 0.3
lata, RDM = 5, 2.0                    # czas misji, margines projektowy (ECSS: zwykle co najmniej 2)
for t_mm in (0.5, 1, 2, 3, 5, 10):
    D = dawka_rok(t_mm)*lata
    print(f"osłona {t_mm:4.1f} mm Al: {dawka_rok(t_mm):5.2f} krad/rok, {lata} lat: {D:5.1f} krad, "
          f"z marginesem {RDM:.0f}: element musi wytrzymać {D*RDM:5.1f} krad")
for tol in (10, 20, 100):
    t = np.linspace(0.1, 20, 2000)
    ok = t[dawka_rok(t)*lata*RDM <= tol]
    print(f"element o odporności {tol:3d} krad: potrzebna osłona {ok[0]:.1f} mm Al" if ok.size
          else f"element o odporności {tol:3d} krad: osłona nie wystarczy — inny element")

# 4) Masa osłony punktowej (kołpak Al nad układem 20 × 20 mm) vs osłona całej skrzynki 100 × 100 × 100 mm
rho = 2.7e-3                          # g/mm³
for t_mm in (2, 5):
    m_spot = (20 + 2*t_mm)**2*t_mm*rho     # płytka nad układem (osłania tylko z jednej strony!)
    m_box = 6*100**2*t_mm*rho
    print(f"{t_mm} mm Al: osłona punktowa ok. {m_spot:.0f} g, cała skrzynka 10 cm ok. {m_box:.0f} g")
```

Rozszerzenia: wygeneruj w SPENVIS krzywą dawka–głębokość i widmo LET dla własnej orbity i zastąp nimi założony model; policz częstość SEU metodą RPP (całkowanie przekroju po widmie LET dla prostopadłościanu 1 × 1 × 0,5 µm); dodaj przedziały ufności (rozkład Poissona) do przekroju czynnego przy małej liczbie zdarzeń.

## Zadania

1. Jaki ładunek deponuje jon o LET 20 MeV·cm²/mg na drodze 2 µm w krzemie?
2. Pamięć 512 Mbit ma częstość $5\cdot 10^{-8}$ upsetów na bit na dobę. Ile upsetów na dobę?
3. Dlaczego ogniwa słoneczne degradują się przede wszystkim przez uszkodzenia przemieszczeniowe, a nie TID?
4. W teście przy fluencji $10^6$ jonów/cm² na urządzeniu zaobserwowano 3 zatrzaśnięcia. Ile wynosi przekrój czynny SEL i dlaczego ta liczba jest mało pewna?
5. Czym różni się SEU od SEFI?

<details>
<summary>Odpowiedzi</summary>

1. Ok. 10 fC/µm na 1 MeV·cm²/mg → 20 × 10 × 2 = 400 fC
2. $512\cdot 2^{20}\cdot 5\cdot 10^{-8} \approx 27$ upsetów na dobę
3. Ogniwo działa dzięki długiemu czasowi życia nośników mniejszościowych, a defekty sieci krystalicznej wprowadzają centra rekombinacji, które go skracają; ogniwo nie ma wrażliwych tlenków bramkowych, więc ładunek uwięziony w tlenku (TID) ma mały wpływ
4. $\sigma = 3/10^6 = 3\cdot 10^{-6}$ cm²; przy 3 zdarzeniach przedział ufności 95% (Poisson) obejmuje ok. 0,6–8,8 zdarzenia, czyli niepewność kilkukrotną
5. SEU to zmiana stanu pojedynczego bitu (przerzutnik, komórka pamięci), usuwana przez nadpisanie; SEFI to zakłócenie funkcji całego układu (zawieszenie, utrata konfiguracji, przejście w tryb testowy), wymagające resetu lub ponownego włączenia zasilania
</details>

## Źródła

- [K. LaBel — Space Radiation Effects on Electronics: Simple Concepts and New Challenges (NASA, PDF)](https://radhome.gsfc.nasa.gov/radhome/papers/mrs04_label.pdf)
- [J. Pellish — Radiation effects in electronics (NASA, ASEC 2017, PDF)](https://ntrs.nasa.gov/api/citations/20170004674/downloads/20170004674.pdf) — TID, DD, SEE z przykładami
- [E. Wyrwas — Radiation Effects Testing Primer (NASA NEPP, PDF)](https://ntrs.nasa.gov/api/citations/20220002512/downloads/Wyrwas-Rad-Effects-Testing-Primer_7f.pdf) — praktyka testów radiacyjnych
- [ECSS-E-ST-10-12C — obliczanie promieniowania i marginesy (PDF)](https://ecss.nl/wp-content/uploads/2008/11/ECSS-E-ST-10-12C(15November2008)Corr.1(22February2017).pdf)
- [SPENVIS (ESA)](https://spenvis.oma.be/)
- [03 Przyrządy półprzewodnikowe](../../modules/03-przyrzady-polprzewodnikowe/) — budowa tranzystorów MOS i bipolarnych
