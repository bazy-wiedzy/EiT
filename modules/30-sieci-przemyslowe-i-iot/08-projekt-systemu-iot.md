# 30.08 — Projekt systemu IoT: energia, aktualizacje, skalowanie

## Po co to jest

Działający prototyp czujnika na biurku to może 10% pracy. Prawdziwy system IoT musi przez lata pracować na baterii, dać się zaktualizować zdalnie (bez wizyty technika u 10 000 urządzeń), przetrwać awarie serwera i sieci, być bezpieczny i dostarczać dane, którym można ufać. Ten temat zbiera decyzje projektowe na poziomie systemu i uczy je liczyć: budżet energii, koszt aktualizacji, zachowanie floty przy awarii.

## Teoria w pigułce

### Budżet energii węzła

Moc średnia:

$$\bar P = \frac{E_{pomiar} + E_{wiad}}{T} + P_{sen} + P_{samorozł}$$

- $E_{wiad}$ obejmuje całą sesję radiową: wybudzenie, kalibrację oscylatora, dołączenie do sieci lub zestawienie połączenia, nadawanie, okna odbiorcze, potwierdzenia — dla Wi-Fi i komórek często o rząd wielkości więcej niż sam czas nadawania.
- $P_{sen}$ — prąd snu mikrokontrolera z RTC, radia, czujników, regulatora napięcia i **dzielników pomiarowych** (dzielnik 1 MΩ na 3,6 V to 3,6 µA — więcej niż sen MCU).
- Czas pracy $t = Q_{bat}/\bar P$, gdzie $Q_{bat}$ to użyteczna energia ogniwa przy danym prądzie szczytowym i temperaturze (ogniwa litowo-tionylowe nie lubią impulsów 200 mA — stosuje się kondensator buforowy lub superkondensator, ogniwa hybrydowe).
- Długie życie ogranicza też samorozładowanie i starzenie ogniwa (rzędu 10–20 lat dla najlepszych ogniw litowych).
- Gdy sen dominuje, dalsze wydłużanie interwału nic nie daje — trzeba walczyć o mikroampery snu.
- **Pozyskiwanie energii** (fotowoltaika wewnątrz budynków, termoelektryka, drgania) z magazynem w superkondensatorze lub akumulatorze — budżet liczony na najgorszy okres (zima, noc).

### Oprogramowanie urządzenia

- Architektura zdarzeniowa: sen → przerwanie (RTC, czujnik) → pomiar → decyzja (wysłać teraz? zbuforować? agregować?) → sen. **Wysyłanie na zmianę** (z progiem i maksymalnym odstępem „jestem żywy”) zamiast stałego okresu.
- **Watchdog** i bezpieczny stan po resecie; licznik restartów i przyczyna resetu w telemetrii.
- Synchronizacja czasu (z sieci, z serwera) — znaczniki czasu pomiarów buforowanych offline.

### Aktualizacje zdalne (OTA, FOTA)

- Wymagania: obraz **podpisany** (weryfikacja przed uruchomieniem, [28.06](../28-bezpieczenstwo-i-kryptografia/06-bezpieczenstwo-systemow-wbudowanych.md)), schemat **A/B** lub z bootloaderem wymiany (MCUboot) i **automatycznym wycofaniem**, gdy nowy obraz nie potwierdzi poprawnego działania; ochrona przed cofnięciem wersji; wznawianie przerwanej transmisji.
- Koszt transmisji decyduje o wykonalności: w LoRaWAN z limitem duty cycle pełny obraz może wymagać wielu godzin i rozsyłania grupowego (multicast + fragmentacja z kodowaniem nadmiarowym, specyfikacje LoRa Alliance TS004/TS005) — dlatego stosuje się **aktualizacje różnicowe** (delta) i kompresję.
- Wdrażanie etapami (*staged rollout*): najpierw 1% floty, obserwacja, potem reszta.
- W UE wymagania **Cyber Resilience Act** (rozporządzenie 2024/2847) i normy EN 18031 dla urządzeń radiowych obejmują m.in. bezpieczne aktualizacje i wsparcie przez deklarowany okres ([28.08](../28-bezpieczenstwo-i-kryptografia/08-bezpieczenstwo-sieci-i-iot.md)).

