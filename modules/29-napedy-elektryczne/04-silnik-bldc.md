# 29.04 — Silnik bezszczotkowy BLDC i komutacja elektroniczna

## Po co to jest

Silnik bezszczotkowy (BLDC) ma magnesy na wirniku i uzwojenia na stojanie — komutację, którą w silniku DC wykonuje szczotkowy komutator, przejmuje elektronika. Brak szczotek to dłuższa żywotność, wyższa sprawność, mniej zakłóceń i większe prędkości. BLDC napędzają drony, hulajnogi, wentylatory komputerowe, dyski, pompy, narzędzia akumulatorowe i elektromobilność. Najprostsze sterowanie — komutacja sześciostopniowa z czujników Halla lub z SEM — mieści się w kilkudziesięciu liniach kodu mikrokontrolera.

## Teoria w pigułce

### Budowa i SEM

- Trzy fazy (gwiazda), wirnik z $p$ parami biegunów: kąt elektryczny $\theta_e = p\,\theta_m$.
- Kształt SEM zależy od rozkładu uzwojeń i magnesów: **trapezowa** (klasyczny BLDC — sterowanie blokowe) lub **sinusoidalna** (PMSM — sterowanie sinusoidalne/wektorowe, [06](06-pmsm-i-sterowanie-wektorowe.md)). Granica jest płynna — wiele „BLDC” ma SEM zbliżoną do sinusa.
- Moment: $T = (e_a i_a + e_b i_b + e_c i_c)/\omega$.

### Komutacja sześciostopniowa (blokowa, 120°)

W każdej chwili przewodzą dwie fazy (jedna do $+U_{dc}$, druga do masy), trzecia „pływa”; co 60° elektrycznych układ przełącza się na kolejną parę. Prąd płynie przez fazy w tym przedziale, w którym ich SEM jest na płaskim wierzchołku — dla SEM trapezowej moment jest wtedy stały (w idealnym modelu), dla sinusoidalnej tętni o $1 - \cos 30° = 13\text{,}4\%$. Prędkość reguluje się wypełnieniem PWM tranzystorów (najczęściej tylko górnych lub tylko dolnych w danym sektorze).

### Wykrywanie położenia

- **Czujniki Halla** (3, co 120° elektrycznych) dają 6 stanów — każdy wskazuje sektor 60° i parę faz do załączenia; stany 000 i 111 oznaczają uszkodzenie czujnika lub przewodu.
- **Bezczujnikowo (sensorless):** pomiar SEM fazy pływającej; jej przejście przez zero (względem punktu neutralnego lub połowy $U_{dc}$) wypada 30° elektrycznych przed właściwą chwilą komutacji — sterownik odczekuje czas odpowiadający 30° przy bieżącej prędkości. SEM jest proporcjonalna do prędkości, więc przy postoju i bardzo wolnym obrocie nie da się jej zmierzyć — potrzebny **rozruch w pętli otwartej** (ustawienie wirnika i wymuszone rozpędzanie) lub metody wstrzykiwania sygnału.

### Praktyka

- Trzyfazowy mostek (6 tranzystorów) z driverami bramkowymi i bootstrapem; czas martwy ([08](08-falownik-i-praktyka-napedu.md)).
- **Wyprzedzenie komutacji** przy dużych prędkościach kompensuje opóźnienie narastania prądu w indukcyjności.
- Regulatory ESC dla dronów: komutacja bezczujnikowa, protokoły sterowania DShot, telemetria; coraz częściej FOC.
- Tętnienia momentu przy komutacji (zmiana prądu w czasie skończonym) powodują hałas — dlatego w zastosowaniach cichych i precyzyjnych stosuje się sterowanie sinusoidalne/FOC.

## Przykład rozwiązany

Tablica komutacji (ćwiczenie): stan Halla 100 → faza A do $+U_{dc}$, faza C do masy; 110 → B+, C−; 010 → B+, A−; 011 → C+, A−; 001 → C+, B−; 101 → A+, B−. Tętnienia momentu w idealnym modelu:

