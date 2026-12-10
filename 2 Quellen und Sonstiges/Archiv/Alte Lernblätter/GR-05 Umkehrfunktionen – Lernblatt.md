---
typ: lernblatt
id: GR-05
thema: "[[GR-05 Umkehrfunktionen]]"
quellen:
  - "[[Merkteil#Seite 22]]"
  - "[[Merkteil#Seite 6]]"
  - "[[Merkteil#Seite 45]]"
stand: 2026-12-10
---

# GR-05 Umkehrfunktionen – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[GR-05 Umkehrfunktionen]] · Übung: [[GR-05 Umkehrfunktionen – Übung]] · Karten: [[GR-05 Umkehrfunktionen – Karteikarten]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Umkehrfunktion | macht $f$ rückgängig | $f^{-1}(f(x))=x$ | „Umkehroperation“ ([[Merkteil#Seite 45]]) |
> | Paare | $6^x$ ↔ $\log_6x$; $e^x$ ↔ $\ln x$; $x^2$ ↔ $\sqrt x$ ($x\ge0$); $\sin$ ↔ $\sin^{-1}$ | | ([[Merkteil#Seite 22]], [[Merkteil#Seite 6]]) |
> | Graph | an $y=x$ spiegeln | $(a\vert b)$ wird $(b\vert a)$ | |
> | Umkehrbar | jedes $y$ nur einmal | streng monoton | |

> [!important] Umkehrfunktion bestimmen *(Ergänzung: Verfahren nicht in den Aufzeichnungen)*
> 1. $y=f(x)$ hinschreiben 2. nach $x$ auflösen 3. $x$ und $y$ tauschen 4. $D$ und $W$ tauschen
> $D_{f^{-1}}=W_f$ und $W_{f^{-1}}=D_f$

## 1 · Umkehrfunktion berechnen

**anwenden →** nach $x$ auflösen, Variablen tauschen.
**brauchen →** $f$ umkehrbar (streng monoton auf $D$).
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | $y=f(x)$ | $y=2x+3$ |
| 2 | Nach $x$ auflösen | $x=\frac{y-3}{2}$ |
| 3 | $x$ und $y$ tauschen | $f^{-1}(x)=\frac{x-3}{2}$ |
| 4 | $D$, $W$ tauschen | beide $\mathbb R$ |
| 5 | **Probe:** $f^{-1}(f(1))$ | $f(1)=5$, $f^{-1}(5)=1$ ✓ |

## 2 · Exponential- und Logarithmusfunktion

**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 22]]) |
| --- | --- | --- |
| 1 | $y=b^x$ | $y=6^x$ |
| 2 | Logarithmieren | $x=\log_6y$ |
| 3 | Tauschen | $f^{-1}(x)=\log_6x$ |
| 4 | $D$, $W$ tauschen | $f$: $D=\mathbb R$, $W=\mathbb R^+$; $f^{-1}$: $D=\mathbb R^+$, $W=\mathbb R$ |
| 5 | **Probe** | $10^3=1000$ ↔ $\log_{10}1000=3$ ✓ |

```mermaid
flowchart LR
  A["y = f(x)"] --> B["nach x auflösen"]
  B --> C["x und y tauschen"]
  C --> D["D und W tauschen"]
  D --> E["Probe: f⁻¹(f(x)) = x"]
```

> [!warning] Sonderfälle
> - $f(x)=x^2$ ist auf $\mathbb R$ **nicht** umkehrbar ($f(2)=f(-2)$): erst auf $x\ge0$ einschränken → $\sqrt x$.
> - $\sin$ nur auf einem Teilstück umkehrbar: TR-Taste $\sin^{-1}$ liefert Winkel zwischen $-90°$ und $90°$ ($\sin^{-1}(0{,}34)\approx20°$, [[Merkteil#Seite 45]]).
> - $f^{-1}(x)$ ist **nicht** $\frac{1}{f(x)}$.

## Bild dazu
$f(x)=x^2$ für $x\ge0$ (blau) und $f^{-1}(x)=\sqrt x$ (lila), gespiegelt an $y=x$.

```desmos-graph
left=-1; right=5; top=5; bottom=-1;
---
y=x^2|blue|x>0
y=\sqrt{x}|purple
y=x|black|dashed
(1,1)|black
(2,4)|blue
(4,2)|purple
```

## Typische Fehler

> [!warning] Fehler
> ❌ $f^{-1}(x)=\frac1{f(x)}$
> ✅ Umkehrfunktion macht $f$ rückgängig, nicht Kehrwert
>
> ❌ Vergessen, $x$ und $y$ zu tauschen
> ✅ Am Ende heißt die Variable wieder $x$
>
> ❌ $x^2$ ohne Einschränkung umgekehrt
> ✅ Nur auf $x\ge0$ (oder $x\le0$)

## Selbsttest

> [!question]- Umkehrfunktion von $e^x$?
> $\ln x$

> [!question]- $f(3)=7$. Welchen Punkt enthält der Graph von $f^{-1}$?
> $(7\vert3)$

> [!question]- Ist $f(x)=x^3$ umkehrbar?
> Ja, streng monoton steigend; $f^{-1}(x)=\sqrt[3]x$.

## Bezug zu anderen Themen
- [[AN-02 e- und ln-Funktion]]: $e^x$ und $\ln x$.
- [[GR-02 Exponential- und Logarithmusgleichungen]]: Gleichungen mit $\log$.
- [[AN-03 Trigonometrische Funktionen]]: $\sin^{-1}$.

## Quelle
- Aufzeichnungen: [[Merkteil#Seite 22]], [[Merkteil#Seite 6]], [[Merkteil#Seite 45]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
