# M10.08 — Czujniki inteligentne i uczenie maszynowe na krawędzi (TinyML)

> ścieżka magisterska (II stopień)

## Po co to jest

Nowoczesny czujnik to nie tylko element pomiarowy, ale mały system: ASIC z przetwornikiem, filtrami, kompensacją, FIFO, detektorami zdarzeń (swobodny spadek, stuknięcie, krok, zmiana orientacji), a coraz częściej z rdzeniem do drzew decyzyjnych lub sieci neuronowych. Dzięki temu urządzenie noszone może działać na baterii guzikowej miesiącami: mikrokontroler śpi, a czujnik budzi go tylko wtedy, gdy wydarzyło się coś istotnego. Ten temat łączy czujniki MEMS z systemami wbudowanymi z [09](../../modules/09-mikrokontrolery-embedded/) i [26](../../modules/26-rtos-i-embedded-linux/) oraz z uczeniem maszynowym z [M06](../M06-sterowanie-zaawansowane-i-uczenie-maszynowe/).

## Teoria w pigułce

### Funkcje czujnika inteligentnego

- **Interfejsy:** I²C (proste, wolne), SPI (szybkie), **I3C** (następca I²C: szybszy, przerwania w paśmie, dynamiczne adresy, mniejsze zużycie energii); linie przerwań.
- **FIFO:** czujnik buforuje próbki (z znacznikami czasu), mikrokontroler odczytuje je paczkami — mniej wybudzeń.
- **Tryby energii:** niska częstotliwość próbkowania z większym szumem, tryby burst, automatyczne przełączanie (activity/inactivity).
- **Wbudowane detektory:** przekroczenie progu (wake-up), swobodny spadek, stuknięcie/podwójne stuknięcie, krokomierz, wykrywanie bezruchu, zmiana orientacji; maszyny stanów konfigurowane przez użytkownika; **rdzenie ML** (drzewa decyzyjne, małe sieci) klasyfikujące aktywność bezpośrednio w czujniku.
- **Fuzja w czujniku lub hubie czujników:** orientacja (kwaternion) liczona w IMU lub osobnym rdzeniu o niskim poborze.

### TinyML — łańcuch projektowy

1. Zbieranie i etykietowanie danych (różne osoby, położenia urządzenia, warunki).
2. Cechy: statystyki w oknach (średnia, odchylenie, energia, przejścia przez zero), cechy widmowe (częstotliwość dominująca, moc w pasmach) — albo surowe okna dla sieci konwolucyjnych.
3. Model: drzewo decyzyjne, regresja logistyczna, mała sieć (MLP, 1D-CNN), uczenie na komputerze.
4. **Kwantyzacja** do int8 (wagi i aktywacje, skale i punkty zerowe) — 4× mniej pamięci, operacje całkowitoliczbowe; walidacja dokładności po kwantyzacji ([M06.08](../M06-sterowanie-zaawansowane-i-uczenie-maszynowe/08-uczenie-ze-wzmocnieniem-i-ml-wbudowane.md)).
5. Wdrożenie: biblioteki TensorFlow Lite for Microcontrollers / LiteRT, CMSIS-NN, generatory kodu producentów; pomiar czasu wnioskowania, pamięci i energii.
6. Walidacja na nowych użytkownikach (podział danych według osób — inaczej dokładność jest zawyżona).

### Budżet energii

Prąd średni $\bar I = I_{czujnik} + I_{MCU,sen} + I_{MCU,akt}\cdot(\text{czas aktywności na sekundę})$; każde wybudzenie mikrokontrolera kosztuje stały narzut (start zegara, obsługa przerwania). Czas pracy z baterią: $C/\bar I$ (bateria CR2032 ok. 220 mAh, z zastrzeżeniem spadku pojemności przy impulsach prądu i w niskiej temperaturze). Najwięcej daje ograniczenie liczby wybudzeń i transmisji radiowych (BLE — kilka mA podczas nadawania).

## Przykład rozwiązany

Rozpoznawanie aktywności (spoczynek, chód, bieg, schody) z akcelerometru 50 Hz w oknach 2 s, 5 cech (średnia i odchylenie modułu, średnia zmiana, częstotliwość dominująca, udział niskich częstotliwości), regresja logistyczna softmax: dokładność 97,8% w zmiennoprzecinkowej i 97,8% po kwantyzacji wag do int8 (80 B → 20 B wag). Pomyłki: chód ↔ schody (5 i 4 okna na 100).

