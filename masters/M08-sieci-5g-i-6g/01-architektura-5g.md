# M08.01 — Architektura systemu 5G: RAN, rdzeń 5GC i budżet opóźnienia

> ścieżka magisterska (II stopień)

## Po co to jest

Sieć 5G to nie tylko nowy interfejs radiowy, ale przede wszystkim nowa architektura: rdzeń zbudowany z usług programowych komunikujących się przez HTTP, podzielona stacja bazowa (jednostki centralne, rozproszone i radiowe), płaszczyzna użytkownika przenoszona na brzeg sieci, wirtualne sieci logiczne (slicing) dla różnych zastosowań. Żeby projektować prywatne sieci przemysłowe, aplikacje o niskich opóźnieniach czy urządzenia IoT pracujące w 5G, trzeba rozumieć, gdzie powstaje opóźnienie i który element sieci za co odpowiada.

## Teoria w pigułce

### Scenariusze i wymagania (IMT-2020)

- **eMBB** (rozszerzona łączność szerokopasmowa): szczytowo 20 Gb/s w dół, 10 Gb/s w górę, 100 Mb/s przepływności doświadczanej przez użytkownika.
- **URLLC** (bardzo niezawodna łączność o małym opóźnieniu): 1 ms opóźnienia na interfejsie radiowym, niezawodność $1 - 10^{-5}$ dla pakietu 32 B.
- **mMTC** (masowa łączność urządzeń): $10^6$ urządzeń/km², długi czas pracy na baterii.

5G zdefiniowało 3GPP w Release 15 (2018) i rozwija w kolejnych wydaniach (Rel-16: URLLC i przemysł, TSN; Rel-17: NTN, RedCap, NR do 71 GHz; Rel-18–20: 5G-Advanced).

### Architektura

