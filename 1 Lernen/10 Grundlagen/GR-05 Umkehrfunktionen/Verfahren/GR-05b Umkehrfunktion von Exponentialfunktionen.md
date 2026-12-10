---
typ: verfahren
id: GR-05b
titel: "Umkehrfunktion von Exponentialfunktionen"
aliases: [GR-05b]
thema: "[[GR-05 Umkehrfunktionen]]"
braucht: ["[[GR-05a Umkehrfunktion berechnen]]", "[[GR-02c Logarithmusgleichung]]"]
pdf: "[[GR-05b Umkehrfunktion von Exponentialfunktionen.pdf]]"
tags: [verfahren/grundlagen]
---

# GR-05b Umkehrfunktion von Exponentialfunktionen

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[GR-05 Umkehrfunktionen]] · A4-Blatt: [[GR-05b Umkehrfunktion von Exponentialfunktionen.pdf|PDF]]

**braucht:** [[GR-05a Umkehrfunktion berechnen]] · [[GR-02c Logarithmusgleichung]]

![[graph-log-umkehr.svg|300]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Umkehrfunktion | macht $f$ rückgängig | $f^{-1}(f(x))=x$ | „Umkehroperation“ ([[Merkteil#Seite 45]]) |
> | Paare | $6^x$ ↔ $\log_6x$; $e^x$ ↔ $\ln x$; $x^2$ ↔ $\sqrt x$ ($x\ge0$); $\sin$ ↔ $\sin^{-1}$ | | ([[Merkteil#Seite 22]], [[Merkteil#Seite 6]]) |
> | Graph | an $y=x$ spiegeln | $(a\vert b)$ wird $(b\vert a)$ | |
> | Umkehrbar | jedes $y$ nur einmal | streng monoton | |

## 1 · Exponential- und Logarithmusfunktion

**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 22]]) |
| --- | --- | --- |
| 1 | $y=b^x$ | $y=6^x$ |
| 2 | Logarithmieren | $x=\log_6y$ |
| 3 | Tauschen | $f^{-1}(x)=\log_6x$ |
| 4 | $D$, $W$ tauschen | $f$: $D=\mathbb R$, $W=\mathbb R^+$; $f^{-1}$: $D=\mathbb R^+$, $W=\mathbb R$ |
| 5 | **Probe** | $10^3=1000$ ↔ $\log_{10}1000=3$ ✓ |

> [!warning] Sonderfälle
> - $f(x)=x^2$ ist auf $\mathbb R$ **nicht** umkehrbar ($f(2)=f(-2)$): erst auf $x\ge0$ einschränken → $\sqrt x$.
> - $\sin$ nur auf einem Teilstück umkehrbar: TR-Taste $\sin^{-1}$ liefert Winkel zwischen $-90°$ und $90°$ ($\sin^{-1}(0{,}34)\approx20°$, [[Merkteil#Seite 45]]).
> - $f^{-1}(x)$ ist **nicht** $\frac{1}{f(x)}$.

> [!warning] Aufpassen
> ❌ $f^{-1}(x)=\frac1{f(x)}$
> ✅ Umkehrfunktion macht $f$ rückgängig, nicht Kehrwert
>
> ❌ Vergessen, $x$ und $y$ zu tauschen
> ✅ Am Ende heißt die Variable wieder $x$
>
> ❌ $x^2$ ohne Einschränkung umgekehrt
> ✅ Nur auf $x\ge0$ (oder $x\le0$)

## Siehe auch
- [[AN-02b Logarithmusgleichung lösen]]

## A4-Blatt
![[GR-05b Umkehrfunktion von Exponentialfunktionen.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Merkteil#Seite 6\|Merkteil S. 6]] | [[Merkteil.pdf#page=6\|Seite 6 ansehen]] |
| [[Merkteil#Seite 22\|Merkteil S. 22]] | [[Merkteil.pdf#page=22\|Seite 22 ansehen]] |
| [[Merkteil#Seite 45\|Merkteil S. 45]] | [[Merkteil.pdf#page=45\|Seite 45 ansehen]] |
<!-- quellen:end -->
