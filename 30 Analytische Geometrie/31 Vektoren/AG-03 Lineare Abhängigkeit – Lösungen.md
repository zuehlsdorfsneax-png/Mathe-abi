---
typ: lösungen
id: AG-03
thema: "[[AG-03 Lineare Abhängigkeit]]"
uebungsblatt: "[[AG-03 Lineare Abhängigkeit – Übung]]"
geprueft: true
stand: 2026-12-10
---

# AG-03 Lineare Abhängigkeit – Lösungen

Zu: [[AG-03 Lineare Abhängigkeit – Übung]]

> [!warning] Erst selbst rechnen
> Jede Lösung ist eingeklappt und wurde mit Python (sympy) nachgerechnet. Zum Prüfen aufklappen.

## Aufgabe 1

> [!success]- Lösung Aufgabe 1
> a) $r=\frac12$ in jeder Zeile → **kollinear**
> b) $2=-4r\Rightarrow r=-\frac12$; $-1=2r\Rightarrow r=-\frac12$; $4=-7r\Rightarrow r=-\frac47$ → **nicht kollinear**

## Aufgabe 2

> [!success]- Lösung Aufgabe 2
> Zeile 1: $2=-1\cdot r$ → $r=-2$; Zeile 3: $6=-3\cdot(-2)$ ✓; Zeile 2: $a=3\cdot(-2)=-6$
>
> **Ergebnis:** $a=-6$

## Aufgabe 3

> [!success]- Lösung Aufgabe 3
> $r+2s=5$, $2r+s=4$, $3r=3$ → $r=1$, $s=2$; Probe: $1+4=5$ ✓, $2+2=4$ ✓
> $\vec w=\vec u+2\vec v$

## Aufgabe 4

> [!success]- Lösung Aufgabe 4
> $\overrightarrow{AB}=\begin{pmatrix}2\\1\\-2\end{pmatrix}$, $\overrightarrow{AC}=\begin{pmatrix}6\\3\\-6\end{pmatrix}=3\overrightarrow{AB}$ → kollinear → **ja**

## Aufgabe 5

> [!success]- Lösung Aufgabe 5
> $M_a=\vec B+\frac12\overrightarrow{BC}=(-1\vert7\vert1)$, $M_b=\vec A+\frac12\overrightarrow{AC}=(-3\vert3\vert3)$
> $\overrightarrow{M_aM_b}=\begin{pmatrix}-2\\-4\\2\end{pmatrix}=-\frac12\begin{pmatrix}4\\8\\-4\end{pmatrix}=-\frac12\overrightarrow{AB}$ → kollinear, Faktor $\vert-\frac12\vert$ → halb so lang ✓

## Aufgabe 6

> [!success]- Lösung Aufgabe 6
> - $\overrightarrow{AB}=\begin{pmatrix}2\\-1\\1\end{pmatrix}$, $\overrightarrow{AC}=\begin{pmatrix}-1\\2\\-1\end{pmatrix}$: $r=-\frac12$ vs. $r=-2$ → nicht kollinear → **spannen eine Ebene auf**
> - $\overrightarrow{AD}=\begin{pmatrix}4\\-2\\2\end{pmatrix}=2\overrightarrow{AB}$ → kollinear → $A,B,D$ liegen auf einer Geraden, **keine Ebene**

## Aufgabe 7

> [!success]- Lösung Aufgabe 7
> $\vec w=r\vec u+s\vec v$: $r=2$, $s=3$, Zeile 3: $2+3=5$ ✓ → $\vec w=2\vec u+3\vec v$ → **linear abhängig**

## Aufgabe 8

> [!success]- Lösung Aufgabe 8
> $r+t=0$, $r+s=0$, $s+t=0$ → $t=-r$, $s=-r$, $-r-r=0$ → $r=0$, also $s=t=0$
> Nur die triviale Lösung → **linear unabhängig**

## Aufgabe 9

> [!success]- Lösung Aufgabe 9
> Ansatz $\begin{pmatrix}1\\2\\a\end{pmatrix}=r\begin{pmatrix}0\\1\\1\end{pmatrix}+s\begin{pmatrix}2\\3\\1\end{pmatrix}$:
> Zeile 1: $2s=1$ → $s=\frac12$; Zeile 2: $r+\frac32=2$ → $r=\frac12$; Zeile 3: $a=r+s=1$
>
> **Ergebnis:** $a=1$
