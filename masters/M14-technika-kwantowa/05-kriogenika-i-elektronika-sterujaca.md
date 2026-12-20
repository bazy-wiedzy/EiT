# M14.05 — Kriogenika i elektronika sterująca

> ścieżka magisterska (II stopień)

## Po co to jest

Kubity nadprzewodzące pracują w temperaturze ok. 10 mK, a elektronika, która nimi steruje, stoi w temperaturze pokojowej. Pomiędzy nimi biegną setki kabli koncentrycznych przez kolejne stopnie kriostatu — każdy wnosi ciepło i szum. Skalowanie do tysięcy i milionów kubitów jest dziś w dużej mierze problemem inżynierii kriogenicznej i elektronicznej, nie fizyki kubitów. Ten temat pokazuje, jak projektuje się okablowanie, jak liczy się szum termiczny w liniach i jakie są kierunki rozwoju elektroniki sterującej.

## Teoria w pigułce

### Kriostat rozcieńczalnikowy

- Stopnie: ok. 50 K i 4 K (chłodziarka pulsacyjna), ok. 0,8 K (*still*), ok. 100 mK (płyta zimna), ok. 10 mK (komora mieszania, MXC) — chłodzenie przez rozpuszczanie helu-3 w helu-4.
- **Moce chłodzenia** maleją dramatycznie z temperaturą: wate przy 4 K, setki µW przy 100 mK, dziesiątki µW przy 20 mK (orientacyjnie; zależnie od modelu).
- Obciążenia: przewodzenie ciepła przez kable i podpory, promieniowanie, rozpraszanie mocy w tłumikach i wzmacniaczach, ciepło z elektroniki kriogenicznej.

### Linie sterujące

- **Tłumiki na kolejnych stopniach** (typowo 20 dB przy 4 K, 20 dB przy 100 mK, 20 dB przy MXC) chłodzą szum termiczny z 300 K: po tłumiku o tłumieniu $A$ w temperaturze $T$ liczba fotonów $n_{wy} = n_{we}/A + (1 - 1/A)\,n_{th}(T)$, gdzie $n_{th}(T) = 1/(e^{hf/kT} - 1)$. Cel: $n_{th} < 10^{-3}$ na wejściu kubitu.
- Filtry: dolnoprzepustowe, filtry podczerwieni (Eccosorb) chroniące przed fotonami o energii zdolnej rozbić pary Coopera.
- Kable: stal nierdzewna, CuNi (słabe przewodnictwo cieplne, duże tłumienie) na górnych stopniach; nadprzewodzące NbTi między zimnymi stopniami (małe straty i przewodzenie); kable taśmowe (*flex*) dla dużej gęstości linii.
- Linie Z (strumień) — prąd stały i impulsy, mniejsze tłumienie, filtry.

### Linie odczytu

Kubit → rezonator → izolatory/cyrkulatory (chronią kubit przed szumem wzmacniaczy) → wzmacniacz parametryczny (JPA lub falowy TWPA) przy MXC → wzmacniacz HEMT przy 4 K (temperatura szumowa ok. 2–4 K) → wzmacniacze w temperaturze pokojowej. Temperatura szumowa toru ze wzoru Friisa; granica kwantowa $hf/(2k)$ — ok. 0,14 K przy 6 GHz ([06](06-odczyt-i-wzmacniacze-kwantowe.md)).

### Elektronika sterująca

- **Temperatura pokojowa**: szybkie przetworniki C/A i A/C, FPGA lub RFSoC, generacja impulsów IQ, demodulacja odczytu, sprzężenie zwrotne w czasie rzeczywistym (warunkowe operacje, dekodowanie korekcji błędów z opóźnieniem rzędu µs, [07](07-algorytmy-i-korekcja-bledow.md)), synchronizacja wielu kanałów.
- **Kriogeniczny CMOS** (przy 4 K) — generacja impulsów blisko kubitów, mniej kabli; ograniczenie: moc rozpraszana przy 4 K (rzędu mW na kubit to za dużo dla dużych systemów).
- **Logika nadprzewodząca** (SFQ) przy niskich temperaturach — bardzo mała moc, ale trudna integracja.
- Multipleksacja: wiele rezonatorów odczytu na jednej linii (częstotliwościowo), współdzielenie linii sterujących.

## Przykład rozwiązany

