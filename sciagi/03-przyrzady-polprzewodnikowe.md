# Ściąga: 03 Przyrządy półprzewodnikowe

> Najważniejsze wzory modułu [03 Przyrządy półprzewodnikowe](../modules/03-przyrzady-polprzewodnikowe/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Złącze p-n i dioda ([03.01](../modules/03-przyrzady-polprzewodnikowe/01-zlacze-pn.md)) ([03.02](../modules/03-przyrzady-polprzewodnikowe/02-dioda-modele.md))

- Napięcie wbudowane $U_{bi} = U_T\ln\frac{N_AN_D}{n_i^2}$
- Szerokość warstwy zubożonej $W = \sqrt{\frac{2\varepsilon(U_{bi} + U_R)}{q}\left(\frac{1}{N_A} + \frac{1}{N_D}\right)}$
- Pojemność złączowa $C_j = C_{j0}/(1 + U_R/U_{bi})^m$, $m \approx 0\text{,}5$
- Równanie Shockleya $I = I_S\left(e^{U/(nU_T)} - 1\right)$
- Wzrost napięcia o $nU_T\ln 10 \approx 60$ mV na dekadę prądu ($n = 1$); współczynnik temperaturowy ok. −2 mV/K
- Rezystancja dynamiczna $r_d = nU_T/I$

## Diody specjalne ([03.03](../modules/03-przyrzady-polprzewodnikowe/03-diody-specjalne.md))

- Zener: $U_Z$ z rezystancją dynamiczną $r_Z$; Schottky — mniejsze napięcie przewodzenia, większy prąd wsteczny
- Warikap: $C(U)$ jak $C_j$; dioda LED: $U_F \approx hc/(q\lambda)$

## Tranzystor bipolarny ([03.04](../modules/03-przyrzady-polprzewodnikowe/04-bjt.md)) ([03.05](../modules/03-przyrzady-polprzewodnikowe/05-bjt-model-malosygnalowy.md))

- Aktywny: $I_C = I_Se^{U_{BE}/U_T}$, $I_C = \beta I_B$, $I_E = I_C + I_B$, $\alpha = \beta/(\beta + 1)$
- Transkonduktancja $g_m = I_C/U_T$ (ok. 40 mS na mA)
- $r_\pi = \beta/g_m$, rezystancja wyjściowa $r_o = U_A/I_C$
- Wzmocnienie wewnętrzne $g_mr_o = U_A/U_T$
- Częstotliwość graniczna $f_T = \frac{g_m}{2\pi(C_\pi + C_\mu)}$

## MOSFET ([03.06](../modules/03-przyrzady-polprzewodnikowe/06-mosfet.md)) ([03.07](../modules/03-przyrzady-polprzewodnikowe/07-mosfet-model-i-klucz.md))

- Nasycenie (kwadratowy model): $I_D = \frac{\mu C_{ox}}{2}\frac{W}{L}(U_{GS} - U_{th})^2(1 + \lambda U_{DS})$
- Zakres liniowy: $I_D = \mu C_{ox}\frac{W}{L}\left[(U_{GS} - U_{th})U_{DS} - \frac{U_{DS}^2}{2}\right]$; $R_{DS,on} \approx \frac{1}{\mu C_{ox}(W/L)(U_{GS} - U_{th})}$
- $g_m = \frac{2I_D}{U_{GS} - U_{th}} = \sqrt{2\mu C_{ox}(W/L)I_D}$; $r_o = 1/(\lambda I_D)$
- Klucz: straty przewodzenia $I^2R_{DS,on}$, przełączania ok. $\frac12 UI(t_r + t_f)f_{sw}$, ładowania bramki $Q_gU_{GS}f_{sw}$

## Elementy mocy i obliczenia cieplne ([03.08](../modules/03-przyrzady-polprzewodnikowe/08-jfet-elementy-mocy-opto.md)) ([03.09](../modules/03-przyrzady-polprzewodnikowe/09-datasheety-i-termika.md))

- Temperatura złącza $T_j = T_a + P(R_{th,jc} + R_{th,cs} + R_{th,sa})$
- Impedancja cieplna przejściowa $Z_{th}(t)$ dla impulsów
- Typowy limit $T_{j,max}$ = 150–175 °C; projektuje się z zapasem (derating)
