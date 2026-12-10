---
typ: verfahren
id: AN-15b
titel: "Rotationskörper mit e-Funktion"
aliases: [AN-15b]
thema: "[[AN-15 Rotationskörper]]"
braucht: ["[[AN-15a Volumen eines Rotationskörpers]]", "[[AN-12b Lineare Verkettung aufleiten]]"]
pdf: "[[AN-15b Rotationskörper mit e-Funktion.pdf]]"
tags: [verfahren/analysis]
---

# AN-15b Rotationskörper mit e-Funktion

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-15 Rotationskörper]] · A4-Blatt: [[AN-15b Rotationskörper mit e-Funktion.pdf|PDF]]

**braucht:** [[AN-15a Volumen eines Rotationskörpers]] · [[AN-12b Lineare Verkettung aufleiten]]

![[graph-rotation-e.svg|300]]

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

## 1 · Körper mit $e$-Funktion

**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 3]]) |
| --- | --- | --- |
| 1 | Quadrieren | $f(x)=e^x$ auf $[0;1]$: $f^2=e^{2x}$ |
| 2 | Stammfunktion | $\frac12e^{2x}$ |
| 3 | Einsetzen | $\frac12e^2-\frac12$ |
| 4 | Mal $\pi$ | $V=\pi\left(\frac12e^2-\frac12\right)\approx3{,}19\pi\approx10{,}04$ |
| 5 | **Probe:** Einheit | Länge³ ✓ |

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

## A4-Blatt
![[AN-15b Rotationskörper mit e-Funktion.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Aufgaben#Seite 3\|Aufgaben S. 3]] | [[Aufgaben.pdf#page=3\|Seite 3 ansehen]] |
| [[Merkteil#Seite 3\|Merkteil S. 3]] | [[Merkteil.pdf#page=3\|Seite 3 ansehen]] |
<!-- quellen:end -->
