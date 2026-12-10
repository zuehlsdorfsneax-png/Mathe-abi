---
typ: lernblatt
id: AG-12
thema: "[[AG-12 Flächen und Volumina]]"
quellen:
  - "[[Merk#Seite 32]]"
  - "[[Merk#Seite 46]]"
  - "[[Übung#Seite 8]]"
  - "[[Unbenannt#Seite 3]]"
stand: 2026-12-10
---

# AG-12 Flächen und Volumina – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-12 Flächen und Volumina]] · Übung: [[AG-12 Flächen und Volumina – Übung]] · Karten: [[AG-12 Flächen und Volumina – Karteikarten]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Kreuzprodukt | $\begin{pmatrix}1\\1\\1\end{pmatrix}\times\begin{pmatrix}4\\5\\6\end{pmatrix}$ | Kreuzschema, Reihenfolge einhalten | $\begin{pmatrix}1\\-2\\1\end{pmatrix}$ ([[Merk#Seite 32]]) |
> | Länge | $\begin{pmatrix}1\\-2\\1\end{pmatrix}$ | Wurzel aus Quadratsumme | $\sqrt6$ |
> | Senkrecht prüfen | $\vec a\cdot\vec b$ | $=0$? | rechter Winkel |
> | Abstand Punkt–Ebene | Hesse | siehe [[AG-10 Abstände zu Ebenen]] | Höhe $h$ |