### Strona serwerowa

- **Rejestr urządzeń** i tożsamość: unikalne klucze lub certyfikaty wgrywane w produkcji (najlepiej w bezpiecznym elemencie), cykl życia: produkcja → dołączenie → praca → wycofanie (unieważnienie poświadczeń).
- **Cyfrowy bliźniak / cień urządzenia**: serwer przechowuje stan zgłoszony i pożądany (np. konfigurację), a urządzenie synchronizuje się przy połączeniu — działa przy urządzeniach rzadko osiągalnych.
- **Dane szeregów czasowych**: baza zoptymalizowana pod czas (InfluxDB, TimescaleDB), retencja i agregacja (surowe dane 30 dni, średnie godzinowe latami), kontrola jakości (zakresy, zamrożone wartości, skoki).
- **Skalowanie**: broker i serwery poziomo, kolejki między etapami przetwarzania.
- **Odporność floty**: po awarii serwera wszystkie urządzenia próbują połączyć się jednocześnie (*thundering herd*). Stały odstęp ponowień i backoff wykładniczy bez losowości utrzymują urządzenia w zsynchronizowanych falach; **backoff wykładniczy z losowym rozrzutem** (*full jitter*: czekaj losowo w przedziale $[0, 2^k \cdot T_0]$) rozprasza je w czasie.

### Bezpieczeństwo całego systemu

Model zagrożeń na każdym etapie: urządzenie (dostęp fizyczny, debug, odczyt pamięci), łącze radiowe (podsłuch, powtórzenie, zagłuszanie), brama, chmura (API, uprawnienia), aplikacja. Zasady: brak domyślnych haseł, unikalne klucze, szyfrowanie i uwierzytelnianie end-to-end, minimalne uprawnienia, możliwość aktualizacji, rejestrowanie zdarzeń. Norma konsumencka ETSI EN 303 645, przemysłowa IEC 62443.

## Przykład rozwiązany

Węzeł z pomiarem 50 ms przy 2 mA i dwoma ogniwami litowymi AA (2 × 2600 mAh, 85% użyteczne, samorozładowanie 1%/rok), 3,3 V. Szacunkowe energie sesji: Wi-Fi z łączeniem i TLS 475 mJ, BLE 0,04 mJ, LoRaWAN SF7 10,3 mJ, SF12 197,9 mJ, NB-IoT w PSM 528 mJ; prądy snu 2–20 µA.

| Wysyłka co | Wi-Fi | BLE | LoRaWAN SF7 | LoRaWAN SF12 | NB-IoT |
|---|---|---|---|---|---|
| 60 s | 0,2 roku | > 15 lat | 8,3 roku | 0,5 roku | 0,2 roku |
| 15 min | 2,7 roku | > 15 lat | > 15 lat | 6,8 roku | 2,7 roku |
| 1 h | 7,8 roku | > 15 lat | > 15 lat | > 15 lat | 9,4 roku |

„> 15 lat” oznacza, że ogranicza już starzenie ogniwa, nie zużycie. BLE wygrywa energią, ale ma zasięg kilkunastu metrów i wymaga bramy w pobliżu; przy wysyłce co godzinę nawet Wi-Fi i NB-IoT są realne.

Aktualizacja obrazu 256 kB: przez LoRaWAN SF7 z limitem 1% (51 B na ramkę 103 ms) — 14,66 h (stąd aktualizacje różnicowe i multicast), przez NB-IoT (~20 kb/s efektywnie) — 104,9 s, przez BLE 2M — 2,1 s.

