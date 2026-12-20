# 30.07 — LPWAN: LoRa i LoRaWAN, NB-IoT, LTE-M

## Po co to jest

Wodomierz w studzience, czujnik wilgotności gleby na polu, lokalizator kontenera, czujnik zapełnienia kosza na śmieci — tu potrzebny jest zasięg kilometrów, praca przez 5–15 lat na baterii i bardzo mała ilość danych (kilkadziesiąt bajtów kilka razy na dobę). Takie wymagania spełniają sieci **LPWAN** (*low-power wide-area network*): **LoRaWAN** w paśmie nielicencjonowanym oraz komórkowe **NB-IoT** i **LTE-M**. Ten temat uczy liczyć czas w eterze, budżet łącza i ograniczenia regulacyjne — od nich zależy, czy projekt w ogóle jest wykonalny.

## Teoria w pigułce

### Modulacja LoRa (Semtech)

- **Chirp spread spectrum**: symbol to liniowo narastająca częstotliwość (chirp) w paśmie $BW$ (125, 250, 500 kHz), przesunięta cyklicznie o wartość niosącą $SF$ bitów. Współczynnik rozpraszania $SF$ = 7…12.
- Czas symbolu $T_{sym} = 2^{SF}/BW$ — każdy kolejny SF podwaja czas symbolu i niesie o 1 bit więcej, więc przepływność spada prawie dwukrotnie, a czułość rośnie o ok. 2,5 dB.
- Demodulacja działa **poniżej poziomu szumu**: minimalny SNR od −7,5 dB (SF7) do −20 dB (SF12). Czułość $P_{min} = -174 + 10\log_{10} BW + NF + SNR_{min}$ [dBm].
- Kodowanie korekcyjne CR = 4/5…4/8, przeplot, wybielanie. Sygnały o różnych SF są niemal ortogonalne — brama odbiera je równolegle.
- **Czas w eterze** (wg noty projektowej Semtech): preambuła $(n_{pre} + 4\text{,}25)\,T_{sym}$ oraz liczba symboli ładunku
$$n_{pay} = 8 + \max\left(\left\lceil \frac{8PL - 4SF + 28 + 16\,CRC - 20\,IH}{4(SF - 2DE)}\right\rceil (CR + 4),\ 0\right)$$
gdzie $PL$ — długość ładunku w bajtach, $IH = 1$ dla nagłówka niejawnego, $DE = 1$ przy optymalizacji niskich przepływności (wymaganej, gdy $T_{sym} > 16$ ms), $CR$ = 1…4.

### LoRaWAN (LoRa Alliance)

- Architektura gwiazdy gwiazd: urządzenia → **bramy** (przekazują wszystko, co odbiorą, nie są przypisane do urządzeń) → **serwer sieci** (deduplikacja, adaptacja szybkości, uwierzytelnianie) → serwer aplikacji / serwer dołączania.
- Klasy urządzeń: **A** — po każdym nadaniu dwa krótkie okna odbiorcze RX1 i RX2, poza tym sen (najoszczędniejsza, downlink tylko po uplinku); **B** — dodatkowe okna synchronizowane beaconem bramy; **C** — odbiornik włączony stale (zasilanie sieciowe).
- Narzut ramki: MHDR 1 B, DevAddr 4 B, FCtrl 1 B, FCnt 2 B, FPort 1 B, MIC 4 B — razem 13 B.
- **ADR** (adaptive data rate): serwer obniża SF i moc urządzeniom z dobrym łączem — krótszy czas w eterze, mniej kolizji, oszczędność energii.
- Bezpieczeństwo: dwa klucze AES-128 (sieciowy — integralność MIC, aplikacyjny — szyfrowanie ładunku), aktywacja OTAA (dołączanie z wymianą nonce) lub ABP (klucze wpisane na stałe — gorsze).
- **Duty cycle** w Europie (pasmo 868 MHz, regulacje ETSI EN 300 220): w większości podpasm 1% (lub 0,1%) czasu nadawania na godzinę; moc do 25 mW e.r.p. (14 dBm). Publiczna sieć The Things Network dodaje politykę uczciwego użycia: 30 s czasu w eterze dziennie na urządzenie i 10 wiadomości downlink.
- Dostęp ALOHA — urządzenie nadaje bez nasłuchu; przy dużej liczbie urządzeń rośnie liczba kolizji (wydajność czystej ALOHA maks. ok. 18%).

### NB-IoT i LTE-M (3GPP, od Rel-13)

| Cecha | NB-IoT | LTE-M (Cat-M1) |
|---|---|---|
| Pasmo kanału | 180 kHz (200 kHz z odstępami) | 1,4 MHz |
| Szczytowa przepływność | dziesiątki–ok. 100 kb/s | do ok. 1 Mb/s |
| Pokrycie | do +20 dB względem GSM (powtórzenia) | ok. +15 dB |
| Mobilność, głos | ograniczona, bez głosu | przełączanie komórek, VoLTE |
| Zastosowania | liczniki, czujniki stacjonarne | lokalizatory, urządzenia noszone, alarmy |

