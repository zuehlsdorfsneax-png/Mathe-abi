---
typ: verfahren
id: AN-06b
titel: "Kettenregel"
aliases: [AN-06b]
thema: "[[AN-06 Ableitungsregeln]]"
braucht: ["[[AN-05b Lokale Änderungsrate mit der h-Methode]]"]
pdf: "[[AN-06b Kettenregel.pdf]]"
tags: [verfahren/analysis]
---

# AN-06b Kettenregel

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-06 Ableitungsregeln]] · A4-Blatt: [[AN-06b Kettenregel.pdf|PDF]]

**braucht:** [[AN-05b Lokale Änderungsrate mit der h-Methode]]

![[graph-kettenregel.svg|300]]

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

## 1 · Kettenregel

**anwenden →** äußere Ableitung (innen stehen lassen) **mal** innere Ableitung.
**brauchen →** eine Funktion **in** einer Funktion.
**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 23]]) |
| --- | --- | --- |
| 1 | Innen und außen bestimmen | $f(x)=(x^3-3x)^6$: außen $u=(\ldots)^6$, innen $v=x^3-3x$ |
| 2 | Äußere ableiten, innen unverändert lassen | $6(x^3-3x)^5$ |
| 3 | Innere ableiten | $v'=3x^2-3$ |
| 4 | Multiplizieren | $f'(x)=6(x^3-3x)^5(3x^2-3)$ |
| 5 | **Probe** an einfachem Fall: ausmultiplizieren | $(1+2x)^2$: Kette $2(1+2x)\cdot2=8x+4$; ausmultipliziert $1+4x+4x^2$ → $4+8x$ ✓ ([[Aufgaben#Seite 23]]) |

> [!tip] Kurzformen der Kettenregel
> - $e^{v(x)}$ → $v'(x)\cdot e^{v(x)}$, z. B. $e^{2x^2}\to4x\,e^{2x^2}$ ([[Merkteil#Seite 16]])
> - $\ln(v(x))$ → $\frac{v'(x)}{v(x)}$, z. B. $\ln(7x-5)\to\frac{7}{7x-5}$ ([[Aufgaben#Seite 4]])
> - $\sin(ax+b)$ → $a\cos(ax+b)$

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

## Weiter mit
- [[AN-12b Lineare Verkettung aufleiten]]

## A4-Blatt
![[AN-06b Kettenregel.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Aufgaben#Seite 4\|Aufgaben S. 4]] | [[Aufgaben.pdf#page=4\|Seite 4 ansehen]] |
| [[Aufgaben#Seite 23\|Aufgaben S. 23]] | [[Aufgaben.pdf#page=23\|Seite 23 ansehen]] |
| [[Merkteil#Seite 16\|Merkteil S. 16]] | [[Merkteil.pdf#page=16\|Seite 16 ansehen]] |
| [[Merkteil#Seite 17\|Merkteil S. 17]] | [[Merkteil.pdf#page=17\|Seite 17 ansehen]] |
| [[Merkteil#Seite 22\|Merkteil S. 22]] | [[Merkteil.pdf#page=22\|Seite 22 ansehen]] |
| [[Merkteil#Seite 23\|Merkteil S. 23]] | [[Merkteil.pdf#page=23\|Seite 23 ansehen]] |
| [[Merkteil#Seite 25\|Merkteil S. 25]] | [[Merkteil.pdf#page=25\|Seite 25 ansehen]] |
<!-- quellen:end -->
