# M08.06 — TSN i sieci deterministyczne

> ścieżka magisterska (II stopień)

## Po co to jest

Sterowanie ruchem robotów, napędów synchronizowanych w maszynie drukarskiej czy systemów w samochodzie wymaga sieci, w której pakiet dociera nie „zwykle szybko”, ale **zawsze** w gwarantowanym czasie, z mikrosekundowym jitterem i bez strat. Zwykły Ethernet tego nie zapewnia — duże ramki innego ruchu blokują łącze, kolejki rosną. Rodzina standardów **Time-Sensitive Networking** (IEEE 802.1) dodaje do Ethernetu wspólny czas, harmonogramy nadawania, wywłaszczanie i redundancję. 5G od Release 16 może działać jako „most TSN” — bezprzewodowy fragment sieci deterministycznej. Temat łączy sieci z [14](../../modules/14-sieci-telekomunikacyjne/) z systemami czasu rzeczywistego z [26](../../modules/26-rtos-i-embedded-linux/).

## Teoria w pigułce

### Składniki TSN

- **Synchronizacja czasu — IEEE 802.1AS (gPTP)**: profil PTP; wybór zegara nadrzędnego, pomiar opóźnienia łącza wymianą czterech znaczników czasu, korekcja w każdym moście. Przesunięcie zegara z pomiaru:
  $$\theta = \frac{(t_2 - t_1) - (t_4 - t_3)}{2}, \qquad d = \frac{(t_4 - t_1) - (t_3 - t_2)}{2}$$
  przy założeniu symetrii łącza — asymetria $\Delta$ daje błąd $\Delta/2$. Znaczniki czasu sprzętowe (w PHY/MAC) dają dokładność rzędu kilkudziesięciu ns na przeskok.
- **Kształtowanie ruchu:**
  - **TAS — 802.1Qbv** (time-aware shaper): bramki kolejek otwierane cyklicznie według listy GCL; okno wyłączne dla ruchu krytycznego i **pas ochronny** przed nim (długość największej ramki), aby rozpoczęta duża ramka nie wchodziła w okno;
  - **wywłaszczanie ramek — 802.1Qbu/802.3br**: ramka ekspresowa przerywa nadawanie ramki zwykłej, która jest kontynuowana później (fragmenty min. 64 B) — blokowanie spada z czasu całej ramki do czasu fragmentu;
  - CBS (802.1Qav, ruch audio/wideo), ATS (802.1Qcr — asynchroniczny, bez wspólnego czasu), CQF (cykliczne kolejkowanie).
- **Niezawodność — 802.1CB (FRER)**: powielanie ramek na rozłącznych ścieżkach i eliminacja duplikatów — zero czasu przełączenia przy awarii łącza.
- **Konfiguracja — 802.1Qcc**: scentralizowana konfiguracja (CNC/CUC) oblicza harmonogramy dla całej sieci, YANG/NETCONF.
- Profile: IEC/IEEE 60802 (automatyka przemysłowa), 802.1DG (samochód), 802.1CM (fronthaul).

### Analiza opóźnienia

Dla ruchu o najwyższym priorytecie przy szeregowaniu ściśle priorytetowym (bez wywłaszczania) najgorszy przypadek na przeskok to: blokowanie przez największą ramkę niższego priorytetu (1522 B przy 1 Gb/s ≈ 12,3 µs) + nadawanie własnej ramki + opóźnienie przełączania. W FIFO — wszystko, co jest w kolejce (nieograniczone przy obciążeniu). TAS z oknami zsynchronizowanymi wzdłuż ścieżki daje opóźnienie bliskie czasowi nadawania i zerowy jitter, ale wymaga globalnego harmonogramu i synchronizacji. Formalne granice — rachunek sieciowy (network calculus).

### 5G jako most TSN

System 5G udaje most TSN: translatory DS-TT (po stronie UE) i NW-TT (po stronie UPF), opóźnienie mostu raportowane do CNC, propagacja czasu gPTP przez sieć 5G (5G jako zegar lub przezroczysty przekaźnik), QoS o deterministycznym charakterze (TSCAI — informacja o okresowości ruchu dla szeregowania). Dokładność czasu przez interfejs radiowy rzędu setek ns.

## Przykład rozwiązany

Port 1 Gb/s, ramki sterujące 128 B co 250 µs, ruch best-effort z ramkami 1522 B przy obciążeniu 70%. Czasy nadawania: ramka sterująca 1,18 µs, best-effort 12,34 µs.

