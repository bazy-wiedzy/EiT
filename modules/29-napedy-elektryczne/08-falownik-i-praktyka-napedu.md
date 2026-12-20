# 29.08 — Falownik i praktyka napędu: czas martwy, pomiar prądu, hamowanie, zabezpieczenia

## Po co to jest

Algorytm sterowania to połowa napędu; druga połowa to stopień mocy, który musi przeżyć zwarcia, przepięcia przy hamowaniu, przegrzanie i zakłócenia — i nie zakłócać wszystkiego wokół. Ten temat zbiera praktyczną wiedzę z projektowania sterowników silników: mostek trójfazowy, drivery bramkowe, czas martwy i jego wpływ na napięcie, pomiar prądu, rezystor hamowania, straty i chłodzenie, zabezpieczenia oraz EMC. Łączy moduł [15 Energoelektronika](../15-energoelektronika-zasilanie/README.md) z resztą tego modułu.

## Teoria w pigułce

### Stopień mocy

- **Mostek trójfazowy** (6 łączników): MOSFET-y przy napięciach do ok. 100–200 V (drony, narzędzia, e-rowery, 48 V w samochodach), IGBT i moduły SiC w napędach sieciowych 400–800 V, GaN w małych, szybkich napędach.
- **Drivery bramkowe:** zasilanie górnych tranzystorów z obwodu bootstrap (wymaga okresowego załączania dolnego tranzystora) lub izolowanego zasilacza; izolacja galwaniczna sterowania przy napięciach sieciowych; ochrona przed zwarciem (desaturacja IGBT), aktywne zaciskanie Millera.
- **Obwód DC:** prostownik + kondensatory (elektrolityczne lub foliowe), dławik; ładowanie wstępne przez rezystor (ograniczenie prądu przy włączeniu).

### Czas martwy

Między wyłączeniem jednego a załączeniem drugiego tranzystora gałęzi wstawia się czas martwy $t_d$ (0,1–3 µs) — bez niego chwilowe przewodzenie obu (shoot-through) zwiera obwód DC. W tym czasie napięcie wyjścia zależy od kierunku prądu (przewodzi dioda), co daje błąd napięcia średniego:

$$\Delta U \approx U_{dc}\, t_d\, f_{PWM}\,\mathrm{sgn}(i)$$

Przy małych napięciach wyjściowych (mała prędkość) błąd jest względnie duży — zniekształca prąd przy przejściach przez zero i pogarsza pracę przy niskich obrotach; stosuje się **kompensację czasu martwego** (dodanie $\Delta U$ zgodnie ze znakiem prądu).

### Pomiar prądu

- **Boczniki** w gałęziach dolnych (najtańsze; prąd widoczny tylko, gdy przewodzi dolny tranzystor — pomiar w środku okresu PWM, przy wektorach zerowych), jeden bocznik w obwodzie DC (rekonstrukcja prądów faz z kolejnych stanów łączników) lub boczniki w fazach (prąd zawsze widoczny, ale wzmacniacz musi znosić duże napięcie wspólne z PWM).
- **Czujniki Halla / magnetorezystancyjne** — izolacja galwaniczna, duże prądy.
- Wzmacniacz z przesunięciem do połowy zakresu przetwornika A/C (prąd dwukierunkowy), filtr RC antyaliasingowy, próbkowanie wyzwalane przez timer PWM, kalibracja przesunięcia zera przy wyłączonym mostku.

### Hamowanie

Przy hamowaniu energia kinetyczna wraca do obwodu DC. Kondensatory przyjmują niewiele: $\Delta E = \frac{1}{2}C(U_{max}^2 - U_{dc}^2)$. Rozwiązania: **czoper hamowania** z rezystorem (tranzystor załącza rezystor, gdy napięcie DC przekroczy próg), **rekuperacja** do sieci (prostownik aktywny) lub do akumulatora (pojazdy elektryczne), hamowanie dynamiczne prądem stałym (silnik indukcyjny).

### Straty i chłodzenie

Straty przewodzenia $\sim I^2 R_{DS(on)}$ (MOSFET) lub $U_{CE(sat)} I$ (IGBT), straty przełączania $\sim\frac{1}{2}U I (t_{on} + t_{off}) f_{PWM}$ — rosną liniowo z częstotliwością PWM. Wybór $f_{PWM}$ to kompromis: wyższa daje mniejsze tętnienia prądu i ciszę akustyczną, niższa — mniejsze straty i EMI. Termika: rezystancje termiczne złącze–obudowa–radiator ([15.07](../15-energoelektronika-zasilanie/07-termika-plytka-emi.md)).

### Zabezpieczenia i EMC

