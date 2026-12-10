---
typ: verfahren
id: AN-12c
titel: "Partielle Integration"
aliases: [AN-12c]
thema: "[[AN-12 Stammfunktionen und Hauptsatz]]"
braucht: ["[[AN-12a Bestimmtes Integral mit dem Hauptsatz]]", "[[AN-06a Produktregel]]"]
pdf: "[[AN-12c Partielle Integration.pdf]]"
tags: [verfahren/analysis]
---

# AN-12c Partielle Integration

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-12 Stammfunktionen und Hauptsatz]] · A4-Blatt: [[AN-12c Partielle Integration.pdf|PDF]]

**braucht:** [[AN-12a Bestimmtes Integral mit dem Hauptsatz]] · [[AN-06a Produktregel]]

![[graph-partielle.svg|300]]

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

## 1 · Partielle Integration (Produktintegration)

**anwenden →** $\int u'v\,dx=uv-\int uv'\,dx$ ([[Merkteil#Seite 9]]).
**brauchen →** ein Faktor, der beim Ableiten einfacher wird ($v$ = Polynom).
**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 9]]) |
| --- | --- | --- |
| 1 | $u'$ und $v$ wählen | $\int e^x(x+1)\,dx$: $u'=e^x$, $v=x+1$ |
| 2 | $u$ und $v'$ | $u=e^x$, $v'=1$ |
| 3 | Formel | $e^x(x+1)-\int e^x\cdot1\,dx$ |
| 4 | Restintegral | $e^x(x+1)-e^x=xe^x$ |
| 5 | **Probe:** ableiten | $(xe^x)'=e^x+xe^x=e^x(x+1)$ ✓ |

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

## A4-Blatt
![[AN-12c Partielle Integration.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Merkteil#Seite 7\|Merkteil S. 7]] | [[Merkteil.pdf#page=7\|Seite 7 ansehen]] |
| [[Merkteil#Seite 9\|Merkteil S. 9]] | [[Merkteil.pdf#page=9\|Seite 9 ansehen]] |
| [[Merkteil#Seite 10\|Merkteil S. 10]] | [[Merkteil.pdf#page=10\|Seite 10 ansehen]] |
| [[Merkteil#Seite 12\|Merkteil S. 12]] | [[Merkteil.pdf#page=12\|Seite 12 ansehen]] |
<!-- quellen:end -->
