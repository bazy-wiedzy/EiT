# Ściąga: 16 Projektowanie PCB, EMC i konstrukcja

> Najważniejsze wzory i reguły modułu [16 PCB, EMC i konstrukcja](../modules/16-pcb-emc-konstrukcja/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Proces i stos warstw ([16.01](../modules/16-pcb-emc-konstrukcja/01-proces-i-schemat.md)) ([16.02](../modules/16-pcb-emc-konstrukcja/02-stos-warstw-i-rozmieszczenie.md))

- Sygnały szybkie tuż przy ciągłej płaszczyźnie odniesienia; nie dzielić płaszczyzn pod ścieżkami
- Pojemność między płaszczyznami $C = \varepsilon_0\varepsilon_rA/h$ (ok. 100 pF/cm² na 100 µm FR-4 przy $\varepsilon_r$ = 4,3… sprawdzać w kalkulatorze)

## Ścieżki i odsprzęganie ([16.03](../modules/16-pcb-emc-konstrukcja/03-sciezki-zasilanie-odsprzeganie.md))

- Obciążalność prądowa ścieżki — IPC-2152 (szerokość zależna od przyrostu temperatury i grubości miedzi)
- Rezystancja ścieżki $R = \rho l/(wt)$; 35 µm Cu: ok. 0,5 mΩ na kwadrat
- Impedancja docelowa sieci zasilania $Z_t = \frac{\Delta U_{dop}}{\Delta I}$
- Indukcyjność przelotki ok. 1 nH; pętla kondensatora odsprzęgającego jak najmniejsza

## Integralność sygnałów ([16.04](../modules/16-pcb-emc-konstrukcja/04-integralnosc-sygnalow.md))

- Długość krytyczna: $l > \frac{t_r}{2t_{pd}}$ ($t_{pd}$ ≈ 6–7 ps/mm w FR-4) — trzeba dopasować impedancję
- Przesłuch maleje z kwadratem stosunku odległości do wysokości nad płaszczyzną (ok. $1/(1 + (s/h)^2)$)
- Pasmo sygnału cyfrowego $f_{knee} \approx 0\text{,}35/t_r$ (lub $0\text{,}5/t_r$)

## Masa i układy mieszane ([16.05](../modules/16-pcb-emc-konstrukcja/05-masa-i-uklady-mieszane.md))

- Prąd powrotny w.cz. płynie pod ścieżką; przy niskich częstotliwościach — drogą najmniejszej rezystancji
- Jedna płaszczyzna masy z rozdzieleniem stref zamiast cięć

## EMC ([16.06](../modules/16-pcb-emc-konstrukcja/06-emc-mechanizmy-i-normy.md)) ([16.07](../modules/16-pcb-emc-konstrukcja/07-filtracja-ekranowanie-esd.md))

- Emisja z pętli różnicowej (pole dalekie) $E \approx 1\text{,}316\cdot 10^{-14}\frac{f^2AI}{r}$ [V/m]
- Emisja wspólna z kabla $E \approx 1\text{,}257\cdot 10^{-6}\frac{fIL}{r}$
- Skuteczność ekranu: absorpcja $A = 8\text{,}69\,t/\delta$ dB; szczelina działa jak antena, gdy jej długość zbliża się do $\lambda/2$
- Filtr LC dolnoprzepustowy: tłumienie 40 dB/dek powyżej $f_0$

## Produkcja ([16.08](../modules/16-pcb-emc-konstrukcja/08-produkcja-montaz-uruchamianie.md))

- Przewodnik: punkty testowe, znaczniki optyczne (fiducial), reguły DFM i DFT
