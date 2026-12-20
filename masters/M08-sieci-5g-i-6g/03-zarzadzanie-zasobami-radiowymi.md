# M08.03 — Zarządzanie zasobami radiowymi: szeregowanie, adaptacja łącza, wiązki

> ścieżka magisterska (II stopień)

## Po co to jest

Przepływność komórki i to, jak ją odczuwają użytkownicy na krawędzi, zależą w równym stopniu od fizyki kanału, co od decyzji podejmowanych co slot przez algorytm szeregowania w stacji bazowej: komu przydzielić które bloki zasobów, jaką modulację i kodowanie wybrać, w którą stronę skierować wiązkę, kiedy powtórzyć transmisję. Te algorytmy nie są ustandaryzowane — to pole konkurencji producentów i miejsce, w którym w 6G wkracza uczenie maszynowe.

## Teoria w pigułce

### Adaptacja łącza

UE mierzy kanał na CSI-RS i raportuje **CQI** (sugerowana modulacja i sprawność kodu), **RI** (liczba warstw) i **PMI** (prekoder). gNB wybiera MCS tak, aby docelowy BLER pierwszej transmisji wynosił ok. 10% (dla URLLC — znacznie mniej, z tablicą MCS o niskiej sprawności). Pętla zewnętrzna (OLLA) koryguje próg na podstawie ACK/NACK — kompensuje błędy i opóźnienie raportów.

### HARQ

Retransmisje z łączeniem w odbiorniku (chase combining, redundancja przyrostowa — wersje redundancji LDPC), wiele równoległych procesów HARQ (do 16), elastyczne opóźnienie potwierdzenia K1. Retransmisja na poziomie grup bloków kodowych (CBG) — powtarza się tylko uszkodzone fragmenty dużego bloku.

### Szeregowanie

Dla każdego slotu i każdego bloku zasobów gNB wybiera użytkownika według metryki:

- **round robin** — po kolei, sprawiedliwy w czasie, ignoruje kanał;
- **max C/I** — zawsze najlepszy kanał: maksymalna przepływność komórki, użytkownicy na krawędzi nie dostają nic;
- **proportional fair (PF)** — $\arg\max_u r_u(t)/\bar R_u(t)$: wybiera użytkownika w szczycie jego własnego zaniku. Wykorzystuje **zróżnicowanie wielu użytkowników** (multiuser diversity) i maksymalizuje $\sum_u\log\bar R_u$ — kompromis przepływność–sprawiedliwość;
- z wymaganiami QoS: wagi priorytetu (5QI), terminy (EDF dla ruchu o ograniczonym opóźnieniu), wywłaszczanie transmisji eMBB przez URLLC (preemption indication).

Miary: przepływność komórki, przepływność 5. percentyla użytkowników (krawędź), indeks sprawiedliwości Jaina $J = (\sum x)^2/(n\sum x^2)$.

### Wiązki i MIMO

- **Zarządzanie wiązkami** (szczególnie FR2): przeszukiwanie (SSB nadawane w różnych kierunkach), pomiar i raport (L1-RSRP), wskazanie wiązki (TCI), odzyskiwanie po utracie wiązki.
- **MU-MIMO**: szeregowanie kilku użytkowników na tych samych zasobach przy rozdzielnych przestrzennie kanałach ([M02.05](../M02-mimo-i-kodowanie/05-massive-mimo.md)) — wybór grup użytkowników o małej korelacji kanałów.

### Pozostałe mechanizmy RRM

Sterowanie mocą w łączu w górę (pętla otwarta z kompensacją części tłumienia + pętla zamknięta), mobilność (pomiary RSRP/RSRQ, zdarzenia A3, przełączenia, warunkowe przełączenia), koordynacja interferencji międzykomórkowej, oszczędzanie energii (DRX w UE, usypianie nośnych i anten w gNB).

## Przykład rozwiązany

Komórka z 10 użytkownikami o średnim SNR od 25 dB do −2 dB, zaniki Rayleigha w każdym slocie, przepływność chwilowa $0\text{,}75\log_2(1 + \mathrm{SNR})$ ograniczona do 7,4 b/s/Hz, 20 000 slotów:

| Algorytm | Przepływność komórki | Najsłabszy użytkownik | Średnia dwóch najsłabszych | Indeks Jaina |
|---|---|---|---|---|
| round robin | 2,72 b/s/Hz | 0,046 | 0,061 | 0,72 |
| proportional fair | 4,07 b/s/Hz | 0,102 | 0,128 | 0,79 |
| max C/I | 6,13 b/s/Hz | 0,000 | 0,000 | 0,21 |

PF daje o 50% więcej niż round robin i jednocześnie podwaja przepływność najsłabszego użytkownika: zysk dla poszczególnych użytkowników od 34% (najlepszy kanał) do 123% (krawędź) — każdy dostaje zasoby wtedy, gdy jego kanał jest akurat w szczycie. Max C/I maksymalizuje sumę kosztem całkowitego zagłodzenia krawędzi.

## Typowe pułapki

