---
typ: lernblatt
id: AG-04
thema: "[[AG-04 Geraden]]"
quellen:
  - "[[Merk#Seite 17]]"
  - "[[Merk#Seite 18]]"
  - "[[Merk#Seite 19]]"
  - "[[Merk#Seite 20]]"
  - "[[Merk#Seite 21]]"
  - "[[Merk#Seite 22]]"
  - "[[Merk#Seite 23]]"
  - "[[Merk#Seite 24]]"
  - "[[Merk#Seite 29]]"
  - "[[Übung#Seite 4]]"
  - "[[Übung#Seite 6]]"
  - "[[Übung#Seite 7]]"
  - "[[Unbenannt#Seite 1]]"
stand: 2026-12-10
---

# AG-04 Geraden – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-04 Geraden]] · Übung: [[AG-04 Geraden – Übung]] · Karten: [[AG-04 Geraden – Karteikarten]]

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

## 3 · Lage zweier Geraden bestimmen

**anwenden →** Erst Richtungsvektoren auf Kollinearität, dann gleichsetzen bzw. Punktprobe.
**brauchen →** $g:\vec x=\vec a+r\vec u$, $h:\vec x=\vec b+s\vec v$.
**machen ↓** (Diagramm aus [[Übung#Seite 4]])

```mermaid
flowchart TD
  K{"u, v Vielfache voneinander?"} -->|ja| P{"Stützpunkt von g auf h?"}
  P -->|ja| I["identisch"]
  P -->|nein| Q["echt parallel"]
  K -->|nein| L{"LGS a + r·u = b + s·v lösbar?"}
  L -->|"genau eine Lösung"| S["schneiden sich in S"]
  L -->|"keine Lösung"| W["windschief"]
```

> [!important] Übersicht ([[Merk#Seite 20]])
> | | kollinear | nicht kollinear |
> | --- | --- | --- |
> | gemeinsame Punkte | identisch (unendlich viele) | schneiden sich (genau einer) |
> | keine gemeinsamen Punkte | parallel (Abstand überall gleich) | windschief |

## 4 · Schnittpunkt berechnen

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

## Bild dazu

```tikz
\begin{document}
\begin{tikzpicture}[scale=1]
\draw[->,gray] (0,0) -- (6,0); \draw[->,gray] (0,0) -- (0,4);
\draw[thick,blue] (-0.5,0.25) -- (6,3.5) node[right] {$g$};
\draw[->,red,thick] (0,0) -- (1,1) node[midway,left] {$\vec a$};
\draw[->,green!60!black,thick] (1,1) -- (3,2) node[midway,above] {$\vec u$};
\fill (1,1) circle (1.5pt) node[below right] {$A$ ($t=0$)};
\fill (3,2) circle (1.5pt) node[below right] {$t=1$};
\fill (5,3) circle (1.5pt) node[below right] {$t=2$};
\end{tikzpicture}
\end{document}
```

## Typische Fehler

> [!warning] Fehler
> ❌ Beim Gleichsetzen für beide Geraden denselben Parameter $t$ benutzt
> ✅ Verschiedene Parameter: $r$ für $g$, $s$ für $h$
>
> ❌ Nur 2 Zeilen gelöst und sofort „schneiden sich“
> ✅ Immer die dritte Zeile als Probe, sonst übersiehst du „windschief“
>
> ❌ Kollinear → sofort „parallel“
> ✅ Erst Punktprobe: identisch oder parallel?

## Selbsttest

> [!question]- Was ist der Unterschied zwischen parallel und windschief?
> Beide ohne gemeinsamen Punkt; parallel: Richtungsvektoren kollinear, windschief: nicht kollinear.

> [!question]- Wann liegt $P$ auf der Strecke $AB$?
> $\vec P=\vec A+t\overrightarrow{AB}$ mit $0\le t\le1$.

## Bezug zu anderen Themen
- [[AG-03 Lineare Abhängigkeit]]: Kollinearität.
- [[GR-04 Lineare Gleichungssysteme (Gauß)]]: LGS beim Gleichsetzen.
- [[AG-06 Lagebeziehungen mit Ebenen]]: dieselbe Logik mit Ebenen.
- [[AG-09 Winkel]]: Schnittwinkel sich schneidender Geraden.
- [[AG-11 Abstände zu Geraden]]: Abstand paralleler oder windschiefer Geraden.

## Quelle
- Aufzeichnungen: [[Merk#Seite 17]], [[Merk#Seite 18]], [[Merk#Seite 19]], [[Merk#Seite 20]], [[Merk#Seite 21]], [[Merk#Seite 22]], [[Merk#Seite 23]], [[Merk#Seite 24]], [[Merk#Seite 29]], [[Übung#Seite 4]], [[Übung#Seite 6]], [[Übung#Seite 7]], [[Unbenannt#Seite 1]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