Linia sterująca przy 6 GHz: na wejściu z 300 K 1041 fotonów termicznych; po tłumiku 20 dB przy 4 K — 23,7; po tłumiku 20 dB przy 100 mK — 0,296; po tłumiku 20 dB przy MXC — 0,00296. To jeszcze nieco powyżej celu $10^{-3}$ — w praktyce dodaje się więcej tłumienia przy MXC lub filtry.

Tor odczytu (1 dB strat przed wzmacniaczem, HEMT 2,5 K, wzmacniacz 60 K w temperaturze pokojowej): z wzmacniaczem parametrycznym temperatura szumowa toru wynosi 0,224 K (1,6 × granica kwantowa 144 mK), bez niego — 4,012 K (27,9 ×). Ten sam stosunek sygnału do szumu osiąga się ok. 18 razy szybciej — co przekłada się wprost na szybkość odczytu i wierność ([06](06-odczyt-i-wzmacniacze-kwantowe.md)).

Budżet cieplny (moce chłodzenia i obciążenia na linię orientacyjne, przykładowe; 2,5 linii na kubit): stopień 4 K (1,5 W, 3 mW na linię) pozwala na ok. 200 kubitów, płyta 100 mK (400 µW, 1 µW na linię) — ok. 160, MXC (20 µW, 0,05 µW na linię) — ok. 160. Impulsy −70 dBm na kubicie przy wypełnieniu 10% rozpraszają ok. 1,0 nW w tłumiku MXC na linię. Kriostat z okablowaniem koncentrycznym mieści więc setki, a nie tysiące kubitów — stąd kable taśmowe, multipleksacja i elektronika kriogeniczna.

## Typowe pułapki

- **Za mało tłumienia przy MXC** — fotony termiczne w rezonatorze odczytu skracają $T_2$.
- **Tłumiki bez dobrego sprzężenia cieplnego** z płytą — nagrzewają się i same stają się źródłem szumu.
- **Pętle masy i zakłócenia** z elektroniki w temperaturze pokojowej przenoszone przez linie Z — szum strumienia.
- **Elektronika kriogeniczna bez budżetu mocy** — kilka mW na kubit przy 4 K wyczerpuje chłodzenie przy kilkuset kubitach.

## Ćwiczenie komputerowe

Liczba fotonów termicznych w linii sterującej po kolejnych tłumikach, temperatura szumowa toru odczytu z wzmacniaczem parametrycznym i bez niego oraz uproszczony budżet cieplny kriostatu:

```python
import numpy as np
h, kB = 6.62607e-34, 1.380649e-23
f = 6e9                                    # częstotliwość sterowania/odczytu

def n_th(T):                               # średnia liczba fotonów termicznych
    return 1/np.expm1(h*f/(kB*T))

# 1) Linia sterująca: tłumiki na kolejnych stopniach chłodzą szum termiczny z 300 K
stopnie = [("50 K", 50, 0), ("4 K", 4, 20), ("0,8 K (still)", 0.8, 0), ("0,1 K", 0.1, 20), ("0,01 K (MXC)", 0.01, 20)]
n = n_th(300)
print(f"300 K: n_th = {n:.0f} fotonów")
for nazwa, T, att_dB in stopnie:
    A = 10**(att_dB/10)
    n = n/A + (1 - 1/A)*n_th(T)
    print(f"po stopniu {nazwa:14s} (tłumik {att_dB:2d} dB): n_th = {n:.2e}")
print(f"cel: n_th < 1e-3 (szum termiczny w linii nie może rozfazowywać kubitu)")

# 2) Odczyt: temperatura szumowa toru (wzór Friisa) z kwantowo ograniczonym wzmacniaczem parametrycznym i bez niego
T_kw = h*f/(2*kB)                          # granica kwantowa (pół fotonu)
def T_sys(elementy):
    T, G = 0.0, 1.0
    for Tn, G_dB in elementy:
        T += Tn/G; G *= 10**(G_dB/10)
    return T
straty_kabla = (0.01*(10**(1/10) - 1), -1)   # 1 dB strat (izolatory, kable) przy 10 mK
z_jpa = [straty_kabla, (T_kw, 20), (0.1*(10**(1/10) - 1), -1), (2.5, 38), (60, 30)]
bez_jpa = [straty_kabla, (0.1*(10**(1/10) - 1), -1), (2.5, 38), (60, 30)]
for nazwa, el in [("z JPA/TWPA", z_jpa), ("tylko HEMT 4 K", bez_jpa)]:
    print(f"{nazwa:16s}: temperatura szumowa toru {T_sys(el):6.3f} K ({T_sys(el)/T_kw:5.1f} × granica kwantowa {T_kw*1e3:.0f} mK)")
print(f"czas pomiaru dla tego samego SNR skraca się ok. {T_sys(bez_jpa)/T_sys(z_jpa):.0f} razy dzięki wzmacniaczowi parametrycznemu")

# 3) Budżet cieplny kriostatu (moce chłodzenia i obciążenia orientacyjne, przykładowe)
moc_chl = {"4 K": 1.5, "0,1 K": 400e-6, "0,01 K": 20e-6}
na_linie = {"4 K": 3e-3, "0,1 K": 1.0e-6, "0,01 K": 0.05e-6}   # przewodzenie kabla + rozpraszanie w tłumikach
linie_na_kubit = 2.5                                             # XY + Z + część linii odczytu
for st in moc_chl:
    print(f"stopień {st:6s}: maks. liczba kubitów ok. {moc_chl[st]/(na_linie[st]*linie_na_kubit):6.0f}")
# Moc rozpraszana w tłumiku MXC przez impulsy sterujące: −70 dBm na wyjściu, tłumik 20 dB, współczynnik wypełnienia 10 %
P_in = 10**((-70 + 20)/10)*1e-3
print(f"impulsy −70 dBm na kubicie: tłumik 20 dB na MXC rozprasza {P_in*0.1*1e9:.1f} nW na linię")
```

