---
typ: verfahren
id: AN-06c
titel: "Quotientenregel"
aliases: [AN-06c]
thema: "[[AN-06 Ableitungsregeln]]"
braucht: ["[[AN-05b Lokale Änderungsrate mit der h-Methode]]"]
pdf: "[[AN-06c Quotientenregel.pdf]]"
tags: [verfahren/analysis]
---

# AN-06c Quotientenregel

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-06 Ableitungsregeln]] · A4-Blatt: [[AN-06c Quotientenregel.pdf|PDF]]

**braucht:** [[AN-05b Lokale Änderungsrate mit der h-Methode]]

![[graph-quotientenregel.svg|300]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Wurzel als Potenz | $\sqrt x$ | $=x^{1/2}$ | $\frac{1}{2\sqrt x}$ |
> | Bruch als Potenz | $\frac1x$ | $=x^{-1}$ | $-\frac1{x^2}$ |
> | Ausmultiplizieren statt Regel | $\frac1x(1-x^3)$ | $=\frac1x-x^2$ | $-\frac1{x^2}-2x$ ([[Merkteil#Seite 25]]) |
> | Innen / außen erkennen | $(x^3-3x)^6$ | außen $(\ldots)^6$, innen $x^3-3x$ | Kettenregel |

> [!important] Grundableitungen ([[Merkteil#Seite 25]], [[Merkteil#Seite 17]])
> | $f(x)$ | $f'(x)$ | | $f(x)$ | $f'(x)$ |
> | --- | --- | --- | --- | --- |
> | $x^n$ | $n\,x^{n-1}$ | | $e^x$ | $e^x$ |
> | $c$ (ohne $x$) | $0$ | | $b^x$ | $b^x\cdot\ln b$ |
> | $\sqrt x$ | $\frac1{2\sqrt x}$ | | $\ln x$ | $\frac1x$ |
> | $\frac1x$ | $-\frac1{x^2}$ | | $\sin x$ | $\cos x$ |
> | $a\cdot f(x)$ | $a\cdot f'(x)$ | | $\cos x$ | $-\sin x$ |

> [!important] Die drei Regeln ([[Merkteil#Seite 17]])
> | Regel | $f$ | $f'$ | Merkspruch |
> | --- | --- | --- | --- |
> | Produkt | $u\cdot v$ | $u'v+uv'$ | „eins ableiten, eins stehen lassen, dann tauschen“ |
> | Quotient | $\frac uv$ | $\frac{u'v-uv'}{v^2}$ | |
> | Kette | $u(v(x))$ | $u'(v(x))\cdot v'(x)$ | „äußere Ableitung mal innere Ableitung“ |

## 1 · Quotientenregel

**anwenden →** $\frac{u'v-uv'}{v^2}$.
**brauchen →** $x$ im Nenner (und im Zähler).
**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 23]]) |
| --- | --- | --- |
| 1 | $u$ (Zähler), $v$ (Nenner) | $f(x)=\frac{2x}{1+3x}$: $u=2x$, $v=1+3x$ |
| 2 | $u'$, $v'$ | $u'=2$, $v'=3$ |
| 3 | Einsetzen | $\frac{2(1+3x)-2x\cdot3}{(1+3x)^2}$ |
| 4 | Nur den **Zähler** vereinfachen | $\frac{2}{(1+3x)^2}$ |
| 5 | **Probe:** $f'(0)$ mit Steigungsdreieck/TR | $f'(0)=2$ ✓ |

> [!warning] Sonderfälle
> - Nur **ein** Faktor hat $x$ ($3\cdot x^2$): Faktorregel reicht, keine Produktregel.
> - Konstante im Nenner ($\frac{x^2}{4}$): $=\frac14x^2$, keine Quotientenregel.
> - $b^x$ mit $b\neq e$: $6^x\to6^x\ln6$ ([[Merkteil#Seite 22]]).
> - $\ln(e^x)=x$ → Ableitung $1$: erst vereinfachen!

> [!warning] Aufpassen
> ❌ Produktregel „Potenzregel“ genannt ([[Merkteil#Seite 25]]) → Regel verwechselt
> ✅ $u\cdot v$ → **Produkt**regel; $x^n$ → **Potenz**regel
>
> ❌ Innere Ableitung vergessen: $(1+2x)^2\to2(1+2x)$
> ✅ $\cdot2$ nicht vergessen: $4(1+2x)$
>
> ❌ Innere Ableitung uneinheitlich ($9x$ statt $3x$, [[Merkteil#Seite 23]])
> ✅ $(x^3-3x)'=3x^2-3$
>
> ❌ $(\cos x)'=\sin x$
> ✅ $(\cos x)'=-\sin x$; aber $\cos(1-t)\to\sin(1-t)$, weil innen $-1$ ([[Aufgaben#Seite 23]])

## A4-Blatt
![[AN-06c Quotientenregel.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Aufgaben#Seite 23\|Aufgaben S. 23]] | [[Aufgaben.pdf#page=23\|Seite 23 ansehen]] |
| [[Merkteil#Seite 17\|Merkteil S. 17]] | [[Merkteil.pdf#page=17\|Seite 17 ansehen]] |
| [[Merkteil#Seite 22\|Merkteil S. 22]] | [[Merkteil.pdf#page=22\|Seite 22 ansehen]] |
| [[Merkteil#Seite 23\|Merkteil S. 23]] | [[Merkteil.pdf#page=23\|Seite 23 ansehen]] |
| [[Merkteil#Seite 25\|Merkteil S. 25]] | [[Merkteil.pdf#page=25\|Seite 25 ansehen]] |
<!-- quellen:end -->
