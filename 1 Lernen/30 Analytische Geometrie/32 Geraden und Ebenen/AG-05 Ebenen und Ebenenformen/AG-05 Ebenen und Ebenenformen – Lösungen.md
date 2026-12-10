---
typ: lösungen
id: AG-05
thema: "[[AG-05 Ebenen und Ebenenformen]]"
uebungsblatt: "[[AG-05 Ebenen und Ebenenformen – Übung]]"
geprueft: true
stand: 2026-12-10
---

# AG-05 Ebenen und Ebenenformen – Lösungen

Zu: [[AG-05 Ebenen und Ebenenformen – Übung]]

> [!warning] Erst selbst rechnen
> Jede Lösung ist eingeklappt und wurde mit Python (sympy) nachgerechnet. Zum Prüfen aufklappen.

## Aufgabe 1

> [!success]- Lösung Aufgabe 1
> $\overrightarrow{AB}=\begin{pmatrix}2\\6\\-1\end{pmatrix}$, $\overrightarrow{AC}=\begin{pmatrix}-1\\9\\-9\end{pmatrix}$ (nicht kollinear)
> $E:\vec x=\begin{pmatrix}1\\-5\\1\end{pmatrix}+r\begin{pmatrix}2\\6\\-1\end{pmatrix}+s\begin{pmatrix}-1\\9\\-9\end{pmatrix}$

## Aufgabe 2

> [!success]- Lösung Aufgabe 2
> $\begin{pmatrix}1\cdot6-1\cdot5\\1\cdot4-1\cdot6\\1\cdot5-1\cdot4\end{pmatrix}=\begin{pmatrix}1\\-2\\1\end{pmatrix}$
> Probe: $1-2+1=0$ ✓, $4-10+6=0$ ✓

## Aufgabe 3

> [!success]- Lösung Aufgabe 3
> $E:\left[\vec x-\begin{pmatrix}2\\0\\1\end{pmatrix}\right]\cdot\begin{pmatrix}0\\3\\5\end{pmatrix}=0$
> $e=0+0+5=5$ → $E:3x_2+5x_3=5$

## Aufgabe 4

> [!success]- Lösung Aufgabe 4
> $S_1(6\vert0\vert0)$, $S_2(0\vert4\vert0)$, $S_3(0\vert0\vert2)$

## Aufgabe 5

> [!success]- Lösung Aufgabe 5
> $\overrightarrow{AB}=\begin{pmatrix}2\\1\\0\end{pmatrix}$, $\overrightarrow{AC}=\begin{pmatrix}0\\2\\3\end{pmatrix}$
> $\vec n=\begin{pmatrix}1\cdot3-0\cdot2\\0\cdot0-2\cdot3\\2\cdot2-1\cdot0\end{pmatrix}=\begin{pmatrix}3\\-6\\4\end{pmatrix}$, $e=3-0+8=11$
> $E:3x_1-6x_2+4x_3=11$; Probe $B$: $9-6+8=11$ ✓, $C$: $3-12+20=11$ ✓

## Aufgabe 6

> [!success]- Lösung Aufgabe 6
> Spurpunkte $S_1(6\vert0\vert0)$, $S_2(0\vert4\vert0)$, $S_3(0\vert0\vert2)$
> $E:\vec x=\begin{pmatrix}6\\0\\0\end{pmatrix}+r\begin{pmatrix}-6\\4\\0\end{pmatrix}+s\begin{pmatrix}-6\\0\\2\end{pmatrix}$
> Probe: $\vec n\cdot\begin{pmatrix}-6\\4\\0\end{pmatrix}=-12+12=0$ ✓, $\vec n\cdot\begin{pmatrix}-6\\0\\2\end{pmatrix}=-12+12=0$ ✓

## Aufgabe 7

> [!success]- Lösung Aufgabe 7
> $\vec n=\begin{pmatrix}2\\6\\-1\end{pmatrix}\times\begin{pmatrix}-1\\9\\-9\end{pmatrix}=\begin{pmatrix}-54+9\\1+18\\18+6\end{pmatrix}=\begin{pmatrix}-45\\19\\24\end{pmatrix}$
> $e=-45-95+24=-116$ → $E:-45x_1+19x_2+24x_3=-116$
> $P$: $-45+38+72=65\neq-116$ → **$P\notin E$**

## Aufgabe 8

> [!success]- Lösung Aufgabe 8
> a) parallel zur $x_1x_2$-Ebene, Spurpunkt nur $(0\vert0\vert2)$
> b) parallel zur $x_3$-Achse (kein $x_3$), Spurpunkte $(4\vert0\vert0)$, $(0\vert4\vert0)$
> c) parallel zur $x_1$-Achse, Spurpunkte $(0\vert1\vert0)$, $(0\vert0\vert\frac13)$

## Aufgabe 9

> [!success]- Lösung Aufgabe 9
> a) Richtungsvektor = Normalenvektor: $2x_1-x_2+2x_3=2-2+6=6$
> b) Richtungen $\begin{pmatrix}2\\-1\\2\end{pmatrix}$ und $\overrightarrow{OQ}=\begin{pmatrix}1\\1\\1\end{pmatrix}$: $\vec n=\begin{pmatrix}-3\\0\\3\end{pmatrix}$ → $\begin{pmatrix}-1\\0\\1\end{pmatrix}$, $e=0$ → $E:-x_1+x_3=0$
> Probe: $Q$: $-1+1=0$ ✓, Richtung: $-2+2=0$ ✓
