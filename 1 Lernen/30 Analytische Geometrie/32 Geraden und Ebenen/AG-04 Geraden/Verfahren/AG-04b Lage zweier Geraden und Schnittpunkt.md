---
typ: verfahren
id: AG-04b
titel: "Lage zweier Geraden und Schnittpunkt"
aliases: [AG-04b]
thema: "[[AG-04 Geraden]]"
braucht: ["[[AG-04a Geradengleichung und Punktprobe]]", "[[AG-03a Kollinearität und drei Punkte auf einer Geraden]]", "[[GR-04a LGS mit drei Variablen (Gauß)]]"]
pdf: "[[AG-04b Lage zweier Geraden und Schnittpunkt.pdf]]"
tags: [verfahren/geometrie]
---

# AG-04b Lage zweier Geraden und Schnittpunkt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-04 Geraden]] · A4-Blatt: [[AG-04b Lage zweier Geraden und Schnittpunkt.pdf|PDF]]

**braucht:** [[AG-04a Geradengleichung und Punktprobe]] · [[AG-03a Kollinearität und drei Punkte auf einer Geraden]] · [[GR-04a LGS mit drei Variablen (Gauß)]]

![[Merk-s20-1.png|300]]
*Merkheft S. 20*

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Geradengleichung | $g:\vec x=\vec a+t\cdot\vec u$ | Stützvektor (Startpunkt) + $t$ mal Richtungsvektor | $\begin{pmatrix}1\\2\\3\end{pmatrix}+t\begin{pmatrix}3\\4\\4\end{pmatrix}$ |
> | Richtungsvektor aus 2 Punkten | $A(1\vert2\vert3)$, $B(4\vert6\vert7)$ | $\vec B-\vec A$ | $\begin{pmatrix}3\\4\\4\end{pmatrix}$ |
> | Kollinear? | $\begin{pmatrix}8\\-4\\2\end{pmatrix}=t\begin{pmatrix}-4\\2\\-1\end{pmatrix}$ | jede Zeile nach $t$ | $t=-2$ überall → ja |
> | Punkt für bestimmtes $t$ | $t=2$ | einsetzen | $\begin{pmatrix}7\\10\\11\end{pmatrix}$ |

## 1 · Lage zweier Geraden bestimmen

**anwenden →** Erst Richtungsvektoren auf Kollinearität, dann gleichsetzen bzw. Punktprobe.
**brauchen →** $g:\vec x=\vec a+r\vec u$, $h:\vec x=\vec b+s\vec v$.
**machen ↓**

> [!important] Übersicht ([[Merk#Seite 20]])
> | | kollinear | nicht kollinear |
> | --- | --- | --- |
> | gemeinsame Punkte | identisch (unendlich viele) | schneiden sich (genau einer) |
> | keine gemeinsamen Punkte | parallel (Abstand überall gleich) | windschief |

## 2 · Schnittpunkt berechnen

**anwenden →** Geraden gleichsetzen, LGS in $r$ und $s$.
**brauchen →** nicht kollineare Richtungsvektoren.
**machen ↓**

| # | Schritt | Beispiel ([[Merk#Seite 21]], Beispiel 2) |
| --- | --- | --- |
| 1 | Kollinear? | $\begin{pmatrix}2\\1\\0\end{pmatrix}$, $\begin{pmatrix}0\\1\\-1\end{pmatrix}$: nein |
| 2 | Gleichsetzen | $\begin{pmatrix}1\\0\\2\end{pmatrix}+r\begin{pmatrix}2\\1\\0\end{pmatrix}=\begin{pmatrix}3\\8\\-5\end{pmatrix}+s\begin{pmatrix}0\\1\\-1\end{pmatrix}$ |
| 3 | Zeilen: $r$, $s$ nach links, Zahlen nach rechts | $2r=2$, $r-s=8$, $s=-7$ |
| 4 | Mit 2 Zeilen lösen | $r=1$, $s=-7$ |
| 5 | **Probe:** in der dritten Zeile | $1-(-7)=8$ ✓ |
| 6 | $r$ in $g$ einsetzen → $S$ | $S(3\vert1\vert2)$ |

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

## Siehe auch
- [[GR-04b LGS mit zwei Variablen]]

## A4-Blatt
![[AG-04b Lage zweier Geraden und Schnittpunkt.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Merk#Seite 20\|Merk S. 20]] | [[Merk.pdf#page=20\|Seite 20 ansehen]] |
| [[Merk#Seite 21\|Merk S. 21]] | [[Merk.pdf#page=21\|Seite 21 ansehen]] |
| [[Merk#Seite 23\|Merk S. 23]] | [[Merk.pdf#page=23\|Seite 23 ansehen]] |
| [[Merk#Seite 24\|Merk S. 24]] | [[Merk.pdf#page=24\|Seite 24 ansehen]] |
<!-- quellen:end -->