Rozszerzenia: znajdź rozkład tłumienia na stopniach minimalizujący ciepło rozpraszane przy MXC przy zachowaniu $n_{th} < 10^{-3}$; dodaj tłumienie kabli zależne od częstotliwości; policz liczbę linii przy multipleksacji 8 rezonatorów odczytu na linię i współdzieleniu linii sterujących.

## Zadania

1. Ile fotonów termicznych przy 5 GHz ma linia w temperaturze 4 K?
2. Tłumik 20 dB przy 100 mK, na wejściu 10 fotonów (6 GHz). Ile fotonów na wyjściu?
3. Dlaczego pierwszy wzmacniacz toru odczytu musi być kwantowo ograniczony, choć dalej jest HEMT o temperaturze szumowej kilku K?
4. Jakie są zalety i wady kriogenicznego CMOS przy 4 K?
5. Dlaczego między zimnymi stopniami stosuje się kable nadprzewodzące?

<details>
<summary>Odpowiedzi</summary>

1. $hf/kT = 0\text{,}060$ → $n_{th} = 1/(e^{0\text{,}060} - 1) \approx 16\text{,}2$
2. $n_{th}(100\,\text{mK}) = 1/(e^{2\text{,}88} - 1) \approx 0\text{,}059$; $n_{wy} = 10/100 + 0\text{,}99\cdot 0\text{,}059 \approx 0\text{,}159$
3. Wzór Friisa: szum kolejnych stopni dzieli się przez wzmocnienie pierwszego; JPA o wzmocnieniu 20 dB zmniejsza udział HEMT stukrotnie, więc temperatura toru zbliża się do granicy kwantowej
4. Zalety: mniej kabli przez kriostat, krótsze połączenia, skalowalność; wady: moc rozpraszana przy 4 K (ograniczone chłodzenie), zmienione parametry tranzystorów w niskiej temperaturze (wymaga modeli), szum i zakłócenia blisko kubitów
5. Mają bardzo małe straty sygnału i bardzo małe przewodnictwo cieplne (nadprzewodnik słabo przewodzi ciepło), więc nie dogrzewają najzimniejszych stopni i nie tłumią słabego sygnału odczytu
</details>

## Źródła

- [P. Krantz i in. — A Quantum Engineer's Guide to Superconducting Qubits (arXiv)](https://arxiv.org/abs/1904.06560) — rozdziały o okablowaniu, wzmacniaczach i elektronice
- [A. Blais i in. — Circuit Quantum Electrodynamics (arXiv)](https://arxiv.org/abs/2005.12667) — szum termiczny i wzmacniacze parametryczne
- [12.04 Szumy](../../modules/12-technika-wcz-rf/04-szumy.md)
- [17 FPGA i HDL](../../modules/17-fpga-hdl/)
