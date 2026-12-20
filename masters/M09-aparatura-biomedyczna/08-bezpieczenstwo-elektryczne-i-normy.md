# M09.08 — Bezpieczeństwo elektryczne, normy i regulacje wyrobów medycznych

> ścieżka magisterska (II stopień)

## Po co to jest

Urządzenie medyczne jest połączone galwanicznie z człowiekiem, często nieprzytomnym, z elektrodami na skórze lub cewnikiem w sercu, w otoczeniu innych urządzeń zasilanych z sieci. Prąd, który zdrowa osoba ledwie odczuje przez skórę, płynąc bezpośrednio przez serce wywołuje migotanie komór. Dlatego elektronika medyczna podlega szczegółowym wymaganiom norm (rodzina IEC 60601) i przepisom (w UE rozporządzenie o wyrobach medycznych MDR), które kształtują architekturę urządzenia od zasilacza po oprogramowanie. Temat łączy się z izolacją i zasilaniem z [15](../../modules/15-energoelektronika-zasilanie/) oraz EMC z [16](../../modules/16-pcb-emc-konstrukcja/).

## Teoria w pigułce

### Skutki prądu

- Prąd 50/60 Hz przez skórę (makroszok): ok. 1 mA — próg odczuwania, ok. 10 mA — prąd samouwolnienia (skurcz uniemożliwia puszczenie przewodu), ok. 100 mA przez klatkę piersiową — migotanie komór; najgroźniejsze częstotliwości 10–200 Hz.
- Prąd wprowadzony bezpośrednio do serca (cewnik, elektroda stymulatora — **mikroszok**): już rzędu 10–100 µA może wywołać migotanie — stąd limit 10 µA dla części typu CF.

### IEC 60601-1 — podstawowe pojęcia

- **Część aplikacyjna** (applied part) — część stykająca się z pacjentem: **typ B** (body, może być uziemiona), **BF** (body floating — izolowana od ziemi; większość elektrod powierzchniowych), **CF** (cardiac floating — do bezpośredniego kontaktu z sercem, najostrzejsze limity); oznaczenie „defibrillation-proof” dla części odpornych na impuls defibrylatora.
- **Prądy upływu:** do uziemienia ochronnego, dotykowy (z obudowy), **pacjenta** (z części aplikacyjnej do ziemi), pomocniczy pacjenta (między częściami aplikacyjnymi). Dopuszczalny prąd upływu pacjenta (AC): typ B i BF — 100 µA w stanie normalnym, 500 µA przy pojedynczym uszkodzeniu; typ CF — 10 µA i 50 µA. Osobny test: napięcie sieci przyłożone do części aplikacyjnej typu F.
- **Środki ochrony:** MOOP (dla operatora) i **MOPP** (dla pacjenta) — wymagana liczba środków (np. 2×MOPP od sieci), odstępy izolacyjne i powierzchniowe, napięcia probiercze (np. 4 kV AC dla 2×MOPP przy 230 V), izolacja wzmocniona.
- **Zasada pojedynczego uszkodzenia:** urządzenie musi pozostać bezpieczne przy jednym uszkodzeniu (przerwanie przewodu ochronnego, zwarcie izolacji, uszkodzenie elementu).
- Normy towarzyszące: IEC 60601-1-2 (EMC), 60601-1-8 (alarmy), 60601-1-11 (opieka domowa), normy szczegółowe IEC/ISO 80601-2-xx i 60601-2-xx (np. 60601-2-25 — elektrokardiografy, 80601-2-61 — pulsoksymetry).

### Rozwiązania techniczne

- Izolowany tor pacjenta: zasilacz z barierą 2×MOPP i **małą pojemnością międzyuzwojeniową** (prąd upływu przez barierę $I = 2\pi fCU$), izolatory cyfrowe (pojemnościowe, magnetyczne, optyczne) na liniach danych, zasilanie bateryjne lub bezprzewodowe.
- Rezystory szeregowe na wejściach (ograniczenie prądu przy uszkodzeniu i podczas defibrylacji), ograniczniki napięcia.
- Prąd RLD i prądy wykrywania odłączenia elektrod ograniczone do wartości bezpiecznych także przy uszkodzeniu.

### Regulacje i system jakości (UE)

