# 26.06 — Sterowniki i interfejsy sprzętu w Linuksie

## Po co to jest

Na płytce z Linuksem czujnik, przetwornik czy wyświetlacz trzeba „zobaczyć” z poziomu aplikacji. Dobra wiadomość: dla tysięcy układów sterowniki już są w jądrze, a jądro udostępnia je przez standardowe interfejsy (IIO, hwmon, input, GPIO, I²C, SPI). Inżynier musi wiedzieć, którego interfejsu użyć, jak czytać dane binarne z bufora, kiedy wystarczy dostęp z przestrzeni użytkownika, a kiedy trzeba napisać sterownik jądra.

## Teoria w pigułce

### „Wszystko jest plikiem”

| Interfejs | Gdzie | Do czego |
|---|---|---|
| **sysfs** | `/sys/class/...`, `/sys/bus/...` | Atrybuty urządzeń jako pliki tekstowe (jedna wartość na plik) |
| **Urządzenia znakowe** | `/dev/...` | Strumienie danych, `read`/`write`/`ioctl`/`mmap` |
| **GPIO** | `/dev/gpiochipN` + biblioteka **libgpiod** | Linie GPIO z właścicielem, zdarzenia na zboczach (stary interfejs sysfs GPIO jest przestarzały) |
| **i2c-dev, spidev** | `/dev/i2c-N`, `/dev/spidevB.C` | Surowe transakcje z przestrzeni użytkownika (prototypowanie) |
| **IIO** (Industrial I/O) | `/sys/bus/iio/devices/iio:deviceX`, `/dev/iio:deviceX` | Przetworniki A/C i C/A, akcelerometry, żyroskopy, czujniki światła — odczyty pojedyncze i buforowane z wyzwalaniem |
| **hwmon** | `/sys/class/hwmon` | Temperatury, napięcia, wentylatory |
| **input** | `/dev/input/eventN` | Przyciski, enkodery, ekrany dotykowe |
| **UIO / VFIO** | `/dev/uioN` | Dostęp do rejestrów i przerwań z przestrzeni użytkownika (FPGA, własne bloki) |

### Bufory IIO

Odczyt ciągły: włącza się kanały (`scan_elements/*_en`), wyzwalanie (timer, przerwanie danych gotowych), długość bufora, i czyta rekordy binarne z `/dev/iio:deviceX`. Format każdego kanału opisuje plik `*_type`, np. `le:s12/16>>4` — little-endian, 12 bitów ze znakiem, zapisane w 16 bitach, przesunięte o 4. Elementy rekordu są wyrównane do wielokrotności własnego rozmiaru (znacznik czasu 64-bitowy — do 8 bajtów). Wartość fizyczna = surowa × `*_scale` (+ `*_offset`).

### Sterownik jądra

- **Model urządzeń:** magistrala (platform, I²C, SPI, USB), urządzenie (z drzewa urządzeń) i sterownik (`compatible` w tablicy `of_match_table`); funkcja **`probe`** wywoływana przy dopasowaniu.
- **Zarządzane zasoby** (`devm_*`) — automatyczne zwalnianie pamięci, przerwań, zegarów przy usunięciu urządzenia.
- **Podsystemy** (IIO, hwmon, regulator, PWM) dają gotowe interfejsy — sterownik implementuje tylko odczyt rejestrów; nie pisze się własnego urządzenia znakowego, jeśli pasuje istniejący podsystem.
- Moduły (`.ko`) ładowane dynamicznie (`modprobe`), budowane razem z jądrem lub poza drzewem.

### Przestrzeń użytkownika czy jądro?

Przestrzeń użytkownika (libgpiod, i2c-dev, spidev, UIO): szybki rozwój, łatwe debugowanie, błąd nie zawiesza systemu — ale brak obsługi przerwań w czasie rzeczywistym na poziomie jądra i dostępu dla innych podsystemów. Sterownik jądra: integracja (np. czujnik widoczny dla hwmon, akcelerometr dla systemu orientacji ekranu), wydajność, przerwania, zarządzanie energią.

## Przykład rozwiązany