Budżet energii (MCU 3 mA aktywny, 2 µA uśpiony, wybudzenie 200 µs):

| Architektura | Prąd średni | CR2032 |
|---|---|---|
| MCU budzony co próbkę, klasyfikacja w MCU co 2 s | 64,5 µA | ok. 142 dni |
| FIFO 32 próbek, odczyt paczkami, klasyfikacja w MCU | 37,7 µA | ok. 243 dni |
| klasyfikacja w czujniku, MCU budzony co ok. 60 s | 30,0 µA | ok. 305 dni |

## Typowe pułapki

- **Ocena modelu na danych tych samych osób, na których był uczony** — dokładność w praktyce dużo niższa.
- **Ignorowanie położenia i orientacji urządzenia** (kieszeń, dłoń, nadgarstek) — cechy zależne od osi zawodzą; moduł przyspieszenia lub augmentacja obrotami.
- **Kwantyzacja bez kalibracji zakresów aktywacji** — nasycenia i duży spadek dokładności.
- **Pomiar energii tylko w trybie aktywnym** — prąd uśpienia, wycieki przez piny i przetwornice często dominują w średniej.
- **Polling czujnika w pętli zamiast przerwań i FIFO** — mikrokontroler nigdy nie zasypia.

## Ćwiczenie komputerowe

Klasyfikacja aktywności z cech okien akcelerometru, regresja logistyczna, kwantyzacja int8 i budżet energii dla trzech architektur:

```python
import numpy as np

rng = np.random.default_rng(8)
fs, okno = 50, 100                             # 50 Hz, okna 2 s
klasy = ["spoczynek", "chód", "bieg", "schody"]
def okno_danych(k):
    t = np.arange(okno)/fs
    f_krok = {0: 0, 1: 1.8, 2: 2.8, 3: 1.4}[k] * (1 + 0.08*rng.standard_normal())
    amp = {0: 0.02, 1: 2.0, 2: 6.0, 3: 2.5}[k] * (1 + 0.2*rng.standard_normal())
    pion = 9.81 + amp*np.sin(2*np.pi*f_krok*t + rng.random()*6) + (0.8 if k == 3 else 0)*np.sin(2*np.pi*f_krok/2*t)
    poz = 0.3*amp*np.sin(2*np.pi*f_krok/2*t + rng.random()*6)
    return np.c_[poz, poz*0.5, pion] + 0.1*rng.standard_normal((okno, 3))
def cechy(w):
    a = np.linalg.norm(w, axis=1)
    widmo = np.abs(np.fft.rfft(a - a.mean()))
    f_dom = np.argmax(widmo) * fs / okno
    return np.array([a.mean(), a.std(), np.abs(np.diff(a)).mean(), f_dom, widmo[1:6].sum() / (widmo.sum() + 1e-9)])
def zbior(n):
    X, y = [], []
    for k in range(4):
        for _ in range(n):
            X.append(cechy(okno_danych(k))); y.append(k)
    return np.array(X), np.array(y)
Xtr, ytr = zbior(200); Xte, yte = zbior(100)
mu, sd = Xtr.mean(0), Xtr.std(0)
# regresja logistyczna wieloklasowa (softmax) uczona spadkiem gradientu
Z = (Xtr - mu)/sd; W = np.zeros((5, 4)); b = np.zeros(4)
Y = np.eye(4)[ytr]
for _ in range(2000):
    L = Z @ W + b; P = np.exp(L - L.max(1, keepdims=True)); P /= P.sum(1, keepdims=True)
    W -= 0.5 * Z.T @ (P - Y) / len(Z); b -= 0.5 * (P - Y).mean(0)
def przewidz(X, W, b): return np.argmax(((X - mu)/sd) @ W + b, axis=1)
acc = (przewidz(Xte, W, b) == yte).mean()
# kwantyzacja wag do int8 (symetryczna, jedna skala) — jak w mikrokontrolerze lub w czujniku z rdzeniem ML
s = np.abs(W).max() / 127
Wq = np.round(W / s).astype(np.int8)
acc_q = (przewidz(Xte, Wq.astype(float)*s, b) == yte).mean()
print(f"dokładność klasyfikacji aktywności: float32 {acc*100:.1f}%, wagi int8 {acc_q*100:.1f}%; "
      f"pamięć wag {W.size*4} B -> {Wq.size} B")
M = np.zeros((4, 4), int)
for p, r in zip(przewidz(Xte, W, b), yte): M[r, p] += 1
print("macierz pomyłek (wiersze — prawda):", *[f"{klasy[i]:10s} {M[i]}" for i in range(4)], sep="\n  ")

# Budżet energii: MCU 3 mA w stanie aktywnym, 2 µA w uśpieniu; każde wybudzenie (zegar, obsługa przerwania) ok. 200 µs
I_akt, I_sen, t_wyb = 3e-3, 2e-6, 200e-6
warianty = [("MCU budzony co próbkę + klasyfikacja w MCU co 2 s", 25e-6, 50*t_wyb + 0.5*5e-3),
            ("FIFO 32 próbki, odczyt paczkami + klasyfikacja w MCU", 25e-6, 50/32*(t_wyb + 32*15e-6) + 0.5*5e-3),
            ("klasyfikacja w czujniku (rdzeń ML), MCU budzony co ok. 60 s", 28e-6, (t_wyb + 100e-6)/60)]
for nazwa, I_czuj, cykl in warianty:       # cykl: łączny czas aktywności MCU na sekundę
    I = I_czuj + I_sen + I_akt * cykl
    print(f"{nazwa:62s}: prąd średni {I*1e6:6.1f} µA -> bateria CR2032 (220 mAh) ok. {0.22/I/24:5.0f} dni")
```