Awaria serwera obsługującego 200 połączeń/s, 10 000 urządzeń: przy stałym odstępie 30 s lub backoffie wykładniczym bez losowości po 15 rundach wciąż 7000 urządzeń jest niepołączonych (co rundę obsłużono tylko 200 z fali); backoff z pełnym rozrzutem łączy wszystkie po 6 rundach.

## Typowe pułapki

- **Pomiar prądu snu zwykłym multimetrem** — zakres µA wprowadza spadek napięcia (*burden voltage*), który resetuje urządzenie przy impulsie nadawania; stosuje się mierniki o dużej dynamice (Nordic PPK2, Joulescope, rezystor + oscyloskop).
- **Zakładanie pojemności baterii z karty przy 25 °C i małym prądzie** — mróz i impulsy 200 mA zmniejszają ją wielokrotnie.
- **OTA bez wycofania** — jedna wadliwa wersja zamienia flotę w cegły.
- **Wspólny klucz w całej partii** — wyciągnięcie go z jednego urządzenia kompromituje wszystkie.
- **Ponawianie bez losowości** — system sam się dobija po każdej awarii.
- **Brak telemetrii o stanie urządzenia** (napięcie baterii, RSSI, liczba restartów) — awarie widać dopiero, gdy urządzenia milkną.

## Ćwiczenie komputerowe

Budżet energii węzła dla różnych radiów i interwałów, czas aktualizacji OTA i symulacja ponawiania połączeń po awarii serwera:

```python
import numpy as np
rng = np.random.default_rng(8)

# Budżet energii węzła: pomiar + wysyłka co T, reszta to sen (wartości typowe, rząd wielkości)
V = 3.3
radia = {   # energia jednej wysyłki [mJ] (z łączeniem/rejestracją) i prąd snu [µA]
    "Wi-Fi (łączenie z AP + TLS)": (1.2*0.120*V*1e3, 20),
    "BLE (rozgłaszanie)":          (0.04, 2),
    "LoRaWAN SF7":                 (10.3, 2),
    "LoRaWAN SF12":                (197.9, 2),
    "NB-IoT (PSM, dobra pokrywa)": (2.0*0.080*V*1e3, 4),
}
E_pomiar = 0.050*0.002*V*1e3                               # 50 ms pomiaru przy 2 mA
Q_bat = 2*2.6*3600*V*0.85                                  # 2 × AA litowe 2600 mAh, 85 % użyteczne [J]
P_sd = 0.01*Q_bat/(365*86400)                              # samorozładowanie 1 %/rok jako stała 'moc' strat
for T in (60, 900, 3600):
    print(f"--- wysyłka co {T} s ---")
    for n, (E_msg, I_sen) in radia.items():
        P = (E_pomiar + E_msg)*1e-3/T + I_sen*1e-6*V
        lata = Q_bat / (P + P_sd) / (365*86400)
        opis = f"{lata:5.1f} lat" if lata < 15 else "> 15 lat (ogranicza starzenie ogniwa)"
        print(f"{n:30s}: P = {P*1e6:8.1f} µW -> {opis}")

# OTA: obraz 256 kB, ile trwa i ile energii kosztuje
obraz = 256*1024
for n, R_eff in [("LoRaWAN SF7 (1 % duty cycle, 51 B/ramkę, 103 ms)", 51/(0.1027/0.01)),
                 ("NB-IoT (~20 kb/s efektywnie)", 20e3/8), ("BLE 2M (~1 Mb/s efektywnie)", 1e6/8)]:
    t = obraz / R_eff
    print(f"OTA przez {n}: {t/3600:8.2f} h" if t > 3600 else f"OTA przez {n}: {t:8.1f} s")

# Efekt 'stada' po awarii serwera: 10 000 urządzeń ponawia połączenie
N, pojemnosc = 10000, 200                                  # serwer obsłuży 200 połączeń na sekundę
for nazwa, gen in [("stały odstęp 30 s", lambda k: np.full(N, 30.0*(k+1))),
                   ("wykładniczy backoff bez losowości", lambda k: np.full(N, 2.0**k)),
                   ("wykładniczy backoff z pełnym jitterem", lambda k: rng.uniform(0, 2.0**k, N))]:
    pozostale = N; t0 = 0.0; prob = 0
    czasy = np.zeros(N)
    while pozostale and prob < 15:
        t_pr = t0 + gen(prob)[:pozostale]
        sekundy, ile = np.unique(np.floor(t_pr), return_counts=True)
        obsluzone = np.minimum(ile, pojemnosc).sum()
        pozostale -= obsluzone
        t0 = t_pr.max() if pozostale else t0
        prob += 1
    print(f"{nazwa:38s}: po {prob:2d} rundach niepołączonych {pozostale:5d}")
```

