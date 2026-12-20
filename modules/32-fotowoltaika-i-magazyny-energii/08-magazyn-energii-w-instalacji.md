# 32.08 — Magazyn energii w instalacji: autokonsumpcja, dobór, ekonomia

## Po co to jest

Instalacja fotowoltaiczna produkuje najwięcej w południe, a dom zużywa najwięcej rano i wieczorem. W systemach rozliczeń, w których energię oddaną do sieci wycenia się po cenie rynkowej (w Polsce net-billing), a kupioną — po pełnej cenie z opłatami, opłaca się zużyć jak najwięcej własnej energii. Magazyn bateryjny przesuwa energię z południa na wieczór, ale kosztuje i zużywa się. Ten temat uczy liczyć to na danych godzinowych i uczciwie ocenić opłacalność — z jawnymi założeniami, bo ceny i przepisy się zmieniają.

## Teoria w pigułce

### Wskaźniki

- **Autokonsumpcja** (*self-consumption*) — część produkcji PV zużyta na miejscu (bezpośrednio lub przez magazyn): $1 - E_{oddana}/E_{PV}$.
- **Samowystarczalność** (*autarkia*, *self-sufficiency*) — część zużycia pokryta z własnej produkcji: $1 - E_{pobrana}/E_{zużycie}$.
- Bez magazynu autokonsumpcja domu jednorodzinnego to zwykle 20–40% (zależnie od proporcji produkcji do zużycia i obecności w domu w dzień); magazyn podnosi ją do 50–80%.

### Rozliczenia (ogólnie)

- **Net-metering** (system opustów): oddana energia „wraca” w ilości (np. 70–80% kWh) — magazyn daje mało.
- **Net-billing**: wartość energii oddanej, liczona według rynkowej ceny energii w danym okresie (godzinowej lub krótszej, ewentualnie miesięcznej średniej), trafia na depozyt prosumencki, z którego opłaca się energię kupioną; opłaty dystrybucyjne za pobraną energię płaci się w całości. W słoneczne południa cena rynkowa bywa bliska zeru lub ujemna — każda zużyta na miejscu kWh jest warta kilka razy więcej niż oddana.
- **Taryfy dynamiczne** — zakup po zmiennej cenie godzinowej; magazyn może też ładować się z sieci w tanich godzinach (arbitraż).
- Szczegółowe zasady (okresy rozliczeń, ceny, wsparcie dla magazynów) zmieniają się — do obliczeń trzeba wziąć aktualne warunki sprzedawcy i operatora.

### Dobór magazynu

- **Pojemność**: punktem wyjścia jest wieczorne i nocne zużycie w dniach słonecznych (np. 5–10 kWh dla domu zużywającego 4000 kWh rocznie); każda kolejna kWh pojemności daje coraz mniej — zimą magazyn i tak się nie naładuje, latem nadwyżka i tak przekracza zużycie nocne.
- **Moc** ładowania/rozładowania — musi pokryć typowe szczyty wieczorne (płyta indukcyjna, pompa ciepła, ładowanie samochodu).
- **Sprawność w cyklu** — ok. 85–95% (ogniwa, przetwornice, BMS, zużycie własne).
- **Trwałość** — liczba cykli i gwarancja energii przepływowej (np. 6000 cykli lub X MWh); jeden pełny cykl dziennie to ok. 300 cykli rocznie.
- **Funkcje**: zasilanie awaryjne (falownik hybrydowy z pracą wyspową — przełączenie w milisekundach do sekund), zarządzanie energią (EMS) — sterowanie pompą ciepła, ładowarką samochodu, bojlerem tak, by zużywać nadwyżki.

### Ekonomia

