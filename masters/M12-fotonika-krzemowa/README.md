# M12 — Fotonika krzemowa

> ścieżka magisterska (II stopień)

## Cel modułu

Rozumieć i projektować układy fotoniki krzemowej: falowody na podłożu SOI (mody, współczynniki efektywny i grupowy, straty), sprzęganie światła z włóknem (sprzęgacze siatkowe i krawędziowe), elementy pasywne (sprzęgacze kierunkowe, MMI, interferometry, rezonatory pierścieniowe, filtry WDM), modulatory wykorzystujące dyspersję plazmową, fotodetektory germanowe z odbiornikami, źródła światła i integrację heterogeniczną z budżetem łącza, łącza optyczne w centrach danych (transceivery 800G/1,6T, optyka współpakowana) oraz projektowanie z PDK i obliczenia fotoniczne (siatki MZI). Modele są liczone w numpy/scipy.

## Wymagania wstępne

- [11 Pole EM, linie, anteny](../../modules/11-pole-em-linie-anteny/) — fale, linie transmisyjne, dopasowanie.
- [22 Optoelektronika i fotonika](../../modules/22-optoelektronika-fotonika/) — źródła, detektory, światłowody, TIA.
- [23 Technologia mikroelektroniczna](../../modules/23-technologia-mikroelektroniczna/) — procesy CMOS, litografia.
- [13 Telekomunikacja](../../modules/13-telekomunikacja/) — modulacje, BER, budżet łącza.
- Pomocniczo: [M04 Technika mikrofalowa i metody pola](../M04-mikrofale-anteny-metody-pola/) (metody numeryczne), [M11 Akceleratory AI](../M11-akceleratory-ai-w-sprzecie/) (temat 08).

## Tematy

| # | Temat | Czas |
|---|---|---|
| 01 | [Falowody krzemowe](01-falowody-krzemowe.md) | 8 h |
| 02 | [Sprzęganie światła: siatki i sprzęgacze krawędziowe](02-sprzeganie-swiatla.md) | 6 h |
| 03 | [Elementy pasywne: sprzęgacze, interferometry, pierścienie](03-elementy-pasywne.md) | 8 h |
| 04 | [Modulatory krzemowe](04-modulatory.md) | 8 h |
| 05 | [Fotodetektory i odbiorniki](05-fotodetektory-i-odbiorniki.md) | 6 h |
| 06 | [Lasery, integracja i budżet łącza](06-lasery-integracja-i-budzet-lacza.md) | 7 h |
| 07 | [Łącza optyczne w centrach danych](07-lacza-optyczne-w-centrach-danych.md) | 6 h |
| 08 | [Projektowanie i obliczenia fotoniczne](08-projektowanie-i-obliczenia-fotoniczne.md) | 7 h |

## Test wejściowy (diagnoza)

Około 40 minut.

1. Zapisz prawo Snella i warunek całkowitego wewnętrznego odbicia.
2. Ile wynosi energia fotonu o długości fali 1550 nm (w eV)?
3. Co to jest interferencja i od czego zależy natężenie przy nałożeniu dwóch fal o różnicy faz $\Delta\varphi$?
4. Jak zmienia się szerokość warstwy zubożonej złącza p-n z napięciem zaporowym?
5. Ile wynosi strata 3 dB w procentach mocy?
6. Co to jest BER i jak zależy od stosunku sygnału do szumu w odbiorniku binarnym?

<details>
<summary>Odpowiedzi</summary>

1. $n_1\sin\theta_1 = n_2\sin\theta_2$; całkowite odbicie dla $\theta > \arcsin(n_2/n_1)$ przy $n_1 > n_2$
2. $E = hc/\lambda \approx 1240/1550 \approx 0\text{,}80$ eV
3. Nakładanie się fal; $I = I_1 + I_2 + 2\sqrt{I_1I_2}\cos\Delta\varphi$
4. $W \propto \sqrt{V_{bi} + V}$ — rośnie z pierwiastkiem napięcia
5. Zostaje ok. 50% mocy
6. Stopa błędów bitowych; dla szumu gaussowskiego $BER = \frac12\text{erfc}(Q/\sqrt2)$, gdzie $Q$ rośnie z amplitudą sygnału względem szumu

