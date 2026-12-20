# 32.07 — System zarządzania baterią (BMS)

## Po co to jest

Pakiet z setek ogniw litowo-jonowych jest bezpieczny i trwały tylko wtedy, gdy każde ogniwo pracuje w swoim oknie napięcia, prądu i temperatury. **BMS** (*battery management system*) mierzy każde ogniwo, chroni pakiet przed przeładowaniem, nadmiernym rozładowaniem, przetężeniem i przegrzaniem, szacuje stan naładowania i zdrowia oraz wyrównuje ogniwa. Od jakości estymacji SOC zależy, ile energii użytkownik może bezpiecznie wykorzystać — a od zabezpieczeń, czy pakiet się nie zapali.

## Teoria w pigułce

### Architektura

- **Monitory ogniw** (AFE — *analog front end*): układy mierzące napięcia 6–18 ogniw szeregowych z dokładnością rzędu milliwoltów, temperatury z termistorów, z obwodami wyrównywania; łączone łańcuchowo przez izolowane interfejsy (isoSPI, daisy-chain z izolacją pojemnościową lub transformatorową) albo bezprzewodowo.
- **Sterownik pakietu**: estymacja stanu, logika zabezpieczeń, sterowanie stycznikami lub tranzystorami odłączającymi, prechargem (wstępne ładowanie kondensatorów falownika przez rezystor przed zamknięciem stycznika), komunikacja (CAN) z ładowarką, falownikiem, pojazdem.
- **Pomiar prądu**: bocznik z izolowanym wzmacniaczem (dokładny, mały offset) lub czujnik Halla (izolowany, większy dryf); często oba dla redundancji.
- **Pomiar izolacji** w pakietach wysokonapięciowych, detekcja zwarcia, nadzór styczników (zgrzanie styków).

### Zabezpieczenia

Przepięcie i podnapięcie ogniwa, przetężenie (ładowanie i rozładowanie, z kilkoma progami czasowymi), zwarcie (szybkie, sprzętowe), temperatura (ładowanie zablokowane poniżej ok. 0 °C, ograniczanie prądu w wysokiej temperaturze), różnica napięć ogniw. W zastosowaniach samochodowych — według ISO 26262 (zwykle ASIL C–D dla ochrony przed przeładowaniem) z niezależnym drugim torem pomiaru ([31.07](../31-elektronika-samochodowa/07-bezpieczenstwo-funkcjonalne-iso26262.md)).

### Estymacja SOC

- **Zliczanie ładunku** (*coulomb counting*): $SOC(t) = SOC_0 - \frac{1}{Q}\int i\,dt$. Dokładne krótkoterminowo, ale całkuje błąd przesunięcia czujnika i błąd stanu początkowego; wymaga okresowej korekty.
- **Z napięcia OCV** po odpoczynku — dobra korekta dla NMC, słaba dla LFP ([06](06-akumulatory-litowo-jonowe.md)).
- **Filtr Kalmana** (rozszerzony EKF, bezśladowy UKF) z modelem zastępczym: predykcja stanu (SOC, napięcia na gałęziach RC) z prądu, korekcja pomiarem napięcia. Łączy zalety obu metod: krótkoterminową dokładność zliczania i długoterminową „kotwicę” napięciową; daje też niepewność estymaty ([M01.07](../../masters/M01-estymacja-detekcja-filtracja/07-filtr-kalmana.md)).
- **SOH** — estymacja pojemności (np. z ilości ładunku między dwoma znanymi stanami SOC) i rezystancji (ze skoków napięcia przy skokach prądu); **SOP** — dostępna moc w najbliższych sekundach (ograniczenia napięciowe przy danej rezystancji).

### Wyrównywanie ogniw (balansowanie)

Ogniwa różnią się pojemnością, samorozładowaniem i temperaturą, więc ich SOC się rozjeżdżają. Pakiet szeregowy kończy rozładowanie, gdy najsłabsze ogniwo osiągnie dolne napięcie, a ładowanie — gdy najbardziej naładowane osiągnie górne.

- **Pasywne** — rozładowywanie ogniw o najwyższym SOC przez rezystory (prądy 50–200 mA); proste i tanie, energia zamienia się w ciepło, wyrównuje tylko „w dół”.
- **Aktywne** — przenoszenie ładunku między ogniwami (kondensatory przełączane, dławiki, przetwornice izolowane); prądy rzędu amperów, wyższa sprawność, większy koszt i złożoność; opłacalne przy dużych pakietach i dużym rozrzucie.
- Pojemności ogniw nie da się wyrównać — po wyrównaniu SOC pakiet ma pojemność najsłabszego ogniwa.

### Termika

Chłodzenie powietrzem, płytami cieczowymi, czasem zanurzeniowe; równomierność temperatury (różnice kilku K między ogniwami przyspieszają ich rozjeżdżanie się); ogrzewanie przed ładowaniem w mrozie; projekt ograniczający propagację *thermal runaway* między ogniwami.