- **Prosty okres zwrotu** = nakład / roczna oszczędność; nie uwzględnia wartości pieniądza w czasie i degradacji.
- **NPV** (wartość bieżąca netto) z dyskontowaniem, wymianą falownika, spadkiem pojemności.
- **LCOS** (*levelized cost of storage*) — koszt magazynu na kWh przepuszczonej energii: nakład / (energia w życiu × sprawność); porównuje się go z różnicą między ceną zakupu a wartością energii oddanej.
- Magazyn opłaca się tym bardziej, im większa różnica cen zakupu i sprzedaży, im większa nadwyżka produkcji w dzień i im więcej zużycia wieczorem.

## Przykład rozwiązany

Dom: zużycie 4000 kWh/rok (szczyty rano i wieczorem, więcej zimą), instalacja 6 kWp (35°, południe): produkcja 6086 kWh/rok (1014 kWh/kWp). Magazyn: moc 3 kW, sprawność 95% w każdą stronę. Założenia cenowe przykładowe: zakup 1,10 zł/kWh z opłatami, wartość energii oddanej 0,15–0,45 zł/kWh zależnie od godziny (najniższa w południe).

| Magazyn | Autokonsumpcja | Samowystarczalność | Pobór z sieci | Oddanie | Koszt netto |
|---|---|---|---|---|---|
| brak | 22,9% | 34,8% | 2609 kWh | 4695 kWh | 1502 zł/rok |
| 5 kWh | 46,5% | 67,3% | 1308 kWh | 3256 kWh | 606 zł/rok |
| 10 kWh | 53,2% | 76,5% | 940 kWh | 2851 kWh | 304 zł/rok |
| 15 kWh | 55,2% | 79,4% | 823 kWh | 2724 kWh | 197 zł/rok |

Bez PV energia kosztowałaby 4400 zł/rok; sama instalacja oszczędza 2898 zł/rok. Magazyn przy założonym koszcie 2000 zł/kWh: 5 kWh oszczędza dodatkowo 896 zł/rok (prosty okres zwrotu 11,2 roku), 10 kWh — 1198 zł/rok (16,7 roku), 15 kWh — 1305 zł/rok (23,0 roku). Malejące korzyści z każdej kolejnej kWh są typowe; przy innych cenach, taryfie dynamicznej, pompie ciepła czy samochodzie elektrycznym wynik może być zupełnie inny.

## Typowe pułapki

- **Dobór magazynu do rocznej nadwyżki** zamiast do dobowego profilu — nadmiarowa pojemność stoi niewykorzystana większość roku.
- **Pomijanie sprawności i zużycia własnego** magazynu i falownika (kilkadziesiąt watów całą dobę to kilkaset kWh rocznie).
- **Liczenie oszczędności przy stałej cenie oddawanej energii** — w net-billingu wartość nadwyżek w południe jest najniższa, co zmienia wynik.
- **Ignorowanie degradacji** — po 10 latach pojemność bywa o 20–30% mniejsza.
- **Brak EMS** — magazyn pełny przed południem, gdy nadwyżki są największe; lepiej celowo opóźniać ładowanie lub sterować odbiornikami.

## Ćwiczenie komputerowe

Roczna symulacja godzinowa domu z instalacją PV i magazynem różnej pojemności: autokonsumpcja, samowystarczalność, koszty i okres zwrotu (ceny są przykładowymi założeniami do podmiany):

