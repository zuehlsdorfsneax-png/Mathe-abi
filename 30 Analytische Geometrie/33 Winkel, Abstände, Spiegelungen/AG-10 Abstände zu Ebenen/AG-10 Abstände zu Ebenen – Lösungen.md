---
typ: lösungen
id: AG-10
thema: "[[AG-10 Abstände zu Ebenen]]"
uebungsblatt: "[[AG-10 Abstände zu Ebenen – Übung]]"
geprueft: true
stand: 2026-12-10
---

# AG-10 Abstände zu Ebenen – Lösungen

Zu: [[AG-10 Abstände zu Ebenen – Übung]]

> [!warning] Erst selbst rechnen
> Jede Lösung ist eingeklappt und wurde mit Python (sympy) nachgerechnet. Zum Prüfen aufklappen.

## Aufgabe 1

> [!success]- Lösung Aufgabe 1
> $\vec n=\begin{pmatrix}1\\1\\0\end{pmatrix}$, $l:\vec x=\begin{pmatrix}1\\1\\1\end{pmatrix}+r\begin{pmatrix}1\\1\\0\end{pmatrix}$
> $1+r+1+r=1$ → $r=-\frac12$, $F(0{,}5\vert0{,}5\vert1)$
> $d=\left\vert\begin{pmatrix}-0{,}5\\-0{,}5\\0\end{pmatrix}\right\vert=\frac{1}{\sqrt2}\approx0{,}707$

## Aufgabe 2

> [!success]- Lösung Aufgabe 2
> $\vert\vec n\vert=3$; $d=\frac{\vert4+2-4-4\vert}{3}=\frac23$

## Aufgabe 3

> [!success]- Lösung Aufgabe 3
> $\vec n=\vec u\times\vec v=\begin{pmatrix}0\\0\\-1\end{pmatrix}$ → $E:x_3=-1$
> $A$ hat $x_3=-1$ → $A$ liegt in $E$, $d=0$.

## Aufgabe 4

> [!success]- Lösung Aufgabe 4
> $E:2x_1+x_2-3x_3=5$; $l:\vec x=\begin{pmatrix}1\\-1\\2\end{pmatrix}+r\begin{pmatrix}2\\1\\-3\end{pmatrix}$
> $2(1+2r)+(-1+r)-3(2-3r)=5$ → $14r-5=5$ → $r=\frac57$
> $F\left(\frac{17}7\middle\vert-\frac27\middle\vert-\frac17\right)$, $d=\frac57\sqrt{14}=\frac{10}{\sqrt{14}}\approx2{,}67$

## Aufgabe 5

> [!success]- Lösung Aufgabe 5
> $\vec n=\begin{pmatrix}4\\-1\\0\end{pmatrix}$, $E:4x_1-x_2=4$
> $4(3{,}5+4t)-(1{,}5-t)=4$ → $17t=-8{,}5$ → $t=-\frac12$, $F(1{,}5\vert2\vert1)$
> $d=\frac12\sqrt{17}\approx2{,}06$

## Aufgabe 6

> [!success]- Lösung Aufgabe 6
> $\vec n=\vec u\times\vec v=\begin{pmatrix}-3\\-1\\2\end{pmatrix}$, $-9-5-4=-18$ → $E:-3x_1-x_2+2x_3=-18$
> $l:\vec x=\begin{pmatrix}5\\2\\-7\end{pmatrix}+t\begin{pmatrix}-3\\-1\\2\end{pmatrix}$: $-3(5-3t)-(2-t)+2(-7+2t)=-18$ → $14t-31=-18$ → $t=\frac{13}{14}$
> $F\left(\frac{31}{14}\middle\vert\frac{15}{14}\middle\vert-\frac{36}{7}\right)$, $d=\frac{13}{14}\sqrt{14}=\frac{13}{\sqrt{14}}\approx3{,}47$

## Aufgabe 7

> [!success]- Lösung Aufgabe 7
> $\vec n\cdot\vec u=2+0-2=0$ → parallel (oder in $E$)
> Stützpunkt: $d=\frac{\vert2+0-10-4\vert}{3}=4$ (≠ 0, also echt parallel)

## Aufgabe 8

> [!success]- Lösung Aufgabe 8
> $\frac{\vert-2t-4\vert}{3}=3$ → $-2t-4=9$ oder $-2t-4=-9$
> $t=-6{,}5$ oder $t=2{,}5$: $P_1(0\vert0\vert-6{,}5)$, $P_2(0\vert0\vert2{,}5)$

## Aufgabe 9

> [!success]- Lösung Aufgabe 9
> $h=\frac{\vert4+10+12-6\vert}{3}=\frac{20}3$
> Lot: $\begin{pmatrix}4\\5\\6\end{pmatrix}+t\begin{pmatrix}1\\2\\2\end{pmatrix}$, einsetzen: $26+9t=6$ → $t=-\frac{20}9$
> $F\left(\frac{16}9\middle\vert\frac59\middle\vert\frac{14}9\right)$; Probe $d=\frac{20}9\cdot3=\frac{20}3$ ✓
