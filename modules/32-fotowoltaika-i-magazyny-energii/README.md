# 32 — Fotowoltaika i magazyny energii

## Cel modułu

Projektować i analizować instalacje fotowoltaiczne z magazynami energii: liczyć zasoby promieniowania słonecznego i uzysk instalacji, modelować ogniwo i moduł (model jednodiodowy, temperatura, zacienienie, diody bocznikujące), dobierać łańcuchy do falownika, implementować śledzenie punktu mocy maksymalnej, rozumieć falownik sieciowy z synchronizacją i wymaganiami przyłączeniowymi, modelować akumulatory litowo-jonowe i projektować system zarządzania baterią (estymacja SOC, wyrównywanie ogniw, zabezpieczenia), a na końcu policzyć, jak magazyn zmienia autokonsumpcję i opłacalność instalacji. To odpowiednik przedmiotów „Odnawialne źródła energii”, „Systemy fotowoltaiczne” i „Magazynowanie energii”.

## Wymagania wstępne

- [02 Fizyka i materiały](../02-fizyka-i-materialy/) — półprzewodniki, pasma energetyczne.
- [03 Przyrządy półprzewodnikowe](../03-przyrzady-polprzewodnikowe/) — złącze p-n, równanie diody.
- [15 Energoelektronika i zasilanie](../15-energoelektronika-zasilanie/) — przetwornice, falowniki, baterie.
- [10 Automatyka](../10-automatyka/) — regulatory, PLL jako układ regulacji.
- [M01 Estymacja i filtr Kalmana](../../masters/M01-estymacja-detekcja-filtracja/) — przydatne w temacie 07 (wystarczą podstawy).

## Tematy

| # | Temat | Czas (od zera / odświeżenie) |
|---|---|---|
| 01 | [Zasoby energii słonecznej: geometria, promieniowanie, uzysk](01-zasoby-energii-slonecznej.md) | 5 h / 2 h |
| 02 | [Ogniwo fotowoltaiczne: model jednodiodowy, temperatura, sprawność](02-ogniwo-fotowoltaiczne.md) | 6 h / 2 h |
| 03 | [Moduły, łańcuchy i zacienienie](03-moduly-lancuchy-i-zacienienie.md) | 5 h / 2 h |
| 04 | [Śledzenie punktu mocy maksymalnej (MPPT) i przetwornice PV](04-mppt-i-przetwornice-pv.md) | 5 h / 2 h |
| 05 | [Falowniki sieciowe i wymagania przyłączeniowe](05-falowniki-sieciowe-i-wymagania-sieci.md) | 6 h / 2 h |
| 06 | [Akumulatory litowo-jonowe: chemie, model, starzenie](06-akumulatory-litowo-jonowe.md) | 6 h / 2 h |
| 07 | [System zarządzania baterią (BMS)](07-systemy-zarzadzania-baterii-bms.md) | 6 h / 2 h |
| 08 | [Magazyn energii w instalacji: autokonsumpcja, dobór, ekonomia](08-magazyn-energii-w-instalacji.md) | 5 h / 2 h |

## Test wejściowy (diagnoza)

Około 40 minut.

1. Zapisz równanie diody Shockleya i wyjaśnij, co oznacza prąd nasycenia $I_0$.
2. Ile energii [kWh] dostarczy odbiornik 2 kW pracujący 3 h?
3. Jak działa przetwornica podwyższająca (boost) i od czego zależy jej napięcie wyjściowe?
4. Czym różni się moc czynna od biernej?
5. Akumulator 48 V, 100 Ah. Ile energii przechowuje i ile wynosi prąd przy obciążeniu 0,5 C?
6. Na czym polega estymacja stanu filtrem Kalmana (w jednym zdaniu)?

<details>
<summary>Odpowiedzi</summary>

1. $I = I_0(e^{V/(nV_T)} - 1)$; $I_0$ to prąd nasycenia (wsteczny) — tym mniejszy, im lepsza dioda i szersza przerwa energetyczna, silnie rośnie z temperaturą
2. 6 kWh
3. Dławik gromadzi energię, gdy łącznik jest zamknięty, i oddaje ją do wyjścia przez diodę, gdy jest otwarty; $U_{wy} = U_{we}/(1 - D)$
4. Moc czynna wykonuje pracę (średnia z $u\cdot i$), moc bierna oscyluje między źródłem a polami elektrycznymi i magnetycznymi odbiornika, nie wykonując pracy
5. 4,8 kWh; 50 A
6. Łączy przewidywanie stanu z modelu z pomiarami, ważąc je odwrotnie do ich niepewności