- **Rozporządzenie (UE) 2017/745 (MDR)** — klasy ryzyka I, IIa, IIb, III (np. stetoskop — I, ciśnieniomierz — IIa, respirator — IIb, implanty serca — III; oprogramowanie diagnostyczne często IIa lub wyżej), ocena zgodności z udziałem jednostki notyfikowanej (poza częścią klasy I), ocena kliniczna, nadzór po wprowadzeniu do obrotu, oznakowanie CE, baza EUDAMED, unikalny identyfikator wyrobu (UDI).
- **ISO 13485** — system zarządzania jakością producenta; **ISO 14971** — zarządzanie ryzykiem (analiza zagrożeń, środki kontroli ryzyka, ryzyko resztkowe); **IEC 62304** — cykl życia oprogramowania wyrobu medycznego (klasy bezpieczeństwa A, B, C w zależności od możliwej szkody); **IEC 62366-1** — użyteczność; cyberbezpieczeństwo (IEC 81001-5-1, [28](../../modules/28-bezpieczenstwo-i-kryptografia/)).

## Przykład rozwiązany

Uproszczony model najgorszego przypadku: napięcie 264 V, 60 Hz na pojemności bariery izolacyjnej.

| Pojemność bariery | Prąd upływu | Ocena (stan normalny) |
|---|---|---|
| 10 pF | 1,00 µA | B, BF, CF — spełnia |
| 50 pF | 4,98 µA | B, BF, CF — spełnia |
| 200 pF | 19,91 µA | B, BF — spełnia; CF — za dużo |
| 1000 pF | 99,53 µA | B, BF — na granicy; CF — za dużo |

Maksymalna pojemność sprzęgająca: ok. 1005 pF dla 100 µA (B, BF) i ok. 100 pF dla 10 µA (CF). Izolacja części aplikacyjnej przy napięciu sieci na niej: 1 MΩ → 264 µA (nie spełnia CF), 10 MΩ → 26,4 µA, 100 MΩ → 2,6 µA. Zwykła przetwornica izolowana 1 kV (60 pF) daje 5,97 µA, przetwornica medyczna 2×MOPP (7 pF) — 0,70 µA, zasilanie bateryjne bez połączenia z siecią — 0,05 µA.

## Typowe pułapki

- **Zwykły zasilacz „izolowany” w urządzeniu z częścią aplikacyjną** — niewystarczające odstępy, napięcia probiercze i zbyt duża pojemność międzyuzwojeniowa.
- **Kondensatory Y w filtrze EMI** po stronie pacjenta — zwiększają prąd upływu; EMC i bezpieczeństwo trzeba projektować razem.
- **Port USB do komputera bez izolacji** w urządzeniu z elektrodami — pacjent połączony z masą komputera zasilanego z sieci.
- **Projektowanie bez analizy ryzyka od początku** — ISO 14971 i IEC 62304 wymagają dokumentacji powstającej razem z projektem, nie po nim.
- **Traktowanie aplikacji zdrowotnej jako „zwykłego oprogramowania”** — oprogramowanie diagnozujące lub monitorujące zwykle jest wyrobem medycznym w rozumieniu MDR.

## Ćwiczenie komputerowe

Prądy upływu przez barierę izolacyjną a limity dla części B, BF i CF, wymagana impedancja izolacji, porównanie sposobów zasilania:

