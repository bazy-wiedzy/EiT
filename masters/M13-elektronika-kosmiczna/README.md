# M13 — Elektronika kosmiczna

> ścieżka magisterska (II stopień)

## Cel modułu

Rozumieć i projektować elektronikę satelitów, zwłaszcza małych (CubeSat i mikrosatelity): mechanikę orbit w zakresie potrzebnym elektronikowi (okres, zaćmienia, kontakt ze stacją), środowisko radiacyjne i jego skutki (TID, SEE, uszkodzenia przemieszczeniowe), techniki odporności (TMR, EDAC, scrubbing, ochrona przed zatrzaśnięciem, dobór elementów), podsystem zasilania (panele, bateria, bilans mocy), kontrolę termiczną, łączność z budżetem łącza i protokołami CCSDS, komputer pokładowy z FDIR oraz wyznaczanie i sterowanie orientacją. Wszystkie rachunki są wykonywane w Pythonie.

## Wymagania wstępne

- [15 Energoelektronika i zasilanie](../../modules/15-energoelektronika-zasilanie/) i [32 Fotowoltaika i magazyny energii](../../modules/32-fotowoltaika-i-magazyny-energii/) — przetwornice, ogniwa PV, baterie.
- [13 Telekomunikacja](../../modules/13-telekomunikacja/) i [11 Pole EM, linie, anteny](../../modules/11-pole-em-linie-anteny/) — modulacje, kodowanie, budżet łącza.
- [26 RTOS i Linux wbudowany](../../modules/26-rtos-i-embedded-linux/) — oprogramowanie pokładowe.
- [33 Testowanie i niezawodność](../../modules/33-testowanie-i-niezawodnosc/) — redundancja, FMEA.
- [10 Automatyka](../../modules/10-automatyka/) — sterowanie orientacją.
- Pomocniczo: [M10 MEMS i czujniki inteligentne](../M10-mems-i-czujniki-inteligentne/) (czujniki orientacji), [M07 Radiolokacja i radionawigacja](../M07-radiolokacja-i-radionawigacja/) (GNSS).

## Tematy

| # | Temat | Czas |
|---|---|---|
| 01 | [Orbity i środowisko kosmiczne](01-orbity-i-srodowisko-kosmiczne.md) | 7 h |
| 02 | [Promieniowanie i jego skutki w elektronice](02-promieniowanie-i-jego-skutki.md) | 8 h |
| 03 | [Projektowanie odporne na promieniowanie](03-projektowanie-odporne-na-promieniowanie.md) | 8 h |
| 04 | [Zasilanie satelity](04-zasilanie-satelity.md) | 7 h |
| 05 | [Kontrola termiczna](05-kontrola-termiczna.md) | 6 h |
| 06 | [Łączność satelitarna](06-lacznosc-satelitarna.md) | 7 h |
| 07 | [Komputer pokładowy i oprogramowanie](07-komputer-pokladowy-i-oprogramowanie.md) | 7 h |
| 08 | [Wyznaczanie i sterowanie orientacją](08-wyznaczanie-i-sterowanie-orientacja.md) | 8 h |

## Test wejściowy (diagnoza)

Około 40 minut.

1. Zapisz trzecie prawo Keplera dla orbity kołowej (okres w funkcji promienia).
2. Co to jest prawo Stefana-Boltzmanna?
3. Ile wynosi strata wolnej przestrzeni (FSPL) przy 2,2 GHz na odległości 1000 km?
4. Jak działa kod Hamminga (7,4)? Ile błędów poprawia?
5. Niezawodność elementu $R(t) = e^{-\lambda t}$. Jaka jest niezawodność układu 2 z 3?
6. Co to jest moment bezwładności i równanie Eulera dla bryły sztywnej?

<details>
<summary>Odpowiedzi</summary>

1. $T = 2\pi\sqrt{r^3/\mu}$, gdzie $\mu = GM$
2. Moc wypromieniowana z jednostki powierzchni $\varepsilon\sigma T^4$
3. $20\log_{10}(4\pi d f/c) = 20\log_{10}(4\pi\cdot 10^6\cdot 2\text{,}2\cdot 10^9/3\cdot 10^8) \approx 159$ dB
4. 3 bity kontrolne z parzystości wybranych grup bitów danych; syndrom wskazuje pozycję błędu — poprawia 1 błąd
5. $3R^2 - 2R^3$
6. Miara bezwładności w ruchu obrotowym; $I\dot{\omega} + \omega\times I\omega = \tau$

**Ocena:** 1 — temat 01; 2 — 05; 3 — 06; 4 — 03; 5 — 03 i 07; 6 — 08.
</details>

## Projekt modułowy: projekt koncepcyjny satelity 3U