```python
import numpy as np
rng = np.random.default_rng(8)

# --- Godzinowy profil produkcji PV (6 kWp, 35°, południe, Polska): model dni pogodnych i pochmurnych ---
lat = np.radians(52.2)
dni_mies = np.array([31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31])
GHI_mies = np.array([20, 35, 75, 115, 150, 155, 160, 135, 90, 55, 25, 15], float)
miesiac = np.repeat(np.arange(12), dni_mies)
D, H = np.meshgrid(np.arange(365), np.arange(24) + 0.5, indexing="ij")
delta = np.radians(23.45)*np.sin(2*np.pi*(285 + D)/365)
omega = np.radians(15*(H - 12))
cz = np.clip(np.sin(lat)*np.sin(delta) + np.cos(lat)*np.cos(delta)*np.cos(omega), 0, 1)
z = np.arccos(cz)
az = np.arctan2(np.sin(omega), np.cos(omega)*np.sin(lat) - np.tan(delta)*np.cos(lat))
AM = np.where(cz > 0.01, 1/(cz + 0.50572*(96.07995 - np.degrees(z))**-1.6364), np.inf)
DNI_cs = np.where(cz > 0.01, 1361*0.7**(AM**0.678), 0.0)
GHI_cs = DNI_cs*cz/0.8
k = GHI_mies/np.array([GHI_cs[miesiac == m].sum()/1000 for m in range(12)])
p_pog = np.clip((k - 0.4)/0.6, 0, 1)
pog = rng.random(365) < p_pog[miesiac]
skala = np.array([GHI_mies[m]/(GHI_cs[miesiac == m].sum()/1000*(pog[miesiac == m].mean()*0.6 + 0.4)) for m in range(12)])
f = np.where(pog, 1.0, 0.4)*skala[miesiac]
b = np.radians(35)
cos_t = np.clip(np.cos(z)*np.cos(b) + np.sin(z)*np.sin(b)*np.cos(az), 0, None)
GHI = GHI_cs*f[:, None]
DHI = np.where(pog[:, None], 0.2*GHI_cs*skala[miesiac][:, None], GHI)
DNI = np.where(pog[:, None], DNI_cs*skala[miesiac][:, None], 0.0)
POA = DNI*cos_t + DHI*(1 + np.cos(b))/2 + 0.2*GHI*(1 - np.cos(b))/2
P_pv = (6.0*POA/1000*0.85).ravel()                         # kW, PR = 0,85
# --- Zużycie domu: 4000 kWh/rok, szczyty rano i wieczorem, więcej zimą ---
h = np.arange(24)
ksztalt = 0.25 + 0.35*np.exp(-((h - 7.5)/1.2)**2) + 0.75*np.exp(-((h - 19)/2.2)**2) + 0.1*((h >= 9) & (h <= 16))
sezon = 1 + 0.25*np.cos(2*np.pi*(np.arange(365) + 10)/365)
P_load = (ksztalt[None, :]*sezon[:, None]*rng.lognormal(0, 0.25, (365, 24))).ravel()
P_load *= 4000/P_load.sum()
print(f"produkcja PV {P_pv.sum():.0f} kWh/rok ({P_pv.sum()/6:.0f} kWh/kWp), zużycie {P_load.sum():.0f} kWh/rok")

def symuluj(E_bat, P_bat=3.0, eta=0.95):
    """eta: sprawność w jedną stronę (ok. 90 % w cyklu); zwraca pobór i oddanie energii do sieci [kWh]."""
    soc, pobor, oddanie = 0.5*E_bat, np.zeros_like(P_pv), np.zeros_like(P_pv)
    for i in range(len(P_pv)):
        nad = P_pv[i] - P_load[i]
        if nad > 0:
            lad = min(nad, P_bat, (E_bat - soc)/eta) if E_bat else 0.0
            soc += lad*eta
            oddanie[i] = nad - lad
        else:
            roz = min(-nad, P_bat, soc*eta) if E_bat else 0.0
            soc -= roz/eta
            pobor[i] = -nad - roz
    return pobor, oddanie
# Założenia cenowe (przykładowe, do własnej aktualizacji): zakup 1,10 zł/kWh z opłatami, wartość energii oddanej
# zależna od godziny (rynek): niska w południe, wyższa rano i wieczorem
cena_zak = 1.10
cena_odd = np.tile(0.45 - 0.30*np.exp(-((h - 13)/2.5)**2), 365)
koszt_bez = (P_load*cena_zak).sum()
wyniki = {}
for E in (0, 5, 10, 15):
    pobor, oddanie = symuluj(E)
    auto = 1 - oddanie.sum()/P_pv.sum()                     # autokonsumpcja: część produkcji zużyta na miejscu
    autarkia = 1 - pobor.sum()/P_load.sum()                 # samowystarczalność: część zużycia pokryta z PV
    koszt = (pobor*cena_zak).sum() - (oddanie*cena_odd).sum()
    wyniki[E] = koszt
    print(f"magazyn {E:2d} kWh: autokonsumpcja {auto*100:4.1f} %, samowystarczalność {autarkia*100:4.1f} %, "
          f"pobór {pobor.sum():5.0f} kWh, oddanie {oddanie.sum():5.0f} kWh, koszt netto {koszt:6.0f} zł/rok")
print(f"koszt energii bez PV: {koszt_bez:.0f} zł/rok; oszczędność samej PV: {koszt_bez - wyniki[0]:.0f} zł/rok")
for E in (5, 10, 15):
    zysk = wyniki[0] - wyniki[E]
    print(f"magazyn {E} kWh przy 2000 zł/kWh: dodatkowa oszczędność {zysk:.0f} zł/rok -> prosty okres zwrotu {E*2000/zysk:.1f} roku")
```

