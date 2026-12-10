---
typ: verfahren
id: AN-15a
titel: "Volumen eines Rotationskörpers"
aliases: [AN-15a]
thema: "[[AN-15 Rotationskörper]]"
braucht: ["[[AN-12a Bestimmtes Integral mit dem Hauptsatz]]"]
pdf: "[[AN-15a Volumen eines Rotationskörpers.pdf]]"
tags: [verfahren/analysis]
---

# AN-15a Volumen eines Rotationskörpers

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-15 Rotationskörper]] · A4-Blatt: [[AN-15a Volumen eines Rotationskörpers.pdf|PDF]]

**braucht:** [[AN-12a Bestimmtes Integral mit dem Hauptsatz]]

![[graph-rotation.svg|300]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Quadrieren | $(\sqrt{x+1})^2$ | Wurzel fällt weg | $x+1$ |
> | Quadrieren | $(e^x)^2$ | Exponent verdoppeln | $e^{2x}$ |
> | Binomische Formel | $(0{,}5x+1)^2$ | $0{,}25x^2+x+1$ | erst ausmultiplizieren, dann integrieren |
> | Stammfunktion | $e^{2x}$ | lineare Kette | $\frac12e^{2x}$ |

> [!important] Rotationsvolumen ([[Aufgaben#Seite 3]], [[Merkteil#Seite 3]])
> Dreht sich die Fläche unter $f$ auf $[a;b]$ um die $x$-Achse, entsteht ein Körper mit
> $$V=\pi\int_a^b\big(f(x)\big)^2\,dx$$

## 1 · Volumen eines Rotationskörpers

**anwenden →** $V=\pi\int_a^b f(x)^2\,dx$.
**brauchen →** Grenzen $a$, $b$; $f(x)^2$ vereinfachen.
**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 3]]) |
| --- | --- | --- |
| 1 | Funktion und Grenzen | $f(x)=\sqrt{x+1}$ auf $[-1;2]$ |
| 2 | Quadrieren | $f(x)^2=x+1$ |
| 3 | Stammfunktion | $\frac12x^2+x$ |
| 4 | Grenzen einsetzen | $(2+2)-\left(\frac12-1\right)=4{,}5$ |
| 5 | Mal $\pi$ | $V=4{,}5\pi\approx14{,}14$ |
| 6 | **Probe:** grobe Abschätzung | Radius bis $\sqrt3\approx1{,}7$, Länge 3: Zylinder $\pi\cdot3\cdot3=9\pi$ ist größer ✓ |

> [!warning] Sonderfälle
> - **Erst quadrieren, dann integrieren**: $\left(\int f\,dx\right)^2$ ist falsch.

> [!warning] Aufpassen
> ❌ $\pi$ vergessen
> ✅ $V=\pi\int\ldots$
>
> ❌ $(0{,}5x+1)^2=0{,}25x^2+1$
> ✅ Binomische Formel: $0{,}25x^2+x+1$
>
> ❌ $(e^x)^2=e^{x^2}$
> ✅ $(e^x)^2=e^{2x}$

## Weiter mit
- [[AN-15b Rotationskörper mit e-Funktion]]

## Siehe auch
- [[AN-13b Fläche zwischen zwei Graphen]]

## A4-Blatt
![[AN-15a Volumen eines Rotationskörpers.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Aufgaben#Seite 3\|Aufgaben S. 3]] | [[Aufgaben.pdf#page=3\|Seite 3 ansehen]] |
| [[Merkteil#Seite 3\|Merkteil S. 3]] | [[Merkteil.pdf#page=3\|Seite 3 ansehen]] |
<!-- quellen:end -->