Rozszerzenia: zastąp regresję logistyczną drzewem decyzyjnym o głębokości 3 (implementacja w numpy) — taki model zmieści się w rdzeniu ML czujnika; dodaj krokomierz (wykrywanie szczytów modułu przyspieszenia z adaptacyjnym progiem); policz wpływ transmisji BLE (8 mA przez 3 ms co 10 s) na czas pracy.

## Zadania

1. Dlaczego odczyt FIFO paczkami zmniejsza pobór energii?
2. Urządzenie pobiera średnio 20 µA. Ile dni pracy daje bateria 220 mAh (bez uwzględnienia samorozładowania)?
3. Czym różni się I3C od I²C?
4. Dlaczego do oceny modelu rozpoznawania aktywności dzieli się dane według osób?
5. Ile pamięci zajmą wagi sieci o 20 000 parametrach w float32 i int8?

<details>
<summary>Odpowiedzi</summary>

1. Mikrokontroler budzi się rzadziej (np. raz na 32 próbki zamiast co próbkę), a narzut każdego wybudzenia (start zegara, obsługa przerwania, transakcja magistrali) jest stały — łączny czas aktywności spada
2. $0\text{,}22/20\cdot 10^{-6} = 11\,000$ h ≈ 458 dni
3. I3C jest szybszy (do kilkunastu Mb/s w trybie SDR i wyższe w HDR), obsługuje przerwania w paśmie (bez osobnych linii), dynamiczne przydzielanie adresów i ma mniejszy pobór energii, zachowując zgodność z wieloma urządzeniami I²C
4. Dane jednej osoby są ze sobą silnie skorelowane (styl chodu, budowa); losowy podział okien powoduje, że model „zna” osoby z testu, a dokładność jest zawyżona względem nowych użytkowników
5. 80 000 B (ok. 78 KiB) i 20 000 B (ok. 20 KiB)
</details>

## Źródła

- [TensorFlow Lite for Microcontrollers (GitHub)](https://github.com/tensorflow/tflite-micro) — wnioskowanie sieci na mikrokontrolerach
- [CMSIS-NN (GitHub)](https://github.com/ARM-software/CMSIS-NN) — zoptymalizowane jądra int8 dla Cortex-M
- [M06.08 Uczenie ze wzmocnieniem i uczenie maszynowe na mikrokontrolerach](../M06-sterowanie-zaawansowane-i-uczenie-maszynowe/08-uczenie-ze-wzmocnieniem-i-ml-wbudowane.md)
- [09 Mikrokontrolery i systemy wbudowane](../../modules/09-mikrokontrolery-embedded/)
