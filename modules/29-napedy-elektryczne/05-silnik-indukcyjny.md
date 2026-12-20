# 29.05 — Silnik indukcyjny i sterowanie skalarne U/f

## Po co to jest

Silnik indukcyjny klatkowy (asynchroniczny) to koń roboczy przemysłu: pompy, wentylatory, sprężarki, przenośniki, obrabiarki, napędy trakcyjne. Jest prosty, tani, odporny i nie ma magnesów. Zasilany bezpośrednio z sieci obraca się ze stałą prędkością; zasilany z **falownika** z regulowaną częstotliwością — z dowolną. Falownik z prostym sterowaniem U/f obniża zużycie energii przez pompy i wentylatory nawet o kilkadziesiąt procent, a zrozumienie schematu zastępczego tłumaczy, czemu silnik zachowuje się tak, a nie inaczej przy małych częstotliwościach.

## Teoria w pigułce

### Pole wirujące i poślizg

Trzy uzwojenia przesunięte o 120° zasilane prądami trójfazowymi wytwarzają pole wirujące z prędkością synchroniczną $n_s = 60f/p$ ($p$ — liczba par biegunów: 3000, 1500, 1000 obr/min przy 50 Hz). Pole indukuje prądy w prętach klatki wirnika — moment powstaje tylko wtedy, gdy wirnik obraca się wolniej niż pole. **Poślizg:** $s = (n_s - n)/n_s$, przy obciążeniu znamionowym zwykle 2–6%; częstotliwość prądów wirnika $sf$.

### Schemat zastępczy (na fazę)

Rezystancja i reaktancja rozproszenia stojana $R_s$, $X_{ls}$; reaktancja magnesowania $X_m$; wirnik sprowadzony na stronę stojana: $X_{lr}'$ i $R_r'/s$. Moc przenoszona przez szczelinę: $P_\delta = 3 I_r'^2 R_r'/s$, moment $T = P_\delta/\omega_s$, straty w wirniku $sP_\delta$ (dlatego praca przy dużym poślizgu jest nieefektywna).

Charakterystyka $T(s)$: moment rozruchowy ($s = 1$), **moment krytyczny** (maksymalny) przy poślizgu krytycznym $s_k \approx R_r'/\sqrt{R_s^2 + (X_{ls} + X_{lr}')^2}$, praca stabilna w zakresie $0 < s < s_k$ (prawie liniowy). Moment krytyczny $\sim U^2$ — spadek napięcia sieci o 10% zmniejsza go o 19%.

### Rozruch

Bezpośredni rozruch — prąd 5–8 razy znamionowy. Metody łagodzenia: przełącznik gwiazda–trójkąt (prąd i moment ÷3), softstart (tyrystory obniżające napięcie), falownik (rozruch przy znamionowym prądzie i pełnym momencie).

### Sterowanie skalarne U/f

Strumień w maszynie $\Psi \approx U/(2\pi f)$; aby utrzymać znamionowy strumień (a więc zdolność wytwarzania momentu) przy zmianie częstotliwości, napięcie zmienia się proporcjonalnie: $U/f = \text{const}$ (np. 400 V/50 Hz = 8 V/Hz). Charakterystyki $T(n)$ przesuwają się równolegle wzdłuż osi prędkości.

- **Małe częstotliwości:** spadek napięcia na $R_s$ staje się porównywalny z napięciem zasilania — strumień i moment krytyczny maleją. Kompensacja: **podbicie napięcia** (boost, kompensacja $I R_s$), kompensacja poślizgu.
- **Powyżej częstotliwości znamionowej:** napięcie nie może już rosnąć — **osłabianie pola**, moment maleje jak $1/f$ (stała moc), moment krytyczny jak $1/f^2$.
- Lepszą dynamikę daje sterowanie wektorowe (FOC z modelem strumienia wirnika) lub bezpośrednie sterowanie momentem (DTC) — te same zasady co w [06](06-pmsm-i-sterowanie-wektorowe.md), z estymacją kąta strumienia.

## Przykład rozwiązany

Silnik 4-biegunowy, 400 V (gwiazda), 50 Hz: $R_s = 1\text{,}5$ Ω, $R_r' = 1\text{,}2$ Ω, $X_{ls} = X_{lr}' = 2\text{,}5$ Ω, $X_m = 70$ Ω. Prędkość synchroniczna 1500 obr/min; moment rozruchowy 36,5 N·m przy prądzie 41,4 A; moment krytyczny 72,6 N·m przy poślizgu 23,4% (1150 obr/min). Przy obciążeniu 26 N·m: poślizg 3,64%, 1445 obr/min, prąd 7,3 A, moc 3,94 kW.

Zasilanie z falownika U/f:

| f | U | Moment krytyczny | Z podbiciem napięcia (liniowo do 12 V/fazę przy 0 Hz) |
|---|---|---|---|
| 50 Hz | 400 V | 72,6 N·m | 72,6 N·m |
| 25 Hz | 200 V | 55,5 N·m | 61,4 N·m (+6,0 V) |
| 10 Hz | 80 V | 29,7 N·m | 43,3 N·m (+9,6 V) |
| 5 Hz | 40 V | 15,8 N·m | 34,0 N·m (+10,8 V) |

Bez podbicia przy 5 Hz silnik ma tylko 22% momentu krytycznego — może nie ruszyć z obciążeniem przenośnika.

## Typowe pułapki