Rozszerzenia: dodaj ogniwo zasilane panelem PV 2 cm² z profilem nasłonecznienia (zima/lato) i sprawdź, czy węzeł przetrwa grudzień; wprowadź wysyłanie na zmianę (próg 0,5 °C) z losowym przebiegiem temperatury i policz oszczędność; zasymuluj aktualizację różnicową (zmiana 5% obrazu) przez LoRaWAN.

## Zadania

1. Węzeł śpi przy 3 µA (3,3 V) i co 10 minut wysyła wiadomość kosztującą 20 mJ. Ile wynosi moc średnia i który składnik dominuje?
2. Dlaczego dzielnik napięcia do pomiaru baterii potrafi skrócić czas pracy o połowę i jak temu zapobiec?
3. Wymień trzy elementy bezpiecznego mechanizmu aktualizacji OTA.
4. Na czym polega backoff wykładniczy z pełnym rozrzutem i dlaczego jest lepszy od stałego odstępu?
5. Po co serwerowi „cień urządzenia” przy urządzeniach w PSM?

<details>
<summary>Odpowiedzi</summary>

1. Wiadomości: 20 mJ / 600 s = 33,3 µW; sen: 9,9 µW; razem ok. 43 µW — dominują wiadomości
2. Dzielnik o rezystancji 1 MΩ pobiera stale µA porównywalne z prądem snu; zasila się go przez tranzystor kluczujący tylko na czas pomiaru (lub używa wewnętrznego pomiaru zasilania MCU)
3. Podpis cyfrowy obrazu weryfikowany przed uruchomieniem, dwie partycje (A/B) z automatycznym wycofaniem przy braku potwierdzenia, ochrona przed cofnięciem wersji (licznik wersji); dodatkowo wznawianie transmisji i wdrażanie etapami
4. Po $k$-tej nieudanej próbie urządzenie czeka losowy czas z przedziału $[0, 2^k T_0]$; losowość rozprasza próby urządzeń w czasie, więc serwer nie dostaje zsynchronizowanych fal przekraczających jego pojemność
5. Urządzenie jest przez większość czasu nieosiągalne — serwer zapisuje pożądaną konfigurację w cieniu, a urządzenie pobiera ją przy najbliższym połączeniu; aplikacje czytają ostatni zgłoszony stan bez budzenia urządzenia
</details>

## Źródła

- [LoRa Alliance — LoRaWAN 1.0.4 Specification Package](https://lora-alliance.org/resource-hub/lorawan-104-specification-package) — także specyfikacje fragmentacji i multicastu
- [GSMA — Mobile IoT Deployment Guide (PDF, 2026)](https://www.gsma.com/solutions-and-impact/technologies/internet-of-things/wp-content/uploads/2026/02/Mobile-IoT-Deployment-Guide-digital.pdf) — PSM i eDRX
- [MCUboot — dokumentacja](https://docs.mcuboot.com/)
- [26.08 Aktualizacje i niezawodność](../26-rtos-i-embedded-linux/08-aktualizacje-i-niezawodnosc.md)
- [15.08 Baterie i falowniki](../15-energoelektronika-zasilanie/08-baterie-i-falowniki.md)
