---
typ: lösungen
id: AG-01
thema: "[[AG-01 Koordinatensystem und Körper]]"
uebungsblatt: "[[AG-01 Koordinatensystem und Körper – Übung]]"
geprueft: true
stand: 2026-12-10
---

# AG-01 Koordinatensystem und Körper – Lösungen

Zu: [[AG-01 Koordinatensystem und Körper – Übung]]

> [!warning] Erst selbst rechnen
> Jede Lösung ist eingeklappt und wurde mit Python (sympy) nachgerechnet. Zum Prüfen aufklappen.

## Aufgabe 1

> [!success]- Lösung Aufgabe 1
> - $A$: $x_1$-Achse
> - $B$: $x_3$-Achse
> - $C$: $x_1x_2$-Ebene ($x_3=0$)
> - $D$: $x_2x_3$-Ebene ($x_1=0$)
> - $E$: frei im Raum

## Aufgabe 2

> [!success]- Lösung Aufgabe 2
> $\overrightarrow{PQ}=\begin{pmatrix}2\\4\\-4\end{pmatrix}$, $\vert\overrightarrow{PQ}\vert=\sqrt{4+16+16}=\sqrt{36}=6$
>
> **Ergebnis:** $\overline{PQ}=6$

## Aufgabe 3

> [!success]- Lösung Aufgabe 3
> $M=\vec A+\frac12\overrightarrow{AB}=\begin{pmatrix}-1\\0\\1\end{pmatrix}+\begin{pmatrix}2\\4\\-2\end{pmatrix}$
>
> **Ergebnis:** $M(1\vert4\vert-1)$

## Aufgabe 4

> [!success]- Lösung Aufgabe 4
> a) $A(0\vert0\vert0)$, $B(4\vert0\vert0)$, $C(4\vert4\vert0)$, $D(0\vert4\vert0)$, $E(0\vert0\vert4)$, $F(4\vert0\vert4)$, $G(4\vert4\vert4)$, $H(0\vert4\vert4)$
> b) $\vert\overrightarrow{AG}\vert=\sqrt{16+16+16}=\sqrt{48}=4\sqrt3\approx6{,}93$

## Aufgabe 5

> [!success]- Lösung Aufgabe 5
> a) $\overrightarrow{AB}=\begin{pmatrix}4\\8\\-4\end{pmatrix}$: $\sqrt{96}\approx9{,}80$; $\overrightarrow{BC}=\begin{pmatrix}-8\\-2\\8\end{pmatrix}$: $\sqrt{132}\approx11{,}49$; $\overrightarrow{AC}=\begin{pmatrix}-4\\6\\4\end{pmatrix}$: $\sqrt{68}\approx8{,}25$ → alle verschieden, **nicht gleichschenklig**.
> b) $M_c=(1\vert4\vert-1)$, $M_a=\vec B+\frac12\overrightarrow{BC}=(-1\vert7\vert1)$, $M_b=\vec A+\frac12\overrightarrow{AC}=(-3\vert3\vert3)$

## Aufgabe 6

> [!success]- Lösung Aufgabe 6
> Punkt auf der $x_2$-Achse: $X(0\vert y\vert0)$. $\overrightarrow{PX}=\begin{pmatrix}-3\\y-1\\0\end{pmatrix}$
> $9+(y-1)^2=25$ → $(y-1)^2=16$ → $y-1=\pm4$ → $y=5$ oder $y=-3$
>
> **Ergebnis:** $X_1(0\vert5\vert0)$, $X_2(0\vert-3\vert0)$

## Aufgabe 7

> [!success]- Lösung Aufgabe 7
> a) $\overrightarrow{BS}=\begin{pmatrix}-2\\2\\5\end{pmatrix}$, $\sqrt{4+4+25}=\sqrt{33}\approx5{,}74$
> b) Grundfläche im Boden, Spitze bei $x_3=5$ → $h=5$; $G=4\cdot4=16$; $V=\frac13\cdot16\cdot5=\frac{80}3\approx26{,}67$

## Aufgabe 8

> [!success]- Lösung Aufgabe 8
> $\overrightarrow{BC}=\begin{pmatrix}1\\3\\2\end{pmatrix}$ → $\vec D=\begin{pmatrix}1\\2\\0\end{pmatrix}+\begin{pmatrix}1\\3\\2\end{pmatrix}=(2\vert5\vert2)$
> Probe: $\overrightarrow{AB}=\begin{pmatrix}3\\1\\1\end{pmatrix}$, $\overrightarrow{DC}=\begin{pmatrix}3\\1\\1\end{pmatrix}$ ✓

## Aufgabe 9

> [!success]- Lösung Aufgabe 9
> Verhältnis $1:3$ → $T$ liegt nach $\frac14$ der Strecke.
> $\overrightarrow{AB}=\begin{pmatrix}8\\4\\-4\end{pmatrix}$, $\vec T=\vec A+\frac14\overrightarrow{AB}=\begin{pmatrix}1\\1\\1\end{pmatrix}+\begin{pmatrix}2\\1\\-1\end{pmatrix}$
>
> **Ergebnis:** $T(3\vert2\vert0)$