Akcelerometr z 12-bitowymi próbkami w kanałach `le:s12/16>>4` i znacznikiem czasu `le:s64/64`, skala 0,009576 m/s² na jednostkę (zakres ±2 g):

- układ rekordu: accel_x bajt 0, accel_y bajt 2, accel_z bajt 4 (po 2 B), znacznik czasu od bajtu 8 (8 B, wyrównanie) — rekord 16 bajtów;
- rekord 1: surowe (12, −5, 1023) → $a_x = +0\text{,}1149$, $a_y = -0\text{,}0479$, $a_z = +9\text{,}7962$ m/s² (płytka leży poziomo);
- rekord 2: surowe (−2048, 2047, 0) → $-19\text{,}6116$, $+19\text{,}6021$, $0$ m/s² — wartości skrajne zakresu.

Pominięcie przesunięcia o 4 dałoby wartości 16 razy za duże; pominięcie rozszerzenia znaku z 12 bitów — ujemne przyspieszenia jako duże dodatnie.

## Typowe pułapki

- **sysfs GPIO** w nowych projektach — przestarzały, bez właściciela linii i atomowych operacji na wielu liniach; używaj libgpiod.
- **Czytanie bufora IIO bez uwzględnienia wyrównania** (znacznik czasu nie zaraz po danych) — przesunięte wartości.
- **Odpytywanie (polling) atrybutu sysfs** w pętli dla dużych szybkości próbkowania — ogromny narzut; do tego służą bufory IIO.
- **Własny sterownik urządzenia znakowego** dla czujnika, który pasuje do IIO lub hwmon — niezgodność ze standardowymi narzędziami.
- **Uprawnienia**: dostęp do `/dev/i2c-*` czy `/dev/gpiochip*` tylko dla roota — konfiguruje się reguły udev i grupy zamiast uruchamiać aplikację jako root.

## Ćwiczenie komputerowe

Dekodowanie rekordów bufora IIO na podstawie opisów typów kanałów:

```python
import re
import struct

# Dekodowanie bufora IIO (Industrial I/O) z /dev/iio:deviceX na podstawie plików scan_elements/*_type
kanaly = [  # (nazwa, indeks, typ z sysfs, skala z in_*_scale)
    ("accel_x", 0, "le:s12/16>>4", 0.009576),
    ("accel_y", 1, "le:s12/16>>4", 0.009576),
    ("accel_z", 2, "le:s12/16>>4", 0.009576),
    ("timestamp", 3, "le:s64/64", 1e-9),
]

def parsuj_typ(t):
    m = re.fullmatch(r"(le|be):([fsu])(\d+)/(\d+)(?:X(\d+))?(?:>>(\d+))?", t)
    endian, znak, bity, mag, _, przes = m.groups()
    return endian, znak, int(bity), int(mag), int(przes or 0)

# Układ rekordu: każdy element wyrównany do wielokrotności swojego rozmiaru (jak w jądrze)
uklad, offset = [], 0
for nazwa, _, typ, skala in sorted(kanaly, key=lambda k: k[1]):
    e, z, b, m, s = parsuj_typ(typ)
    rozm = m // 8
    offset = (offset + rozm - 1) // rozm * rozm
    uklad.append((nazwa, offset, e, z, b, rozm, s, skala))
    offset += rozm
rekord = (offset + 7) // 8 * 8
print("układ rekordu:", ", ".join(f"{u[0]} @ bajt {u[1]} ({u[5]} B)" for u in uklad), f"| rozmiar {rekord} B")

# Sztuczny bufor: dwa rekordy z czujnika (12-bitowe próbki dosunięte do lewej, jak w rejestrach)
def koduj(wartosci, t_ns):
    surowe = bytearray(rekord)
    for (nazwa, o, *_), v in zip(uklad[:3], wartosci):
        struct.pack_into("<H", surowe, o, (v & 0xFFF) << 4)       # 12 bitów U2 w bitach 15..4
    struct.pack_into("<q", surowe, uklad[3][1], t_ns)
    return bytes(surowe)
bufor = koduj([12, -5, 1023], 1_700_000_000_000_000_000) + koduj([-2048, 2047, 0], 1_700_000_000_010_000_000)

def dekoduj(bufor):
    for k in range(len(bufor) // rekord):
        r = bufor[k * rekord:(k + 1) * rekord]
        wynik = {}
        for nazwa, o, e, z, b, rozm, s, skala in uklad:
            fmt = {2: "h", 4: "i", 8: "q"}[rozm]
            fmt = fmt if z == "s" else fmt.upper()
            v = struct.unpack_from(("<" if e == "le" else ">") + fmt, r, o)[0]
            v >>= s                                              # przesunięcie (dla ujemnych: arytmetyczne)
            v &= (1 << b) - 1
            if z == "s" and v & (1 << (b - 1)):
                v -= 1 << b                                      # rozszerzenie znaku z b bitów
            wynik[nazwa] = v * skala
        yield wynik

for w in dekoduj(bufor):
    print(f"ax = {w['accel_x']:+.4f}, ay = {w['accel_y']:+.4f}, az = {w['accel_z']:+.4f} m/s^2, t = {w['timestamp']:.3f} s")
```