**Ocena:** 1 — temat 01; 2 — 05; 3 — 03; 4 — 04; 5 — 02 i 06; 6 — 05 i 07.
</details>

## Projekt modułowy: projekt i analiza prostego układu fotonicznego

- [ ] **Projekt (tematy 01–03, 08):** w KLayout z SiEPIC-Tools i otwartym PDK (SiEPIC EBeam) zaprojektuj układ z dwoma sprzęgaczami siatkowymi, interferometrem MZ o niezrównoważonych ramionach i rezonatorem pierścieniowym; sprawdź reguły projektowe.
- [ ] **Modelowanie:** oblicz współczynniki efektywny i grupowy falowodu (metoda indeksu efektywnego lub solver modów, np. biblioteka open-source), przewidywane FSR interferometru i pierścienia, Q i tłumienie w rezonansie.
- [ ] **Dane pomiarowe:** jeśli nie masz dostępu do wytwarzania, użyj opublikowanych pomiarów z kursów otwartych (repozytoria SiEPIC openEBL) — dopasuj model do widma, wyznacz $n_g$, straty i współczynnik sprzężenia.
- [ ] **System (tematy 04–07):** budżet łącza 4-kanałowego transceivera z modulatorami pierścieniowymi: moc lasera, straty, zapas, energia na bit, moc strojenia.
- [ ] **Raport:** porównanie modelu z danymi, analiza tolerancji produkcyjnych i wrażliwości na temperaturę.

## Sprawdzian końcowy modułu

- [ ] Liczę mody falowodu płaskiego i paskowego, współczynniki efektywny i grupowy, oceniam straty i promień zgięcia.
- [ ] Projektuję sprzęgacz siatkowy (okres, kąt), liczę straty niedopasowania modów i tolerancje ustawienia włókna.
- [ ] Projektuję sprzęgacz kierunkowy, MZI i pierścień; liczę FSR, Q, finesse, warunek sprzężenia krytycznego.
- [ ] Liczę zmianę współczynnika z dyspersji plazmowej, $V_\pi L$ modulatora MZ, przesunięcie rezonansu modulatora pierścieniowego i jego pasmo.
- [ ] Liczę czułość fotodiody, pasmo i czułość odbiornika (OMA) dla NRZ i PAM4 z FEC.
- [ ] Opisuję metody integracji źródeł światła z krzemem, układam budżet mocy łącza i energii na bit.
- [ ] Wyjaśniam architekturę transceiverów i optyki współpakowanej, liczę moc optyki w przełącznikach i klastrach.
- [ ] Korzystam z PDK, rozumiem tolerancje produkcyjne i strojenie termiczne, modeluję siatki MZI do obliczeń.

## Główne źródła modułu

| Źródło | Najlepsze do |
|---|---|
| [D. Thomson i in. — Roadmap on silicon photonics (J. Opt. 2016, PDF)](https://optoelectronics.ece.ucsb.edu/sites/default/files/2017-06/Thomson16jo.pdf) | Przegląd platformy, źródeł, modulatorów, detektorów i integracji |
| [SiEPIC EBeam PDK (GitHub)](https://github.com/siepic/SiEPIC_EBeam_PDK) | Otwarty PDK, biblioteka elementów, KLayout |
| [SiEPIC-Tools (GitHub)](https://github.com/SiEPIC/SiEPIC-Tools) | Narzędzia do projektowania, weryfikacji i symulacji obwodów |
| [Y. Shen i in. — Deep learning with coherent nanophotonic circuits (arXiv)](https://arxiv.org/abs/1610.02365v1) | Obliczenia fotoniczne na siatkach MZI |
| [W. Clements i in. — Optimal design for universal multiport interferometers (arXiv)](https://arxiv.org/pdf/1603.08788) | Siatka Clementsa |
| [Siemens — Five key trends of co-packaged optics in 2026](https://blogs.sw.siemens.com/semiconductor-packaging/2026/02/05/five-key-trends-of-co-packaged-optics-cpo-in-2026/) | Optyka współpakowana w systemach AI |
| L. Chrostowski, M. Hochberg — *Silicon Photonics Design: From Devices to Systems* (płatna) | Podstawowy podręcznik projektowania |
| G. Reed, A. Knights — *Silicon Photonics: An Introduction* (płatna) | Wprowadzenie do fizyki i technologii |
