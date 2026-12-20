# 31.08 — ADAS i cyberbezpieczeństwo pojazdu

## Po co to jest

Systemy wspomagania kierowcy (ADAS) — automatyczne hamowanie awaryjne, adaptacyjny tempomat, utrzymanie pasa ruchu — są w UE obowiązkowe w nowych samochodach i stanowią pierwszy krok do jazdy automatycznej. Każdy z nich to łańcuch: czujniki → percepcja i fuzja → decyzja → wykonanie, z twardymi wymaganiami czasowymi. Jednocześnie pojazd połączony z internetem (telematyka, aktualizacje zdalne, aplikacje) stał się celem ataków — od 2024 r. każdy nowy typ pojazdu w UE musi mieć homologację cyberbezpieczeństwa. Ten temat łączy oba obszary, bo właśnie w ADAS skutki ataku są najgroźniejsze.

## Teoria w pigułce

### Poziomy automatyzacji (SAE J3016)

0 — brak; 1 — wspomaganie jednej osi (tempomat adaptacyjny **albo** utrzymanie pasa); 2 — częściowa automatyzacja (obie osie, kierowca stale nadzoruje); 3 — warunkowa (system prowadzi w określonych warunkach, kierowca przejmuje na wezwanie); 4 — wysoka (w obszarze działania bez kierowcy); 5 — pełna. Poziomy 0–2 to ADAS, 3+ to jazda automatyczna.

### Czujniki

| Czujnik | Mocne strony | Słabe strony |
|---|---|---|
| Kamera | klasyfikacja (znaki, piesi, pasy), tania | słaba ocena odległości, światło, pogoda |
| Radar 77 GHz (FMCW, [M07](../../masters/M07-radiolokacja-i-radionawigacja/)) | odległość i prędkość wprost, pogoda | słaba rozdzielczość kątowa (poprawia radar obrazujący 4D) |
| Lidar | dokładna chmura punktów 3D | koszt, warunki atmosferyczne |
| Ultradźwięki | parkowanie, tanio | zasięg kilku metrów |
| GNSS/IMU, mapy | położenie globalne | dokładność, dostępność sygnału |

**Fuzja** łączy pomiary (filtr Kalmana i jego rozszerzenia, [M01](../../masters/M01-estymacja-detekcja-filtracja/)) na poziomie obiektów lub surowych danych; śledzenie obiektów, przewidywanie trajektorii, planowanie ruchu.

### Automatyczne hamowanie awaryjne (AEB)

- **Czas do zderzenia** $TTC = d/v_{wzgl}$ — podstawowa miara pilności. Typowa sekwencja: ostrzeżenie (FCW) przy TTC rzędu 2–3 s, hamowanie częściowe, a pełne hamowanie przy TTC ok. 1–1,5 s.
- **Droga zatrzymania** = droga przejechana w czasie opóźnień (percepcja, decyzja, siłownik hamulca) + droga narastania opóźnienia (ograniczony zryw) + droga hamowania pełnego $v^2/(2a)$. Każde 100 ms opóźnienia przy 90 km/h to 2,5 m.
- Wymagania homologacyjne (UN R152) i oceny Euro NCAP (scenariusze samochód–samochód, pieszy, rowerzysta, motocyklista z celami testowymi według ISO 19206).
- Fałszywe zadziałanie też jest niebezpieczne (najechanie z tyłu przez inny pojazd) — to zagadnienie zarówno bezpieczeństwa funkcjonalnego, jak i SOTIF.

### Cyberbezpieczeństwo pojazdu

