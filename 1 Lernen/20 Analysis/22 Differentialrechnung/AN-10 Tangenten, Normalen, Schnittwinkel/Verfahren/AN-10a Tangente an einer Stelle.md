---
typ: verfahren
id: AN-10a
titel: "Tangente an einer Stelle"
aliases: [AN-10a]
thema: "[[AN-10 Tangenten, Normalen, Schnittwinkel]]"
braucht: ["[[AN-06a Produktregel]]"]
pdf: "[[AN-10a Tangente an einer Stelle.pdf]]"
tags: [verfahren/analysis]
---

# AN-10a Tangente an einer Stelle

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-10 Tangenten, Normalen, Schnittwinkel]] · A4-Blatt: [[AN-10a Tangente an einer Stelle.pdf|PDF]]

**braucht:** [[AN-06a Produktregel]]

![[graph-tangente.svg|300]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Geradengleichung | $y=mx+n$ | $m$ Steigung, $n$ $y$-Achsenabschnitt | |
> | Steigung an $x_0$ | $f'(x_0)$ | $x_0$ in $f'$ | $m$ |
> | Punkt | $f(x_0)$ | $x_0$ in $f$ | $B(x_0\vert f(x_0))$ |
> | Steigungswinkel | $\tan\alpha=m$ | $\alpha=\tan^{-1}(m)$ (TR in DEG) | $m=\frac12$ → $26{,}57°$ ([[Merkteil#Seite 16]]) |

> [!important] Tangente und Normale ([[Merkteil#Seite 18]])
> Die Tangente berührt den Graphen in $B(x_0\vert f(x_0))$ und hat dort dieselbe Steigung:
> $$t(x_0)=f(x_0),\qquad m_t=f'(x_0)$$
> In Extrempunkten ist $m=0$, in Wendepunkten ist $\vert m\vert$ maximal.

## 1 · Tangente an einer Stelle

**anwenden →** „gesuchte Stelle $x$ in $f'$ → $m$; $x$ in $f$ → $y$; in $y=mx+n$ einsetzen, $n$ allein stellen“ ([[Merkteil#Seite 17]]).
**brauchen →** $f'$.
**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 18]]) |
| --- | --- | --- |
| 1 | $f'$ bilden | $h(x)=x^3-4x$: $h'(x)=3x^2-4$ |
| 2 | $x_0$ in $f'$ → $m$ | $m=h'(1)=-1$ |
| 3 | $x_0$ in $f$ → Punkt | $h(1)=-3$, $B(1\vert-3)$ |
| 4 | In $y=mx+n$ einsetzen, $n$ ausrechnen | $-3=-1\cdot1+n$ → $n=-2$ |
| 5 | Tangente | $t(x)=-x-2$ |
| 6 | **Probe:** $t(1)=h(1)$? | $-1-2=-3$ ✓ |

> [!warning] Sonderfälle
> - $f'(x_0)=0$: Tangente waagerecht $y=f(x_0)$; Normale senkrecht $x=x_0$.
> - Schnittwinkel $>90°$: $180°$ minus Ergebnis.

> [!warning] Aufpassen
> ❌ $x_0$ in $f$ für die Steigung eingesetzt
> ✅ Steigung aus $f'$, Punkt aus $f$
>
> ❌ Normalensteigung $-m$ oder $\frac1m$
> ✅ $-\frac1m$ (Kehrwert **und** Vorzeichen)
>
> ❌ TR in RAD beim $\tan^{-1}$
> ✅ Für Winkel in Grad auf DEG

## Weiter mit
- [[AN-10b Steigungs- und Schnittwinkel]]

## Siehe auch
- [[AN-05b Lokale Änderungsrate mit der h-Methode]]

## A4-Blatt
![[AN-10a Tangente an einer Stelle.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Merkteil#Seite 16\|Merkteil S. 16]] | [[Merkteil.pdf#page=16\|Seite 16 ansehen]] |
| [[Merkteil#Seite 17\|Merkteil S. 17]] | [[Merkteil.pdf#page=17\|Seite 17 ansehen]] |
| [[Merkteil#Seite 18\|Merkteil S. 18]] | [[Merkteil.pdf#page=18\|Seite 18 ansehen]] |
<!-- quellen:end -->