```python
import numpy as np

# Skutki prądu 50/60 Hz przepływającego przez ciało (rząd wielkości)
skutki = [(1e-3, "próg odczuwania (przez skórę)"), (10e-3, "prąd samouwolnienia — skurcz mięśni"),
          (100e-3, "migotanie komór przy przepływie przez klatkę piersiową (makroszok)"),
          (10e-6, "granica bezpieczeństwa przy przepływie bezpośrednio przez serce (mikroszok, cewnik)")]
for I, opis in sorted(skutki):
    print(f"{I*1e3:8.3f} mA: {opis}")

# Dopuszczalne prądy upływu pacjenta (prąd przemienny) wg IEC 60601-1: [stan normalny, pojedyncze uszkodzenie]
limity = {"B": (100e-6, 500e-6), "BF": (100e-6, 500e-6), "CF": (10e-6, 50e-6)}
U, f = 264.0, 60.0                              # najgorszy przypadek: 110% napięcia 240 V, 60 Hz
def prad(C): return 2*np.pi*f*C*U
for C in (10e-12, 50e-12, 200e-12, 1e-9):
    I = prad(C)
    oceny = ", ".join(f"{k}: {'OK' if I <= v[0] else 'za dużo'}" for k, v in limity.items())
    print(f"pojemność bariery izolacyjnej {C*1e12:6.0f} pF -> upływ {I*1e6:6.2f} µA  ({oceny}, stan normalny)")
for typ, (n, sfc) in limity.items():
    print(f"typ {typ:2s}: maks. pojemność sprzęgająca dla {n*1e6:.0f} µA: {n/(2*np.pi*f*U)*1e12:7.0f} pF")

# Napięcie sieci na części aplikacyjnej (pojedyncze uszkodzenie): prąd przez pacjenta ograniczony impedancją izolacji
for Z_iso in (1e6, 10e6, 100e6):
    print(f"izolacja części aplikacyjnej {Z_iso/1e6:5.0f} MΩ: prąd przy 264 V {U/Z_iso*1e6:7.1f} µA "
          f"-> {'spełnia CF (50 µA)' if U/Z_iso <= 50e-6 else 'nie spełnia CF'}")

# Zasilanie z baterii vs przetwornica izolowana: pojemność międzyuzwojeniowa typowych modułów DC/DC
for nazwa, C in (("zwykła przetwornica izolowana 1 kV", 60e-12), ("przetwornica medyczna 2×MOPP", 7e-12),
                 ("zasilanie bateryjne bez połączenia z siecią", 0.5e-12)):
    print(f"{nazwa:42s}: upływ {prad(C)*1e6:6.2f} µA")
```

Rozszerzenia: dodaj kondensatory Y filtru EMI (np. 2×2,2 nF) i oblicz prąd upływu do uziemienia; policz prąd przez pacjenta przy uszkodzeniu wzmacniacza RLD (wyjście nasycone na +5 V) dla rezystora ograniczającego 100 kΩ i 1 MΩ; sporządź prostą tabelę analizy ryzyka (zagrożenie, przyczyna, prawdopodobieństwo, ciężkość, środek kontroli) dla monitora EKG.

## Zadania

1. Czym różnią się części aplikacyjne typu B, BF i CF?
2. Jakie są dopuszczalne prądy upływu pacjenta (AC) dla części typu CF w stanie normalnym i przy pojedynczym uszkodzeniu?
3. Oblicz prąd upływu przez pojemność 100 pF przy 230 V, 50 Hz.
4. Jaka może być największa pojemność bariery izolacyjnej, aby prąd przy 264 V, 60 Hz nie przekroczył 50 µA?
5. Do czego służą normy ISO 14971 i IEC 62304?

<details>
<summary>Odpowiedzi</summary>

1. B — część może być połączona z ziemią, najmniej rygorystyczna; BF — część izolowana od ziemi (pływająca), do kontaktu z ciałem; CF — izolowana, o najostrzejszych limitach prądów upływu, do bezpośredniego kontaktu z sercem
2. 10 µA w stanie normalnym i 50 µA przy pojedynczym uszkodzeniu
3. $I = 2\pi\cdot 50\cdot 10^{-10}\cdot 230 \approx 7\text{,}2$ µA
4. $C = I/(2\pi fU) = 50\cdot 10^{-6}/(2\pi\cdot 60\cdot 264) \approx 502$ pF
5. ISO 14971 — proces zarządzania ryzykiem wyrobu medycznego przez cały cykl życia (identyfikacja zagrożeń, szacowanie i kontrola ryzyka, ocena ryzyka resztkowego); IEC 62304 — wymagania dla procesów cyklu życia oprogramowania wyrobu medycznego, zależne od klasy bezpieczeństwa (A, B, C)
</details>

## Źródła

- [Fluke Biomedical — przewodnik po testowaniu bezpieczeństwa elektrycznego (IEC 60601-1, prądy upływu, mikroszok)](https://www-live.flukebiomedical.com/sites/default/files/6002127_0000_eng_a_w.pdf)
- [MDDI — Leakage Current Standards Simplified](https://www.mddionline.com/components/leakage-current-standards-simplified)
- [Rozporządzenie (UE) 2017/745 w sprawie wyrobów medycznych (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2017/745/oj)
- [15 Energoelektronika i zasilanie](../../modules/15-energoelektronika-zasilanie/) i [16 PCB, EMC i konstrukcja](../../modules/16-pcb-emc-konstrukcja/)
