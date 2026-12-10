---
typ: lösungen
id: AG-06
thema: "[[AG-06 Lagebeziehungen mit Ebenen]]"
uebungsblatt: "[[AG-06 Lagebeziehungen mit Ebenen – Übung]]"
geprueft: true
stand: 2026-12-10
---

# AG-06 Lagebeziehungen mit Ebenen – Lösungen

Zu: [[AG-06 Lagebeziehungen mit Ebenen – Übung]]

> [!warning] Erst selbst rechnen
> Jede Lösung ist eingeklappt und wurde mit Python (sympy) nachgerechnet. Zum Prüfen aufklappen.

## Aufgabe 1

> [!success]- Lösung Aufgabe 1
> - $P$: $2-1+6=7$ ✓ → $P\in E$
> - $Q$: $6-2+3=7$ ✓ → $Q\in E$
> - $R$: $0-1+9=8\neq7$ → $R\notin E$

## Aufgabe 2

> [!success]- Lösung Aufgabe 2
> 1. Zeilen: $x_1=1+t$, $x_2=1$, $x_3=1+t$
> 2. Einsetzen: $2(1+t)+1-(1+t)=4$ → $2+t=4$ → $t=2$
> 3. $D=\begin{pmatrix}1\\1\\1\end{pmatrix}+2\begin{pmatrix}1\\0\\1\end{pmatrix}=(3\vert1\vert3)$
> 4. Probe: $6+1-3=4$ ✓
>
> **Ergebnis:** $D(3\vert1\vert3)$

## Aufgabe 3

> [!success]- Lösung Aufgabe 3
> a) $(4+t)-2t+t=4$ → $4=4$ wahr → **$g_1$ liegt in $E$**.
> b) $2t-2t+0=4$ → $0=4$ falsch → **$g_2$ parallel zu $E$**.
> c) $(1+t)-2+(1+t)=4$ → $2t=4$ → $t=2$ → **Schnittpunkt $S(3\vert1\vert3)$**. Probe: $3-2+3=4$ ✓
>
> Schnellcheck *(Ergänzung)*: $\vec n\cdot\vec w$ ist bei a) und b) $0$, bei c) $2$.

## Aufgabe 4

> [!success]- Lösung Aufgabe 4
> - $\vec n_2=\begin{pmatrix}-2\\-4\\2\end{pmatrix}=-2\vec n_1$ → parallel oder identisch. $E_2$ durch $-2$ geteilt: $x_1+2x_2-x_3=3$, genau $E_1$ → **identisch**.
> - $\vec n_3=2\vec n_1$. $E_3$ durch 2 geteilt: $x_1+2x_2-x_3=0{,}5\neq3$ → **echt parallel**.
>   (Punktprobe geht auch: $P(3\vert0\vert0)\in E_1$, in $E_3$: $6\neq1$.)

## Aufgabe 5

> [!success]- Lösung Aufgabe 5
> 1. $\vec n_1=\begin{pmatrix}1\\1\\1\end{pmatrix}$, $\vec n_2=\begin{pmatrix}1\\-1\\1\end{pmatrix}$, keine Vielfachen → schneiden sich.
> 2. $\left(\begin{array}{ccc}1&1&1\\1&-1&1\end{array}\,\middle\vert\,\begin{array}{c}6\\2\end{array}\right)$, II − I: $\left(\begin{array}{ccc}1&1&1\\0&-2&0\end{array}\,\middle\vert\,\begin{array}{c}6\\-4\end{array}\right)$
> 3. $-2x_2=-4$ → $x_2=2$; $x_3=t$; I: $x_1+2+t=6$ → $x_1=4-t$
> 4. $g:\vec x=\begin{pmatrix}4\\2\\0\end{pmatrix}+t\begin{pmatrix}-1\\0\\1\end{pmatrix}$
> 5. Probe: $4+2+0=6$ ✓, $4-2+0=2$ ✓, $-1+0+1=0$ ✓, $-1-0+1=0$ ✓

## Aufgabe 6

> [!success]- Lösung Aufgabe 6
> 1. Zeilen: $x_1=1+r$, $x_2=r+s$, $x_3=2-s$
> 2. In $E_2$: $(1+r)+(r+s)+(2-s)=5$ → $3+2r=5$ → $r=1$ ($s$ fällt weg)
> 3. $r=1$ einsetzen: $g:\vec x=\begin{pmatrix}2\\1\\2\end{pmatrix}+s\begin{pmatrix}0\\1\\-1\end{pmatrix}$
> 4. Probe: $2+1+2=5$ ✓, $0+1-1=0$ ✓