| SEM | Prądy | Tętnienia momentu |
|---|---|---|
| trapezowa | blokowe (6 kroków) | 0% |
| sinusoidalna | blokowe (6 kroków) | 14,0% (teoria 13,4%, różnica z dyskretyzacji) |
| sinusoidalna | sinusoidalne | 0% |
| trapezowa | sinusoidalne | 14,7% |

Wniosek: sposób sterowania trzeba dopasować do kształtu SEM. Przejścia SEM fazy pływającej przez zero wypadają przy 0°, 60°, …, 300°, komutacje przy 30°, 90°, …, 330° — opóźnienie 30° elektrycznych.

## Typowe pułapki

- **Zła kolejność czujników Halla lub faz** — silnik drga, grzeje się albo kręci się w przeciwną stronę z dużym prądem.
- **Pomiar SEM bez filtracji podczas impulsów PWM** — zakłócenia przełączania dają fałszywe przejścia przez zero; próbkuje się w określonej fazie okresu PWM.
- **Rozruch bezczujnikowy pod obciążeniem** (np. pompa z ciśnieniem, śmigło na wietrze) — wirnik nie nadąża za wymuszeniem.
- **Mylenie liczby biegunów z liczbą par biegunów** — błędna prędkość mechaniczna i stała SEM.
- **Brak ograniczenia prądu przy zablokowaniu wirnika** — uszkodzenie mostka.

## Ćwiczenie komputerowe

Dekodowanie czujników Halla, tablica komutacji, tętnienia momentu dla różnych kombinacji SEM i prądów oraz opóźnienie komutacji względem przejścia SEM przez zero:

```python
import numpy as np

th = np.radians(np.arange(0, 360, 0.1))       # kąt elektryczny wirnika
def trapez(x):                                 # SEM trapezowa: płaska przez 120°, zbocza po 30°
    return np.interp(np.mod(x, 2*np.pi), np.radians([0, 30, 150, 210, 330, 360]), [0, 1, 1, -1, -1, 0])
przes = np.radians([0, -120, -240])           # fazy A, B, C
E_trap = np.array([trapez(th + p) for p in przes])
E_sin = np.array([np.sin(th + p) for p in przes])

# Czujniki Halla co 120°, ustawione tak, by ich zbocza wypadały 30° po przejściu SEM przez zero
H = np.array([(np.mod(th + p - np.radians(30), 2*np.pi) < np.pi).astype(int) for p in przes])
stan = H[0] * 4 + H[1] * 2 + H[2]
# dla każdego stanu: która faza do „+”, która do „−” (trzecia pływa) — wybór tam, gdzie SEM jest największa/najmniejsza
tabela = {}
for s in np.unique(stan):
    idx = np.where(stan == s)[0]
    e = E_trap[:, idx].mean(axis=1)
    tabela[int(s)] = ("ABC"[int(np.argmax(e))], "ABC"[int(np.argmin(e))])
for s in (4, 6, 2, 3, 1, 5):
    print(f"Hall {s:03b}: faza {tabela[s][0]} do +Udc, faza {tabela[s][1]} do masy")
print(f"stany 000 i 111 nie występują -> wykrywanie uszkodzenia czujnika: {sorted(set(range(8)) - set(tabela))}")

def prady_6krok():
    I = np.zeros_like(E_trap)
    for s, (p, m) in tabela.items():
        maska = stan == s
        I["ABC".index(p), maska] = 1.0
        I["ABC".index(m), maska] = -1.0
    return I
I6 = prady_6krok()
Isin = E_sin.copy()
def tetnienia(E, I):
    T = (E * I).sum(axis=0)                    # moment ~ suma e·i / prędkość
    return (T.max() - T.min()) / T.mean() * 100
print(f"SEM trapezowa + komutacja 6-krokowa   : tętnienia momentu {tetnienia(E_trap, I6):5.1f}%")
print(f"SEM sinusoidalna + komutacja 6-krokowa: tętnienia momentu {tetnienia(E_sin, I6):5.1f}%  (teoria 1 - cos 30° = {(1-np.cos(np.radians(30)))*100:.1f}%)")
print(f"SEM sinusoidalna + prądy sinusoidalne : tętnienia momentu {tetnienia(E_sin, Isin):5.1f}%")
print(f"SEM trapezowa + prądy sinusoidalne    : tętnienia momentu {tetnienia(E_trap, Isin):5.1f}%")

# Sterowanie bezczujnikowe: przejście przez zero SEM fazy pływającej wypada 30° przed kolejną komutacją
zm = np.where(np.diff(stan) != 0)[0]
kom = np.degrees(th[zm + 1])
zera = []
for f in range(3):
    pl = (I6[f] == 0)
    zc = np.where(pl[:-1] & pl[1:] & ((E_trap[f][:-1] > 0) != (E_trap[f][1:] > 0)))[0]
    zera += list(np.degrees(th[zc + 1]))
zera = sorted(int(round(z)) % 360 for z in zera)
kom = sorted(int(round(k)) for k in kom)
opozn = [min((k - z) % 360 for k in kom if (k - z) % 360 > 0) for z in zera]
print(f"przejścia przez zero SEM fazy pływającej [°]: {zera}; komutacje [°]: {kom}")
print(f"komutacja następuje {np.mean(opozn):.0f}° elektrycznych po przejściu przez zero")
```