- **Zbyt duże podbicie napięcia** — nasycenie obwodu magnetycznego, duży prąd magnesujący i przegrzewanie przy małym obciążeniu.
- **Długotrwała praca przy małej prędkości** z wentylatorem na wale — chłodzenie słabnie; potrzebna obca wentylacja.
- **Praca powyżej częstotliwości znamionowej** z momentem znamionowym — moment krytyczny maleje jak $1/f^2$, silnik wypada z charakterystyki.
- **Długie kable silnikowe przy falowniku** — odbicia fali i przepięcia na zaciskach (izolacja!), prądy łożyskowe; filtry du/dt lub sinusoidalne.
- **Mylenie połączenia gwiazda/trójkąt** na tabliczce (230/400 V) — praca przy niewłaściwym napięciu.

## Ćwiczenie komputerowe

Charakterystyka moment–poślizg ze schematu zastępczego i moment krytyczny przy sterowaniu U/f z podbiciem napięcia:

```python
import numpy as np

# Silnik indukcyjny klatkowy, 4 bieguny (p = 2 pary), 400 V (gwiazda), 50 Hz — schemat zastępczy na fazę
p, U_n, f_n = 2, 400.0, 50.0
Rs, Rr, Xls, Xlr, Xm = 1.5, 1.2, 2.5, 2.5, 70.0   # Ω przy 50 Hz (wirnik sprowadzony na stronę stojana)

def moment(s, f=f_n, U=U_n, boost=0.0):
    """Moment z dokładnego schematu zastępczego (gałąź magnesująca w środku)."""
    k = f / f_n
    Uf = U / np.sqrt(3) + boost
    Zs = Rs + 1j * Xls * k
    Zm = 1j * Xm * k
    Zr = Rr / s + 1j * Xlr * k
    I1 = Uf / (Zs + Zm * Zr / (Zm + Zr))
    I2 = I1 * Zm / (Zm + Zr)
    ws = 2 * np.pi * f / p                       # prędkość synchroniczna, rad/s
    return 3 * np.abs(I2)**2 * Rr / s / ws, np.abs(I1)

s = np.linspace(1e-4, 1, 20000)
T, I1 = moment(s)
k_max = np.argmax(T)
n_s = 60 * f_n / p
print(f"prędkość synchroniczna {n_s:.0f} obr/min")
print(f"moment rozruchowy {T[-1]:.1f} N·m przy prądzie {I1[-1]:.1f} A; moment krytyczny {T[k_max]:.1f} N·m "
      f"przy poślizgu {s[k_max]*100:.1f}% ({n_s*(1-s[k_max]):.0f} obr/min)")
T_zn = 26.0
s_zn = s[np.argmin(np.abs(T[:k_max] - T_zn))]
Tz, Iz = moment(s_zn)
print(f"przy obciążeniu {T_zn} N·m: poślizg {s_zn*100:.2f}%, {n_s*(1-s_zn):.0f} obr/min, prąd {Iz:.1f} A, "
      f"moc {T_zn * 2*np.pi*n_s*(1-s_zn)/60/1e3:.2f} kW")

# Sterowanie skalarne U/f = const z falownika: moment krytyczny przy niskich częstotliwościach maleje (spadek na Rs)
print("U/f = const:")
for f in (50, 25, 10, 5):
    U = U_n * f / f_n
    Tf, _ = moment(s, f, U)
    Tb, _ = moment(s, f, U, boost=12.0 * (1 - f / f_n))   # podbicie malejące liniowo do zera przy 50 Hz
    print(f"  f = {f:2d} Hz, U = {U:3.0f} V: moment krytyczny {Tf.max():5.1f} N·m; "
          f"z podbiciem napięcia {12*(1-f/f_n):4.1f} V/fazę: {Tb.max():5.1f} N·m")
```

Rozszerzenia: narysuj (matplotlib) rodzinę charakterystyk $T(n)$ dla 10–70 Hz z osłabianiem pola powyżej 50 Hz; policz sprawność i współczynnik mocy w funkcji obciążenia; porównaj zużycie energii wentylatora ($T \sim n^2$) przy regulacji przepustnicą i falownikiem.

## Zadania

1. Silnik 4-biegunowy zasilany 50 Hz obraca się z prędkością 1440 obr/min. Oblicz poślizg i częstotliwość prądów w wirniku.
2. Jaka jest prędkość synchroniczna silnika 2-biegunowego przy 60 Hz?
3. Napięcie sieci spadło o 10%. Jak zmieni się moment krytyczny silnika?
4. Dlaczego przy sterowaniu U/f stosuje się podbicie napięcia przy małych częstotliwościach?
5. Moc przenoszona przez szczelinę wynosi 4 kW przy poślizgu 5%. Ile wynoszą straty w wirniku i moc mechaniczna?

<details>
<summary>Odpowiedzi</summary>

1. $s = (1500 - 1440)/1500 = 4\%$; $f_r = 0\text{,}04\cdot 50 = 2$ Hz
2. 3600 obr/min
3. Moment krytyczny $\sim U^2$: $0\text{,}9^2 = 0\text{,}81$, czyli spadek o 19%
4. Przy małej częstotliwości reaktancje maleją proporcjonalnie do $f$, a spadek napięcia na rezystancji stojana pozostaje — przy $U \sim f$ strumień i moment krytyczny maleją; podbicie kompensuje spadek $I R_s$
5. Straty w wirniku $sP_\delta = 200$ W, moc mechaniczna $(1-s)P_\delta = 3\text{,}8$ kW
</details>

## Źródła

- [MIT 6.685 Electric Machines — notatki o maszynach indukcyjnych](https://ocw.mit.edu/courses/6-685-electric-machines-fall-2013)
- [Microchip — Motor Control Algorithms (AC Induction Motors: U/f, FOC)](https://www.microchip.com/en-us/solutions/technologies/motor-control-and-drive/motor-control-algorithms)
- [15.08 Baterie i falowniki](../15-energoelektronika-zasilanie/08-baterie-i-falowniki.md)