- **Powierzchnia ataku**: złącze OBD, telematyka (modem komórkowy), Wi-Fi i Bluetooth multimediów, klucz zbliżeniowy (ataki przekaźnikowe), ładowanie pojazdów elektrycznych, aktualizacje zdalne, aplikacje i serwery producenta, czujniki (oślepianie, podszywanie się pod GNSS).
- Znane ataki pokazały drogę: zdalne przejęcie multimediów → przeprogramowanie bramy → wstrzykiwanie ramek CAN do hamulców i układu kierowniczego.
- **UN R155** — homologacja **systemu zarządzania cyberbezpieczeństwem** (CSMS) producenta (procesy oceny ryzyka, monitorowania i reagowania przez cały cykl życia) i typu pojazdu; obowiązuje w UE dla wszystkich nowych pojazdów od lipca 2024. **UN R156** — system zarządzania aktualizacjami oprogramowania (SUMS), w tym identyfikatory wersji oprogramowania związane z homologacją (RXSWIN). **ISO/SAE 21434** — inżynieria cyberbezpieczeństwa (analiza zagrożeń i ocena ryzyka TARA, cele i wymagania, weryfikacja), **ISO 24089** — inżynieria aktualizacji.
- **Architektura obrony w głąb**: segmentacja sieci (bramy i zapory między domenami), bezpieczny rozruch i podpisane aktualizacje ([28.06](../28-bezpieczenstwo-i-kryptografia/06-bezpieczenstwo-systemow-wbudowanych.md)), sprzętowe moduły bezpieczeństwa (HSM) w mikrokontrolerach, uwierzytelnianie diagnostyki (UDS 0x29), **SecOC** na magistralach, MACsec i TLS w Ethernecie, systemy wykrywania włamań (IDS) z raportowaniem do centrum bezpieczeństwa producenta (VSOC).

### SecOC (AUTOSAR)

- Do ramki dołącza się **wartość świeżości** (licznik lub znacznik czasu; w ramce zwykle tylko jej młodsze bity) i **obcięty MAC** (typowo AES-128-CMAC, np. 24–64 bity) liczony z identyfikatora, danych i pełnej wartości świeżości.
- Odbiornik odtwarza pełny licznik z młodszych bitów i ostatniej zaakceptowanej wartości (okno akceptacji), przelicza MAC i porównuje; ramka powtórzona (stary licznik) lub zmieniona jest odrzucana.
- Obcięcie MAC to kompromis między ładunkiem (8 lub 64 B) a odpornością: atakujący może zgadywać, więc odbiornik musi ograniczać tempo prób i raportować błędy weryfikacji (IDS), a klucze muszą być unikalne dla pojazdu.

## Przykład rozwiązany

AEB z opóźnieniem percepcji 200 ms, siłownika 150 ms, zrywem 40 m/s³ i przeszkodą wykrytą z 60 m:

| Prędkość | Sucha nawierzchnia (9 m/s²) | Mokra (5 m/s²) |
|---|---|---|
| 50 km/h | 17,1 m — zdąży | 25,0 m — zdąży |
| 70 km/h | 30,0 m — zdąży | 45,8 m — zdąży |
| 90 km/h | 46,3 m — zdąży | 72,8 m — nie zdąży |
| 110 km/h | 66,0 m — nie zdąży | 106,0 m — nie zdąży |

Przy 90 km/h na suchej nawierzchni skrócenie percepcji ze 500 do 100 ms skraca drogę zatrzymania z 53,8 do 43,8 m. Czas do zderzenia: 90 km/h za pojazdem jadącym 60 km/h w odległości 40 m — 4,80 s (czas na ostrzeżenie); 50 km/h do nieruchomej przeszkody z 25 m — 1,80 s (hamowanie).

SecOC: ramka z danymi `10 27`, młodszym bajtem licznika i 24-bitowym MAC to `10 27 E9 C6 4A E0`. Odbiornik akceptuje ją raz; powtórzona (atak powtórzeniowy) i zmieniona o jeden bit — odrzucone. Przy 24-bitowym MAC i 100 próbach zgadywania na sekundę atakujący trafia średnio po 1,9 doby, przy 32 bitach po 1,36 roku, przy 64 bitach — nigdy w praktyce. Dlatego krótkie MAC wymagają wykrywania i ograniczania prób.

## Typowe pułapki

