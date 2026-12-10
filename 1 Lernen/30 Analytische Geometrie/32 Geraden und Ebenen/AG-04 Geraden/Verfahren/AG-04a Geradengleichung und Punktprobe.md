---
typ: verfahren
id: AG-04a
titel: "Geradengleichung und Punktprobe"
aliases: [AG-04a]
thema: "[[AG-04 Geraden]]"
braucht: ["[[AG-02a Rechnen mit Vektoren und Vektorkette]]"]
pdf: "[[AG-04a Geradengleichung und Punktprobe.pdf]]"
tags: [verfahren/geometrie]
---

# AG-04a Geradengleichung und Punktprobe

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-04 Geraden]] · A4-Blatt: [[AG-04a Geradengleichung und Punktprobe.pdf|PDF]]

**braucht:** [[AG-02a Rechnen mit Vektoren und Vektorkette]]

![[Merk-s17-1.png|300]]
*Merkheft S. 17*

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Geradengleichung | $g:\vec x=\vec a+t\cdot\vec u$ | Stützvektor (Startpunkt) + $t$ mal Richtungsvektor | $\begin{pmatrix}1\\2\\3\end{pmatrix}+t\begin{pmatrix}3\\4\\4\end{pmatrix}$ |
> | Richtungsvektor aus 2 Punkten | $A(1\vert2\vert3)$, $B(4\vert6\vert7)$ | $\vec B-\vec A$ | $\begin{pmatrix}3\\4\\4\end{pmatrix}$ |
> | Kollinear? | $\begin{pmatrix}8\\-4\\2\end{pmatrix}=t\begin{pmatrix}-4\\2\\-1\end{pmatrix}$ | jede Zeile nach $t$ | $t=-2$ überall → ja |
> | Punkt für bestimmtes $t$ | $t=2$ | einsetzen | $\begin{pmatrix}7\\10\\11\end{pmatrix}$ |

## 1 · Geradengleichung aufstellen

**anwenden →** $g:\vec x=\vec A+t\cdot\overrightarrow{AB}$.
**brauchen →** zwei Punkte (oder einen Punkt und eine Richtung).
**machen ↓**

| # | Schritt | Beispiel ([[Merk#Seite 19]]) |
| --- | --- | --- |
| 1 | Punkte notieren | $A(2\vert1\vert3)$, $B(5\vert4\vert7)$ |
| 2 | Richtungsvektor $\vec u=\vec B-\vec A$ | $\begin{pmatrix}3\\3\\4\end{pmatrix}$ |
| 3 | Stützvektor $\vec a=\vec A$ | $\begin{pmatrix}2\\1\\3\end{pmatrix}$ |
| 4 | Gleichung hinschreiben | $g:\vec x=\begin{pmatrix}2\\1\\3\end{pmatrix}+t\begin{pmatrix}3\\3\\4\end{pmatrix}$ |
| 5 | **Probe:** $t=0$ gibt $A$, $t=1$ gibt $B$ | $\begin{pmatrix}5\\4\\7\end{pmatrix}=B$ ✓ |

> [!tip] Merke ([[Unbenannt#Seite 1]])
> $g:\vec x=$ (gegebener Punkt, „Startpunkt der Gerade“) $+\ r\ \cdot$ (Vektor zwischen den Punkten, „gibt die Richtung an“). Jedes Vielfache von $\vec u$ ist auch ein Richtungsvektor, jeder Punkt auf $g$ auch ein Stützpunkt.

## 2 · Punktprobe (liegt $P$ auf $g$?)

**anwenden →** $\vec P=\vec a+t\vec u$, jede Zeile nach $t$ auflösen.
**brauchen →** Gerade und Punkt.
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | Gleichsetzen | $\begin{pmatrix}8\\7\\11\end{pmatrix}=\begin{pmatrix}2\\1\\3\end{pmatrix}+t\begin{pmatrix}3\\3\\4\end{pmatrix}$ |
| 2 | Jede Zeile nach $t$ | $t=2$, $t=2$, $t=2$ |
| 3 | Überall gleich → liegt drauf; sonst nicht | $P\in g$ |
| 4 | **Probe:** $t$ einsetzen | ✓ |

> [!tip] Strecke statt Gerade
> Der Punkt liegt auf der **Strecke** $AB$, wenn zusätzlich $0\le t\le1$ ist (bei $g:\vec x=\vec A+t\overrightarrow{AB}$).

> [!warning] Sonderfälle
> - Dritte Zeile passt nicht ($0=5$ o. ä.) → **windschief** ([[Merk#Seite 24]]).
> - Kollinear und Punktprobe klappt mit demselben $s$ in allen Zeilen → **identisch**, sonst **parallel** ([[Merk#Seite 23]]).
> - Tipp aus deinem Heft: beim Umstellen $-s\vec v$ beachten, Vorzeichen im Vektor umdrehen.

> [!warning] Aufpassen
> ❌ Beim Gleichsetzen für beide Geraden denselben Parameter $t$ benutzt
> ✅ Verschiedene Parameter: $r$ für $g$, $s$ für $h$
>
> ❌ Nur 2 Zeilen gelöst und sofort „schneiden sich“
> ✅ Immer die dritte Zeile als Probe, sonst übersiehst du „windschief“
>
> ❌ Kollinear → sofort „parallel“
> ✅ Erst Punktprobe: identisch oder parallel?

## Weiter mit
- [[AG-04b Lage zweier Geraden und Schnittpunkt]]
- [[AG-05a Ebene aus drei Punkten]]
- [[AG-06b Durchstoßpunkt Gerade–Ebene]]
- [[AG-09a Winkel zwischen Geraden]]
- [[AG-11 Abstand Punkt–Gerade]]

## A4-Blatt
![[AG-04a Geradengleichung und Punktprobe.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Merk#Seite 17\|Merk S. 17]] | [[Merk.pdf#page=17\|Seite 17 ansehen]] |
| [[Merk#Seite 19\|Merk S. 19]] | [[Merk.pdf#page=19\|Seite 19 ansehen]] |
| [[Merk#Seite 23\|Merk S. 23]] | [[Merk.pdf#page=23\|Seite 23 ansehen]] |
| [[Merk#Seite 24\|Merk S. 24]] | [[Merk.pdf#page=24\|Seite 24 ansehen]] |
| [[Unbenannt#Seite 1\|Unbenannt S. 1]] | [[Unbenannt.pdf#page=1\|Seite 1 ansehen]] |
<!-- quellen:end -->
