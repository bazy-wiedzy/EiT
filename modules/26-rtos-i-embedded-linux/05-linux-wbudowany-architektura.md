# 26.05 — Linux wbudowany: architektura, uruchamianie i drzewo urządzeń

## Po co to jest

Gdy urządzenie potrzebuje sieci, systemu plików, kamery, wyświetlacza z interfejsem graficznym, uczenia maszynowego lub zdalnych aktualizacji, mikrokontroler z RTOS-em przestaje wystarczać. Wtedy pracuje procesor aplikacyjny (Cortex-A, RISC-V) z jednostką zarządzania pamięcią i Linuksem — od routerów i bramek IoT po falowniki, oscyloskopy i samochody. Inżynier elektronik musi umieć zbudować taki system, uruchomić go na własnej płytce i opisać jej sprzęt w drzewie urządzeń.

## Teoria w pigułce

### Linux czy RTOS?

| Cecha | Mikrokontroler + RTOS | Procesor aplikacyjny + Linux |
|---|---|---|
| Pamięć | kB–MB, bez MMU | MB–GB, MMU, ochrona procesów |
| Start | milisekundy | sekundy |
| Czas rzeczywisty | twardy, mikrosekundy | z PREEMPT_RT — dziesiątki µs ([07](07-czas-rzeczywisty-w-linuksie.md)) |
| Oprogramowanie | własne, małe | ogromny ekosystem: sieć, systemy plików, Python, biblioteki |
| Pobór mocy, koszt | mały | większy |

Często łączy się oba: układy heterogeniczne (np. Cortex-A + Cortex-M w jednym SoC) — Linux na rdzeniu aplikacyjnym, pętle czasu rzeczywistego na mikrokontrolerowym, komunikacja przez wspólną pamięć (remoteproc/RPMsg).

### Łańcuch uruchamiania

1. **ROM** w procesorze ładuje pierwszy etap z wybranego nośnika (eMMC, SD, QSPI, USB).
2. **SPL / TF-A** — inicjalizacja pamięci DRAM i zegarów, środowisko bezpieczne.
3. **U-Boot** — bootloader: ładuje jądro, drzewo urządzeń (DTB) i ewentualnie initramfs; konsola do diagnostyki, uruchamianie przez sieć (TFTP/NFS) w trakcie rozwoju.
4. **Jądro Linux** — sterowniki dopasowane do węzłów drzewa urządzeń, montaż systemu plików.
5. **Przestrzeń użytkownika** — `init` (BusyBox lub systemd), usługi, aplikacja.

### Budowa systemu

- **Kompilacja skrośna** (cross-compilation) — kompilator dla architektury docelowej na komputerze PC.
- **Buildroot** — prosty system budowania całego obrazu (toolchain, jądro, bootloader, rootfs) z menu konfiguracji; szybki start, mały obraz.
- **Yocto Project / OpenEmbedded** — warstwy, receptury, pakiety; standard w przemyśle dla złożonych produktów i długiego utrzymania, trudniejszy na początku.

### Drzewo urządzeń (device tree)

Sprzęt niewykrywalny automatycznie (kontrolery na szynie procesora, czujniki na I²C/SPI, piny, zegary, przerwania) opisuje się w pliku `.dts`, kompilowanym do binarnego `.dtb`:

- węzły odpowiadają urządzeniom (`nazwa@adres`), właściwość **`compatible`** wiąże węzeł ze sterownikiem;
- **`reg`** — adres i rozmiar (liczba komórek wg `#address-cells` i `#size-cells` rodzica; na I²C rozmiar 0, a adres to adres urządzenia);
- `interrupts`, `clocks`, `pinctrl-*`, `status = "okay"`/`"disabled"`;
- **nakładki** (overlays) włączają urządzenia bez przebudowy całego DTB (np. moduły na złączu płytki).

## Przykład rozwiązany

Fragment drzewa urządzeń (adresy przykładowe) analizowany prostym parserem: UART, kontroler I²C z czujnikiem temperatury pod adresem 0x48, przetwornik A/C (wyłączony) i SPI.

