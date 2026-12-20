# 29 — Napędy elektryczne i sterowanie silnikami

## Cel modułu

Projektować i uruchamiać napędy elektryczne z elektronicznym sterowaniem: liczyć moment, bezwładność i przekładnie, modelować silnik prądu stałego i stroić regulację kaskadową (prąd → prędkość → położenie), sterować silnikami krokowymi z mikrokrokiem, komutować silniki BLDC z czujników Halla i bezczujnikowo, rozumieć silnik indukcyjny i sterowanie U/f, wdrażać sterowanie polowo zorientowane (FOC) silników PMSM z modulacją SVPWM, mierzyć położenie i prędkość enkoderami i resolwerami — oraz projektować stopień mocy falownika z pomiarem prądu, hamowaniem i zabezpieczeniami. To odpowiednik przedmiotów „Napęd elektryczny” i „Sterowanie napędów” na styku elektroniki, automatyki i energoelektroniki.

## Wymagania wstępne

- [01 Teoria obwodów](../01-teoria-obwodow/) — obwody RL, prąd przemienny, trójfazowość.
- [02.03 Magnetyzm i indukcja](../02-fizyka-i-materialy/03-magnetyzm-i-indukcja.md).
- [09 Mikrokontrolery](../09-mikrokontrolery-embedded/) — timery, PWM, ADC.
- [10 Automatyka](../10-automatyka/) — regulatory PID, przestrzeń stanów.
- [15 Energoelektronika i zasilanie](../15-energoelektronika-zasilanie/) — tranzystory mocy, falowniki, straty.

## Tematy

| # | Temat | Czas (od zera / odświeżenie) |
|---|---|---|
| 01 | [Podstawy napędu elektrycznego: moment, bezwładność, przekładnie](01-podstawy-napedu-elektrycznego.md) | 5 h / 2 h |
| 02 | [Silnik prądu stałego i regulacja kaskadowa](02-silnik-pradu-stalego.md) | 6 h / 2 h |
| 03 | [Silnik krokowy i mikrokrokowanie](03-silnik-krokowy.md) | 5 h / 2 h |
| 04 | [Silnik bezszczotkowy BLDC i komutacja elektroniczna](04-silnik-bldc.md) | 6 h / 2 h |
| 05 | [Silnik indukcyjny i sterowanie skalarne U/f](05-silnik-indukcyjny.md) | 6 h / 2 h |
| 06 | [Silnik PMSM i sterowanie polowo zorientowane (FOC)](06-pmsm-i-sterowanie-wektorowe.md) | 8 h / 3 h |
| 07 | [Czujniki położenia i prędkości: enkodery, resolwery, pomiar prędkości](07-czujniki-polozenia-i-predkosci.md) | 5 h / 2 h |
| 08 | [Falownik i praktyka napędu: czas martwy, pomiar prądu, hamowanie, zabezpieczenia](08-falownik-i-praktyka-napedu.md) | 6 h / 2 h |

## Test wejściowy (diagnoza)

Około 40 minut.

1. Obwód RL: $R = 2$ Ω, $L = 10$ mH. Ile wynosi stała czasowa i jaki prąd ustali się przy 12 V?
2. Jak obliczyć moc mechaniczną z momentu i prędkości obrotowej podanej w obr/min?
3. Co to jest siła elektromotoryczna indukcji i od czego zależy?
4. Jaką transmitancję ma regulator PI i po co jest człon całkujący?
5. Jak działa mostek H i jak PWM reguluje napięcie średnie?
6. Ile wynosi przesunięcie fazowe między napięciami fazowymi w sieci trójfazowej?

<details>
<summary>Odpowiedzi</summary>

1. $\tau = L/R = 5$ ms; $I = 6$ A
2. $P = T\omega = T\cdot 2\pi n/60$
3. Napięcie indukowane przez zmianę strumienia magnetycznego, $e = -d\Psi/dt$ — w maszynach proporcjonalne do prędkości obrotowej i strumienia
4. $K_p + K_i/s$; człon całkujący usuwa uchyb ustalony (np. przy stałym zakłóceniu)
5. Cztery łączniki pozwalają przyłożyć do obciążenia napięcie o obu biegunowościach; przy PWM napięcie średnie jest proporcjonalne do wypełnienia
6. 120°

