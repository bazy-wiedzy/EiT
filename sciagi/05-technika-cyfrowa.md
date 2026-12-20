# Ściąga: 05 Technika cyfrowa

> Najważniejsze wzory i reguły modułu [05 Technika cyfrowa](../modules/05-technika-cyfrowa/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Systemy liczbowe ([05.01](../modules/05-technika-cyfrowa/01-liczby-i-kody.md))

- Liczba $n$-bitowa bez znaku: $0$ … $2^n - 1$; w kodzie U2: $-2^{n-1}$ … $2^{n-1} - 1$
- Negacja w U2: odwróć bity i dodaj 1
- Przepełnienie przy dodawaniu U2: przeniesienie do bitu znaku różne od przeniesienia z bitu znaku
- Kod Graya: $g = b \oplus (b \gg 1)$

## Algebra Boole'a ([05.02](../modules/05-technika-cyfrowa/02-algebra-boolea-i-minimalizacja.md))

- Prawa De Morgana: $\overline{A + B} = \bar{A}\bar{B}$, $\overline{AB} = \bar{A} + \bar{B}$
- Pochłanianie $A + AB = A$; $A + \bar{A}B = A + B$
- Siatka Karnaugha: grupy $2^k$ sąsiednich jedynek

## Układy kombinacyjne ([05.03](../modules/05-technika-cyfrowa/03-uklady-kombinacyjne.md))

- Sumator pełny: $S = A \oplus B \oplus C_{in}$, $C_{out} = AB + C_{in}(A \oplus B)$
- Multiplekser $2^n$:1 — $n$ linii adresowych; dekoder $n \to 2^n$

## Przerzutniki, liczniki, automaty ([05.04](../modules/05-technika-cyfrowa/04-przerzutniki-i-rejestry.md)) ([05.05](../modules/05-technika-cyfrowa/05-liczniki-i-automaty.md))

- D: $Q^+ = D$; JK: $Q^+ = J\bar{Q} + \bar{K}Q$; T: $Q^+ = T \oplus Q$
- Licznik modulo $N$ wymaga $\lceil\log_2 N\rceil$ przerzutników
- Automat Moore'a — wyjścia zależą od stanu; Mealy'ego — od stanu i wejść

## Parametry czasowe ([05.06](../modules/05-technika-cyfrowa/06-parametry-czasowe.md))

- Maksymalna częstotliwość $f_{max} = \frac{1}{t_{CQ} + t_{komb} + t_{su} + t_{skew}}$
- Warunek czasu podtrzymania: $t_{CQ} + t_{komb,min} \ge t_h + t_{skew}$
- Średni czas między błędami metastabilności $MTBF = \frac{e^{t_r/\tau}}{T_0 f_{clk} f_{dane}}$ — synchronizator z 2 przerzutników

## CMOS i interfejsy ([05.07](../modules/05-technika-cyfrowa/07-technologia-cmos.md))

- Moc dynamiczna $P = \alpha C U^2 f$; statyczna — upływ
- Marginesy szumowe $NM_H = U_{OH} - U_{IH}$, $NM_L = U_{IL} - U_{OL}$
- Opóźnienie bramki ok. $0\text{,}69RC$ obciążenia

## Pamięci i układy programowalne ([05.08](../modules/05-technika-cyfrowa/08-pamieci-i-pld.md))

- Pojemność $2^{adres}\times$ szerokość słowa
- SRAM — 6 tranzystorów na bit; DRAM — 1T1C z odświeżaniem; flash — ograniczona liczba cykli zapisu