- Nadprądowe (sprzętowy komparator wyłączający PWM w mikrosekundach — wejście break timera), nad- i podnapięciowe obwodu DC, termiczne (NTC na radiatorze, model cieplny silnika $I^2t$), utrata czujnika, przekroczenie prędkości; **Safe Torque Off** (STO) — bezpieczne odcięcie impulsów bramkowych w napędach maszyn (norma IEC 61800-5-2).
- EMC: strome zbocza (du/dt do kilkudziesięciu kV/µs) generują zakłócenia przewodzone i promieniowane, prądy łożyskowe i upływowe przez pojemności kabla i silnika; filtry EMI na wejściu, ekranowane kable silnikowe uziemione obustronnie, krótkie pętle komutacyjne na PCB ([16](../16-pcb-emc-konstrukcja/README.md)).

## Przykład rozwiązany

1. **Czas martwy** przy $U_{dc} = 325$ V: 1 µs przy 16 kHz daje błąd 5,2 V (3,2% amplitudy maksymalnej) — ale przy 5 Hz, gdy napięcie zadane wynosi ok. 16 V, to aż 32%. Skrócenie czasu martwego do 0,3 µs zmniejsza błąd do 1,56 V (10% przy 5 Hz).
2. **Bocznik** 5 mΩ dla 20 A: spadek 100 mV, moc szczytowa 2 W; wzmocnienie 16 V/V wokół 1,65 V przetwornika 12-bitowego 3,3 V daje 10,1 mA/LSB.
3. **Hamowanie:** wirnik z obciążeniem $J = 0\text{,}05$ kg·m² zatrzymywany z 3000 obr/min oddaje 2467 J; kondensator 470 µF między 325 V a 400 V przyjmie tylko 12,8 J. Przy hamowaniu w 1 s moc średnia 2467 W — rezystor ok. 32 Ω (szczytowo 4935 W przy 400 V; dobiera się go na moc średnią w cyklu, a nie szczytową).
4. **Straty MOSFET-a** (10 A, $R_{DS(on)} = 20$ mΩ, 48 V, czasy przełączania 50 ns): przewodzenie 1,00 W; przełączanie 0,24 W przy 10 kHz, 0,48 W przy 20 kHz, 1,20 W przy 50 kHz, 2,40 W przy 100 kHz.

## Typowe pułapki

- **Zbyt krótki czas martwy** (nie uwzględniono opóźnień driverów i rozrzutu tranzystorów) — przewodzenie skrośne, grzanie, a przy pechu eksplozja tranzystorów.
- **Zabezpieczenie nadprądowe tylko programowe** — za wolne przy zwarciu; potrzebna ścieżka sprzętowa.
- **Brak rezystora hamowania** w napędzie z dużą bezwładnością — falownik wyłącza się błędem przepięcia albo kondensatory ulegają uszkodzeniu.
- **Masa sygnałowa i masa mocy połączone przypadkowo** — prądy silnika płyną przez masę przetwornika A/C, pomiar prądu jest zaszumiony.
- **Zasilanie bootstrapu przy 100% wypełnienia** — kondensator bootstrap się rozładowuje i górny tranzystor wyłącza się w nieoczekiwanej chwili.

## Ćwiczenie komputerowe

Rachunki projektowe stopnia mocy: błąd czasu martwego, dobór bocznika, energia hamowania i rezystor, straty w tranzystorach w funkcji częstotliwości PWM:

```python
import numpy as np

# 1) Czas martwy w gałęzi falownika: błąd napięcia średniego ~ U_dc · t_d · f_PWM (znak zależy od kierunku prądu)
U_dc = 325.0                                   # V (wyprostowane 230 V AC)
for f_pwm, t_d in ((8e3, 1.0e-6), (16e3, 1.0e-6), (16e3, 0.3e-6), (100e3, 0.1e-6)):
    dU = U_dc * t_d * f_pwm
    print(f"f_PWM = {f_pwm/1e3:5.0f} kHz, czas martwy {t_d*1e6:.1f} µs: błąd napięcia {dU:5.2f} V "
          f"({dU / (U_dc/2) * 100:.2f}% amplitudy maks.) — przy 5 Hz (U ≈ {U_dc/2*5/50:.1f} V) to {dU/(U_dc/2*5/50)*100:.0f}%")

# 2) Pomiar prądu bocznikiem w gałęzi dolnej + wzmacniacz -> przetwornik A/C 12 bit, 3,3 V, przesunięcie 1,65 V
I_max, R_sh = 20.0, 0.005
P = I_max**2 * R_sh
U_sh = I_max * R_sh
G = 1.6 / U_sh                                 # wykorzystanie ±1,6 V wokół środka zakresu
lsb = 3.3 / 4096 / G / R_sh
print(f"bocznik {R_sh*1e3:.0f} mΩ: spadek {U_sh*1e3:.0f} mV przy {I_max:.0f} A, moc {P:.1f} W (wartość szczytowa), "
      f"wzmocnienie {G:.0f} V/V, rozdzielczość {lsb*1e3:.1f} mA/LSB")

# 3) Hamowanie: energia kinetyczna wraca do obwodu DC — bez rezystora hamowania kondensator się przeładuje
J, n1, n2 = 0.05, 3000, 0                      # kg·m², obr/min
E = 0.5 * J * ((n1*2*np.pi/60)**2 - (n2*2*np.pi/60)**2)
C, U_max = 470e-6, 400.0
dE_C = 0.5 * C * (U_max**2 - U_dc**2)
print(f"energia hamowania {E:.0f} J; kondensator {C*1e6:.0f} µF przyjmie od {U_dc:.0f} V do {U_max:.0f} V "
      f"tylko {dE_C:.1f} J -> potrzebny czoper z rezystorem lub zwrot energii do sieci")
t_ham = 1.0
P_sr = E / t_ham
R_ham = U_max**2 / (2 * P_sr)                  # rezystor dobrany tak, by przy U_max przejmował 2x moc średnią
print(f"hamowanie w {t_ham:.0f} s: moc średnia {P_sr:.0f} W, rezystor hamowania ok. {R_ham:.0f} Ω "
      f"(szczytowo {U_max**2/R_ham:.0f} W)")

# 4) Straty w tranzystorach mostka (MOSFET-y): przewodzenie + przełączanie
I_sk, R_on, U_mos, t_sw = 10.0, 0.02, 48.0, 50e-9
for f in (10e3, 20e3, 50e3, 100e3):
    P_przew = I_sk**2 * R_on * 0.5             # każdy tranzystor przewodzi średnio połowę okresu
    P_przel = 0.5 * U_mos * I_sk * 2 * t_sw * f
    print(f"f_PWM = {f/1e3:5.0f} kHz: przewodzenie {P_przew:.2f} W, przełączanie {P_przel:.2f} W na tranzystor")
```

Rozszerzenia: dodaj straty przełączania diod (ładunek odzyskiwania $Q_{rr}$) i znajdź częstotliwość PWM minimalizującą sumę strat tranzystorów i strat w silniku od tętnień prądu; zasymuluj prąd fazy z czasem martwym i bez kompensacji przy 2 Hz i obejrzyj zniekształcenia przy przejściach przez zero; policz temperaturę złącza dla radiatora o rezystancji 2 K/W.

## Zadania

1. Falownik: $U_{dc} = 560$ V, $f_{PWM} = 8$ kHz, czas martwy 2 µs. Ile wynosi błąd napięcia wywołany czasem martwym?
2. Dlaczego bocznik w gałęzi dolnej mierzy prąd fazy tylko w części okresu PWM i kiedy należy próbkować?
3. Koło zamachowe o energii 10 kJ ma zostać zatrzymane w 5 s. Jaka jest moc średnia rezystora hamowania?
4. Jak zmienią się straty przełączania tranzystora po zwiększeniu częstotliwości PWM z 10 do 40 kHz?
5. Czym jest funkcja Safe Torque Off i dlaczego nie realizuje się jej programowo w mikrokontrolerze sterującym?

<details>
<summary>Odpowiedzi</summary>

1. $560\cdot 2\cdot 10^{-6}\cdot 8000 \approx 9$ V
2. Prąd płynie przez dolny bocznik tylko wtedy, gdy przewodzi dolny tranzystor (lub jego dioda); próbkuje się w środku okresu PWM przy symetrycznej modulacji, gdy wszystkie dolne tranzystory są załączone (wektor zerowy), z dala od zboczy
3. $10\,000/5 = 2$ kW
4. Wzrosną czterokrotnie (straty przełączania $\sim f_{PWM}$)
5. To bezpieczne odcięcie impulsów sterujących tranzystorami, tak że silnik nie może wytworzyć momentu (np. przy otwarciu osłony maszyny); realizuje się ją niezależną ścieżką sprzętową o określonym poziomie nienaruszalności bezpieczeństwa, bo błąd oprogramowania lub procesora nie może jej unieważnić
</details>

## Źródła

- [Microchip — Motor Control Algorithms (noty aplikacyjne o stopniach mocy i pomiarze prądu)](https://www.microchip.com/en-us/solutions/technologies/motor-control-and-drive/motor-control-algorithms)
- [Microchip AN1292 — Sensorless FOC for PMSM (PDF)](https://www.microchip.com/content/dam/mchp/documents/OTH/ApplicationNotes/ApplicationNotes/01292A.pdf) — praktyczna implementacja z pomiarem prądów i SVPWM
- [15.04 Elementy, straty, sprawność](../15-energoelektronika-zasilanie/04-elementy-straty-sprawnosc.md) i [15.08 Baterie i falowniki](../15-energoelektronika-zasilanie/08-baterie-i-falowniki.md)
