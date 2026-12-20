# Ściąga: 09 Mikrokontrolery i systemy wbudowane

> Najważniejsze wzory modułu [09 Mikrokontrolery i embedded](../modules/09-mikrokontrolery-embedded/). Wyprowadzenia, przykłady i zadania są w tematach modułu.

## Zegary i zasilanie ([09.01](../modules/09-mikrokontrolery-embedded/01-architektura.md))

- Pojemności obciążenia kwarcu: $C_L = \frac{C_1C_2}{C_1 + C_2} + C_{pas}$
- Średni prąd w trybie uśpienia: $\bar{I} = \frac{I_{akt}t_{akt} + I_{sen}t_{sen}}{t_{akt} + t_{sen}}$; czas pracy $= Q_{bat}/\bar{I}$

## GPIO i przerwania ([09.02](../modules/09-mikrokontrolery-embedded/02-gpio-i-przerwania.md))

- Rezystor dla LED: $R = (U_{CC} - U_F)/I_F$
- Podciąganie I²C/otwarty dren: $R_{p,max} = \frac{t_r}{0\text{,}8473\,C_b}$
- Drgania styków: filtr RC $\tau \gg t_{drgań}$ lub programowo (5–20 ms)

## Timery i PWM ([09.03](../modules/09-mikrokontrolery-embedded/03-timery-i-pwm.md))

- $f_{PWM} = \frac{f_{clk}}{(PSC + 1)(ARR + 1)}$; rozdzielczość $\log_2(ARR + 1)$ bitów
- Wypełnienie $D = CCR/(ARR + 1)$; średnie napięcie $DU$
- Filtr RC na wyjściu PWM: tętnienia ok. $\frac{U D(1 - D)}{f_{PWM}RC}$

## A/C, C/A, DMA ([09.04](../modules/09-mikrokontrolery-embedded/04-adc-dac-dma.md))

- Wynik $N = \frac{U_{we}}{U_{ref}}(2^n - 1)$; LSB $= U_{ref}/2^n$
- Czas próbkowania: $t_s > (R_{źr} + R_{sw})C_{sh}\ln(2^{n+1})$
- Przepustowość DMA: częstotliwość próbkowania × rozmiar próbki

## Interfejsy ([09.05](../modules/09-mikrokontrolery-embedded/05-uart-spi-i2c.md)) ([09.06](../modules/09-mikrokontrolery-embedded/06-can-rs485-usb-radio.md))

- UART: dzielnik $f_{clk}/(16\cdot baud)$; błąd szybkości ≤ ok. 2%; ramka 8N1 = 10 bitów
- SPI: tryby CPOL/CPHA; I²C: 100 kHz / 400 kHz / 1 MHz, adres 7-bitowy
- CAN: terminacja 120 Ω na obu końcach; długość magistrali maleje z szybkością (ok. 40 m przy 1 Mb/s)
- RS-485: do 32 obciążeń jednostkowych, terminacja 120 Ω

## Oprogramowanie i sprzęt ([09.07](../modules/09-mikrokontrolery-embedded/07-oprogramowanie-embedded.md)) ([09.08](../modules/09-mikrokontrolery-embedded/08-sprzet-wokol-mcu.md))

- Rejestry: ustawienie bitu `REG |= (1u << n)`, kasowanie `REG &= ~(1u << n)`
- Zmienne współdzielone z przerwaniem — `volatile` i sekcje krytyczne
- Odsprzęganie: 100 nF przy każdym wyprowadzeniu zasilania + kondensator zbiorczy