| Mechanizm | Opóźnienie średnie | Opóźnienie maks. | Jitter | 5 przeskoków (najgorzej) |
|---|---|---|---|---|
| FIFO | 15,37 µs | 124,78 µs | 123,60 µs | ok. 624 µs |
| ścisły priorytet | 5,56 µs | 13,51 µs | 12,32 µs | ok. 68 µs |
| wywłaszczanie (802.1Qbu) | 1,98 µs | 2,36 µs | 1,18 µs | ok. 12 µs |
| TAS z pasem ochronnym (802.1Qbv) | 1,18 µs | 1,18 µs | 0,00 µs | ok. 6 µs (przy zsynchronizowanych oknach) |

gPTP: przy asymetrii łącza 60 ns (1,20 µs i 1,26 µs) zmierzone przesunięcie zegara wynosi 3670 ns zamiast 3700 ns — błąd 30 ns, czyli połowa asymetrii.

## Typowe pułapki

- **TAS bez pasa ochronnego** — ramka best-effort rozpoczęta tuż przed oknem zajmuje okno krytyczne.
- **Harmonogramy niezsynchronizowane między mostami** — ramka przychodzi tuż po zamknięciu okna i czeka cały cykl.
- **Pas ochronny = największa ramka** marnuje pasmo przy krótkich cyklach — wywłaszczanie zmniejsza go do fragmentu.
- **Asymetria opóźnień w łączu** (różne długości włókien, różne PHY) — stały błąd synchronizacji nie do wykrycia samym PTP.
- **Mieszanie zwykłych przełączników z TSN** — jeden przełącznik bez obsługi gPTP i TAS niszczy gwarancje całej ścieżki.

## Ćwiczenie komputerowe

Symulacja portu Ethernet z ruchem sterującym i best-effort: FIFO, ścisły priorytet, wywłaszczanie i TAS z pasem ochronnym; wymiana znaczników czasu gPTP z asymetrią:

```python
import numpy as np

rng = np.random.default_rng(6)
R = 1e9                                        # 1 Gb/s
def t_tx(bajty): return (bajty + 20) * 8 / R   # + preambuła, SFD i przerwa międzyramkowa
T_cyk, ctrl_B, be_B = 250e-6, 128, 1522        # cykl sterowania 250 µs, ramka sterująca 128 B, best-effort do 1522 B
print(f"czas nadawania: ramka sterująca {t_tx(ctrl_B)*1e6:.2f} µs, ramka best-effort {t_tx(be_B)*1e6:.2f} µs")

def symuluj(tryb, obciazenie=0.7, cykle=4000):
    """Jeden port wyjściowy; zwraca opóźnienia ramek sterujących (kolejkowanie + nadawanie)."""
    sr_be = obciazenie * R / ((be_B + 20) * 8)
    t_be = np.cumsum(rng.exponential(1/sr_be, int(sr_be * T_cyk * cykle * 1.2)))
    t_ctrl = np.arange(cykle) * T_cyk + 10e-6   # ramka sterująca przychodzi 10 µs po początku cyklu
    okno = (10e-6, 10e-6 + t_tx(ctrl_B))       # TAS: okno wyłączne dla ruchu sterującego
    straz = t_tx(be_B)                         # pas ochronny: BE nie może zacząć, jeśli nie skończy przed oknem
    teraz, i_be, kolejka_be, opozn = 0.0, 0, [], []
    for tc in t_ctrl:
        # obsłuż ruch BE do chwili przyjścia ramki sterującej
        while True:
            while i_be < len(t_be) and t_be[i_be] <= max(teraz, 0):
                kolejka_be.append(t_be[i_be]); i_be += 1
            if not kolejka_be:
                if i_be < len(t_be) and t_be[i_be] < tc:
                    teraz = max(teraz, t_be[i_be]); continue
                break
            start = max(teraz, kolejka_be[0])
            if tryb == "TAS":
                faza = start % T_cyk
                do_okna = (okno[0] - faza) % T_cyk           # czas do najbliższego okna sterowania
                if do_okna < straz:                          # ramka BE nie zdąży przed oknem: bramka zamknięta
                    start += do_okna + (okno[1] - okno[0])
                elif okno[0] <= faza < okno[1]:              # trwa okno wyłączne
                    start += okno[1] - faza
            if start >= tc and tryb != "FIFO": break
            if tryb == "FIFO" and kolejka_be[0] > tc: break
            teraz = start + t_tx(be_B); kolejka_be.pop(0)
            if teraz > tc and tryb != "FIFO": break
        # nadawanie ramki sterującej
        if tryb == "preempcja" and teraz > tc:
            teraz = tc + min(teraz - tc, t_tx(127))           # BE wywłaszczona po bieżącym fragmencie (≤ 127 B)
        start = max(teraz, tc)
        teraz = start + t_tx(ctrl_B)
        opozn.append(teraz - tc)
    return np.array(opozn)
for tryb in ("FIFO", "priorytet", "preempcja", "TAS"):
    d = symuluj(tryb)
    print(f"{tryb:10s}: opóźnienie na przeskok średnio {d.mean()*1e6:7.2f} µs, maks. {d.max()*1e6:7.2f} µs, "
          f"jitter (maks.-min.) {(d.max()-d.min())*1e6:7.2f} µs; 5 przeskoków w najgorszym razie ~ {5*d.max()*1e6:6.1f} µs")

# gPTP (IEEE 802.1AS): pomiar opóźnienia ścieżki i przesunięcia zegara wymianą czterech znaczników czasu
offset, d_ab, d_ba = 3.7e-6, 1.20e-6, 1.26e-6   # prawdziwe przesunięcie zegara i asymetryczne opóźnienia
t1 = 0.0; t2 = t1 + d_ab + offset; t3 = t2 + 10e-6; t4 = t3 - offset + d_ba
opozn_est = ((t4 - t1) - (t3 - t2)) / 2
offset_est = ((t2 - t1) - (t4 - t3)) / 2
print(f"gPTP: opóźnienie łącza {opozn_est*1e9:.0f} ns, przesunięcie {offset_est*1e9:.0f} ns "
      f"(prawdziwe {offset*1e9:.0f} ns; błąd = połowa asymetrii {(d_ba-d_ab)/2*1e9:.0f} ns)")
```