- **Liczenie drogi hamowania bez opóźnień układu** — 350 ms przy 90 km/h to prawie 9 m.
- **Fuzja czujników bez synchronizacji czasu** — pomiary sprzed różnych chwil dają „duchy” i przesunięte obiekty.
- **Brama CAN jako jedyna obrona** — po jej przejęciu cała sieć jest otwarta; potrzebne są uwierzytelnianie ramek i IDS.
- **Wspólny klucz SecOC dla całej floty** — wydobycie go z jednego sterownika otwiera wszystkie pojazdy.
- **Licznik świeżości nieodporny na restart** — po resecie sterownik akceptuje stare ramki albo odrzuca wszystkie nowe; potrzebna synchronizacja (np. główny licznik od nadzorcy świeżości).

## Ćwiczenie komputerowe

Droga zatrzymania AEB z opóźnieniami i ograniczonym zrywem, czas do zderzenia oraz model SecOC z licznikiem świeżości, wykrywaniem powtórzeń i oceną obciętego MAC:

```python
import hmac, hashlib, struct
import numpy as np

# --- AEB: czy zdążymy zatrzymać się przed nieruchomą przeszkodą? ---
def aeb(v_kmh, t_det, t_ster, a_max=9.0, jerk=40.0, odl_wykr=60.0):
    """t_det: opóźnienie percepcji (czujnik + fuzja), t_ster: siłownik hamulca; narastanie opóźnienia z ograniczonym zrywem."""
    v = v_kmh/3.6
    s_opozn = v*(t_det + t_ster)
    t_nar = a_max/jerk                                     # czas narastania hamowania
    s_nar = v*t_nar - jerk*t_nar**3/6
    v_po = v - a_max*t_nar/2
    s_ham = v_po**2/(2*a_max)
    s = s_opozn + s_nar + s_ham
    return s, s <= odl_wykr
for v in (50, 70, 90, 110):
    for naw, a in (("sucha", 9.0), ("mokra", 5.0)):
        s, ok = aeb(v, 0.2, 0.15, a_max=a)
        print(f"{v:3d} km/h, nawierzchnia {naw}: droga zatrzymania {s:5.1f} m -> "
              f"{'zdąży' if ok else 'nie zdąży'} (przeszkoda wykryta z 60 m)")
s1, _ = aeb(90, 0.1, 0.15); s2, _ = aeb(90, 0.5, 0.15)
print(f"90 km/h, sucho: percepcja 100 ms -> {s1:.1f} m, 500 ms -> {s2:.1f} m (każde 100 ms to {90/3.6*0.1:.1f} m)")
# Czas do zderzenia (TTC) i progi ostrzeżenia
for v_wl, v_cel, d in [(90, 60, 40), (50, 0, 25), (130, 120, 30)]:
    dv = (v_wl - v_cel)/3.6
    print(f"własna {v_wl} km/h, cel {v_cel} km/h, odległość {d} m: TTC = {d/dv:.2f} s")

# --- SecOC: uwierzytelnianie ramek z licznikiem świeżości i obciętym MAC ---
klucz = bytes(range(16))
def secoc_tx(id_pdu, dane, licznik, mac_bit=24, fv_bit=8):
    m = struct.pack(">H", id_pdu) + dane + struct.pack(">Q", licznik)
    mac = hmac.new(klucz, m, hashlib.sha256).digest()      # w AUTOSAR typowo AES-128-CMAC; tu HMAC dla prostoty
    return dane + bytes([licznik & ((1 << fv_bit) - 1)]) + mac[:mac_bit//8]
def secoc_rx(id_pdu, ramka, ostatni, okno=16, mac_bit=24):
    dane, fv_lo, mac = ramka[:-1-mac_bit//8], ramka[-1-mac_bit//8], ramka[-mac_bit//8:]
    for kand in range(ostatni + 1, ostatni + 1 + okno):    # odtworzenie pełnego licznika z młodszych bitów
        if kand & 0xFF == fv_lo:
            if hmac.compare_digest(secoc_tx(id_pdu, dane, kand)[-mac_bit//8:], mac):
                return True, kand
            break
    return False, ostatni
ostatni = 1000
r = secoc_tx(0x123, bytes([0x10, 0x27]), 1001)
print(f"\nramka SecOC: {r.hex(' ')}")
ok, ostatni = secoc_rx(0x123, r, ostatni); print("odbiór poprawnej ramki:", ok)
ok, _ = secoc_rx(0x123, r, ostatni); print("ponowne odtworzenie tej samej ramki (atak powtórzeniowy):", ok)
zm = bytearray(r); zm[0] ^= 0x01
ok, _ = secoc_rx(0x123, bytes(zm), ostatni); print("zmieniona ramka:", ok)
for bity in (24, 32, 64):
    p = 2.0**-bity
    t = 1/p/100
    opis = f"{t/86400:.1f} doby" if t < 86400*365 else f"{t/86400/365:.2e} lat"
    print(f"MAC obcięty do {bity} bitów: P(odgadnięcia) = {p:.1e}; przy 100 próbach/s oczekiwany sukces po {opis}")
```