Rozszerzenia: wprowadź własny profil zużycia (np. z licznika lub aplikacji operatora) i dane PV z PVGIS; dodaj pompę ciepła (zużycie zależne od temperatury zewnętrznej) i ładowanie samochodu wieczorem; dodaj degradację pojemności 2% rocznie i policz NPV przy stopie dyskontowej 6%; porównaj z taryfą dynamiczną i ładowaniem magazynu z sieci nocą.

## Zadania

1. Instalacja wyprodukowała 5000 kWh, oddała do sieci 3200 kWh, a dom zużył 4500 kWh. Oblicz autokonsumpcję i samowystarczalność.
2. Dlaczego w net-billingu magazyn opłaca się bardziej niż w systemie opustów?
3. Magazyn 10 kWh kosztuje 20 000 zł, wytrzyma 6000 cykli przy sprawności 90%. Ile wynosi koszt magazynowania 1 kWh (LCOS, bez dyskontowania)?
4. Dlaczego zwiększanie pojemności magazynu z 10 do 15 kWh daje znacznie mniej niż z 0 do 5 kWh?
5. Wymień dwa sposoby zwiększenia autokonsumpcji bez magazynu bateryjnego.

<details>
<summary>Odpowiedzi</summary>

1. Autokonsumpcja $(5000 - 3200)/5000 = 36\%$; samowystarczalność $1800/4500 = 40\%$ (zużycie własne 1800 kWh)
2. W net-billingu energia oddana jest warta cenę rynkową (często niską w południe), a kupiona kosztuje pełną cenę z opłatami — każda kWh przesunięta przez magazyn oszczędza tę różnicę; w opustach oddana energia wraca w dużej części „za darmo”, więc różnica jest mała
3. $20\,000/(10\cdot 6000\cdot 0\text{,}9) \approx 0\text{,}37$ zł/kWh
4. Pierwsze kWh pokrywają wieczorne i nocne zużycie niemal każdego słonecznego dnia; kolejne przydają się tylko w dni z dużą nadwyżką i dużym zużyciem nocnym, a zimą magazyn i tak się nie napełnia
5. Przesuwanie zużycia na godziny produkcji (pralka, zmywarka, ładowanie samochodu, pompa ciepła lub grzałka w zasobniku wody sterowane nadwyżką), orientacja wschód–zachód lub inne nachylenie modułów, mniejsza moc instalacji względem zużycia
</details>

## Źródła

- [PVGIS (JRC)](https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis_en) — symulacja instalacji z magazynem (moduł „off-grid” i dane godzinowe)
- [A. Smets i in. — Solar Energy (TU Delft, PDF)](https://courses.edx.org/c4x/DelftX/ET.3034TU/asset/solar_energy_v1.1.pdf) — magazynowanie i ekonomia systemów PV
- [Battery University — BU-808](https://batteryuniversity.com/article/bu-808-how-to-prolong-lithium-based-batteries) — trwałość a sposób pracy
- [15.08 Baterie i falowniki](../15-energoelektronika-zasilanie/08-baterie-i-falowniki.md)