Rozszerzenia: dodaj model RL faz i pokaż tętnienia momentu wynikające ze skończonego czasu zmiany prądu przy komutacji (zależne od prędkości); zasymuluj bezczujnikowy rozruch: wymuszona komutacja z narastającą częstotliwością, potem przejście na detekcję przejść przez zero; zaimplementuj wyprzedzenie komutacji zależne od prędkości.

## Zadania

1. Silnik ma 14 biegunów magnetycznych i obraca się z prędkością 6000 obr/min. Jaka jest częstotliwość elektryczna i co ile mikrosekund następuje komutacja?
2. Dlaczego przy komutacji sześciostopniowej silnika z sinusoidalną SEM moment tętni?
3. Co oznacza stan 111 czujników Halla?
4. Dlaczego sterowanie bezczujnikowe na podstawie SEM nie działa przy postoju?
5. Silnik ma stałą SEM 5 V/1000 obr/min (międzyfazowo). Przy jakiej prędkości SEM zrówna się z napięciem zasilania 24 V?

<details>
<summary>Odpowiedzi</summary>

1. $p = 7$ par biegunów; $f_e = 7\cdot 100 = 700$ Hz; 6 komutacji na okres elektryczny: $1/(6\cdot 700) \approx 238$ µs
2. Prąd jest stały w sektorze 60°, a SEM sinusoidalna — iloczyn $e\cdot i$ zmienia się w obrębie sektora od $\cos 30°$ do 1 wartości szczytowej (tętnienia ok. 13%)
3. Stan niedozwolony (podobnie 000) — uszkodzenie czujnika, przerwa w przewodzie lub brak zasilania czujników; sterownik powinien zatrzymać napęd
4. SEM jest proporcjonalna do prędkości — przy postoju jest zerowa, przy bardzo małej prędkości ginie w szumie i spadkach napięcia, więc nie da się określić położenia wirnika
5. Ok. $24/5\cdot 1000 = 4800$ obr/min (prędkość biegu jałowego, bez uwzględnienia spadków napięcia)
</details>

## Źródła

- [Microchip AN885 — Brushless DC (BLDC) Motor Fundamentals](https://www.microchip.com/en-us/application-notes/an885)
- [Microchip Developer Help — BLDC Motor Algorithms](https://developerhelp.microchip.com/xwiki/bin/view/applications/motors/control-algorithms/bldc/) — komutacja, czujniki, sterowanie sześciostopniowe i FOC
- [SimpleFOC — dokumentacja](https://docs.simplefoc.com/) — otwarta biblioteka sterowania silnikami BLDC i krokowymi