> [!important] Kreuzprodukt ([[Merk#Seite 32]], [[Unbenannt#Seite 3]])
> $$\vec a\times\vec b=\begin{pmatrix}a_2b_3-a_3b_2\\a_3b_1-a_1b_3\\a_1b_2-a_2b_1\end{pmatrix}$$
> - steht **senkrecht** auf $\vec a$ und $\vec b$ → Normalenvektor
> - $\vec b\times\vec a=-(\vec a\times\vec b)$ (antikommutativ), nicht assoziativ
> - $\vec a,\vec b$ kollinear → $\vec a\times\vec b=\vec 0$

> [!important] Flächen und Volumen *(Ergänzung: Formeln nicht in den Aufzeichnungen)*
> | Figur | Formel |
> | --- | --- |
> | Parallelogramm aus $\vec a,\vec b$ | $A=\vert\vec a\times\vec b\vert$ |
> | Dreieck $ABC$ | $A=\frac12\vert\overrightarrow{AB}\times\overrightarrow{AC}\vert$ |
> | Pyramide | $V=\frac13\cdot G\cdot h$ ($h$ = Abstand Spitze–Grundebene) |
> | Dreieckspyramide $ABCS$ | $V=\frac16\left\vert(\overrightarrow{AB}\times\overrightarrow{AC})\cdot\overrightarrow{AS}\right\vert$ |

## 1 · Kreuzprodukt ausrechnen

**anwenden →** Kreuzschema.
**brauchen →** zwei Vektoren im Raum.
**machen ↓**

| # | Schritt | Beispiel ([[Merk#Seite 32]]) |
| --- | --- | --- |
| 1 | Beide Vektoren untereinander, die ersten zwei Zeilen unten nochmal | $\vec a=\begin{pmatrix}1\\1\\1\end{pmatrix}$, $\vec b=\begin{pmatrix}4\\5\\6\end{pmatrix}$ |
| 2 | 1. Zeile: $a_2b_3-a_3b_2$ | $1\cdot6-1\cdot5=1$ |
| 3 | 2. Zeile: $a_3b_1-a_1b_3$ | $1\cdot4-1\cdot6=-2$ |
| 4 | 3. Zeile: $a_1b_2-a_2b_1$ | $1\cdot5-1\cdot4=1$ |
| 5 | Kürzen, wenn möglich | $(36\vert28\vert68)\to(9\vert7\vert17)$ ([[Übung#Seite 8]]) |
| 6 | **Probe:** Skalarprodukt mit $\vec a$ und $\vec b$ | $1-2+1=0$, $4-10+6=0$ ✓ |

## 2 · Flächeninhalt Dreieck / Parallelogramm *(Ergänzung)*

**anwenden →** $A=\vert\vec a\times\vec b\vert$, beim Dreieck die Hälfte.
**brauchen →** zwei Seitenvektoren **vom selben Eckpunkt** aus.
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | Seitenvektoren ab einem Eckpunkt | $A(1\vert0\vert0)$, $B(0\vert2\vert0)$, $C(0\vert0\vert3)$: $\overrightarrow{AB}=\begin{pmatrix}-1\\2\\0\end{pmatrix}$, $\overrightarrow{AC}=\begin{pmatrix}-1\\0\\3\end{pmatrix}$ |
| 2 | Kreuzprodukt | $\begin{pmatrix}6\\3\\2\end{pmatrix}$ |
| 3 | Länge | $\sqrt{36+9+4}=7$ |
| 4 | Dreieck: halbieren | $A=3{,}5$ |
| 5 | **Probe** (falls rechtwinklig): $\frac12\cdot a\cdot b$ | hier nicht rechtwinklig; Alternative: $\frac12\cdot g\cdot h$ mit [[AG-11 Abstände zu Geraden]] |

## 3 · Besonderes Viereck erkennen ([[Merk#Seite 46]] Aufgabe 10)

**anwenden →** Seitenvektoren vergleichen, Längen, Skalarprodukte.
**machen ↓**

| # | Schritt | Beispiel a) $A(1\vert-8\vert-4)$, $B(5\vert0\vert4)$, $C(13\vert-8\vert8)$, $D(9\vert-16\vert0)$ |
| --- | --- | --- |
| 1 | $\overrightarrow{AB}=\overrightarrow{DC}$? → Parallelogramm | $\begin{pmatrix}4\\8\\8\end{pmatrix}=\begin{pmatrix}4\\8\\8\end{pmatrix}$ ✓ |
| 2 | $\overrightarrow{AB}\cdot\overrightarrow{AD}=0$? → Rechteck | $\overrightarrow{AD}=\begin{pmatrix}8\\-8\\4\end{pmatrix}$: $32-64+32=0$ ✓ |
| 3 | $\vert\overrightarrow{AB}\vert=\vert\overrightarrow{AD}\vert$? → Raute | $12=12$ ✓ → **Quadrat** |
| 4 | Fläche | $12\cdot12=144$ |
| 5 | **Probe:** $\vert\overrightarrow{AB}\times\overrightarrow{AD}\vert$ | $144$ ✓ |

```mermaid
flowchart TD
  A{"AB = DC ?"} -->|"nein"| X["kein Parallelogramm"]
  A -->|"ja"| B{"AB · AD = 0 ?"}
  B -->|"ja"| C{"gleich lang?"}
  B -->|"nein"| D{"gleich lang?"}
  C -->|"ja"| Q["Quadrat"]
  C -->|"nein"| R["Rechteck"]
  D -->|"ja"| Ra["Raute"]
  D -->|"nein"| P["Parallelogramm"]
```

## 4 · Volumen einer Pyramide *(Ergänzung)*

**anwenden →** $V=\frac13 G h$.
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | Grundfläche $G$ | Pyramide $OABC$ mit $C(0\vert0\vert3)$, Grundfläche $ABC$ aus Verfahren 2: $G=3{,}5$ |
| 2 | Ebene der Grundfläche | $\vec n=\begin{pmatrix}6\\3\\2\end{pmatrix}$, $E:6x_1+3x_2+2x_3=6$ |
| 3 | Höhe = Abstand Spitze $O(0\vert0\vert0)$ – $E$ | $h=\frac{\vert0-6\vert}{7}=\frac67$ |
| 4 | Volumen | $V=\frac13\cdot3{,}5\cdot\frac67=1$ |
| 5 | **Probe:** Spatformel | $\frac16\vert\begin{pmatrix}6\\3\\2\end{pmatrix}\cdot\begin{pmatrix}-1\\0\\0\end{pmatrix}\vert=1$ ✓ |

> [!warning] Sonderfälle
> - Kreuzprodukt $=\vec 0$: Vektoren kollinear, die Punkte liegen auf einer Geraden (kein Dreieck).
> - Beim Dreieck die $\frac12$ nicht vergessen, bei der Dreieckspyramide $\frac16$.
> - Viereck: erst prüfen, ob es überhaupt ein Parallelogramm ist, sonst gilt $\vert\vec a\times\vec b\vert$ nicht.

## Bild dazu
Parallelogramm aus $\vec a$ und $\vec b$, das Kreuzprodukt steht senkrecht darauf; seine Länge ist die Fläche.

```tikz
\begin{document}
\begin{tikzpicture}[scale=1.2]
\fill[green!15] (0,0) -- (3,0) -- (4,1.2) -- (1,1.2) -- cycle;
\draw[green!50!black] (0,0) -- (3,0) -- (4,1.2) -- (1,1.2) -- cycle;
\draw[->,blue,thick] (0,0) -- (3,0) node[below] {$\vec a$};
\draw[->,blue,thick] (0,0) -- (1,1.2) node[left] {$\vec b$};
\draw[->,red,thick] (0,0) -- (0,2.4) node[above] {$\vec a\times\vec b$};
\node[green!40!black] at (2,0.6) {$A=\vert\vec a\times\vec b\vert$};
\draw[dashed] (1,1.2) -- (1,0);
\end{tikzpicture}
\end{document}
```

## Typische Fehler

> [!warning] Fehler
> ❌ Reihenfolge im Kreuzschema vertauscht → falsches Vorzeichen in einer Zeile
> ✅ Immer Probe mit Skalarprodukt
>
> ❌ Seitenvektoren wild gemischt ($\overrightarrow{AB}$ und $\overrightarrow{CD}$ beim Dreieck)
> ✅ Beide Vektoren vom selben Eckpunkt aus
>
> ❌ Beim Kürzen nur eine Zeile geteilt
> ✅ Alle drei Koordinaten durch dieselbe Zahl: $(36\vert28\vert68):4=(9\vert7\vert17)$

## Selbsttest

> [!question]- $\begin{pmatrix}1\\1\\1\end{pmatrix}\times\begin{pmatrix}2\\2\\2\end{pmatrix}$?
> $\vec 0$, die Vektoren sind kollinear.

> [!question]- $\vec a\times\vec b=\begin{pmatrix}1\\-2\\1\end{pmatrix}$. Was ist $\vec b\times\vec a$?
> $\begin{pmatrix}-1\\2\\-1\end{pmatrix}$

> [!question]- Fläche des Dreiecks mit $\vert\overrightarrow{AB}\times\overrightarrow{AC}\vert=10$?
> $5$

## Bezug zu anderen Themen
- [[AG-05 Ebenen und Ebenenformen]]: $\vec n=\vec u\times\vec v$.
- [[AG-08 Skalarprodukt und Orthogonalität]]: rechte Winkel prüfen.
- [[AG-10 Abstände zu Ebenen]]: Pyramidenhöhe.
- [[AG-01 Koordinatensystem und Körper]]: Körper im Koordinatensystem.

## Quelle
- Aufzeichnungen: [[Merk#Seite 32]], [[Merk#Seite 46]], [[Übung#Seite 8]], [[Unbenannt#Seite 3]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
