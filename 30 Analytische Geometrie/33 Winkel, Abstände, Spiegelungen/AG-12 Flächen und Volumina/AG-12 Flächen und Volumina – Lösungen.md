---
typ: lösungen
id: AG-12
thema: "[[AG-12 Flächen und Volumina]]"
uebungsblatt: "[[AG-12 Flächen und Volumina – Übung]]"
geprueft: true
stand: 2026-12-10
---

# AG-12 Flächen und Volumina – Lösungen

Zu: [[AG-12 Flächen und Volumina – Übung]]

> [!warning] Erst selbst rechnen
> Jede Lösung ist eingeklappt und wurde mit Python (sympy) nachgerechnet. Zum Prüfen aufklappen.

## Aufgabe 1

> [!success]- Lösung Aufgabe 1
> $\begin{pmatrix}6-5\\4-6\\5-4\end{pmatrix}=\begin{pmatrix}1\\-2\\1\end{pmatrix}$, umgekehrt $\begin{pmatrix}-1\\2\\-1\end{pmatrix}$
> Probe: $1-2+1=0$, $4-10+6=0$ ✓

## Aufgabe 2

> [!success]- Lösung Aufgabe 2
> $\begin{pmatrix}2-2\\2-2\\2-2\end{pmatrix}=\vec 0$: die Vektoren sind kollinear.

## Aufgabe 3

> [!success]- Lösung Aufgabe 3
> $\overrightarrow{AB}\times\overrightarrow{AC}=\begin{pmatrix}-1\\2\\0\end{pmatrix}\times\begin{pmatrix}-1\\0\\3\end{pmatrix}=\begin{pmatrix}6\\3\\2\end{pmatrix}$, Länge $7$ → $A=3{,}5$

## Aufgabe 4

> [!success]- Lösung Aufgabe 4
> Immer $\overrightarrow{AB}=\overrightarrow{DC}=\begin{pmatrix}4\\8\\8\end{pmatrix}$ → Parallelogramm, $\vert\overrightarrow{AB}\vert=12$.
> a) $\overrightarrow{AD}=\begin{pmatrix}8\\-8\\4\end{pmatrix}$, $\vert\overrightarrow{AD}\vert=12$, $\overrightarrow{AB}\cdot\overrightarrow{AD}=0$ → **Quadrat**, $A=144$
> b) $\overrightarrow{AD}=\begin{pmatrix}4\\-6\\4\end{pmatrix}$, $\vert\overrightarrow{AD}\vert=2\sqrt{17}$, Skalarprodukt $0$ → **Rechteck**, $A=12\cdot2\sqrt{17}=24\sqrt{17}\approx98{,}95$
> c) $\overrightarrow{AD}=\begin{pmatrix}0\\0\\12\end{pmatrix}$, Länge $12$, Skalarprodukt $96\neq0$ → **Raute**, $A=\left\vert\overrightarrow{AB}\times\overrightarrow{AD}\right\vert=\left\vert\begin{pmatrix}96\\-48\\0\end{pmatrix}\right\vert=48\sqrt5\approx107{,}3$

## Aufgabe 5

> [!success]- Lösung Aufgabe 5
> $\vec a\times\vec b=\begin{pmatrix}2-12\\3+4\\8+1\end{pmatrix}=\begin{pmatrix}-10\\7\\9\end{pmatrix}$ (nicht kürzbar)
> Probe: $-20-7+27=0$, $-10+28-18=0$ ✓

## Aufgabe 6

> [!success]- Lösung Aufgabe 6
> $\overrightarrow{AB}\times\overrightarrow{AC}=\begin{pmatrix}9\\-12\\6\end{pmatrix}\times\begin{pmatrix}-3\\-6\\7\end{pmatrix}=\begin{pmatrix}-48\\-81\\-90\end{pmatrix}$
> Länge $\sqrt{16965}=3\sqrt{1885}$ → $A=\frac32\sqrt{1885}\approx65{,}1$ ✓ (gleich wie mit Höhe)

## Aufgabe 7

> [!success]- Lösung Aufgabe 7
> $G=4\cdot4=16$, Grundfläche liegt in $x_3=0$ → $h=6$
> $V=\frac13\cdot16\cdot6=32$

## Aufgabe 8

> [!success]- Lösung Aufgabe 8
> $E_{ABC}:6x_1+3x_2+2x_3=6$, $h=d(O,E)=\frac{6}{7}$
> $V=\frac13\cdot3{,}5\cdot\frac67=1$
> Spat: $\frac16\left\vert\begin{pmatrix}6\\3\\2\end{pmatrix}\cdot\overrightarrow{AO}\right\vert=\frac16\vert-6\vert=1$ ✓