- **PSM** (*power saving mode*): urządzenie po wysłaniu danych pozostaje krótko osiągalne (timer T3324), a potem „wyłącza się” dla sieci na czas do wielu dni (T3412), nie tracąc rejestracji — budzi się bez ponownego dołączania.
- **eDRX** (*extended discontinuous reception*): wydłużone cykle nasłuchu stronicowania (sekundy–godziny) — kompromis między osiągalnością a energią.
- Poziomy pokrycia (CE): w słabym zasięgu sieć każe powtarzać transmisje dziesiątki–setki razy — energia wiadomości rośnie o rząd wielkości.
- Licencjonowane pasmo, operator gwarantuje jakość, brak duty cycle; kosztem jest abonament i większy pobór szczytowy (do ok. 200–500 mA przy 23 dBm).

### Dobór

LoRaWAN — własna lub społecznościowa infrastruktura, bardzo mała energia, małe ilości danych, brak opłat za transmisję, ale limity czasu w eterze i ograniczony downlink. NB-IoT/LTE-M — zasięg operatora wszędzie, większe dane, downlink na żądanie, aktualizacje oprogramowania realne, ale abonament i większa energia jednej sesji. Alternatywy: Sigfox (bardzo mało danych), Wi-SUN (siatki dla energetyki), mioty (TS 103 357) i satelitarny IoT (NTN, [M08](../../masters/M08-sieci-5g-i-6g/)).

## Przykład rozwiązany

Czas w eterze LoRa przy $BW = 125$ kHz, CR 4/5, preambule 8 symboli i CRC (LoRaWAN: 10 B danych + 13 B narzutu = 23 B):

| SF | $T_{sym}$ [ms] | 23 B [ms] | 51 B [ms] | wiadomości/h przy 1% | wiadomości/dobę przy 30 s |
|---|---|---|---|---|---|
| 7 | 1,024 | 61,7 | 102,7 | 583 | 486 |
| 8 | 2,048 | 113,2 | 184,8 | 318 | 265 |
| 9 | 4,096 | 205,8 | 328,7 | 174 | 145 |
| 10 | 8,192 | 370,7 | 616,4 | 97 | 80 |
| 11 | 16,384 | 823,3 | 1314,8 | 43 | 36 |
| 12 | 32,768 | 1482,8 | 2465,8 | 24 | 20 |

Przejście z SF7 na SF12 wydłuża wiadomość 24 razy — nie 32, bo przy SF11 i SF12 włącza się optymalizacja $DE$.

Budżet łącza (14 dBm, łączny zysk anten 2 dBi, szum odbiornika 6 dB): czułość −124,5 dBm (SF7), −132,0 dBm (SF10), −137,0 dBm (SF12); dopuszczalne tłumienie 140,5, 148,0 i 153,0 dB. Z uproszczonym modelem tłumienia dla terenu podmiejskiego (868 MHz, brama na wysokości 30 m) i 10 dB zapasu na zaniki daje to zasięg ok. 1,8, 2,9 i 3,9 km — w terenie otwartym znacznie więcej, w mieście z czujnikami w piwnicach mniej.

Energia jednej wiadomości (nadawanie 40 mA przy 3,3 V plus dwa okna odbiorcze): ok. 10,3 mJ przy SF7 i 197,9 mJ przy SF12 — dlatego ADR i dobra lokalizacja bram mają bezpośredni wpływ na czas pracy baterii.

## Typowe pułapki

- **Stałe SF12 „dla pewności zasięgu”** — 24 razy więcej energii i czasu w eterze, szybkie wyczerpanie limitu duty cycle i kolizje z innymi urządzeniami.
- **Potwierdzane uplinki (confirmed) dla każdej wiadomości** — brama też podlega duty cycle; downlinki w LoRaWAN są zasobem deficytowym.
- **Synchronizacja wysyłek wszystkich urządzeń** (np. o pełnej godzinie) — fala kolizji ALOHA; dodaje się losowe przesunięcie.
- **Zapominanie o licznikach ramek** — po restarcie z wyzerowanym FCnt serwer odrzuca ramki (ochrona przed powtórzeniem).
- **Szacowanie energii NB-IoT tylko z czasu nadawania** — dołączanie do sieci, zestawianie połączenia i czas osiągalności po wysyłce zużywają wielokrotnie więcej.

## Ćwiczenie komputerowe

Czas w eterze LoRa ze wzoru Semtech, limity duty cycle i polityki uczciwego użycia, budżet łącza i energia wiadomości:

```python
import math

def lora_toa(PL, SF, BW=125e3, CR=1, n_pre=8, CRC=1, IH=0, DE=None):
    """Czas w eterze wg Semtech LoRa Modem Design Guide. CR=1..4 oznacza 4/5..4/8."""
    Tsym = 2**SF / BW
    if DE is None:
        DE = 1 if Tsym > 16e-3 else 0                     # optymalizacja niskich przepływności
    T_pre = (n_pre + 4.25) * Tsym
    n_pay = 8 + max(math.ceil((8*PL - 4*SF + 28 + 16*CRC - 20*IH) / (4*(SF - 2*DE))) * (CR + 4), 0)
    return T_pre + n_pay*Tsym, Tsym, n_pay
LORAWAN_NARZUT = 13                                        # MHDR 1 + DevAddr 4 + FCtrl 1 + FCnt 2 + FPort 1 + MIC 4
print("SF  Tsym[ms]  ToA(10 B danych)[ms]  ToA(51 B)[ms]  wiadomości/h przy 1 %  wiadomości/dzień przy 30 s")
for SF in range(7, 13):
    t10, Ts, _ = lora_toa(10 + LORAWAN_NARZUT, SF)
    t51, _, _ = lora_toa(51, SF)
    print(f"{SF:2d} {Ts*1e3:8.3f}  {t10*1e3:19.1f}  {t51*1e3:13.1f}  {int(36/t10):20d}  {int(30/t10):25d}")
# Budżet łącza: czułość = −174 + 10 log10(BW) + NF + SNR_min
SNR_min = {7: -7.5, 8: -10, 9: -12.5, 10: -15, 11: -17.5, 12: -20}
P_tx, G, NF = 14, 2, 6                                     # dBm (EU868), zyski anten łącznie, szum odbiornika
for SF in (7, 10, 12):
    czul = -174 + 10*math.log10(125e3) + NF + SNR_min[SF]
    MAPL = P_tx + G - czul
    # model Okumura–Hata (teren podmiejski, uproszczony): L = 120,9 + 37,6 log10(d [km]) przy 868 MHz, h_bs=30 m
    d = 10**((MAPL - 10 - 120.9) / 37.6)                   # 10 dB zapasu na zaniki
    print(f"SF{SF}: czułość {czul:6.1f} dBm, dopuszczalne tłumienie {MAPL:5.1f} dB, zasięg ok. {d:4.1f} km (z 10 dB zapasu)")
# Energia wiadomości: nadawanie 14 dBm ~ 40 mA przy 3,3 V; okna odbiorcze RX1/RX2 (ok. 2 × 30 ms w najprostszym przypadku)
for SF in (7, 12):
    t, _, _ = lora_toa(10 + LORAWAN_NARZUT, SF)
    E = t*0.040*3.3 + 2*0.030*0.011*3.3
    print(f"SF{SF}: energia jednej wiadomości ≈ {E*1e3:.1f} mJ")
```

Rozszerzenia: policz przepływność użyteczną i maksymalny ładunek dla każdego SF przy limicie 30 s/dobę; zasymuluj kolizje czystej ALOHA dla 1000 urządzeń wysyłających co 15 minut z losowym SF; dodaj model zaników log-normalnych i wyznacz prawdopodobieństwo odbioru w funkcji odległości.

## Zadania

1. Ile trwa symbol LoRa przy SF9 i $BW = 250$ kHz?
2. Urządzenie nadaje wiadomość trwającą 370,7 ms w podpaśmie z limitem 1%. Jak długo musi potem odczekać przed kolejnym nadaniem w tym podpaśmie?
3. O ile zmienia się czułość odbiornika LoRa przy przejściu z $BW = 125$ kHz na 500 kHz przy tym samym SF?
4. Dlaczego urządzenia klasy A nie mogą otrzymać polecenia w dowolnej chwili?
5. Czym różni się PSM od eDRX?

<details>
<summary>Odpowiedzi</summary>

1. $2^9/250\,000 = 2\text{,}048$ ms
2. Czas nadawania stanowi 1% okresu, więc kolejne nadanie po $0\text{,}3707\cdot(1/0\text{,}01 - 1) \approx 36\text{,}7$ s
3. Pogarsza się o $10\log_{10}4 \approx 6$ dB (czterokrotnie szersze pasmo szumu)
4. Odbiornik włącza się tylko w dwóch oknach po własnym uplinku — sieć musi czekać na najbliższą wiadomość od urządzenia, by wysłać downlink
5. W PSM urządzenie po krótkiej osiągalności jest całkowicie nieosiągalne do następnej wysyłki lub aktualizacji obszaru (najmniejsza energia); w eDRX okresowo, co wydłużony cykl, nasłuchuje stronicowania, więc sieć może się z nim skontaktować z opóźnieniem równym cyklowi
</details>

## Źródła

- [Semtech — LoRa Modem Design Guide (PDF)](https://www.mouser.com/pdfdocs/semtech-lora-modem-design.pdf) — wzór na czas w eterze
- [LoRa Alliance — LoRaWAN 1.0.4 Specification Package](https://lora-alliance.org/resource-hub/lorawan-104-specification-package)
- [The Things Network — duty cycle i polityka uczciwego użycia](https://www.thethingsnetwork.org/docs/lorawan/duty-cycle/)
- [GSMA — Mobile IoT Deployment Guide (PDF, 2026)](https://www.gsma.com/solutions-and-impact/technologies/internet-of-things/wp-content/uploads/2026/02/Mobile-IoT-Deployment-Guide-digital.pdf)
- [11.08 Propagacja i budżet łącza](../11-pole-em-linie-anteny/08-propagacja-i-budzet-lacza.md)
- [14.07 Sieci komórkowe i IoT](../14-sieci-telekomunikacyjne/07-sieci-komorkowe-i-iot.md)
