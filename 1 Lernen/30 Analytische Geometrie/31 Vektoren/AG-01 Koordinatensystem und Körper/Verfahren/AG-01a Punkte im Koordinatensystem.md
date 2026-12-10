---
typ: verfahren
id: AG-01a
titel: "Punkte im Koordinatensystem"
aliases: [AG-01a]
thema: "[[AG-01 Koordinatensystem und Körper]]"
braucht: []
pdf: "[[AG-01a Punkte im Koordinatensystem.pdf]]"
tags: [verfahren/geometrie]
---

# AG-01a Punkte im Koordinatensystem

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-01 Koordinatensystem und Körper]] · A4-Blatt: [[AG-01a Punkte im Koordinatensystem.pdf|PDF]]

![[Merk-s4-1.png|300]]
*Merkheft S. 4*

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Punkt im Raum | $P(x_1\vert x_2\vert x_3)$ | 3 Zahlen: nach vorne, nach rechts, nach oben | $P(3\vert2\vert1)$ |
> | Verbindungsvektor | $P(1\vert2\vert3)$, $Q(4\vert4\vert4)$ | „Ende minus Anfang“ | $\overrightarrow{PQ}=\begin{pmatrix}3\\2\\1\end{pmatrix}$ |
> | Länge eines Vektors | $\begin{pmatrix}3\\2\\1\end{pmatrix}$ | Wurzel aus Summe der Quadrate | $\sqrt{9+4+1}=\sqrt{14}\approx3{,}74$ |
> 
> Achsen: $x_1$ schräg nach vorne, $x_2$ nach rechts, $x_3$ nach oben. Negative $x_1$-Achse gestrichelt.

## 1 · Punkt einzeichnen

**anwenden →** „Treppe“ vom Ursprung aus: erst $x_1$, dann $x_2$, dann $x_3$.
**brauchen →** Koordinatensystem; auf der $x_1$-Achse ist 1 Einheit kürzer gezeichnet (schräg).
**machen ↓**

| # | Schritt | Beispiel ([[Merk#Seite 4]]) |
| --- | --- | --- |
| 1 | Auf der $x_1$-Achse $x_1$ Einheiten nach vorne | 3 nach vorne |
| 2 | Parallel zur $x_2$-Achse $x_2$ Einheiten nach rechts | 2 nach rechts |
| 3 | Parallel zur $x_3$-Achse $x_3$ Einheiten nach oben | 1 nach oben → $P(3\vert2\vert1)$ |
| 4 | **Probe:** Hilfslinien bilden einen „Kasten“-Weg, Punkt am Ende | ✓ |

## 2 · Lage eines Punkts erkennen

**anwenden →** Schauen, welche Koordinaten $0$ sind.
**brauchen →** nur die Koordinaten.
**machen ↓**

| # | Schritt | Beispiel ([[Merk#Seite 5]]) |
| --- | --- | --- |
| 1 | Zwei Koordinaten sind 0 → Punkt liegt auf der Achse der dritten | $Q(3\vert0\vert0)$ → $x_1$-Achse |
| 2 | Eine Koordinate ist 0 → Punkt liegt in der Ebene der beiden anderen | $R(2\vert5\vert0)$ → $x_1x_2$-Ebene |
| 3 | Keine ist 0 → Punkt liegt „frei“ im Raum | $P(3\vert2\vert1)$ |
| 4 | **Probe:** Punkt einzeichnen, liegt er auf der Achse/Ebene? | ✓ |

> [!important] Achsen und Koordinatenebenen
> | liegt auf / in | Bedingung |
> | --- | --- |
> | $x_1$-Achse | $x_2=x_3=0$ |
> | $x_2$-Achse | $x_1=x_3=0$ |
> | $x_3$-Achse | $x_1=x_2=0$ |
> | $x_1x_2$-Ebene („Boden“) | $x_3=0$ |
> | $x_1x_3$-Ebene | $x_2=0$ |
> | $x_2x_3$-Ebene | $x_1=0$ |

> [!warning] Aufpassen
> ❌ Verbindungsvektor „Anfang minus Ende“: $\overrightarrow{PQ}=\vec P-\vec Q$
> ✅ „Ende minus Anfang“: $\overrightarrow{PQ}=\vec Q-\vec P$ (für die Länge egal, für Richtung und Mittelpunkt nicht)
>
> ❌ Beim Betrag negative Zahlen ohne Klammer quadriert: $-4^2=-16$
> ✅ $(-4)^2=16$
>
> ❌ Punkt mit $x_3=0$ „auf der $x_3$-Achse“
> ✅ $x_3=0$ heißt: liegt **im Boden** ($x_1x_2$-Ebene)

## Weiter mit
- [[AG-01b Abstand und Mittelpunkt]]
- [[AG-02a Rechnen mit Vektoren und Vektorkette]]

## A4-Blatt
![[AG-01a Punkte im Koordinatensystem.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Merk#Seite 4\|Merk S. 4]] | [[Merk.pdf#page=4\|Seite 4 ansehen]] |
| [[Merk#Seite 5\|Merk S. 5]] | [[Merk.pdf#page=5\|Seite 5 ansehen]] |
<!-- quellen:end -->