Rozszerzenia: zbuduj ścieżkę 5 mostów i porównaj zsynchronizowane i niezsynchronizowane okna TAS; dodaj drugi strumień krytyczny i ułóż harmonogram GCL bez kolizji; zasymuluj gPTP przez łańcuch 10 mostów z losowym szumem znaczników czasu i wyznacz narastanie błędu synchronizacji.

## Zadania

1. Jak długo zajmuje łącze ramka 1522 B (plus 20 B narzutu) przy 100 Mb/s, 1 Gb/s i 10 Gb/s?
2. Dlaczego TAS wymaga synchronizacji czasu w całej sieci?
3. Jaki problem rozwiązuje pas ochronny i dlaczego wywłaszczanie pozwala go skrócić?
4. Wyznacz przesunięcie zegara i opóźnienie łącza dla znaczników: $t_1 = 0$, $t_2 = 5\text{,}0$ µs, $t_3 = 15\text{,}0$ µs, $t_4 = 12\text{,}0$ µs.
5. Do czego służy 802.1CB i czym różni się od klasycznej redundancji z przełączaniem (np. protokołami drzewa rozpinającego)?

<details>
<summary>Odpowiedzi</summary>

1. 123,4 µs; 12,34 µs; 1,23 µs
2. Bramki w kolejnych mostach otwierają się według wspólnego harmonogramu — okna muszą być wyrównane z czasem przyjścia ramek; bez wspólnego czasu okna dryfują i ramki trafiają na zamknięte bramki
3. Zapobiega rozpoczęciu nadawania dużej ramki zwykłej, która nie skończy się przed oknem krytycznym; przy wywłaszczaniu ramkę można przerwać, więc pas wystarczy na długość fragmentu (ok. 1 µs przy 1 Gb/s) zamiast całej ramki (12,3 µs)
4. $\theta = ((5 - 0) - (12 - 15))/2 = 4$ µs; $d = ((12 - 0) - (15 - 5))/2 = 1$ µs
5. Powiela ramki i wysyła je równolegle rozłącznymi ścieżkami, a odbiornik usuwa duplikaty po numerze sekwencyjnym — awaria jednej ścieżki nie powoduje żadnej straty ani przerwy; klasyczna redundancja wykrywa awarię i dopiero przełącza ruch (milisekundy do sekund przerwy)
</details>

## Źródła

- [IEEE 802.1 Time-Sensitive Networking (TSN) Task Group — lista standardów i projektów](https://1.ieee802.org/tsn/)
- [26 Systemy operacyjne czasu rzeczywistego i Linux wbudowany](../../modules/26-rtos-i-embedded-linux/) — czas rzeczywisty po stronie urządzeń
- 3GPP TS 23.501 (5G jako most TSN), TS 23.502
