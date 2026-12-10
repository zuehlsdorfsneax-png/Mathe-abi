---
typ: verfahren
id: AN-06a
titel: "Produktregel"
aliases: [AN-06a]
thema: "[[AN-06 Ableitungsregeln]]"
braucht: ["[[AN-05b Lokale Änderungsrate mit der h-Methode]]"]
pdf: "[[AN-06a Produktregel.pdf]]"
tags: [verfahren/analysis]
---

# AN-06a Produktregel

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-06 Ableitungsregeln]] · A4-Blatt: [[AN-06a Produktregel.pdf|PDF]]

**braucht:** [[AN-05b Lokale Änderungsrate mit der h-Methode]]

![[graph-produktregel.svg|300]]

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

## 1 · Produktregel

**anwenden →** $f=u\cdot v$ → $f'=u'v+uv'$.
**brauchen →** zwei Faktoren, die **beide** $x$ enthalten.
**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 20]]) |
| --- | --- | --- |
| 1 | $u$ und $v$ festlegen | $f(x)=(x+1)e^{-0{,}5x}$: $u=x+1$, $v=e^{-0{,}5x}$ |
| 2 | $u'$ und $v'$ (bei $v$ Kettenregel!) | $u'=1$, $v'=-0{,}5e^{-0{,}5x}$ |
| 3 | Einsetzen in $u'v+uv'$ | $e^{-0{,}5x}+(x+1)(-0{,}5)e^{-0{,}5x}$ |
| 4 | $e$-Term ausklammern, zusammenfassen | $f'(x)=0{,}5(1-x)e^{-0{,}5x}$ |
| 5 | **Probe:** einen Wert einsetzen | $f'(0)=0{,}5$ ✓ (passt zu [[Merkteil#Seite 16]]) |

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
- [[AN-07a Extrempunkte]]
- [[AN-10a Tangente an einer Stelle]]
- [[AN-12c Partielle Integration]]
- [[AN-19c Modell mit e-Funktion]]

## A4-Blatt
![[AN-06a Produktregel.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Aufgaben#Seite 20\|Aufgaben S. 20]] | [[Aufgaben.pdf#page=20\|Seite 20 ansehen]] |
| [[Aufgaben#Seite 23\|Aufgaben S. 23]] | [[Aufgaben.pdf#page=23\|Seite 23 ansehen]] |
| [[Merkteil#Seite 16\|Merkteil S. 16]] | [[Merkteil.pdf#page=16\|Seite 16 ansehen]] |
| [[Merkteil#Seite 17\|Merkteil S. 17]] | [[Merkteil.pdf#page=17\|Seite 17 ansehen]] |
| [[Merkteil#Seite 22\|Merkteil S. 22]] | [[Merkteil.pdf#page=22\|Seite 22 ansehen]] |
| [[Merkteil#Seite 23\|Merkteil S. 23]] | [[Merkteil.pdf#page=23\|Seite 23 ansehen]] |
| [[Merkteil#Seite 25\|Merkteil S. 25]] | [[Merkteil.pdf#page=25\|Seite 25 ansehen]] |
<!-- quellen:end -->