## Aufgabe 7

> [!success]- Lösung Aufgabe 7
> a) $\vec n=\begin{pmatrix}1\\2\\0\end{pmatrix}\times\begin{pmatrix}0\\1\\1\end{pmatrix}=\begin{pmatrix}2\cdot1-0\cdot1\\0\cdot0-1\cdot1\\1\cdot1-2\cdot0\end{pmatrix}=\begin{pmatrix}2\\-1\\1\end{pmatrix}$, $e=\vec n\cdot\begin{pmatrix}1\\0\\0\end{pmatrix}=2$ → $E:2x_1-x_2+x_3=2$
> b) $2t-0+(5-t)=2$ → $t=-3$ → $D(-3\vert0\vert8)$. Probe: $-6-0+8=2$ ✓
> c) $2t-t+(5-t)=2$ → $5=2$ falsch → keine Lösung → $h$ parallel zu $E$. (Auch: $\vec n\cdot\begin{pmatrix}1\\1\\-1\end{pmatrix}=2-1-1=0$.)

## Aufgabe 8

> [!success]- Lösung Aufgabe 8
> a) $\vec{AB}=\begin{pmatrix}2\\-1\\3\end{pmatrix}$ → $g:\vec x=\begin{pmatrix}2\\4\\-1\end{pmatrix}+r\begin{pmatrix}2\\-1\\3\end{pmatrix}$
> b) In $E$ fehlt $x_1$ → $E$ ist **parallel zur $x_1$-Achse**.
> c) $(4-r)+3(-1+3r)=1$ → $1+8r=1$ → $r=0$ → $g$ schneidet $E$ im Punkt $A(2\vert4\vert-1)$. Probe: $4-3=1$ ✓
> d) Ausmultiplizieren: $0\cdot(x_1+17)+2(x_2-1)+6x_3=0$ → $2x_2+6x_3=2$ → geteilt durch 2: $x_2+3x_3=1$, also genau $E$ → **identisch**.

## Aufgabe 9

> [!success]- Lösung Aufgabe 9
> 1. $\vec n=\begin{pmatrix}1\\1\\-2\end{pmatrix}\times\begin{pmatrix}4\\6\\-6\end{pmatrix}=\begin{pmatrix}6\\-2\\2\end{pmatrix}$, gekürzt $\begin{pmatrix}3\\-1\\1\end{pmatrix}$; $e=3\cdot(-3)-(-6)+8=5$ → $E:3x_1-x_2+x_3=5$
> 2. $\vec n\cdot\vec w=3(4-a)-(1-3a)+(-10-a^2)=1-a^2$ → $=0$ genau für $a=1$ oder $a=-1$
> 3. Stützpunkt in $E$: $18-9+(a-5)=a+4$
>    - $a=1$: $5=5$ ✓ → **② $g_1$ liegt in $E$**
>    - $a=-1$: $3\neq5$ → **③ $g_{-1}$ parallel zu $E$**
>    - **① für alle $a\neq\pm1$ schneiden sie sich.** Einsetzen: $(a+4)+t(1-a^2)=5$ → $t=\frac{1}{a+1}$
> 4. $a=0$: $t=1$ → $S=\begin{pmatrix}6\\9\\-5\end{pmatrix}+\begin{pmatrix}4\\1\\-10\end{pmatrix}=(10\vert10\vert-15)$. Probe: $30-10-15=5$ ✓

## Aufgabe 10

> [!success]- Lösung Aufgabe 10
> a) $\begin{pmatrix}a\\2\\1\end{pmatrix}=k\begin{pmatrix}2\\4\\2\end{pmatrix}$ geht nur mit $k=\frac12$ → $a=1$. Für $a=1$: $F$ durch 2 geteilt ist $x_1+2x_2+x_3=1{,}5\neq4$ → **parallel für $a=1$, identisch für kein $a$**.
> b) $E_0:2x_2+x_3=4$, $F$ halbiert: $x_1+2x_2+x_3=1{,}5$. $F-E_0$: $x_1=-2{,}5$. $x_2=t$ → $x_3=4-2t$
> $g:\vec x=\begin{pmatrix}-2{,}5\\0\\4\end{pmatrix}+t\begin{pmatrix}0\\1\\-2\end{pmatrix}$
> Probe: $0+4=4$ ✓, $-5+0+8=3$ ✓, $2-2=0$ ✓, $0+4-4=0$ ✓