**Ocena:** 1 — tematy 02–03; 2 — 01 i 08; 3 — 04; 4 — 05; 5 — 06; 6 — 07.
</details>

## Projekt modułowy: mała instalacja PV z magazynem

- [ ] **Pomiar modułu (tematy 02–03):** charakterystyka I–U małego modułu PV (10–50 W) obciążeniem elektronicznym lub zestawem rezystorów, przy różnym nasłonecznieniu i temperaturze; dopasowanie modelu jednodiodowego; efekt zacienienia jednego ogniwa.
- [ ] **Regulator ładowania (temat 04):** przetwornica obniżająca na mikrokontrolerze z algorytmem P&O, pomiar sprawności śledzenia przy zmianach nasłonecznienia.
- [ ] **Akumulator i BMS (tematy 06–07):** pakiet 4S LiFePO₄ z monitorem ogniw, pomiar pojemności, identyfikacja modelu Thevenina z testu impulsowego, estymacja SOC zliczaniem ładunku i filtrem Kalmana, wyrównywanie pasywne.
- [ ] **System (tematy 01, 08):** rejestracja produkcji i zużycia przez kilka tygodni, porównanie z modelem z PVGIS, symulacja doboru magazynu dla danych domu.
- [ ] **Raport:** charakterystyki, sprawności, błędy estymacji SOC, bilans energii i analiza opłacalności z jawnymi założeniami.

## Sprawdzian końcowy modułu

- [ ] Liczę położenie Słońca, promieniowanie na płaszczyznę nachyloną i roczny uzysk; korzystam z PVGIS.
- [ ] Modeluję ogniwo i moduł modelem jednodiodowym, liczę FF, sprawność i wpływ temperatury.
- [ ] Analizuję zacienienie i działanie diod bocznikujących, dobieram liczbę modułów w łańcuchu do falownika.
- [ ] Implementuję i porównuję algorytmy MPPT, rozumiem problem maksimów lokalnych.
- [ ] Opisuję budowę falownika sieciowego, synchronizację PLL, wymagania NC RfG i ochronę przed pracą wyspową.
- [ ] Porównuję chemie ogniw litowo-jonowych, modeluję ogniwo obwodem zastępczym, rozumiem mechanizmy starzenia.
- [ ] Projektuję funkcje BMS: pomiar, estymacja SOC i SOH, wyrównywanie, zabezpieczenia, termika.
- [ ] Symuluję roczną pracę instalacji z magazynem i liczę autokonsumpcję, samowystarczalność i opłacalność.

## Główne źródła modułu

| Źródło | Najlepsze do |
|---|---|
| [PVEducation (C. Honsberg, S. Bowden)](https://pveducation.org/pvcdrom/welcome-to-pvcdrom) | Fizyka ogniw, promieniowanie, moduły, systemy |
| [A. Smets i in. — Solar Energy (TU Delft, PDF)](https://courses.edx.org/c4x/DelftX/ET.3034TU/asset/solar_energy_v1.1.pdf) | Podręcznik fotowoltaiki od fizyki do systemu |
| [PVGIS (JRC Komisji Europejskiej)](https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis_en) | Promieniowanie i uzysk PV dla dowolnej lokalizacji |
| [pvlib python — dokumentacja](https://pvlib-python.readthedocs.io/en/stable/user_guide/modeling_topics/singlediode.html) | Modelowanie PV w Pythonie (model jednodiodowy, położenie Słońca) |
| [Battery University — BU-808](https://batteryuniversity.com/article/bu-808-how-to-prolong-lithium-based-batteries) | Starzenie ogniw litowo-jonowych w praktyce |
| [G. Plett — The role of battery management in electric vehicles (PDF)](https://aspire.usu.edu/wp-content/uploads/2024/07/ASPIRE_ETS_S24_ver1-1.pdf) | Modele ogniw i algorytmy BMS |
| [Rozporządzenie (UE) 2016/631 — NC RfG](https://eur-lex.europa.eu/eli/reg/2016/631/2016-04-27/eng/pdf) | Wymagania przyłączenia generatorów do sieci |
| G. Plett — *Battery Management Systems*, t. 1–2 (płatna) | Modele ogniw i estymacja stanu |
| R. Teodorescu, M. Liserre, P. Rodríguez — *Grid Converters for Photovoltaic and Wind Power Systems* (płatna) | Falowniki sieciowe, synchronizacja, wymagania |
