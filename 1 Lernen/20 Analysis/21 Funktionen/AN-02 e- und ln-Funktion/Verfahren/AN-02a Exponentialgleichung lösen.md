---
typ: verfahren
id: AN-02a
titel: "Exponentialgleichung lösen"
aliases: [AN-02a]
thema: "[[AN-02 e- und ln-Funktion]]"
braucht: ["[[GR-02a Exponentialgleichung a·bˣ = c]]"]
pdf: "[[AN-02a Exponentialgleichung lösen.pdf]]"
tags: [verfahren/analysis]
---

# AN-02a Exponentialgleichung lösen

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-02 e- und ln-Funktion]] · A4-Blatt: [[AN-02a Exponentialgleichung lösen.pdf|PDF]]

**braucht:** [[GR-02a Exponentialgleichung a·bˣ = c]]

![[graph-expgleichung.svg|300]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | $\ln$ macht $e$ weg | $e^{2x}=5$ | $\vert\ln$ | $2x=\ln5$ |
> | $e$ macht $\ln$ weg | $\ln x=-1$ | „e hoch, um ln wegzubekommen“ | $x=e^{-1}=\frac1e$ ([[Merkteil#Seite 3]]) |
> | Basiswechsel | $b^x$ | $=e^{\ln(b)\cdot x}$ | „wichtigster Grundsatz“ ([[Merkteil#Seite 4]]) |
> | Sonderwerte | $e^0=1$, $\ln1=0$, $\ln e=1$ | | |
> | $e$-Term | $e^{\ldots}>0$ | nie $0$, nie negativ | Satz vom Nullprodukt: nur den Rest $=0$ |

> [!important] Steckbrief ([[Merkteil#Seite 3]], [[Grundkursfunktionstypen#Seite 3]])
> | | $f(x)=e^x$ | $f(x)=\ln x$ |
> | --- | --- | --- |
> | Definitionsbereich | $\mathbb R$ | $x>0$ |
> | Wertebereich | $y>0$ | $\mathbb R$ |
> | besonderer Punkt | $(0\vert1)$ | $(1\vert0)$ |
> | Ableitung | $e^x$ | $\frac1x$ |
> | Asymptote | $x$-Achse ($x\to-\infty$) | $y$-Achse ($x\to0$) |
> | Extrema / Wendepunkte | keine | keine ($\frac1x=0$ unlösbar) |
> 
> $e^x$ und $\ln x$ sind **Umkehrfunktionen**: Graphen an $y=x$ gespiegelt.

> [!important] Logarithmusgesetze ([[Merkteil#Seite 4]])
> $\ln(x\cdot y)=\ln x+\ln y$ · $\ln\frac xy=\ln x-\ln y$ · $\ln(x^r)=r\cdot\ln x$

## 1 · Exponentialgleichung lösen

**anwenden →** $e$-Term allein stellen, dann $\ln$.
**brauchen →** Logarithmusgesetze.
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | $e$-Term allein stellen | $3e^{x-1}=12$ → $e^{x-1}=4$ |
| 2 | $\vert\ln$ auf beiden Seiten | $x-1=\ln4$ |
| 3 | nach $x$ auflösen | $x=1+\ln4\approx2{,}39$ |
| 4 | **Probe** | $3e^{\ln4}=3\cdot4=12$ ✓ |

> [!warning] Sonderfälle
> - $e^x=-3$: **keine Lösung** ($e^x>0$).
> - $\ln$ nur für positive Argumente: Lösungen mit $\ln(\text{negativ})$ streichen.
> - $b^x$ mit anderer Basis: $(b^x)'=\ln(b)\cdot b^x$, z. B. $(2^x)'=\ln2\cdot2^x\approx0{,}69\cdot2^x$ ([[Aufgaben#Seite 28]]).

> [!warning] Aufpassen
> ❌ $\ln(a+b)=\ln a+\ln b$
> ✅ Nur $\ln(a\cdot b)=\ln a+\ln b$
>
> ❌ $e^{2x}=5$ → $x=\ln\frac52$
> ✅ $2x=\ln5$ → $x=\frac{\ln5}2\approx0{,}80$ ([[Merkteil#Seite 4]])
>
> ❌ Bei $\ln(x^2)=0$ nur $x=1$
> ✅ $x=\pm1$

## Weiter mit
- [[AN-02b Logarithmusgleichung lösen]]

## Siehe auch
- [[GR-02b Gleichung mit e]]

## A4-Blatt
![[AN-02a Exponentialgleichung lösen.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Aufgaben#Seite 28\|Aufgaben S. 28]] | [[Aufgaben.pdf#page=28\|Seite 28 ansehen]] |
| [[Grundkursfunktionstypen#Seite 3\|Grundkursfunktionstypen S. 3]] | [[Grundkursfunktionstypen.pdf#page=3\|Seite 3 ansehen]] |
| [[Merkteil#Seite 3\|Merkteil S. 3]] | [[Merkteil.pdf#page=3\|Seite 3 ansehen]] |
| [[Merkteil#Seite 4\|Merkteil S. 4]] | [[Merkteil.pdf#page=4\|Seite 4 ansehen]] |
<!-- quellen:end -->