## Przykład rozwiązany

Ogniwo NMC 5 Ah z modelem $R_0$ + $R_1C_1$, profil impulsów prądu przez 2 h (od −5 A do 10 A), szum pomiaru napięcia 5 mV, czujnik prądu z przesunięciem 50 mA. Oba estymatory startują od błędnego SOC 60% (rzeczywisty 90%):

| Czas | SOC rzeczywisty | Zliczanie ładunku | EKF |
|---|---|---|---|
| 1 min | 88,7% | 58,7% | 88,8% |
| 10 min | 80,4% | 50,2% | 80,5% |
| 60 min | 59,2% | 28,2% | 59,4% |
| 119 min | 25,4% | −6,6% | 25,5% |

Zliczanie ładunku nigdy nie usuwa błędu początkowego i dodatkowo dryfuje przez przesunięcie czujnika (RMS błędu w drugiej godzinie 31,51%); EKF koryguje się napięciem w ciągu sekund i utrzymuje błąd 0,26% RMS.

Pakiet 16S z rozrzutem pojemności (4,908–5,212 Ah) i SOC (44,5–53,9%): bez wyrównania da się wykorzystać 4,500 Ah, po wyrównaniu — 4,908 Ah (pojemność najsłabszego ogniwa). Największy nadmiar ładunku to 0,496 Ah — wyrównanie pasywne prądem 100 mA trwa 5,0 h, a w rezystorach ginie ok. 15,2 Wh.

## Typowe pułapki

- **Czujnik prądu z przesunięciem kilkudziesięciu mA** — przy długich okresach małego obciążenia SOC dryfuje o procenty na dobę; kalibracja zera przy prądzie zerowym.
- **Wyrównywanie przy każdym napięciu** — w środkowym zakresie płaskiej krzywej LFP różnice napięć nie odzwierciedlają różnic SOC; wyrównuje się na górze ładowania lub na podstawie estymat SOC.
- **Brak prechargu** — zamknięcie stycznika na rozładowane kondensatory falownika to prąd udarowy tysięcy amperów i zgrzanie styków.
- **Pojedynczy tor pomiaru napięcia ogniw** — awaria AFE oznacza brak ochrony przed przeładowaniem; potrzebny niezależny nadzór.
- **EKF z nieaktualnym modelem** — parametry ogniwa zmieniają się z temperaturą i starzeniem; model trzeba adaptować lub szacować parametry wspólnie ze stanem.

## Ćwiczenie komputerowe

Porównanie estymacji SOC zliczaniem ładunku i rozszerzonym filtrem Kalmana, pojemność pakietu z rozrzutem ogniw i czas wyrównywania pasywnego:

```python
import numpy as np
rng = np.random.default_rng(7)

def ocv(s):
    return 3.0 + 0.45*(1 - np.exp(-25*s)) + 0.55*s + 0.2*s**8
def docv(s):
    return 0.45*25*np.exp(-25*s) + 0.55 + 1.6*s**7
Q, R0, R1, C1 = 5.0, 0.020, 0.015, 2000.0
dt = 1.0
a1 = np.exp(-dt/(R1*C1))
# Profil obciążenia: impulsy prądu (rozładowanie/ładowanie) przez 2 h
N = 7200
I = np.repeat(rng.choice([-5.0, 0.0, 2.5, 5.0, 10.0], N//30, p=[0.2, 0.25, 0.25, 0.2, 0.1]), 30)
s_true, v1 = 0.90, 0.0
s_tab, V_tab = [], []
for i in range(N):
    V_tab.append(ocv(s_true) - I[i]*R0 - v1 + rng.normal(0, 0.005))   # pomiar napięcia z szumem 5 mV
    s_tab.append(s_true)
    s_true -= I[i]*dt/3600/Q
    v1 = a1*v1 + R1*(1 - a1)*I[i]
s_tab, V_tab = np.array(s_tab), np.array(V_tab)
I_meas = I + 0.050                                          # czujnik prądu z przesunięciem 50 mA
# 1) zliczanie ładunku od złego stanu początkowego
s_cc = 0.60 - np.cumsum(I_meas)*dt/3600/Q
# 2) rozszerzony filtr Kalmana: stan [SOC, v1]
x = np.array([0.60, 0.0]); P = np.diag([0.1, 1e-4])
Qn = np.diag([1e-7, 1e-6]); Rn = 0.005**2
A = np.array([[1, 0], [0, a1]])
s_ekf = []
for i in range(N):
    s_ekf.append(x[0])
    # korekcja pomiarem napięcia
    H = np.array([docv(x[0]), -1.0])
    y = V_tab[i] - (ocv(x[0]) - I_meas[i]*R0 - x[1])
    S = H @ P @ H + Rn
    K = P @ H / S
    x = x + K*y; P = (np.eye(2) - np.outer(K, H)) @ P
    # predykcja
    x = A @ x + np.array([-I_meas[i]*dt/3600/Q, R1*(1 - a1)*I_meas[i]])
    P = A @ P @ A.T + Qn
s_ekf = np.array(s_ekf)
for t_min in (1, 10, 60, 119):
    j = t_min*60
    print(f"po {t_min:3d} min: SOC rzeczywisty {s_tab[j]*100:5.1f} %, zliczanie ładunku {s_cc[j]*100:5.1f} %, EKF {s_ekf[j]*100:5.1f} %")
print(f"RMS błędu w drugiej godzinie: zliczanie {np.sqrt(np.mean((s_cc - s_tab)[3600:]**2))*100:.2f} %, "
      f"EKF {np.sqrt(np.mean((s_ekf - s_tab)[3600:]**2))*100:.2f} %")

# Pakiet 16S: rozrzut pojemności i stanu naładowania
n = 16
Qc = 5.0*(1 + rng.normal(0, 0.015, n))
s0 = 0.5 + rng.normal(0, 0.03, n)
zakres = np.min(Qc*s0) + np.min(Qc*(1 - s0))              # ile da się rozładować + naładować bez przekroczenia granic
print(f"\npojemności ogniw {Qc.min():.3f}–{Qc.max():.3f} Ah, SOC {s0.min()*100:.1f}–{s0.max()*100:.1f} %")
print(f"użyteczna pojemność pakietu bez wyrównania: {zakres:.3f} Ah, po wyrównaniu (do najsłabszego ogniwa): {Qc.min():.3f} Ah")
# Wyrównanie pasywne na górze ładowania: nadmiar ładunku względem najmniej naładowanego (w Ah) rozpraszany prądem 100 mA
nadmiar = (Qc*s0 - (Qc*s0).min())
print(f"największy nadmiar ładunku {nadmiar.max():.3f} Ah -> wyrównanie prądem 100 mA trwa {nadmiar.max()/0.1:.1f} h; "
      f"strata energii {nadmiar.sum()*3.7:.1f} Wh w rezystorach")
```

