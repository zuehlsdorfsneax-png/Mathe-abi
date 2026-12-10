---
typ: verfahren
id: AN-13b
titel: "Fläche zwischen zwei Graphen"
aliases: [AN-13b]
thema: "[[AN-13 Flächenberechnung]]"
braucht: ["[[AN-13a Fläche zwischen Graph und x-Achse]]"]
pdf: "[[AN-13b Fläche zwischen zwei Graphen.pdf]]"
tags: [verfahren/analysis]
---

# AN-13b Fläche zwischen zwei Graphen

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-13 Flächenberechnung]] · A4-Blatt: [[AN-13b Fläche zwischen zwei Graphen.pdf|PDF]]

**braucht:** [[AN-13a Fläche zwischen Graph und x-Achse]]

![[graph-zwei-graphen.svg|300]]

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

## 1 · Fläche zwischen zwei Graphen

**anwenden →** $\int(f-g)\,dx$ zwischen den Schnittstellen.
**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 5]], ohne Hilfsmittel) |
| --- | --- | --- |
| 1 | Gleichsetzen → Schnittstellen | $\frac13x^2=3$ → $x=\pm3$ |
| 2 | Wer liegt oben? (Testwert) | $x=0$: $g(0)=3>f(0)=0$ → $g$ oben |
| 3 | Differenz | $d(x)=3-\frac13x^2$ |
| 4 | Integrieren | $\left[3x-\frac19x^3\right]_{-3}^{3}=6-(-6)=12$ |
| 5 | **Probe:** Formel $A=\frac23\cdot b\cdot h$ | $\frac23\cdot6\cdot3=12$ ✓ |

> [!tip] Mehr als zwei Schnittstellen ([[Aufgaben#Seite 2]])
> $f(x)=\frac1{50}x^3-\frac25x^2+2x$, $g(x)=-\frac1{10}x^2+x$: Schnittstellen $0$, $5$, $10$.
> $\int_0^5(f-g)\,dx=\frac{25}8$, $\int_5^{10}(f-g)\,dx=-\frac{25}8$ → $A=\frac{25}4=6{,}25$.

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

## Siehe auch
- [[AN-15a Volumen eines Rotationskörpers]]

## A4-Blatt
![[AN-13b Fläche zwischen zwei Graphen.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Aufgaben#Seite 2\|Aufgaben S. 2]] | [[Aufgaben.pdf#page=2\|Seite 2 ansehen]] |
| [[Aufgaben#Seite 5\|Aufgaben S. 5]] | [[Aufgaben.pdf#page=5\|Seite 5 ansehen]] |
| [[Aufgaben#Seite 10\|Aufgaben S. 10]] | [[Aufgaben.pdf#page=10\|Seite 10 ansehen]] |
<!-- quellen:end -->
