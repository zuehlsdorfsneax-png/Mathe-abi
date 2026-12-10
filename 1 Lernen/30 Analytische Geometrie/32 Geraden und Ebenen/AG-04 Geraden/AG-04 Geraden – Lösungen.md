---
typ: lösungen
id: AG-04
thema: "[[AG-04 Geraden]]"
uebungsblatt: "[[AG-04 Geraden – Übung]]"
geprueft: true
stand: 2026-12-10
---

# AG-04 Geraden – Lösungen

Zu: [[AG-04 Geraden – Übung]]

> [!warning] Erst selbst rechnen
> Jede Lösung ist eingeklappt und wurde mit Python (sympy) nachgerechnet. Zum Prüfen aufklappen.

## Aufgabe 1

> [!success]- Lösung Aufgabe 1
> $\vec u=\vec B-\vec A=\begin{pmatrix}3\\3\\4\end{pmatrix}$ → $g:\vec x=\begin{pmatrix}2\\1\\3\end{pmatrix}+t\begin{pmatrix}3\\3\\4\end{pmatrix}$
> Probe: $t=1$ → $(5\vert4\vert7)=B$ ✓

## Aufgabe 2

> [!success]- Lösung Aufgabe 2
> - $P$: $2+3t=8\Rightarrow t=2$; $1+3t=7\Rightarrow t=2$; $3+4t=11\Rightarrow t=2$ → **$P\in g$**
> - $Q$: $t=1$, $t=1$, $3+4t=6\Rightarrow t=\frac34$ → **$Q\notin g$**

## Aufgabe 3

> [!success]- Lösung Aufgabe 3
> 1. $\begin{pmatrix}8\\-4\\2\end{pmatrix}=-2\begin{pmatrix}-4\\2\\-1\end{pmatrix}$ → kollinear
> 2. Punktprobe $\begin{pmatrix}2\\-3\\1\end{pmatrix}=\begin{pmatrix}-2\\-1\\6\end{pmatrix}+s\begin{pmatrix}-4\\2\\-1\end{pmatrix}$: $s=-1$, $s=-1$, $s=5$ ↯
> **Ergebnis:** echt parallel

## Aufgabe 4

> [!success]- Lösung Aufgabe 4
> 1. Nicht kollinear ($\frac32\ne-2$)
> 2. $2r-3s=-1$, $r+2s=3$, $-r-4s=-5$
> 3. Zeile 2 und 3 addiert: $-2s=-2$ → $s=1$, $r=1$
> 4. Probe Zeile 1: $2-3=-1$ ✓
> 5. $S=\begin{pmatrix}1\\-3\\-3\end{pmatrix}+\begin{pmatrix}2\\1\\-1\end{pmatrix}=(3\vert-2\vert-4)$

## Aufgabe 5

> [!success]- Lösung Aufgabe 5
> $r-s=2$, $3r+s=2$, $-3s=3$ → $s=-1$, $r=1$; Probe: $3-1=2$ ✓
> $S=(2\vert3\vert-2)$

## Aufgabe 6

> [!success]- Lösung Aufgabe 6
> Nicht kollinear (erste Zeile $1$ vs. $0$).
> $1+r=0\Rightarrow r=-1$; $r=1+s\Rightarrow s=-2$; $0=1+s\Rightarrow s=-1$ ↯ → keine Lösung → **windschief**

## Aufgabe 7

> [!success]- Lösung Aufgabe 7
> $g:\vec x=\begin{pmatrix}1\\2\\3\end{pmatrix}+t\begin{pmatrix}3\\4\\4\end{pmatrix}$
> - $P$: $t=0{,}5$ in allen Zeilen, $0\le0{,}5\le1$ → **auf der Strecke**
> - $Q$: $t=2$ in allen Zeilen → auf $g$, aber $t>1$ → **nicht auf der Strecke**

## Aufgabe 8

> [!success]- Lösung Aufgabe 8
> $g:\vec x=\begin{pmatrix}1{,}5\\9\\0{,}5\end{pmatrix}+t\begin{pmatrix}-1\\5\\0{,}2\end{pmatrix}$ ($t$ in Minuten)
> a) $t=4$: $(-2{,}5\vert29\vert1{,}3)$ → 1,3 km Höhe
> b) $0{,}5+0{,}2t=2{,}5$ → $t=10$ min
> c) $1{,}5-t=-4{,}5$ → $t=6$; $9+5\cdot6=39$ ✓ → Höhe $0{,}5+1{,}2=1{,}7$ km

## Aufgabe 9

> [!success]- Lösung Aufgabe 9
> Zeile 1: $1+r=3+s$, Zeile 3: $r=4-s$ → $r=3$, $s=1$
> Zeile 2: $a+2\cdot3=2$ → $a=-4$
> $S=\begin{pmatrix}1\\-4\\0\end{pmatrix}+3\begin{pmatrix}1\\2\\1\end{pmatrix}=(4\vert2\vert3)$; Probe mit $h$: $(3+1\vert2\vert4-1)$ ✓
> Für $a\ne-4$: keine Lösung, Richtungsvektoren nicht kollinear → **windschief**