- **Ocena algorytmu tylko po przepływności komórki** — max C/I „wygrywa”, a połowa użytkowników nie ma usługi.
- **Stała czasowa średniej w PF** zbyt krótka (algorytm reaguje na szum) lub zbyt długa (brak sprawiedliwości w krótkich oknach, ważne dla ruchu interaktywnego).
- **Zaniki szybsze niż opóźnienie raportu CQI** (szybki ruch) — zysk z różnorodności użytkowników znika; potrzebny konserwatywny MCS.
- **Docelowy BLER 10% dla URLLC** — przy budżecie bez czasu na retransmisję trzeba celować w $10^{-5}$ już przy pierwszej transmisji.
- **MU-MIMO bez dobrego CSI** — interferencja między warstwami zamiast zysku.

## Ćwiczenie komputerowe

Porównanie algorytmów szeregowania (round robin, proportional fair, max C/I) w komórce z zanikami Rayleigha:

```python
import numpy as np

rng = np.random.default_rng(3)
# 10 użytkowników w komórce: średni SNR od 25 dB (blisko) do -2 dB (krawędź), zaniki Rayleigha co slot
U, T = 10, 20000
snr_sr_db = np.linspace(25, -2, U)
snr = 10**(snr_sr_db/10)[:, None] * rng.exponential(1.0, (U, T))
# przepływność chwilowa: Shannon z ograniczeniem (maks. 7,4 b/s/Hz ≈ 256QAM, R≈0,93) i 75% sprawności implementacji
r = np.minimum(0.75 * np.log2(1 + snr), 7.4)

def symuluj(regula, tc=100):
    sr = np.full(U, 1e-3)                      # średnia przepływność (filtr wykładniczy) dla PF
    suma = np.zeros(U)
    for t in range(T):
        if regula == "RR": u = t % U
        elif regula == "MaxCI": u = np.argmax(r[:, t])
        else: u = np.argmax(r[:, t] / sr)       # proportional fair
        suma[u] += r[u, t]
        x = np.zeros(U); x[u] = r[u, t]
        sr = (1 - 1/tc) * sr + x / tc
    return suma / T
def jain(x): return x.sum()**2 / (len(x) * (x**2).sum())
for nazwa in ("RR", "PF", "MaxCI"):
    th = symuluj(nazwa)
    print(f"{nazwa:6s}: przepływność komórki {th.sum():.2f} b/s/Hz, najsłabszy użytkownik {th.min():.3f}, "
          f"średnia dwóch najsłabszych {np.sort(th)[:2].mean():.3f}, indeks Jaina {jain(th):.2f}")
# zysk z różnorodności wielu użytkowników: PF wybiera użytkownika w szczycie zaniku
th_rr, th_pf = symuluj("RR"), symuluj("PF")
print("zysk PF nad RR dla poszczególnych użytkowników [%]:", np.round((th_pf/th_rr - 1)*100).astype(int))
```

Rozszerzenia: dodaj opóźnienie raportu CQI o kilka slotów i skorelowane w czasie zaniki (model Jakesa) — jak maleje zysk PF przy rosnącej prędkości?; zaimplementuj adaptację MCS z tablicą CQI i pętlą OLLA dążącą do BLER 10%; dodaj ruch URLLC z terminami i wywłaszczanie eMBB.

## Zadania

1. Dlaczego algorytm proportional fair zwiększa przepływność komórki względem round robin, choć dba o sprawiedliwość?
2. Oblicz indeks Jaina dla przepływności [4, 1, 1, 1].
3. Do czego służy pętla zewnętrzna adaptacji łącza (OLLA)?
4. Co to jest redundancja przyrostowa w HARQ i dlaczego jest lepsza od prostego powtórzenia?
5. Jak gNB wybiera wiązkę dla UE w paśmie milimetrowym przy pierwszym dostępie?

<details>
<summary>Odpowiedzi</summary>

1. Przydziela zasoby użytkownikowi, którego chwilowy kanał jest dobry względem jego własnej średniej — każdy nadaje w swoich szczytach zaniku (zróżnicowanie wielu użytkowników), więc średnia sprawność widmowa transmisji rośnie
2. $J = 7^2/(4\cdot 19) = 49/76 \approx 0\text{,}64$
3. Koryguje próg wyboru MCS na podstawie potwierdzeń ACK/NACK, tak aby rzeczywisty BLER pierwszej transmisji osiągnął cel (np. 10%) mimo błędów, kwantyzacji i opóźnienia raportów CQI
4. Każda retransmisja niesie inne bity parzystości (inną wersję redundancji), więc po połączeniu odbiornik ma kod o niższej sprawności (większej nadmiarowości), a nie tylko zysk energetyczny jak przy powtórzeniu
5. Nadaje bloki synchronizacji SSB kolejno w różnych wiązkach (beam sweeping); UE wybiera najsilniejszy SSB i używa powiązanej z nim okazji dostępu losowego (RACH), co informuje gNB o najlepszej wiązce; potem wiązki są doprecyzowywane na CSI-RS
</details>

## Źródła

- [L. Peterson, O. Sunay — 5G Mobile Networks: A Systems Approach](https://5g.systemsapproach.org) — szeregowanie i RAN
- 3GPP TS 38.214 (procedury warstwy fizycznej dla danych: CSI, MCS), TS 38.321 (MAC: HARQ, szeregowanie)
- [M02.05 Massive MIMO](../M02-mimo-i-kodowanie/05-massive-mimo.md)