- [ ] **Misja i orbita (01):** wybierz orbitę (np. heliosynchroniczną 500–600 km), policz okres, zaćmienia, przeloty nad własną stacją.
- [ ] **Środowisko (02–03):** pobierz z SPENVIS krzywą dawka–głębokość i widma LET dla orbity; dobierz osłonę i elementy, zaplanuj EDAC i scrubbing, oszacuj liczbę upsetów.
- [ ] **Zasilanie i termika (04–05):** bilans mocy w trybach pracy, liczba ogniw, pojemność baterii; model termiczny kilku węzłów z przypadkami gorącym i zimnym.
- [ ] **Łączność (06):** budżet łącza UHF i S, Doppler, ilość danych na dobę; format ramek CCSDS.
- [ ] **Oprogramowanie i ADCS (07–08):** architektura komputera pokładowego z trybem bezpiecznym, FDIR i watchdogiem; symulacja detumblingu i stabilizacji.
- [ ] **Sprzęt (opcjonalnie):** model laboratoryjny na płytkach (mikrokontroler, IMU, radio LoRa lub UHF, zasilanie z ogniw) z telemetrią w pakietach CCSDS i testem w komorze klimatycznej lub zamrażarce.

## Sprawdzian końcowy modułu

- [ ] Liczę parametry orbity kołowej, czas zaćmienia, nachylenie orbity heliosynchronicznej i czas kontaktu ze stacją.
- [ ] Rozróżniam TID, SEE (SEU, SET, SEL, SEFI, SEB, SEGR) i uszkodzenia przemieszczeniowe; czytam krzywe Weibulla i krzywe dawka–głębokość.
- [ ] Projektuję TMR, EDAC z odświeżaniem, ochronę przed zatrzaśnięciem; oceniam elementy COTS.
- [ ] Układam bilans mocy, dobieram panele i baterię, porównuję MPPT z połączeniem bezpośrednim.
- [ ] Liczę temperatury równowagi, dobieram powłoki i radiatory.
- [ ] Układam budżet łącza, liczę Doppler i ilość danych, znam ramki i pakiety CCSDS.
- [ ] Projektuję architekturę komputera pokładowego z FDIR, watchdogiem i trybami pracy.
- [ ] Rozumiem czujniki i elementy wykonawcze ADCS, algorytm B-dot, momenty zakłócające i odciążanie kół.

## Główne źródła modułu

| Źródło | Najlepsze do |
|---|---|
| [NASA — State-of-the-Art of Small Spacecraft Technology (wydanie online, 2026)](https://www.nasa.gov/smallsat-institute/sst-soa) | Przegląd wszystkich podsystemów małych satelitów |
| [NASA — State-of-the-Art Small Spacecraft Technology (PDF, 2025)](https://www.nasa.gov/wp-content/uploads/2025/02/soa-2024.pdf) | Pełny raport w jednym pliku |
| [MIT 16.851 Satellite Engineering (2003)](https://ocw.mit.edu/courses/16-851-satellite-engineering-fall-2003) | Wykłady o podsystemach satelity |
| [K. LaBel — Space Radiation Effects on Electronics (NASA, PDF)](https://radhome.gsfc.nasa.gov/radhome/papers/mrs04_label.pdf) | Wprowadzenie do efektów radiacyjnych |
| [SPENVIS (ESA)](https://spenvis.oma.be/) | Modele środowiska kosmicznego, dawki, widma LET |
| [ECSS-E-ST-10-12C — obliczanie promieniowania i marginesy (PDF)](https://ecss.nl/wp-content/uploads/2008/11/ECSS-E-ST-10-12C(15November2008)Corr.1(22February2017).pdf) | Metody i polityka marginesów radiacyjnych |
| [CCSDS 132.0-B-3 — TM Space Data Link Protocol (PDF)](https://public.ccsds.org/Pubs/132x0b3.pdf) | Ramki telemetrii |
| [CubeSat Design Specification Rev. 14.1 (PDF)](https://www.nasa.gov/wp-content/uploads/2018/01/cubesatdesignspecificationrev14_12022-02-09.pdf) | Wymagania standardu CubeSat |
| [NASA — CubeSat 101 (PDF)](https://www.nasa.gov/wp-content/uploads/2017/03/nasa_csli_cubesat_101_508.pdf) | Proces budowy i wystrzelenia CubeSata |
| J. Wertz, D. Everett, J. Puschell (red.) — *Space Mission Engineering: The New SMAD* (płatna) | Klasyczny podręcznik projektowania misji |
| F. L. Markley, J. Crassidis — *Fundamentals of Spacecraft Attitude Determination and Control* (płatna) | ADCS |
