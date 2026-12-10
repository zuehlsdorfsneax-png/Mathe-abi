---
typ: lösungen
id: AG-08
thema: "[[AG-08 Skalarprodukt und Orthogonalität]]"
uebungsblatt: "[[AG-08 Skalarprodukt und Orthogonalität – Übung]]"
geprueft: true
stand: 2026-12-10
---

# AG-08 Skalarprodukt und Orthogonalität – Lösungen

Zu: [[AG-08 Skalarprodukt und Orthogonalität – Übung]]

> [!warning] Erst selbst rechnen
> Jede Lösung ist eingeklappt und wurde mit Python (sympy) nachgerechnet. Zum Prüfen aufklappen.

## Aufgabe 1

> [!success]- Lösung Aufgabe 1
> a) $4-4+0=0$ → **orthogonal**
> b) $2+2+6=10\neq0$ → **nicht orthogonal**

## Aufgabe 2

> [!success]- Lösung Aufgabe 2
> $2b_1-4-4=0$ → $b_1=4$

## Aufgabe 3

> [!success]- Lösung Aufgabe 3
> $\vec u\cdot\vec v=7-4-3=0$ → orthogonal
> Schnitt: $-2+7r=s$, $-2r=4+2s$, $3+3r=1-s$ → aus Zeile 1 und 3: $r=0$, $s=-2$; Zeile 2: $0=4-4$ ✓
> Schnittpunkt $(-2\vert0\vert3)$ → **senkrecht schneidend**

## Aufgabe 4

> [!success]- Lösung Aufgabe 4
> $\begin{pmatrix}2\cdot0-3\cdot1\\3\cdot2-1\cdot0\\1\cdot1-2\cdot2\end{pmatrix}=\begin{pmatrix}-3\\6\\-3\end{pmatrix}$ → $\begin{pmatrix}1\\-2\\1\end{pmatrix}$
> Probe: $1-4+3=0$ ✓, $2-2+0=0$ ✓

## Aufgabe 5

> [!success]- Lösung Aufgabe 5
> $\overrightarrow{AB}=\begin{pmatrix}2\\1\\2\end{pmatrix}$, $\overrightarrow{AC}=\begin{pmatrix}-1\\2\\0\end{pmatrix}$: $-2+2+0=0$ → **rechter Winkel bei $A$**

## Aufgabe 6

> [!success]- Lösung Aufgabe 6
> $\overrightarrow{FP}=\begin{pmatrix}2-r\\-r\\1\end{pmatrix}$, $\cdot\begin{pmatrix}1\\1\\0\end{pmatrix}=2-2r=0$ → $r=1$, $F(1\vert1\vert0)$
> $h:\vec x=\begin{pmatrix}2\\0\\1\end{pmatrix}+t\begin{pmatrix}-1\\1\\-1\end{pmatrix}$; Probe: $-1+1+0=0$ ✓

## Aufgabe 7

> [!success]- Lösung Aufgabe 7
> - $g$: $\begin{pmatrix}4\\-2\\4\end{pmatrix}=2\vec n$ → **$g\perp E$**
> - $h$: $\vec n\cdot\begin{pmatrix}1\\2\\0\end{pmatrix}=2-2+0=0$ → $h$ parallel zu $E$ (oder in $E$); $O$ in $E$: $0\neq3$ → **echt parallel**

## Aufgabe 8

> [!success]- Lösung Aufgabe 8
> $a+2a+3(a-1)=6a-3=0$ → $a=\frac12$

## Aufgabe 9

> [!success]- Lösung Aufgabe 9
> $\vec a+\vec b=\begin{pmatrix}3\\2\\3\end{pmatrix}$, $\vec a-\vec b=\begin{pmatrix}-1\\2\\1\end{pmatrix}$: $-3+4+3=4$; $\vert\vec a\vert^2-\vert\vec b\vert^2=9-5=4$ ✓
> Raute: $\vert\vec a\vert=\vert\vec b\vert$ → Skalarprodukt der Diagonalen $\vec a+\vec b$ und $\vec a-\vec b$ ist 0 → **Diagonalen stehen senkrecht**.
