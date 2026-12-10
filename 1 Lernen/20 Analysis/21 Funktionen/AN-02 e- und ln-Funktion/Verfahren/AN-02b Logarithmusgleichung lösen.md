---
typ: verfahren
id: AN-02b
titel: "Logarithmusgleichung lösen"
aliases: [AN-02b]
thema: "[[AN-02 e- und ln-Funktion]]"
braucht: ["[[AN-02a Exponentialgleichung lösen]]"]
pdf: "[[AN-02b Logarithmusgleichung lösen.pdf]]"
tags: [verfahren/analysis]
---

# AN-02b Logarithmusgleichung lösen

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-02 e- und ln-Funktion]] · A4-Blatt: [[AN-02b Logarithmusgleichung lösen.pdf|PDF]]

**braucht:** [[AN-02a Exponentialgleichung lösen]]

![[graph-ln.svg|300]]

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

## 1 · Logarithmusgleichung lösen

**anwenden →** $\ln$-Term allein stellen, dann „$e$ hoch“.
**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 3]]) |
| --- | --- | --- |
| 1 | $\ln$ allein stellen | $\ln(x)+1=0$ → $\ln x=-1$ |
| 2 | $e$ hoch | $x=e^{-1}$ |
| 3 | Definitionsbereich prüfen | $x=\frac1e>0$ ✓ |
| 4 | **Probe** | $\ln(e^{-1})+1=-1+1=0$ ✓ |

> [!tip] Nullstelle von $\ln(\ldots)$
> $\ln(\text{Term})=0$ ⇔ $\text{Term}=1$: $\ln(2x+1)=0$ → $x=0$; $\ln(x^2)=0$ → $x=\pm1$.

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

## Siehe auch
- [[GR-02c Logarithmusgleichung]]
- [[GR-05b Umkehrfunktion von Exponentialfunktionen]]

## A4-Blatt
![[AN-02b Logarithmusgleichung lösen.pdf]]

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