Rozszerzenia na sprzęcie: na Raspberry Pi lub innej płytce z Linuksem odczytaj czujnik I²C z działającym sterownikiem IIO (np. akcelerometr ADXL345 lub przetwornik ADS1115) najpierw przez sysfs (`in_*_raw`), potem przez bufor z wyzwalaniem; zmierz maksymalną szybkość w obu trybach. Napisz prosty program z libgpiod czekający na zbocze przycisku.

## Zadania

1. Kanał ma typ `le:u10/16>>6`. Jak odczytać wartość z dwóch bajtów 0xC0 0xFF?
2. Dlaczego nowy interfejs GPIO (urządzenie znakowe + libgpiod) zastąpił interfejs sysfs?
3. Kiedy wystarczy sterownik w przestrzeni użytkownika (i2c-dev), a kiedy warto napisać sterownik jądra?
4. Dlaczego w przykładzie znacznik czasu zaczyna się od bajtu 8, a nie 6?
5. Ile wynosi przyspieszenie dla surowej wartości −2048 przy skali 0,009576 m/s² i jakiemu zakresowi to odpowiada?

<details>
<summary>Odpowiedzi</summary>

1. Little-endian: słowo 0xFFC0; przesunięcie o 6: 0x3FF; maska 10 bitów: 1023 (bez znaku) — maksymalna wartość
2. Sysfs GPIO nie miał właściciela linii (konflikty między programami), nie pozwalał atomowo ustawiać wielu linii, zdarzenia na zboczach były niewygodne, a numeracja globalna zmieniała się między płytkami; urządzenie znakowe zwalnia linie automatycznie po zamknięciu i obsługuje zdarzenia ze znacznikami czasu
3. Przestrzeń użytkownika: prototyp, jedna aplikacja, mała szybkość, brak potrzeby przerwań w jądrze; sterownik jądra: urządzenie ma być dostępne przez standardowy podsystem (IIO, hwmon, input), potrzebne są przerwania, DMA, zarządzanie energią, wiele aplikacji lub duża przepustowość
4. Element 8-bajtowy musi być wyrównany do wielokrotności 8 bajtów — po trzech kanałach 2-bajtowych (6 B) dodaje się 2 bajty wypełnienia
5. $-2048\cdot 0\text{,}009576 = -19\text{,}61$ m/s² ≈ −2 g — skrajna wartość zakresu ±2 g
</details>

## Źródła

- [Linux kernel documentation — Industrial IIO device buffers](https://docs.kernel.org/iio/iio_devbuf.html)
- [Bootlin — Embedded Linux system development (darmowe slajdy i laboratoria)](https://bootlin.com/training/embedded-linux/) — dostęp do sprzętu z przestrzeni użytkownika, model sterowników
- [Linux kernel documentation](https://docs.kernel.org/) — podsystemy GPIO, I²C, SPI, hwmon
- [09.05 UART, SPI, I²C](../09-mikrokontrolery-embedded/05-uart-spi-i2c.md)
