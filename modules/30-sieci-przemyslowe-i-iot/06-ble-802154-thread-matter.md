# 30.06 — Radio krótkiego zasięgu: BLE, IEEE 802.15.4, Thread, Matter

## Po co to jest

Czujnik temperatury w mieszkaniu, opaska sportowa, zamek w drzwiach, czujnik w maszynie bez dostępu do kabla — wszystkie potrzebują radia o zasięgu kilkunastu–kilkudziesięciu metrów, które przez lata pracuje z małej baterii. W paśmie 2,4 GHz dominują dwie rodziny: **Bluetooth Low Energy** i radia **IEEE 802.15.4** (pod Zigbee i Thread), a nad nimi warstwa aplikacji **Matter** ujednolica inteligentny dom. Ten temat pokazuje, jak działają, ile energii kosztuje transmisja i jak sieć zachowuje się pod obciążeniem.

## Teoria w pigułce

### Bluetooth Low Energy (Core Specification 5.x/6.x)

- 40 kanałów po 2 MHz w paśmie 2,4 GHz: 3 kanały **rozgłoszeniowe** (37, 38, 39 — wybrane między kanałami Wi-Fi 1, 6 i 11) i 37 kanałów danych z przeskokami częstotliwości (AFH omija zajęte kanały).
- Modulacja GFSK; warstwy fizyczne: 1M (1 Mb/s), 2M (2 Mb/s, krótszy czas nadawania), **Coded** (S=2 i S=8, 500 i 125 kb/s — ok. 4 razy większy zasięg kosztem czasu).
- **Rozgłaszanie** (*advertising*): urządzenie co interwał (20 ms–10,24 s, plus losowe opóźnienie 0–10 ms przeciw stałym kolizjom) nadaje pakiet kolejno na trzech kanałach. Pakiet: preambuła 1 B, adres dostępu 4 B, nagłówek 2 B, adres urządzenia 6 B, dane do 31 B, CRC 3 B. Rozszerzone rozgłaszanie (BLE 5) pozwala na dłuższe dane na kanałach pomocniczych. Wystarcza do beaconów i czujników nadających bez połączenia.
- **Połączenie**: centrala ustala interwał połączenia (7,5 ms–4 s), urządzenie peryferyjne budzi się tylko w umówionych zdarzeniach; *peripheral latency* pozwala pomijać zdarzenia bez danych.
- Warstwy wyższe: **GATT** — urządzenie udostępnia usługi i charakterystyki (np. usługa Heart Rate, charakterystyka pomiaru) identyfikowane UUID; odczyt, zapis, powiadomienia. Bezpieczeństwo: parowanie LE Secure Connections (ECDH na P-256), szyfrowanie AES-CCM.
- Nowsze funkcje: **LE Audio** (kodek LC3, Auracast), **Channel Sounding** (Core 6.0 — pomiar odległości fazowy i czasowy), **BLE Mesh** (sieć siatkowa przez zalewanie).

### IEEE 802.15.4

- Pasmo 2,4 GHz: 16 kanałów co 5 MHz, O-QPSK z rozpraszaniem DSSS, 250 kb/s (symbol 16 µs). Istnieją też warstwy sub-GHz (868/915 MHz) i UWB (802.15.4z — precyzyjna lokalizacja).
- Ramka do 127 B (z nagłówkiem MAC 9–25 B i FCS 2 B), adresy krótkie 16-bit lub długie 64-bit.
- **Niesynchroniczny CSMA-CA**: przed nadaniem losowe odczekanie 0…$2^{BE}-1$ okresów (*backoff period* 320 µs = 20 symboli), potem ocena zajętości kanału (CCA, 8 symboli); zajęty → $BE \leftarrow \min(BE+1, maxBE)$ i ponowna próba (domyślnie $BE$ od 3 do 5, do 4 ponowień), wolny → nadawanie po przełączeniu odbiór/nadawanie. Potwierdzenia ACK i do 3 retransmisji MAC.
- Kolizje powstają, gdy dwa węzły ocenią kanał jako wolny w tym samym okresie — rośnie to szybko z obciążeniem.
- Warianty z harmonogramem: **TSCH** (802.15.4e, przeskoki kanałów i szczeliny czasowe — przemysłowe WirelessHART, ISA100.11a, 6TiSCH) — deterministyczne i niezawodne w zakłóceniach.

### Zigbee i Thread

- **Zigbee** — własny stos sieciowy na 802.15.4: koordynator, routery, urządzenia końcowe, siatka; profile aplikacyjne (Zigbee Cluster Library). Do komunikacji z IP potrzebna brama tłumacząca.
- **Thread** — sieć **IPv6** na 802.15.4 (6LoWPAN kompresuje nagłówki IPv6/UDP do kilku bajtów): routery (do 32 w partycji), lider wybierany dynamicznie, urządzenia końcowe (do kilkuset), w tym **uśpione** (SED), które budzą się i odpytują rodzica o buforowane wiadomości. Brak pojedynczego punktu awarii, samonaprawiająca się siatka. **Router brzegowy** (*border router*) łączy Thread z Wi-Fi/Ethernetem na poziomie IP (bez tłumaczenia protokołów). Implementacja otwarta: OpenThread.
- Bezpieczeństwo: AES-CCM na warstwie MAC z kluczem sieci, dołączanie urządzeń (*commissioning*) z uwierzytelnieniem.