Rozszerzenia: dodaj pomiar odległości z szumem i filtr Kalmana estymujący prędkość względną, a decyzję o hamowaniu oprzyj na TTC z estymaty; zastąp HMAC algorytmem AES-CMAC (biblioteka cryptography) i porównaj z wektorami testowymi RFC 4493; dodaj prosty IDS liczący odrzucone ramki SecOC na sekundę i wszczynający alarm.

## Zadania

1. Pojazd jedzie 72 km/h, opóźnienie całego łańcucha AEB wynosi 0,4 s. Jaką drogę przejedzie, zanim hamulce zaczną działać?
2. Czym różni się poziom 2 od poziomu 3 automatyzacji?
3. Czego dotyczy UN R155, a czego UN R156?
4. Dlaczego w ramce SecOC przesyła się tylko młodsze bity licznika świeżości?
5. Wymień trzy wektory ataku na pojazd połączony z internetem.

<details>
<summary>Odpowiedzi</summary>

1. 20 m/s × 0,4 s = 8 m
2. Na poziomie 2 kierowca stale nadzoruje jazdę i odpowiada za nią; na poziomie 3 system prowadzi w określonych warunkach, a kierowca może zająć się czym innym, ale musi przejąć kierowanie na wezwanie
3. R155 — system zarządzania cyberbezpieczeństwem producenta i homologacja typu pojazdu w zakresie cyberbezpieczeństwa; R156 — system zarządzania aktualizacjami oprogramowania i bezpieczne aktualizacje (także zdalne)
4. Dla oszczędności miejsca w ramce (8 B w CAN CC); pełną wartość odbiornik odtwarza z ostatniej zaakceptowanej, a MAC liczony jest z pełnej wartości, więc ochrona przed powtórzeniem pozostaje
5. Np. modem telematyczny i serwery producenta, multimedia przez Bluetooth/Wi-Fi, złącze OBD (urządzenia podłączane), klucz zbliżeniowy (przekaźnik), stacje ładowania, aktualizacje zdalne, podszywanie się pod GNSS
</details>

## Źródła

- [UN Regulation No. 155 — cyber security and CSMS (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2025/5/oj/eng)
- [UN Regulation No. 156 — software update and SUMS (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2021/388/oj)
- [AUTOSAR — Specification of Secure Onboard Communication Protocol (PDF, R24-11)](https://autosar.org/fileadmin/standards/R24-11/FO/AUTOSAR_FO_PRS_SecOcProtocol.pdf)
- [Euro NCAP — Crash Avoidance Frontal Collisions Protocol v1.2 (PDF, 2026)](https://cdn.euroncap.com/cars/assets/Euro_NCAP_Protocol_Crash_Avoidance_Frontal_Collisions_v1_2_220d87e28a.pdf)
- [UK VCA — Cyber Security and Software Updating](https://www.vehicle-certification-agency.gov.uk/connected-and-automated-vehicles/cyber-security-and-software-updating/)
- [28.08 Bezpieczeństwo sieci i IoT](../28-bezpieczenstwo-i-kryptografia/08-bezpieczenstwo-sieci-i-iot.md)
