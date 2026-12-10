---
typ: lösungen
id: AG-07
thema: "[[AG-07 Geraden- und Ebenenscharen]]"
uebungsblatt: "[[AG-07 Geraden- und Ebenenscharen – Übung]]"
geprueft: true
stand: 2026-12-10
---

# AG-07 Geraden- und Ebenenscharen – Lösungen

Zu: [[AG-07 Geraden- und Ebenenscharen – Übung]]

> [!warning] Erst selbst rechnen
> Jede Lösung ist eingeklappt und wurde mit Python (sympy) nachgerechnet. Zum Prüfen aufklappen.

## Aufgabe 1

> [!success]- Lösung Aufgabe 1
> $3a-2a+1=5$ → $a=4$

## Aufgabe 2

> [!success]- Lösung Aufgabe 2
> $\vec n\cdot\vec w=a+1-2=a-1=0$ → $a=1$
> Stützpunkt: $1+0-0=1\neq4$ → $g_1$ ist echt parallel, liegt nicht in $E$.

## Aufgabe 3

> [!success]- Lösung Aufgabe 3
> $\begin{pmatrix}1\\a\\1\end{pmatrix}=k\begin{pmatrix}2\\4\\2\end{pmatrix}$: $k=\frac12$, $a=4k=2$

## Aufgabe 4

> [!success]- Lösung Aufgabe 4
> $\vec n=\vec u\times\vec v=\begin{pmatrix}6\\-2\\2\end{pmatrix}$, $E:3x_1-x_2+x_3=5$
> $\vec n\cdot\vec w=3(4-a)-(1-3a)+(-10-a^2)=1-a^2$ → $a=\pm1$
> Stützpunkt: $18-9+(a-5)=4+a$
> - $a=1$: $5=5$ → ② $g_1$ liegt in $E$
> - $a=-1$: $3\neq5$ → ③ $g_{-1}\parallel E$
> - sonst ① Schnitt bei $t=\frac{1}{a+1}$

## Aufgabe 5

> [!success]- Lösung Aufgabe 5
> $a=0$: $t=1$, $S=\begin{pmatrix}6\\9\\-5\end{pmatrix}+\begin{pmatrix}4\\1\\-10\end{pmatrix}=(10\vert10\vert-15)$; Probe $30-10-15=5$ ✓
> $a=2$: $t=\frac13$, $S=\begin{pmatrix}6\\9\\-3\end{pmatrix}+\frac13\begin{pmatrix}2\\-5\\-14\end{pmatrix}=\left(\frac{20}{3}\middle\vert\frac{22}{3}\middle\vert-\frac{23}{3}\right)$; Probe $20-\frac{22}3-\frac{23}3=5$ ✓

## Aufgabe 6

> [!success]- Lösung Aufgabe 6
> a) $a+1+1=2$ → $a=0$
> b) $\vec n_a\cdot\vec u=a+1-2=0$ → $a=1$; Ursprung: $0\neq2$ → $g$ liegt nicht in $E_1$, echt parallel.

## Aufgabe 7

> [!success]- Lösung Aufgabe 7
> Gleichsetzen: $1+ta=3+s$, $2+t=3$, $t=1+s$
> 2. Zeile: $t=1$; 3. Zeile: $s=0$; 1. Zeile: $1+a=3$ → $a=2$
> $S(3\vert3\vert1)$

## Aufgabe 8

> [!success]- Lösung Aufgabe 8
> a) $\vec n\cdot\vec w=3-1+a=a+2=0$ → $a=-2$; Stützpunkt $(1\vert-2\vert2)$: $3+2+2=7\neq5$ → parallel.
> b) Einsetzen: $3(1+t)-(a+t)+(2+at)=5$ → $t(a+2)=a$ → $t=\frac{a}{a+2}$ ($a\neq-2$)
> $x_3=2+at=2+\frac{a^2}{a+2}=0$ → $a^2+2a+4=0$, Diskriminante $4-16<0$ → keine Lösung.
