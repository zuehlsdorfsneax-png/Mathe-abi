---
typ: lernblatt
id: AN-15
thema: "[[AN-15 Rotationskörper]]"
quellen:
  - "[[Merkteil#Seite 3]]"
  - "[[Aufgaben#Seite 3]]"
stand: 2026-12-10
---

# AN-15 Rotationskörper – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-15 Rotationskörper]] · Übung: [[AN-15 Rotationskörper – Übung]] · Karten: [[AN-15 Rotationskörper – Karteikarten]]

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
> Idee: Der Körper besteht aus dünnen Scheiben mit Radius $f(x)$, Fläche $\pi f(x)^2$ *(Ergänzung)*.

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

## 2 · Körper mit $e$-Funktion

**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 3]]) |
| --- | --- | --- |
| 1 | Quadrieren | $f(x)=e^x$ auf $[0;1]$: $f^2=e^{2x}$ |
| 2 | Stammfunktion | $\frac12e^{2x}$ |
| 3 | Einsetzen | $\frac12e^2-\frac12$ |
| 4 | Mal $\pi$ | $V=\pi\left(\frac12e^2-\frac12\right)\approx3{,}19\pi\approx10{,}04$ |
| 5 | **Probe:** Einheit | Länge³ ✓ |

```mermaid
flowchart LR
  A["f und Grenzen a, b"] --> B["f(x)² vereinfachen"]
  B --> C["Stammfunktion"]
  C --> D["F(b) − F(a)"]
  D --> E["mal π"]
```

> [!warning] Sonderfälle
> - **Erst quadrieren, dann integrieren**: $\left(\int f\,dx\right)^2$ ist falsch.
> - Kegel *(Ergänzung)*: $f(x)=\frac rh x$ auf $[0;h]$ → $V=\frac13\pi r^2h$ (gute Probe).
> - Kugel *(Ergänzung)*: $f(x)=\sqrt{r^2-x^2}$ auf $[-r;r]$ → $V=\frac43\pi r^3$.
> - Hohlkörper (Fläche zwischen zwei Graphen) *(Ergänzung)*: $V=\pi\int(f^2-g^2)\,dx$, **nicht** $\pi\int(f-g)^2\,dx$.

## Bild dazu
Die Fläche unter $f(x)=\sqrt{x+1}$ auf $[-1;2]$ (grün) und ihr Spiegelbild: Bei der Drehung um die $x$-Achse entsteht ein Körper wie ein liegender Kelch.

```desmos-graph
left=-1.5; right=2.5; top=2.2; bottom=-2.2;
---
y=\sqrt{x+1}|blue
y=-\sqrt{x+1}|blue|dashed
0<y<\sqrt{x+1}|green|-1<x<2
x=2|black|dashed
```

## Typische Fehler

> [!warning] Fehler
> ❌ $\pi$ vergessen
> ✅ $V=\pi\int\ldots$
>
> ❌ $(0{,}5x+1)^2=0{,}25x^2+1$
> ✅ Binomische Formel: $0{,}25x^2+x+1$
>
> ❌ $(e^x)^2=e^{x^2}$
> ✅ $(e^x)^2=e^{2x}$

## Selbsttest

> [!question]- Formel für das Rotationsvolumen um die $x$-Achse?
> $V=\pi\int_a^bf(x)^2\,dx$

> [!question]- $f(x)=x$ auf $[0;3]$. Welcher Körper, welches Volumen?
> Kegel, $V=\pi\int_0^3x^2\,dx=9\pi$

> [!question]- $\left(\sqrt{x}\right)^2$?
> $x$

## Bezug zu anderen Themen
- [[AN-12 Stammfunktionen und Hauptsatz]]: Stammfunktionen.
- [[AN-16 Parameter aus Fläche oder Volumen]]: Grenze aus Volumen bestimmen.
- [[AG-12 Flächen und Volumina]]: Volumen in der Geometrie.

## Quelle
- Aufzeichnungen: [[Merkteil#Seite 3]], [[Aufgaben#Seite 3]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