Rozszerzenia: dodaj do stanu EKF pojemność ogniwa (wspólna estymacja SOC i SOH) i zasymuluj ogniwo o pojemności 4,5 Ah przy modelu zakładającym 5 Ah; zasymuluj cykl ładowania pakietu 16S z wyrównywaniem pasywnym włączanym powyżej 4,1 V; porównaj z wyrównywaniem aktywnym o sprawności 85% i prądzie 1 A.

## Zadania

1. Czujnik prądu ma przesunięcie 10 mA, ogniwo 100 Ah. Ile wynosi błąd SOC po tygodniu samego zliczania?
2. Dlaczego wyrównywanie nie zwiększy pojemności pakietu ponad pojemność najsłabszego ogniwa?
3. Wymień trzy zabezpieczenia, które BMS musi realizować sprzętowo lub z niezależnym torem.
4. Na czym polega korekcja w filtrze Kalmana stosowanym do estymacji SOC?
5. Po co jest precharge w pakiecie wysokonapięciowym?

<details>
<summary>Odpowiedzi</summary>

1. $0\text{,}01\cdot 168\,\text{h} = 1\text{,}68$ Ah → 1,68% SOC
2. W pakiecie szeregowym przez wszystkie ogniwa płynie ten sam prąd; wyrównanie SOC sprawia, że wszystkie osiągają granice jednocześnie, ale ogniwo o najmniejszej pojemności nadal wyznacza ładunek między pełnym a pustym
3. Np. przepięcie ogniwa, zwarcie (przetężenie szybkie), przegrzanie (także podnapięcie i nadzór styczników)
4. Model przewiduje napięcie zacisków z estymowanego SOC i prądu; różnica między napięciem zmierzonym a przewidzianym (innowacja), pomnożona przez wzmocnienie Kalmana zależne od niepewności modelu i pomiaru, koryguje estymatę SOC
5. Ogranicza prąd ładowania kondensatorów obwodu pośredniego falownika przy załączaniu (przez rezystor), zanim zamknie się główny stycznik — chroni styki, kondensatory i ogniwa przed udarem prądu
</details>

## Źródła

- [G. Plett — The role of battery management in electric vehicles (PDF)](https://aspire.usu.edu/wp-content/uploads/2024/07/ASPIRE_ETS_S24_ver1-1.pdf)
- [G. Plett — Extended Kalman filtering for battery management systems, cz. 1 (J. Power Sources, 2004)](https://www.doi.org/10.1016/J.JPOWSOUR.2004.02.031)
- [Battery Design — BMS: metryki bezpieczeństwa funkcjonalnego](https://www.batterydesign.net/battery-management-system/functional-safety/bms-hardware-architectural-metrics-spfm-lfm-pmhf/)
- [M01.07 Filtr Kalmana](../../masters/M01-estymacja-detekcja-filtracja/07-filtr-kalmana.md) i [M01.08 Filtry nieliniowe](../../masters/M01-estymacja-detekcja-filtracja/08-nieliniowe-filtry-i-fuzja.md)