- **NG-RAN:** stacje gNB; podział funkcjonalny na **CU** (jednostka centralna: RRC, SDAP, PDCP — podział CU-CP/CU-UP), **DU** (RLC, MAC, wyższa część PHY) i **RU** (niższa część PHY, RF). Interfejsy: F1 (CU–DU, podział opcji 2), fronthaul (DU–RU, podział 7.2x w O-RAN, [05](05-sieci-transportowe-dwdm-i-fronthaul.md)), Xn (między gNB), NG (do rdzenia).
- **5GC — architektura oparta na usługach (SBA):** funkcje sieciowe udostępniają usługi przez interfejsy HTTP/2 + JSON:
  - **AMF** — dostęp i mobilność (rejestracja, przełączenia, NAS),
  - **SMF** — sesje PDU, wybór i sterowanie UPF (protokół PFCP),
  - **UPF** — płaszczyzna użytkownika: przekazywanie pakietów, tunelowanie GTP-U, QoS, punkt styku z siecią danych; może być w centrum lub lokalnie (MEC),
  - **AUSF/UDM** — uwierzytelnianie (5G-AKA, EAP-AKA') i dane abonentów, **PCF** — polityki, **NRF** — rejestr funkcji, **NSSF** — wybór plastra sieci, **NEF** — udostępnianie usług sieci aplikacjom.
- **Tryby wdrożenia:** NSA (opcja 3x — NR jako dodatkowa nośna do rdzenia LTE EPC) i SA (opcja 2 — pełne 5G z rdzeniem 5GC; dopiero SA daje slicing, URLLC, nowe QoS).

### QoS

Przepływy QoS (QFI) w ramach sesji PDU; charakterystyki 5QI (typ GBR/non-GBR/delay-critical GBR, budżet opóźnienia pakietu, dopuszczalna stopa strat). SDAP odwzorowuje przepływy na nośniki radiowe (DRB).

### Skąd bierze się opóźnienie

1. Oczekiwanie na okazję nadawczą (zależy od długości slotu — numerologia, [02](02-warstwa-fizyczna-nr.md); minisloty 2–7 symboli).
2. Prośba o przydział (SR) i przydział (grant) w łączu w górę — eliminowane przez przydziały skonfigurowane (configured grant).
3. Transmisja, przetwarzanie w UE i gNB (dekodowanie LDPC, HARQ).
4. Transport do UPF (5 µs/km światłowodu) i dalej do aplikacji — stąd **MEC**: UPF i serwer aplikacji przy stacji bazowej.
5. Retransmisje HARQ (każda dodaje ok. 1–2 slotów) albo powielenie pakietów (PDCP duplication) dla niezawodności bez dodatkowego opóźnienia.

## Przykład rozwiązany

Uproszczony budżet opóźnienia w jedną stronę (UE → aplikacja; przetwarzanie UE + gNB 0,5 ms, UPF + aplikacja 0,15 ms):

| Konfiguracja | Razem |
|---|---|
| µ=0 (15 kHz), slot 14 symboli, z SR/grant, UPF 400 km | 6,15 ms |
| µ=1 (30 kHz), slot 14 symboli, z SR/grant, UPF 400 km | 4,40 ms |
| µ=1, minislot 2 symbole, configured grant, UPF 400 km | 2,76 ms |
| jw., UPF lokalnie (MEC) 10 km | 0,81 ms |
| µ=3 (120 kHz), minislot 2 symbole, configured grant, MEC 10 km | 0,73 ms |

Największy pojedynczy składnik w drugim i trzecim wierszu to światłowód do odległego UPF (2 ms) — bez MEC nie da się zejść poniżej 1 ms. Niezawodność: przy BLER 1% potrzeba trzech prób dla $10^{-6}$; dwie niezależne ścieżki z BLER $10^{-3}$ dają $10^{-6}$ bez czekania na retransmisję.

## Typowe pułapki

- **Utożsamianie 5G z wyższą przepływnością** — w trybie NSA nie ma slicingu, URLLC ani nowego QoS.
- **Mylenie opóźnienia interfejsu radiowego (1 ms) z opóźnieniem end-to-end** — rdzeń, transport i aplikacja dokładają często więcej niż radio.
- **Pominięcie procedury SR/grant** w łączu w górę — dodaje kilka slotów.
- **Prywatna sieć bez lokalnego UPF** — ruch przemysłowy wędruje do rdzenia operatora i z powrotem.
- **Traktowanie niezawodności $10^{-5}$ jako średniej** — wymaganie dotyczy pakietów dostarczonych w zadanym budżecie opóźnienia; spóźniony pakiet to pakiet stracony.

## Ćwiczenie komputerowe

Budżet opóźnienia end-to-end dla różnych numerologii, minislotów, przydziałów skonfigurowanych i położenia UPF oraz niezawodność z retransmisjami i powielaniem:

```python
import numpy as np

# Budżet opóźnienia w jedną stronę (UE -> aplikacja) dla różnych konfiguracji 5G NR
def slot_ms(mu): return 1.0 / 2**mu                   # slot = 14 symboli; 1 ms / 2^mu
def budzet(mu, symbole, upf_km, grant_free, przetw_gnb=0.25, przetw_ue=0.25, upf_ms=0.05, app_ms=0.1):
    T_sym = slot_ms(mu) / 14
    czekanie = T_sym * symbole / 2                     # średnie czekanie na początek okazji nadawczej
    sr = 0 if grant_free else 2 * slot_ms(mu)          # prośba o przydział (SR) + przydział (grant)
    tx = T_sym * symbole
    swiatlowod = upf_km * 5e-3                         # 5 µs/km
    return {"czekanie": czekanie, "SR+grant": sr, "transmisja": tx, "UE+gNB": przetw_ue + przetw_gnb,
            "transport": swiatlowod, "UPF+aplikacja": upf_ms + app_ms}
konf = [("eMBB: µ=0 (15 kHz), slot 14 symb., UPF w centrum 400 km", 0, 14, 400, False),
        ("µ=1 (30 kHz), slot 14 symb., UPF 400 km", 1, 14, 400, False),
        ("URLLC: µ=1, minislot 2 symb., bez SR (configured grant), UPF 400 km", 1, 2, 400, True),
        ("URLLC: µ=1, minislot 2 symb., bez SR, UPF lokalnie (MEC) 10 km", 1, 2, 10, True),
        ("URLLC: µ=3 (120 kHz), minislot 2 symb., bez SR, MEC 10 km", 3, 2, 10, True)]
for opis, mu, sym, km, gf in konf:
    b = budzet(mu, sym, km, gf)
    print(f"{opis}\n   " + ", ".join(f"{k} {v:.3f}" for k, v in b.items()) + f"  ->  razem {sum(b.values()):.2f} ms")

# Niezawodność: retransmisje HARQ a cel 99,999% przy opóźnieniu ograniczonym
bler = 1e-2
for n in (1, 2, 3):
    print(f"BLER pojedynczej transmisji {bler:g}, {n} próba(y): prawdopodobieństwo porażki {bler**n:.0e}")
# Powielenie pakietu przez dwie niezależne ścieżki (PDCP duplication)
p1 = 1e-3
print(f"dwie niezależne ścieżki z BLER {p1:g}: porażka {p1**2:.0e} — bez czekania na retransmisję")
```

Rozszerzenia: uwzględnij zależność czasu przetwarzania UE od numerologii (zdolności przetwarzania N1/N2 z TS 38.214); dodaj retransmisję HARQ do budżetu i znajdź konfigurację spełniającą 1 ms przy $10^{-5}$; porównaj łącze w dół i w górę. Praktycznie: uruchom otwarty rdzeń Open5GS i stację srsRAN w trybie symulowanym (ZeroMQ) i zmierz opóźnienie `ping`.

## Zadania

1. Wymień trzy scenariusze IMT-2020 i po jednym kluczowym wymaganiu każdego.
2. Za co odpowiadają AMF, SMF i UPF?
3. Czym różni się wdrożenie NSA od SA i dlaczego slicing wymaga SA?
4. Serwer aplikacji jest 300 km od stacji bazowej. Ile wynosi samo opóźnienie światłowodu w obie strony?
5. Dlaczego przydział skonfigurowany (configured grant) skraca opóźnienie łącza w górę?

<details>
<summary>Odpowiedzi</summary>

1. eMBB — szczytowo 20 Gb/s w dół; URLLC — 1 ms i niezawodność $1 - 10^{-5}$; mMTC — $10^6$ urządzeń/km²
2. AMF — rejestracja, uwierzytelnianie (z AUSF), mobilność i sygnalizacja NAS; SMF — zestawianie i zarządzanie sesjami PDU, wybór i konfiguracja UPF; UPF — przekazywanie pakietów użytkownika, tunele GTP-U, egzekwowanie QoS, styk z siecią danych
3. NSA używa rdzenia LTE (EPC) z NR jako dodatkową nośną; SA ma natywny rdzeń 5GC; slicing (NSSF, identyfikatory S-NSSAI, izolacja funkcji rdzenia) istnieje tylko w 5GC
4. $2\cdot 300\text{ km}\cdot 5\,\mu\text{s/km} = 3$ ms
5. UE ma z góry przydzielone okresowe zasoby i nadaje od razu, bez wysyłania prośby o przydział i czekania na odpowiedź (co kosztuje co najmniej dwa sloty)
</details>

## Źródła

- [L. Peterson, O. Sunay — 5G Mobile Networks: A Systems Approach (darmowa książka online)](https://5g.systemsapproach.org) — architektura RAN i rdzenia, dezagregacja
- [srsRAN Project — dokumentacja (otwarta stacja gNB CU/DU, z rdzeniem Open5GS)](https://docs.srsran.com/projects/project)
- 3GPP TS 23.501 (architektura systemu 5G), TS 38.300 (NR i NG-RAN — opis ogólny)
- [14 Sieci telekomunikacyjne](../../modules/14-sieci-telekomunikacyjne/)