**Ocena:** 1 — tematy 02–03; 2–3 — 01; 4 — 02 i 06; 5 — 02 i 08; 6 — 04–06.
</details>

## Projekt modułowy: serwonapęd z silnikiem BLDC

- [ ] **Sprzęt (tematy 04, 08):** silnik BLDC (np. gimbalowy lub z hulajnogi) z enkoderem magnetycznym, trójfazowy mostek z driverem (gotowa płytka lub własna), mikrokontroler z timerem do sterowania silnikami; pomiar prądów bocznikami.
- [ ] **Identyfikacja (tematy 01–02):** pomiar $R$, $L$, stałej SEM (obracanie silnika i pomiar napięcia) i bezwładności (próba wybiegu lub odpowiedź na skok momentu).
- [ ] **Komutacja (tematy 04, 07):** najpierw sześciostopniowa z czujników Halla lub enkodera, potem pomiar prędkości metodą M i T.
- [ ] **FOC (tematy 06, 07):** wyrównanie kąta enkodera, pętle prądu $i_d$, $i_q$, pętla prędkości i położenia; porównanie tętnień momentu i hałasu z komutacją blokową.
- [ ] **Stopień mocy (temat 08):** pomiar błędu czasu martwego, zabezpieczenie nadprądowe sprzętowe, test hamowania z pomiarem napięcia obwodu DC.
- [ ] **Raport:** odpowiedzi skokowe pętli, pasma, tętnienia, porównanie z symulacją.

## Sprawdzian końcowy modułu

- [ ] Liczę moment, bezwładność zastępczą, przełożenie i moment skuteczny; dobieram silnik do obciążenia.
- [ ] Modeluję silnik DC i stroję kaskadę PI prądu i prędkości z ograniczeniami i anti-windup.
- [ ] Dobieram napięcie, prąd i tryb mikrokroku silnika krokowego, rozumiem rezonans i rampy.
- [ ] Realizuję komutację BLDC z czujników Halla i bezczujnikowo z przejść SEM przez zero.
- [ ] Liczę charakterystyki silnika indukcyjnego ze schematu zastępczego i stosuję sterowanie U/f.
- [ ] Implementuję FOC: transformacje Clarke/Park, regulatory dq z odsprzężeniem, SVPWM, osłabianie pola.
- [ ] Dekoduję enkodery, dobieram metodę pomiaru prędkości do zakresu, znam resolwery.
- [ ] Projektuję stopień mocy: czas martwy, pomiar prądu, hamowanie, straty, zabezpieczenia i EMC.

## Główne źródła modułu

| Źródło | Najlepsze do |
|---|---|
| [MIT 6.685 Electric Machines (2013) — J. Kirtley](https://ocw.mit.edu/courses/6-685-electric-machines-fall-2013) | Elektromechanika i teoria maszyn elektrycznych |
| [Microchip — Motor Control Algorithms (noty aplikacyjne)](https://www.microchip.com/en-us/solutions/technologies/motor-control-and-drive/motor-control-algorithms) | DC, krokowe, BLDC, indukcyjne, PMSM — od podstaw do implementacji |
| [Microchip AN885 — BLDC Motor Fundamentals](https://www.microchip.com/en-us/application-notes/an885) i [AN907 — Stepping Motors Fundamentals](https://www.microchip.com/en-us/application-notes/an907) | Budowa i sterowanie BLDC i silników krokowych |
| [Microchip AN1292 — Sensorless FOC for PMSM (PDF)](https://www.microchip.com/content/dam/mchp/documents/OTH/ApplicationNotes/ApplicationNotes/01292A.pdf) | FOC bezczujnikowe z estymatorem PLL i osłabianiem pola |
| [SimpleFOC — dokumentacja](https://docs.simplefoc.com/) | Otwarta implementacja FOC dla BLDC i silników krokowych z teorią |
| [onsemi TND6197 — Stepping Motors and Stepping Motor Control System (PDF)](https://www.onsemi.com/pub/Collateral/TND6197-D.PDF) | Fizyka i sterowanie silników krokowych |
| N. Mohan — *Electric Machines and Drives: A First Course* (płatna) | Przystępny podręcznik napędów |
| R. Krishnan — *Permanent Magnet Synchronous and Brushless DC Motor Drives* (płatna) | PMSM i BLDC w szczegółach |
