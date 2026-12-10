---
typ: verfahren
id: AN-10b
titel: "Steigungs- und Schnittwinkel"
aliases: [AN-10b]
thema: "[[AN-10 Tangenten, Normalen, Schnittwinkel]]"
braucht: ["[[AN-10a Tangente an einer Stelle]]"]
pdf: "[[AN-10b Steigungs- und Schnittwinkel.pdf]]"
tags: [verfahren/analysis]
---

# AN-10b Steigungs- und Schnittwinkel

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-10 Tangenten, Normalen, Schnittwinkel]] · A4-Blatt: [[AN-10b Steigungs- und Schnittwinkel.pdf|PDF]]

**braucht:** [[AN-10a Tangente an einer Stelle]]

![[graph-schnittwinkel.svg|300]]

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

## 1 · Steigungs- und Schnittwinkel

**anwenden →** $\alpha=\tan^{-1}(m)$; Schnittwinkel = Differenz der Steigungswinkel.
**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 16]]) |
| --- | --- | --- |
| 1 | Steigungen an der Schnittstelle | $f(x)=(x+1)e^{-0{,}5x}$ bei $x=0$: $m_1=f'(0)=\frac12$; Gerade $y=x+1$: $m_2=1$ |
| 2 | Steigungswinkel | $\alpha=\tan^{-1}\frac12\approx26{,}57°$, $\beta=\tan^{-1}1=45°$ |
| 3 | Differenz | $\beta-\alpha\approx18{,}43°$ |
| 4 | Größer als $90°$? → $180°$ minus | nein |
| 5 | **Probe:** Skizze, spitzer Winkel | ✓ |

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

## Siehe auch
- [[AG-09a Winkel zwischen Geraden]]

## A4-Blatt
![[AN-10b Steigungs- und Schnittwinkel.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Merkteil#Seite 16\|Merkteil S. 16]] | [[Merkteil.pdf#page=16\|Seite 16 ansehen]] |
| [[Merkteil#Seite 18\|Merkteil S. 18]] | [[Merkteil.pdf#page=18\|Seite 18 ansehen]] |
<!-- quellen:end -->
