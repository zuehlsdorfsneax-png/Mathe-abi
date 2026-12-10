---
typ: lösungen
id: AG-11
thema: "[[AG-11 Abstände zu Geraden]]"
uebungsblatt: "[[AG-11 Abstände zu Geraden – Übung]]"
geprueft: true
stand: 2026-12-10
---

# AG-11 Abstände zu Geraden – Lösungen

Zu: [[AG-11 Abstände zu Geraden – Übung]]

> [!warning] Erst selbst rechnen
> Jede Lösung ist eingeklappt und wurde mit Python (sympy) nachgerechnet. Zum Prüfen aufklappen.

## Aufgabe 1

> [!success]- Lösung Aufgabe 1
> $x_1$-Achse: $\vec x=t\begin{pmatrix}1\\0\\0\end{pmatrix}$; $\overrightarrow{PX}=\begin{pmatrix}t-1\\-2\\-3\end{pmatrix}$, $\cdot\vec u$: $t-1=0$ → $t=1$
> $F(1\vert0\vert0)$, $d=\sqrt{0+4+9}=\sqrt{13}\approx3{,}61$

## Aufgabe 2

> [!success]- Lösung Aufgabe 2
> $\overrightarrow{AP}=\begin{pmatrix}13+9t\\20+2t\\6-6t\end{pmatrix}$; $\cdot\vec u$: $121+121t=0$ → $t=-1$
> $\overrightarrow{AP}=\begin{pmatrix}4\\18\\12\end{pmatrix}$, $d=22$; $F(-13\vert1\vert14)$

## Aufgabe 3

> [!success]- Lösung Aufgabe 3
> $x_3$-Achse: $\vec x=t\begin{pmatrix}0\\0\\1\end{pmatrix}$; $\overrightarrow{PX}\cdot\vec u=t-0=0$ → $t=0$, $F(0\vert0\vert0)$
> $d=\sqrt{9+16}=5$

## Aufgabe 4

> [!success]- Lösung Aufgabe 4
> $\overrightarrow{AP}=\begin{pmatrix}-3+t\\3+2t\\-6+2t\end{pmatrix}$; $\cdot\vec u$: $-3+t+6+4t-12+4t=9t-9=0$ → $t=1$
> $F(2\vert3\vert2)$, $\overrightarrow{AF}=\begin{pmatrix}-2\\5\\-4\end{pmatrix}$, $d=\sqrt{45}=3\sqrt5\approx6{,}71$

## Aufgabe 5

> [!success]- Lösung Aufgabe 5
> $H:9x_1+2x_2-6x_3=-199$; $g$ einsetzen: $121t-78=-199$ → $t=-1$, $F(-13\vert1\vert14)$, $d=22$ ✓

## Aufgabe 6

> [!success]- Lösung Aufgabe 6
> $\begin{pmatrix}2\\4\\4\end{pmatrix}=2\begin{pmatrix}1\\2\\2\end{pmatrix}$ → parallel; $(3\vert3\vert0)$ auf $g$? $t=3$ und $t=1{,}5$ → nein, echt parallel.
> Abstand von $Q(3\vert3\vert0)$ zu $g$: $\overrightarrow{QP}=\begin{pmatrix}t-3\\2t-3\\2t\end{pmatrix}$, $\cdot\vec u$: $9t-9=0$ → $t=1$
> $F(1\vert2\vert2)$, $\overrightarrow{QF}=\begin{pmatrix}-2\\-1\\2\end{pmatrix}$, $d=3$

## Aufgabe 7

> [!success]- Lösung Aufgabe 7
> $AB:\vec x=\begin{pmatrix}2\\0\\3\end{pmatrix}+t\begin{pmatrix}9\\-12\\6\end{pmatrix}$; $\overrightarrow{CP}=\begin{pmatrix}3+9t\\6-12t\\-7+6t\end{pmatrix}$
> $\cdot\vec u$: $27+81t-72+144t-42+36t=261t-87=0$ → $t=\frac13$, $F(5\vert-4\vert5)$
> $h_c=\left\vert\begin{pmatrix}6\\2\\-5\end{pmatrix}\right\vert=\sqrt{65}\approx8{,}06$
> $\vert\overrightarrow{AB}\vert=\sqrt{261}=3\sqrt{29}$, $A_\triangle=\frac12\cdot3\sqrt{29}\cdot\sqrt{65}\approx65{,}1$

## Aufgabe 8

> [!success]- Lösung Aufgabe 8
> Nicht parallel (Richtungen keine Vielfachen). Gleichsetzen: $1+t=0$, $2+t=s$, $0=3+s$ → $t=-1$, $s=1$ und $s=-3$: Widerspruch → windschief.
> $\vec n=\vec u\times\vec v=\begin{pmatrix}1\\-1\\1\end{pmatrix}$, $d=\frac{\vert(-1)\cdot1+(-2)(-1)+3\cdot1\vert}{\sqrt3}=\frac{4}{\sqrt3}\approx2{,}31$