### Matter (CSA)

Warstwa aplikacji dla inteligentnego domu na IP: działa przez **Thread**, **Wi-Fi** i **Ethernet**, a BLE służy do pierwszego dołączenia urządzenia. Model danych pochodzi z Zigbee Cluster Library (węzeł → punkty końcowe → klastry → atrybuty i komendy). Uwierzytelnianie urządzeń certyfikatami (atestacja producenta), lokalne sterowanie bez chmury, **multi-admin** — jedno urządzenie obsługiwane naraz przez kilka ekosystemów.

### Porównanie

| Cecha | BLE | Zigbee | Thread (+ Matter) | Wi-Fi |
|---|---|---|---|---|
| Szybkość PHY | 1–2 Mb/s (125 kb/s Coded) | 250 kb/s | 250 kb/s | do Gb/s |
| Topologia | gwiazda (+ Mesh) | siatka | siatka IPv6 | gwiazda |
| Energia węzła | bardzo mała | mała | mała (SED) | duża |
| Dostęp z IP | przez bramę/telefon | przez bramę | natywnie (router brzegowy) | natywnie |

## Przykład rozwiązany

Czujnik BLE rozgłasza 31 B danych na trzech kanałach (PHY 1M): pakiet trwa 376 µs. Przy prądzie nadawania 5,3 mA, odbioru 5,4 mA (krótkie nasłuchy przy przełączaniu kanałów), napięciu 3 V i stałym narzucie wybudzenia 15 µJ jedno zdarzenie kosztuje 40,2 µJ. Z prądem snu 2 µA i baterią CR2032 (220 mAh, 80% użyteczne):

| Interwał | Moc średnia | Czas pracy |
|---|---|---|
| 0,1 s | 408,3 µW | 0,1 roku |
| 1 s | 46,2 µW | 1,3 roku |
| 10 s | 10,0 µW | 6,0 lat (sen jest już dominujący; w praktyce ogranicza też samorozładowanie) |

Sieć 802.15.4 z niesynchronicznym CSMA-CA (ramki z 40 B danych, każdy węzeł 2 ramki/s, bez retransmisji MAC): przy 5 węzłach dostarczono 99,6% ramek, przy 50 — 96,0%, przy 100 — 88,8%, przy 200 — tylko 67,5%, a przepływność użyteczna (86,4 kb/s) to zaledwie jedna trzecia z 250 kb/s. Retransmisje poprawiają dostarczanie przy małym obciążeniu, ale przy dużym same zwiększają ruch.

## Typowe pułapki

- **Krótki interwał rozgłaszania „żeby było szybciej”** — bateria na tygodnie zamiast lat.
- **Zakłócenia od Wi-Fi** — kanały 802.15.4 nakładają się na kanały Wi-Fi; kanały 15, 20, 25, 26 leżą między kanałami Wi-Fi 1, 6, 11.
- **Urządzenia uśpione jako routery** — router w siatce musi stale słuchać; zasilanie bateryjne tylko dla urządzeń końcowych.
- **Zakładanie zasięgu z karty katalogowej** — ciało człowieka, ściany żelbetowe i metalowe obudowy tłumią 2,4 GHz o kilkanaście–kilkadziesiąt dB.
- **Stała wartość klucza lub kodu parowania wpisana w firmware** — jedno urządzenie zdradza wszystkie.

## Ćwiczenie komputerowe

Energia rozgłaszania BLE i czas pracy na baterii, symulacja niesynchronicznego CSMA-CA w sieci 802.15.4 przy rosnącej liczbie węzłów:

