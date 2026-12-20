# Ściąga: 04 Układy analogowe

> Najważniejsze wzory modułu [04 Układy analogowe](../modules/04-uklady-analogowe/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Diody w układach ([04.01](../modules/04-uklady-analogowe/01-uklady-z-diodami.md))

- Prostownik z kondensatorem: tętnienia $\Delta U \approx \frac{I}{fC}$ (jednopołówkowy), $\frac{I}{2fC}$ (dwupołówkowy)
- Stabilizator Zenera: $R = \frac{U_{we,min} - U_Z}{I_{Z,min} + I_{L,max}}$

## Polaryzacja i wzmacniacze ([04.02](../modules/04-uklady-analogowe/02-polaryzacja-tranzystorow.md)) ([04.03](../modules/04-uklady-analogowe/03-wzmacniacze-jednotranzystorowe.md))

- Wspólny emiter z $R_E$: $A_u \approx -\frac{R_C}{r_e + R_E}$, $r_e = 1/g_m$
- Wspólny emiter bez $R_E$: $A_u = -g_m(R_C \parallel r_o)$
- Wtórnik emiterowy: $A_u \approx 1$, $R_{wy} \approx \frac{1}{g_m} + \frac{R_g}{\beta + 1}$
- Efekt Millera: $C_{we} = C_\mu(1 + \lvert A_u\rvert)$
- Pasmo z biegunem dominującym $f_H \approx \frac{1}{2\pi R C}$ węzła o największej stałej czasowej

## Wzmacniacz różnicowy i lustra ([04.04](../modules/04-uklady-analogowe/04-wzmacniacz-roznicowy-i-lustra.md))

- Wzmocnienie różnicowe $A_d = g_mR_C$ (wyjście różnicowe); współbieżne $A_{cm} \approx -\frac{R_C}{2R_{EE}}$
- CMRR $= \lvert A_d/A_{cm}\rvert$
- Lustro prądowe: $I_{wy} = I_{ref}\frac{(W/L)_2}{(W/L)_1}$; rezystancja wyjściowa $r_o$ (kaskoda: ok. $g_mr_o^2$)

## Stopnie wyjściowe ([04.05](../modules/04-uklady-analogowe/05-stopnie-wyjsciowe.md))

- Klasa A: sprawność maks. 25% (obciążenie rezystancyjne) / 50% (transformator)
- Klasa B/AB: sprawność maks. $\pi/4 \approx 78\text{,}5\%$
- Klasa D: sprawność zwykle powyżej 90%

## Sprzężenie zwrotne i stabilność ([04.06](../modules/04-uklady-analogowe/06-sprzezenie-zwrotne-i-stabilnosc.md))

- $A_f = \frac{A}{1 + A\beta}$; wzmocnienie pętli $T = A\beta$
- Pasmo × wzmocnienie stałe: $f_{3dB,f} = f_{3dB}(1 + A\beta)$
- Zapas fazy ≥ 45° (zwykle 60°); przeregulowanie rośnie przy małym zapasie

## Wzmacniacz operacyjny ([04.07](../modules/04-uklady-analogowe/07-wzmacniacz-operacyjny-idealny.md)) ([04.08](../modules/04-uklady-analogowe/08-wzmacniacz-operacyjny-rzeczywisty.md))

- Odwracający $A_u = -R_2/R_1$; nieodwracający $A_u = 1 + R_2/R_1$
- Sumujący $U_{wy} = -R_f\sum U_i/R_i$; różnicowy (równe stosunki) $U_{wy} = \frac{R_2}{R_1}(U_2 - U_1)$
- Integrator $U_{wy} = -\frac{1}{RC}\int U_{we}\,dt$; różniczkujący $U_{wy} = -RC\frac{dU_{we}}{dt}$
- Pasmo przy wzmocnieniu szumowym $G_n$: $f_{3dB} = GBW/G_n$
- Szybkość narastania: pasmo mocy $f_p = \frac{SR}{2\pi U_m}$
- Błąd od napięcia niezrównoważenia: $U_{wy} = U_{OS}(1 + R_2/R_1)$

## Filtry aktywne ([04.09](../modules/04-uklady-analogowe/09-filtry-aktywne.md))

- RC 1. rzędu $f_c = \frac{1}{2\pi RC}$
- Sallen-Key dolnoprzepustowy (wzmocnienie 1): $f_0 = \frac{1}{2\pi\sqrt{R_1R_2C_1C_2}}$, $Q = \frac{\sqrt{R_1R_2C_1C_2}}{C_2(R_1 + R_2)}$ ($C_2$ — kondensator do masy, $C_1$ — w pętli sprzężenia)
- Butterworth: $Q$ = 0,707 (2. rząd); spadek $20n$ dB/dekadę dla rzędu $n$

## Komparatory, generatory, stabilizatory ([04.10](../modules/04-uklady-analogowe/10-komparatory-i-generatory.md)) ([04.11](../modules/04-uklady-analogowe/11-stabilizatory.md))

- Przerzutnik Schmitta: histereza $\Delta U = 2U_{sat}\frac{R_1}{R_1 + R_2}$
- Generator z mostkiem Wiena: $f = \frac{1}{2\pi RC}$, wymagane wzmocnienie 3
- Generator na NE555 (astabilny): $f \approx \frac{1\text{,}44}{(R_1 + 2R_2)C}$
- Stabilizator liniowy: $P = (U_{we} - U_{wy})I$, sprawność $\approx U_{wy}/U_{we}$