| Węzeł | compatible | Zakres adresów | Stan |
|---|---|---|---|
| /soc/serial@40011000 | st,stm32h7-uart | 0x40011000–0x400113FF | aktywny |
| /soc/i2c@40005400 | st,stm32f7-i2c | 0x40005400–0x400057FF | aktywny |
| /soc/i2c@40005400/czujnik@48 | ti,tmp102 | adres na magistrali 0x48 | — |
| /soc/adc@40022000 | st,stm32h7-adc-core | 0x40022000–0x40022FFF | wyłączony |
| /soc/spi@40022800 | st,stm32h7-spi | 0x40022800–0x40022BFF | aktywny |

Parser wykrywa konflikt: zakres przetwornika (rozmiar 0x1000) nachodzi na SPI. Dziś nic się nie dzieje, bo węzeł jest wyłączony — ale ktoś, kto go włączy, dostanie trudny do zrozumienia błąd sterownika. Takie błędy wyłapuje `dtc` z ostrzeżeniami i walidacja wiązań (`make dtbs_check`).

## Typowe pułapki

- **Węzeł bez pasującego `compatible`** lub z literówką — sterownik się nie ładuje, a jądro nic nie mówi; sprawdzaj `dmesg` i `/sys/firmware/devicetree`.
- **Zapomniany `status = "okay"`** — urządzenie zdefiniowane w pliku SoC jest domyślnie wyłączone.
- **Konfiguracja pinów** (pinctrl) pominięta — kontroler działa, ale sygnał nie wychodzi na pin.
- **Ręczne kopiowanie bibliotek na płytkę** zamiast systemu budowania — niepowtarzalny obraz, problemy z wersjami.
- **Brak konsoli szeregowej** na płytce prototypowej — bez niej diagnostyka problemów startu jest prawie niemożliwa.

## Ćwiczenie komputerowe

Prosty parser drzewa urządzeń: węzły, zakresy adresów i wykrywanie konfliktów:

```python
import re

# Fragment drzewa urządzeń (device tree) płytki z procesorem ARM — opis sprzętu dla jądra Linux
DTS = """
/ {
    #address-cells = <1>;
    #size-cells = <1>;
    soc {
        #address-cells = <1>;
        #size-cells = <1>;
        uart0: serial@40011000 {
            compatible = "st,stm32h7-uart";
            reg = <0x40011000 0x400>;
            interrupts = <37>;
            status = "okay";
        };
        i2c1: i2c@40005400 {
            compatible = "st,stm32f7-i2c";
            reg = <0x40005400 0x400>;
            #address-cells = <1>;
            #size-cells = <0>;
            status = "okay";
            czujnik@48 {
                compatible = "ti,tmp102";
                reg = <0x48>;
            };
        };
        adc1: adc@40022000 {
            compatible = "st,stm32h7-adc-core";
            reg = <0x40022000 0x1000>;
            status = "disabled";
        };
        spi2: spi@40022800 {
            compatible = "st,stm32h7-spi";
            reg = <0x40022800 0x400>;
            status = "okay";
        };
    };
};
"""

def parsuj(tekst):
    """Minimalny parser podzbioru składni DTS: węzły, właściwości z <liczbami> i "napisami"."""
    tokeny = re.findall(r'"[^"]*"|<[^>]*>|[{};=]|[^\s{};=]+', tekst)
    stos, korzen = [], None
    i = 0
    while i < len(tokeny):
        tk = tokeny[i]
        if i + 1 < len(tokeny) and tokeny[i + 1] == "{":
            nazwa = tk.split(":")[-1]                     # pomijamy etykietę "uart0:"
            wezel = {"nazwa": nazwa, "wlasc": {}, "dzieci": []}
            if stos:
                stos[-1]["dzieci"].append(wezel)
            else:
                korzen = wezel
            stos.append(wezel); i += 2; continue
        if tk == "}":
            stos.pop(); i += 2; continue                  # "}" i ";"
        if i + 1 < len(tokeny) and tokeny[i + 1] == "=":
            wart = tokeny[i + 2]
            if wart.startswith("<"):
                wart = [int(x, 0) for x in wart[1:-1].split()]
            else:
                wart = wart.strip('"')
            stos[-1]["wlasc"][tk] = wart; i += 4; continue
        i += 1
    return korzen

def obejdz(w, sciezka="", rodzic_ac=1, rodzic_sc=1, zakresy=None):
    zakresy = [] if zakresy is None else zakresy
    p = w["wlasc"]
    pelna = (sciezka + "/" + w["nazwa"]).replace("//", "/")
    if "reg" in p and rodzic_sc > 0:
        adr, rozm = p["reg"][0], p["reg"][rodzic_ac]
        aktywny = p.get("status", "okay") == "okay"
        zakresy.append((adr, adr + rozm, pelna, aktywny))
        print(f"{pelna:32s} {p.get('compatible', ''):22s} 0x{adr:08X}–0x{adr + rozm - 1:08X}"
              f" {'aktywny' if aktywny else 'wyłączony'}")
    elif "reg" in p:
        print(f"{pelna:32s} {p.get('compatible', ''):22s} adres na magistrali: 0x{p['reg'][0]:02X}")
    for d in w["dzieci"]:
        obejdz(d, pelna, p.get("#address-cells", [rodzic_ac])[0], p.get("#size-cells", [rodzic_sc])[0], zakresy)
    return zakresy

zakresy = sorted(obejdz(parsuj(DTS)))
for (a0, a1, n0, akt0), (b0, b1, n1, akt1) in zip(zakresy, zakresy[1:]):
    if b0 < a1:
        uwaga = "" if akt0 and akt1 else " — jeden węzeł wyłączony, ale włączenie go spowoduje konflikt"
        print(f"KONFLIKT ADRESÓW: {n0} i {n1} (0x{b0:08X} < 0x{a1:08X}){uwaga}")
```

