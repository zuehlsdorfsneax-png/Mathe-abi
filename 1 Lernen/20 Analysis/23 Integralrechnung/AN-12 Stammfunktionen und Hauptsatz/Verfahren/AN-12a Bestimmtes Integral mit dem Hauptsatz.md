---
typ: verfahren
id: AN-12a
titel: "Bestimmtes Integral mit dem Hauptsatz"
aliases: [AN-12a]
thema: "[[AN-12 Stammfunktionen und Hauptsatz]]"
braucht: ["[[AN-11a Ober- und Untersumme]]"]
pdf: "[[AN-12a Bestimmtes Integral mit dem Hauptsatz.pdf]]"
tags: [verfahren/analysis]
---

# AN-12a Bestimmtes Integral mit dem Hauptsatz

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-12 Stammfunktionen und Hauptsatz]] · A4-Blatt: [[AN-12a Bestimmtes Integral mit dem Hauptsatz.pdf|PDF]]

**braucht:** [[AN-11a Ober- und Untersumme]]

![[graph-hauptsatz.svg|300]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Als Potenz schreiben | $\frac1{x^2}$, $\sqrt x$, $\frac1{\sqrt x}$ | $x^{-2}$, $x^{1/2}$, $x^{-1/2}$ | ([[Merkteil#Seite 10]]) |
> | Stammfunktion | $F'(x)=f(x)$ | „Ableiten rückwärts“ | Probe: $F$ ableiten |
> | $+C$ | $F(x)=\frac13x^3+1$ | Konstante fällt beim Ableiten weg | beim bestimmten Integral egal ([[Merkteil#Seite 12]]) |
> | Eckige Klammer | $[F(x)]_a^b$ | $F(b)-F(a)$ | Hauptsatz |

> [!important] Stammfunktionen ([[Merkteil#Seite 10]], [[Merkteil#Seite 7]])
> | $f(x)$ | $F(x)$ | | $f(x)$ | $F(x)$ |
> | --- | --- | --- | --- | --- |
> | $x^n$ ($n\neq-1$) | $\frac{1}{n+1}x^{n+1}$ | | $e^x$ | $e^x$ |
> | $\sqrt x$ | $\frac23x^{3/2}$ | | $\sin x$ | $-\cos x$ |
> | $\frac1{\sqrt x}$ | $2\sqrt x$ | | $\cos x$ | $\sin x$ |
> | $\frac1x$ | | | $k$ (Zahl) | $kx$ |
> 
> **Lineare Kette** („nur für lineare innere Funktion“): $f(ax+b)$ → $\frac1a F(ax+b)$, z. B. $e^{2x+1}\to\frac12e^{2x+1}$, $\sin(3x)\to-\frac13\cos(3x)$.
> **Hauptsatz:** $\displaystyle\int_a^bf(x)\,dx=F(b)-F(a)$

## 1 · Bestimmtes Integral mit dem Hauptsatz

**anwenden →** Stammfunktion, obere minus untere Grenze.
**brauchen →** Stammfunktionsregeln (Potenz-, Faktor-, Summenregel).
**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 7]]) |
| --- | --- | --- |
| 1 | Summanden einzeln aufleiten | $\int_1^2(x^4-6x^2+9)\,dx$: $F(x)=\frac15x^5-2x^3+9x$ |
| 2 | Eckige Klammer | $\left[\frac15x^5-2x^3+9x\right]_1^2$ |
| 3 | Obere Grenze einsetzen | $F(2)=6{,}4-16+18=8{,}4$ |
| 4 | Untere Grenze einsetzen | $F(1)=0{,}2-2+9=7{,}2$ |
| 5 | Subtrahieren | $8{,}4-7{,}2=1{,}2$ |
| 6 | **Probe:** $F$ ableiten | $x^4-6x^2+9$ ✓ |

> [!warning] Sonderfälle
> - Lineare Kette nur bei **linearer** innerer Funktion: $e^{x^2}$ hat keine einfache Stammfunktion.
> - $x^2e^x$: zweimal partiell integrieren → $e^x(x^2-2x+2)$ ([[Merkteil#Seite 10]]).

> [!warning] Aufpassen
> ❌ $\int\cos(ax+b)\,dx=-\frac1a\sin(ax+b)$ ([[Merkteil#Seite 7]])
> ✅ $+\frac1a\sin(ax+b)+C$ – nur $\sin$ bekommt beim Aufleiten ein Minus
>
> ❌ Lineare Kette: mit der inneren Ableitung **multipliziert**
> ✅ Beim Aufleiten **durch** $a$ teilen
>
> ❌ $F(a)-F(b)$
> ✅ obere minus untere Grenze

## Weiter mit
- [[AN-09c Stammfunktion F aus dem Graphen von f]]
- [[AN-11b Flächenbilanz deuten]]
- [[AN-12b Lineare Verkettung aufleiten]]
- [[AN-12c Partielle Integration]]
- [[AN-13a Fläche zwischen Graph und x-Achse]]
- [[AN-15a Volumen eines Rotationskörpers]]
- [[AN-16b Grenze gesucht]]

## A4-Blatt
![[AN-12a Bestimmtes Integral mit dem Hauptsatz.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Aufgaben#Seite 7\|Aufgaben S. 7]] | [[Aufgaben.pdf#page=7\|Seite 7 ansehen]] |
| [[Merkteil#Seite 7\|Merkteil S. 7]] | [[Merkteil.pdf#page=7\|Seite 7 ansehen]] |
| [[Merkteil#Seite 10\|Merkteil S. 10]] | [[Merkteil.pdf#page=10\|Seite 10 ansehen]] |
| [[Merkteil#Seite 12\|Merkteil S. 12]] | [[Merkteil.pdf#page=12\|Seite 12 ansehen]] |
<!-- quellen:end -->