```python
import heapq
import numpy as np
rng = np.random.default_rng(6)

# --- BLE: energia rozgłaszania (advertising) ---
def ble_adv(payload_B=31, kanaly=3, I_tx=5.3e-3, I_rx=5.4e-3, V=3.0, narzut_mJ=0.015):
    pdu = 1 + 4 + 2 + 6 + payload_B + 3                   # preambuła, adres dostępu, nagłówek, AdvA, dane, CRC
    t_pak = pdu*8/1e6                                      # PHY 1M
    t_przelacz = 150e-6                                    # przejście między kanałami 37/38/39 (z krótkim nasłuchem)
    E = kanaly*(t_pak*I_tx*V + t_przelacz*I_rx*V) + narzut_mJ*1e-3
    return E, t_pak
E, t = ble_adv()
print(f"pakiet rozgłoszeniowy {t*1e6:.0f} µs, energia jednego zdarzenia {E*1e6:.1f} µJ")
I_sen, V, Q = 2e-6, 3.0, 0.220*3600*0.8                    # sen 2 µA, CR2032 220 mAh, 80 % użyteczne
for T in (0.1, 1.0, 10.0):
    P = E/T + I_sen*V
    print(f"interwał {T:5.1f} s: moc średnia {P*1e6:6.1f} µW -> CR2032 na {Q*V/P/86400/365:5.1f} roku")

# --- IEEE 802.15.4: niesynchroniczny CSMA-CA, symulacja w okresach backoff (320 µs) ---
def csma(N, ladunek_B=40, lam_na_wezel=1.0, czas=60.0, minBE=3, maxBE=5, maxBackoffs=4):
    Tbo = 320e-6
    ramka_slotow = int(np.ceil(((6 + 9 + ladunek_B + 2)*8/250e3) / Tbo))   # SHR+PHR, nagłówek MAC, dane, FCS
    sloty = int(czas/Tbo)
    # zgłoszenia: proces Poissona w każdym węźle
    przyjscia = [sorted(rng.integers(0, sloty, rng.poisson(lam_na_wezel*czas))) for _ in range(N)]
    stan = []                                              # (slot_próby, węzeł, NB, BE)
    for w, lst in enumerate(przyjscia):
        for s in lst:
            stan.append((int(s + rng.integers(0, 2**minBE)), w, 0, minBE))
    heapq.heapify(stan)
    ok = kolizje = odrzucone = 0
    transmisje = []                                        # (start, koniec)
    while stan:
        s, w, NB, BE = heapq.heappop(stan)
        zajety = any(a <= s < b for a, b in transmisje[-4:])
        if zajety:                                         # CCA: w kanale trwa nadawanie
            NB += 1; BE = min(BE + 1, maxBE)
            if NB > maxBackoffs:
                odrzucone += 1
            else:
                heapq.heappush(stan, (int(s + 1 + rng.integers(0, 2**BE)), w, NB, BE))
            continue
        # kanał wolny: nadawanie po obrocie RX->TX (ok. 1 slot) – w tym czasie inni też mogą uznać kanał za wolny
        start, koniec = s + 1, s + 1 + ramka_slotow
        transmisje.append((start, koniec))
    transmisje.sort()
    for i, (a, b) in enumerate(transmisje):
        nak = (i > 0 and transmisje[i-1][1] > a) or (i + 1 < len(transmisje) and transmisje[i+1][0] < b)
        kolizje += nak; ok += not nak
    wszystkie = ok + kolizje + odrzucone
    return ok/wszystkie, ok*ladunek_B*8/czas
for N in (5, 20, 50, 100, 200):
    pdr, thr = csma(N, lam_na_wezel=2.0)
    print(f"{N:3d} węzłów × 2 ramki/s: dostarczono {pdr*100:5.1f} %, przepływność użyteczna {thr/1e3:5.1f} kb/s")
```

Rozszerzenia: dodaj retransmisje MAC (do 3 prób po braku ACK) i potwierdzenia; porównaj PHY 1M, 2M i Coded S=8 pod względem energii pakietu; dodaj losowe opóźnienie rozgłaszania i policz prawdopodobieństwo kolizji dwóch beaconów o tym samym interwale; uruchom symulację sieci Thread w OpenThread (OTNS).

## Zadania

1. Ile trwa nadanie pakietu rozgłoszeniowego BLE z 20 B danych w PHY 1M i 2M (pomijając różnicę długości preambuły)?
2. Dlaczego kanały rozgłoszeniowe BLE wybrano tak, a nie inaczej?
3. Ile trwa jeden okres backoff w 802.15.4 w paśmie 2,4 GHz i z czego to wynika?
4. Co odróżnia Thread od Zigbee z punktu widzenia integracji z siecią domową?
5. Jaką rolę pełni BLE w urządzeniu Matter działającym przez Thread?

<details>
<summary>Odpowiedzi</summary>

1. PDU 1 + 4 + 2 + 6 + 20 + 3 = 36 B = 288 bitów: 288 µs w 1M i 144 µs w 2M
2. Leżą (2402, 2426, 2480 MHz) poza głównymi kanałami Wi-Fi 1, 6, 11 i są rozstawione w paśmie, by zakłócenie wąskopasmowe nie blokowało wszystkich trzech
3. 20 symboli × 16 µs = 320 µs (symbol O-QPSK przenosi 4 bity przy 62,5 ksymb/s)
4. Thread przenosi IPv6 do samego urządzenia — router brzegowy tylko routuje pakiety, bez tłumaczenia protokołu aplikacji; Zigbee wymaga bramy tłumaczącej
5. Służy do pierwszego dołączenia (commissioning) — przekazania poświadczeń sieci Thread z telefonu lub kontrolera; potem komunikacja idzie przez Thread/IP
</details>

## Źródła

- [Bluetooth Core Specification 6.0 (HTML)](https://bluetooth.com/wp-content/uploads/Files/Specification/HTML/Core-60/out/en/index-en.html)
- [OpenThread — Thread Primer](https://openthread.io/guides/thread-primer)
- [13.08 Kanał radiowy i systemy](../13-telekomunikacja/08-kanal-radiowy-i-systemy.md)
- [14.07 Sieci komórkowe i IoT](../14-sieci-telekomunikacyjne/07-sieci-komorkowe-i-iot.md)