Rozszerzenia na sprzęcie: zbuduj obraz Buildroot dla Raspberry Pi lub płytki z Cortex-A (np. STM32MP1, BeagleBone); dodaj nakładkę drzewa urządzeń z czujnikiem I²C, który ma sterownik w jądrze (np. TMP102), i odczytaj temperaturę z `/sys/class/hwmon`.

## Zadania

1. Do czego służy właściwość `compatible` w węźle drzewa urządzeń?
2. Dlaczego pod kontrolerem I²C ustawia się `#size-cells = <0>`?
3. Kiedy wybrać Buildroot, a kiedy Yocto?
4. Uporządkuj etapy startu: jądro, U-Boot, ROM procesora, init, SPL.
5. Dlaczego Linux z MMU daje większą odporność na błędy aplikacji niż system bez MMU?

<details>
<summary>Odpowiedzi</summary>

1. Wskazuje model urządzenia (od najbardziej szczegółowego do ogólnego); jądro dopasowuje do niego sterownik z tablicą zgodności `of_match_table`
2. Urządzenia I²C mają tylko adres na magistrali, bez rozmiaru obszaru — `reg` zawiera jedną komórkę (adres 7-bitowy)
3. Buildroot — mały, prosty system, szybki start, jeden produkt, mały zespół; Yocto — złożone produkty, wiele wariantów, pakiety i aktualizacje, długie utrzymanie, wsparcie producentów SoC
4. ROM procesora → SPL → U-Boot → jądro (z DTB) → init
5. Każdy proces ma własną przestrzeń adresową; błędny wskaźnik powoduje błąd ochrony (segfault) i zakończenie tylko tego procesu, a nie uszkodzenie pamięci jądra lub innych procesów
</details>

## Źródła

- [Bootlin — Embedded Linux system development (darmowe slajdy i laboratoria)](https://bootlin.com/training/embedded-linux/) — łańcuch startu, bootloadery, jądro, drzewo urządzeń, systemy budowania
- [Devicetree Specification](https://www.devicetree.org/specifications) — specyfikacja formatu
- [The Buildroot user manual](https://buildroot.org/downloads/manual/manual.html)
- [Linux kernel documentation](https://docs.kernel.org/)
