---
typ: lernblatt
id: AG-11
thema: "[[AG-11 Abstände zu Geraden]]"
quellen:
  - "[[Merk#Seite 47]]"
stand: 2026-12-10
---

# AG-11 Abstände zu Geraden – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-11 Abstände zu Geraden]] · Übung: [[AG-11 Abstände zu Geraden – Übung]] · Karten: [[AG-11 Abstände zu Geraden – Karteikarten]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Laufender Punkt auf $g$ | $g:\vec x=\vec p+t\vec u$ | „Gerade $g$ ist Punkt $P$ sozusagen“ | $P=\vec p+t\vec u$ |
> | Verbindungsvektor | $\overrightarrow{AP}=\overrightarrow{OP}-\overrightarrow{OA}$ | Ende minus Anfang | Vektor mit $t$ drin |
> | Senkrecht | $\vec a\cdot\vec b=0$ | Skalarprodukt null | Gleichung für $t$ |
> | Länge | $\vert\overrightarrow{AP}\vert$ | Wurzel aus Quadratsumme | Abstand |

> [!important] Idee ([[Merk#Seite 47]])
> Der Abstand ist der **kürzeste** Weg von $A$ zur Geraden. Auf diesem Weg steht $\overrightarrow{AP}$ **senkrecht** auf $\vec u$:
> $$\overrightarrow{AP}\cdot\vec u=0\quad\Rightarrow\quad t\quad\Rightarrow\quad d(g,A)=\vert\overrightarrow{AP}\vert$$

## 1 · Abstand Punkt–Gerade mit laufendem Punkt

**anwenden →** $\overrightarrow{AP}\cdot\vec u=0$.
**brauchen →** Gerade $g$ in Parameterform, Punkt $A$.
**machen ↓**

| # | Schritt | Beispiel ([[Merk#Seite 47]]) |
| --- | --- | --- |
| 1 | Laufenden Punkt $P$ auf $g$ hinschreiben | $g:\vec x=\begin{pmatrix}-4\\3\\8\end{pmatrix}+t\begin{pmatrix}9\\2\\-6\end{pmatrix}$, $A(-17\vert-17\vert2)$ |
| 2 | $\overrightarrow{AP}=\overrightarrow{OP}-\overrightarrow{OA}$ | $\begin{pmatrix}13+9t\\20+2t\\6-6t\end{pmatrix}$ |
| 3 | Mit $\vec u$ malnehmen, $=0$ setzen | $9(13+9t)+2(20+2t)-6(6-6t)=0$ → $121+121t=0$ |
| 4 | $t$ ausrechnen | $t=-1$ |
| 5 | $t$ in $\overrightarrow{AP}$ → Länge = Abstand | $\begin{pmatrix}4\\18\\12\end{pmatrix}$, $d=\sqrt{16+324+144}=22$ |
| 6 | $t$ in $g$ → Lotfußpunkt | $F(-13\vert1\vert14)$ |
| 7 | **Probe:** $\overrightarrow{AF}\cdot\vec u=0$? | $36+36-72=0$ ✓ |

```mermaid
flowchart LR
  A["P = p + t·u"] --> B["AP = P − A"]
  B --> C["AP · u = 0 → t"]
  C --> D["t einsetzen"]
  D --> E["d = Länge von AP, F = Fußpunkt"]
```

## 2 · Gleicher Abstand mit Hilfsebene *(Ergänzung, Buch-Basisaufgabe 3 auf [[Merk#Seite 47]])*

**anwenden →** Ebene durch $A$ mit $\vec n=\vec u$, mit $g$ schneiden.
**machen ↓**

| # | Schritt | Beispiel (gleiche Aufgabe) |
| --- | --- | --- |
| 1 | Hilfsebene $H$: $\vec n=\vec u$, $A$ einsetzen | $9x_1+2x_2-6x_3=-153-34-12=-199$ |
| 2 | $g$ in $H$ einsetzen | $9(-4+9t)+2(3+2t)-6(8-6t)=-199$ → $121t-78=-199$ |
| 3 | $t$ → Fußpunkt $F$ | $t=-1$, $F(-13\vert1\vert14)$ |
| 4 | $d=\vert\overrightarrow{AF}\vert$ | $22$ |
| 5 | **Probe:** gleiches Ergebnis wie Verfahren 1 | ✓ |

## 3 · Abstand windschiefer Geraden *(Ergänzung)*

**anwenden →** $\vec n=\vec u\times\vec v$, dann wie Hesse.
**brauchen →** Geraden sind windschief (siehe [[AG-04 Geraden]]).
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | $\vec n=\vec u\times\vec v$ | $g:\begin{pmatrix}1\\2\\0\end{pmatrix}+t\begin{pmatrix}1\\1\\0\end{pmatrix}$, $h:\begin{pmatrix}0\\0\\3\end{pmatrix}+s\begin{pmatrix}0\\1\\1\end{pmatrix}$: $\vec n=\begin{pmatrix}1\\-1\\1\end{pmatrix}$ |
| 2 | Verbindungsvektor der Stützpunkte | $\begin{pmatrix}-1\\-2\\3\end{pmatrix}$ |
| 3 | $d=\frac{\vert(\vec q-\vec p)\cdot\vec n\vert}{\vert\vec n\vert}$ | $\frac{\vert-1+2+3\vert}{\sqrt3}=\frac4{\sqrt3}\approx2{,}31$ |
| 4 | **Probe:** $\vec n\cdot\vec u=0$ und $\vec n\cdot\vec v=0$ | ✓ |

> [!warning] Sonderfälle
> - $d=0$: $A$ liegt auf $g$.
> - **Parallele Geraden:** Stützpunkt der einen nehmen, Abstand Punkt–Gerade zur anderen.
> - Sich schneidende Geraden haben Abstand $0$.
> - Höhe im Dreieck $ABC$ = Abstand von $C$ zur Geraden $AB$.

## Bild dazu
Lot von $A$ auf $g$: $\overrightarrow{AF}\perp\vec u$.

```tikz
\begin{document}
\begin{tikzpicture}[scale=1.1]
\draw[blue,thick] (-3,0) -- (3.5,0) node[right] {$g$};
\draw[->,blue,very thick] (-2.5,0) -- (-1.3,0) node[below] {$\vec u$};
\fill (-2.5,0) circle (1.4pt) node[below] {$\vec p$};
\fill (0.8,2.2) circle (1.6pt) node[above] {$A$};
\fill (0.8,0) circle (1.6pt) node[below] {$F$};
\draw[dashed,thick] (0.8,0) -- (0.8,2.2) node[midway,right] {$d$};
\draw (0.8,0.25) -- (1.05,0.25) -- (1.05,0);
\draw[->,gray] (0.8,2.2) -- (2.4,0.05);
\fill[gray] (2.4,0) circle (1.3pt) node[below] {$P$};
\node[gray] at (2.3,1.3) {\small länger};
\end{tikzpicture}
\end{document}
```

## Typische Fehler

> [!warning] Fehler
> ❌ $\overrightarrow{AP}$ mit dem Stützvektor statt mit $\vec u$ malgenommen
> ✅ Senkrecht zur **Richtung** $\vec u$
>
> ❌ Vorzeichen bei $-\overrightarrow{OA}$ vergessen: $\begin{pmatrix}-17\\-17\\2\end{pmatrix}$ addiert
> ✅ $-\overrightarrow{OA}=\begin{pmatrix}17\\17\\-2\end{pmatrix}$
>
> ❌ $t$ als Abstand angegeben
> ✅ $t$ erst einsetzen, dann Länge

## Selbsttest

> [!question]- Welche Bedingung liefert $t$?
> $\overrightarrow{AP}\cdot\vec u=0$

> [!question]- Abstand von $P(1\vert2\vert3)$ zur $x_1$-Achse?
> Fußpunkt $(1\vert0\vert0)$, $d=\sqrt{4+9}=\sqrt{13}$.

> [!question]- Wie berechnest du die Höhe $h_c$ im Dreieck $ABC$?
> Abstand von $C$ zur Geraden durch $A$ und $B$.

## Bezug zu anderen Themen
- [[AG-08 Skalarprodukt und Orthogonalität]]: Senkrecht-Bedingung.
- [[AG-10 Abstände zu Ebenen]]: Hesse, Lotfußpunkt bei Ebenen.
- [[AG-12 Flächen und Volumina]]: Dreiecksfläche mit Höhe.

## Quelle
- Aufzeichnungen: [[Merk#Seite 47]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
