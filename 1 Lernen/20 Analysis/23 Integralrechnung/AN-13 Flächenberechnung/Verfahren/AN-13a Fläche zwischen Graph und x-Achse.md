---
typ: verfahren
id: AN-13a
titel: "Fläche zwischen Graph und x-Achse"
aliases: [AN-13a]
thema: "[[AN-13 Flächenberechnung]]"
braucht: ["[[AN-12a Bestimmtes Integral mit dem Hauptsatz]]", "[[AN-07c Nullstellen und Symmetrie]]"]
pdf: "[[AN-13a Fläche zwischen Graph und x-Achse.pdf]]"
tags: [verfahren/analysis]
---

# AN-13a Fläche zwischen Graph und x-Achse

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-13 Flächenberechnung]] · A4-Blatt: [[AN-13a Fläche zwischen Graph und x-Achse.pdf|PDF]]

**braucht:** [[AN-12a Bestimmtes Integral mit dem Hauptsatz]] · [[AN-07c Nullstellen und Symmetrie]]

![[graph-flaeche-achse.svg|300]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Nullstellen | $f(x)=0$ | Ausklammern, $pq$-Formel | Grenzen der Teilflächen |
> | Hauptsatz | $\int_a^bf\,dx=F(b)-F(a)$ | | siehe [[AN-12 Stammfunktionen und Hauptsatz]] |
> | Betrag | $\vert-4\vert=4$ | Flächen sind nie negativ | |
> | Differenzfunktion | $d(x)=f(x)-g(x)$ | Schnittstellen = Nullstellen von $d$ | Fläche zwischen Graphen |

> [!important] Fläche ≠ Integral ([[Aufgaben#Seite 10]])
> Integral = **Bilanz** (unter der Achse negativ). Fläche = **Summe der Beträge** der Teilintegrale zwischen den Nullstellen:
> $$A=\left\vert\int_{x_1}^{x_2}f\,dx\right\vert+\left\vert\int_{x_2}^{x_3}f\,dx\right\vert+\ldots$$
> Zwischen zwei Graphen: dasselbe mit $f-g$ und den **Schnittstellen**.

## 1 · Fläche zwischen Graph und $x$-Achse

**anwenden →** an den Nullstellen aufteilen, Beträge addieren.
**brauchen →** Nullstellen im Intervall.
**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 11]]) |
| --- | --- | --- |
| 1 | Nullstellen | $f(x)=x^3-6x^2+8x=x(x-2)(x-4)$: $0$, $2$, $4$ |
| 2 | Stammfunktion | $F(x)=\frac14x^4-2x^3+4x^2$ |
| 3 | Teilintegrale | $\int_0^2f\,dx=4$, $\int_2^4f\,dx=-4$ |
| 4 | Beträge addieren | $A=4+4=8$ |
| 5 | **Probe:** Bilanz | $4+(-4)=0=\int_0^4f\,dx$ ✓ |

> [!warning] Sonderfälle
> - Doppelte Nullstelle (Berührpunkt): **kein** Vorzeichenwechsel, nicht aufteilen ($\frac1{50}x(x-10)^2\ge0$ auf $[0;10]$ → $A_1=\frac{50}3$).
> - Symmetrie nutzen: punktsymmetrischer Graph auf $[-a;a]$ → Bilanz $0$, Fläche $=2\cdot$ halbe Fläche.
> - Intervallgrenzen vorgegeben: zusätzlich Nullstellen **innerhalb** des Intervalls suchen.

> [!warning] Aufpassen
> ❌ Einfach von der ersten bis zur letzten Nullstelle integriert
> ✅ An jeder Nullstelle mit Vorzeichenwechsel aufteilen
>
> ❌ Negative Fläche angegeben
> ✅ Beträge
>
> ❌ Bei zwei Graphen die Schnittstellen vergessen und von $0$ an integriert
> ✅ Grenzen = Schnittstellen (falls nicht anders vorgegeben)

## Weiter mit
- [[AN-13b Fläche zwischen zwei Graphen]]
- [[AN-16a Parameter in der Funktion]]

## A4-Blatt
![[AN-13a Fläche zwischen Graph und x-Achse.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Aufgaben#Seite 10\|Aufgaben S. 10]] | [[Aufgaben.pdf#page=10\|Seite 10 ansehen]] |
| [[Merkteil#Seite 11\|Merkteil S. 11]] | [[Merkteil.pdf#page=11\|Seite 11 ansehen]] |
<!-- quellen:end -->
