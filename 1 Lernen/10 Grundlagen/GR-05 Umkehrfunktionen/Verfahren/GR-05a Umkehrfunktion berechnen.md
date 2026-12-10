---
typ: verfahren
id: GR-05a
titel: "Umkehrfunktion berechnen"
aliases: [GR-05a]
thema: "[[GR-05 Umkehrfunktionen]]"
braucht: []
pdf: "[[GR-05a Umkehrfunktion berechnen.pdf]]"
tags: [verfahren/grundlagen]
---

# GR-05a Umkehrfunktion berechnen

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[GR-05 Umkehrfunktionen]] · A4-Blatt: [[GR-05a Umkehrfunktion berechnen.pdf|PDF]]

![[graph-umkehr.svg|300]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Umkehrfunktion | macht $f$ rückgängig | $f^{-1}(f(x))=x$ | „Umkehroperation“ ([[Merkteil#Seite 45]]) |
> | Paare | $6^x$ ↔ $\log_6x$; $e^x$ ↔ $\ln x$; $x^2$ ↔ $\sqrt x$ ($x\ge0$); $\sin$ ↔ $\sin^{-1}$ | | ([[Merkteil#Seite 22]], [[Merkteil#Seite 6]]) |
> | Graph | an $y=x$ spiegeln | $(a\vert b)$ wird $(b\vert a)$ | |
> | Umkehrbar | jedes $y$ nur einmal | streng monoton | |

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

## Weiter mit
- [[GR-05b Umkehrfunktion von Exponentialfunktionen]]

## A4-Blatt
![[GR-05a Umkehrfunktion berechnen.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Merkteil#Seite 6\|Merkteil S. 6]] | [[Merkteil.pdf#page=6\|Seite 6 ansehen]] |
| [[Merkteil#Seite 22\|Merkteil S. 22]] | [[Merkteil.pdf#page=22\|Seite 22 ansehen]] |
| [[Merkteil#Seite 45\|Merkteil S. 45]] | [[Merkteil.pdf#page=45\|Seite 45 ansehen]] |
<!-- quellen:end -->
