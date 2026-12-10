---
typ: lernblatt
id: AG-01
thema: "[[AG-01 Koordinatensystem und Körper]]"
quellen:
  - "[[Merk#Seite 1]]"
  - "[[Merk#Seite 3]]"
  - "[[Merk#Seite 4]]"
  - "[[Merk#Seite 5]]"
  - "[[Merk#Seite 6]]"
  - "[[Merk#Seite 8]]"
  - "[[Merk#Seite 13]]"
stand: 2026-12-10
---

# AG-01 Koordinatensystem und Körper – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-01 Koordinatensystem und Körper]] · Übung: [[AG-01 Koordinatensystem und Körper – Übung]] · Karten: [[AG-01 Koordinatensystem und Körper – Karteikarten]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Punkt im Raum | $P(x_1\vert x_2\vert x_3)$ | 3 Zahlen: nach vorne, nach rechts, nach oben | $P(3\vert2\vert1)$ |
> | Verbindungsvektor | $P(1\vert2\vert3)$, $Q(4\vert4\vert4)$ | „Ende minus Anfang“ | $\overrightarrow{PQ}=\begin{pmatrix}3\\2\\1\end{pmatrix}$ |
> | Länge eines Vektors | $\begin{pmatrix}3\\2\\1\end{pmatrix}$ | Wurzel aus Summe der Quadrate | $\sqrt{9+4+1}=\sqrt{14}\approx3{,}74$ |
>
> Achsen: $x_1$ schräg nach vorne, $x_2$ nach rechts, $x_3$ nach oben. Negative $x_1$-Achse gestrichelt.

## 1 · Punkt einzeichnen

**anwenden →** „Treppe“ vom Ursprung aus: erst $x_1$, dann $x_2$, dann $x_3$.
**brauchen →** Koordinatensystem; auf der $x_1$-Achse ist 1 Einheit kürzer gezeichnet (schräg).
**machen ↓**

| # | Schritt | Beispiel ([[Merk#Seite 4]]) |
| --- | --- | --- |
| 1 | Auf der $x_1$-Achse $x_1$ Einheiten nach vorne | 3 nach vorne |
| 2 | Parallel zur $x_2$-Achse $x_2$ Einheiten nach rechts | 2 nach rechts |
| 3 | Parallel zur $x_3$-Achse $x_3$ Einheiten nach oben | 1 nach oben → $P(3\vert2\vert1)$ |
| 4 | **Probe:** Hilfslinien bilden einen „Kasten“-Weg, Punkt am Ende | ✓ |

```tikz
\begin{document}
\begin{tikzpicture}[x={(-0.5cm,-0.5cm)},y={(1cm,0cm)},z={(0cm,1cm)},scale=1.2]
\draw[->] (0,0,0) -- (4,0,0) node[below left] {$x_1$};
\draw[->] (0,0,0) -- (0,3.5,0) node[right] {$x_2$};
\draw[->] (0,0,0) -- (0,0,2.5) node[above] {$x_3$};
\draw[dashed] (0,0,0) -- (-1.5,0,0);
\draw[red,thick] (0,0,0) -- (3,0,0);
\draw[blue,thick] (3,0,0) -- (3,2,0);
\draw[orange,thick] (3,2,0) -- (3,2,1);
\fill (3,2,1) circle (2pt) node[right] {$P(3|2|1)$};
\end{tikzpicture}
\end{document}
```

## 2 · Lage eines Punkts erkennen

**anwenden →** Schauen, welche Koordinaten $0$ sind.
**brauchen →** nur die Koordinaten.
**machen ↓**

| # | Schritt | Beispiel ([[Merk#Seite 5]]) |
| --- | --- | --- |
| 1 | Zwei Koordinaten sind 0 → Punkt liegt auf der Achse der dritten | $Q(3\vert0\vert0)$ → $x_1$-Achse |
| 2 | Eine Koordinate ist 0 → Punkt liegt in der Ebene der beiden anderen | $R(2\vert5\vert0)$ → $x_1x_2$-Ebene |
| 3 | Keine ist 0 → Punkt liegt „frei“ im Raum | $P(3\vert2\vert1)$ |
| 4 | **Probe:** Punkt einzeichnen, liegt er auf der Achse/Ebene? | ✓ |

> [!important] Achsen und Koordinatenebenen
> | liegt auf / in | Bedingung |
> | --- | --- |
> | $x_1$-Achse | $x_2=x_3=0$ |
> | $x_2$-Achse | $x_1=x_3=0$ |
> | $x_3$-Achse | $x_1=x_2=0$ |
> | $x_1x_2$-Ebene („Boden“) | $x_3=0$ |
> | $x_1x_3$-Ebene | $x_2=0$ |
> | $x_2x_3$-Ebene | $x_1=0$ |

## 3 · Abstand zweier Punkte (Streckenlänge)

**anwenden →** Länge des Verbindungsvektors.
**brauchen →** beide Punkte.
**machen ↓**

| # | Schritt | Beispiel ([[Merk#Seite 8]]) |
| --- | --- | --- |
| 1 | Verbindungsvektor „Ende minus Anfang“ | $P(1\vert2\vert3)$, $Q(4\vert4\vert4)$: $\overrightarrow{PQ}=\begin{pmatrix}3\\2\\1\end{pmatrix}$ |
| 2 | Jede Zeile quadrieren, addieren | $9+4+1=14$ |
| 3 | Wurzel ziehen | $\vert\overrightarrow{PQ}\vert=\sqrt{14}\approx3{,}74$ |
| 4 | **Probe:** Ergebnis positiv, nicht größer als die Summe der Beträge der Zeilen | $3{,}74\le6$ ✓ |

> [!important] Formel
> $$\overline{PQ}=\vert\overrightarrow{PQ}\vert=\sqrt{(q_1-p_1)^2+(q_2-p_2)^2+(q_3-p_3)^2}$$

## 4 · Mittelpunkt einer Strecke

**anwenden →** Zum Anfangspunkt den halben Verbindungsvektor addieren (oder Mittelwert der Koordinaten).
**brauchen →** beide Endpunkte.
**machen ↓**

| # | Schritt | Beispiel ([[Merk#Seite 13]], Aufgabe 3) |
| --- | --- | --- |
| 1 | Verbindungsvektor | $A(-1\vert0\vert1)$, $B(3\vert8\vert-3)$: $\overrightarrow{AB}=\begin{pmatrix}4\\8\\-4\end{pmatrix}$ |
| 2 | Halbieren | $0{,}5\cdot\overrightarrow{AB}=\begin{pmatrix}2\\4\\-2\end{pmatrix}$ |
| 3 | Zu $A$ addieren | $M_c=\vec A+0{,}5\overrightarrow{AB}=(1\vert4\vert-1)$ |
| 4 | **Probe:** Mittelwert der Koordinaten | $\left(\frac{-1+3}2\middle\vert\frac{0+8}2\middle\vert\frac{1-3}2\right)=(1\vert4\vert-1)$ ✓ |

> [!warning] Sonderfälle
> - Teilverhältnis *(Ergänzung)*: $T$ teilt $AB$ im Verhältnis $1:3$ → $\vec T=\vec A+\frac14\overrightarrow{AB}$ (1 von 4 Teilen).
> - Fehlender Eckpunkt im Parallelogramm $ABCD$ *(Ergänzung)*: $\vec D=\vec A+\overrightarrow{BC}$.

## Körper im Raum *(Ergänzung)*
Würfel, Quader, Pyramide: Eckpunkte über die Kantenlängen ablesen. Würfel mit Kante 4 und $A$ im Ursprung: $A(0\vert0\vert0)$, $B(4\vert0\vert0)$, $C(4\vert4\vert0)$, $D(0\vert4\vert0)$, oben dieselben mit $x_3=4$ ($E$ bis $H$). Volumen und Flächen: [[AG-12 Flächen und Volumina]].

## Typische Fehler

> [!warning] Fehler
> ❌ Verbindungsvektor „Anfang minus Ende“: $\overrightarrow{PQ}=\vec P-\vec Q$
> ✅ „Ende minus Anfang“: $\overrightarrow{PQ}=\vec Q-\vec P$ (für die Länge egal, für Richtung und Mittelpunkt nicht)
>
> ❌ Beim Betrag negative Zahlen ohne Klammer quadriert: $-4^2=-16$
> ✅ $(-4)^2=16$
>
> ❌ Punkt mit $x_3=0$ „auf der $x_3$-Achse“
> ✅ $x_3=0$ heißt: liegt **im Boden** ($x_1x_2$-Ebene)

## Selbsttest

> [!question]- Wo liegt $P(0\vert0\vert-2)$?
> Auf der $x_3$-Achse (unterhalb des Ursprungs).

> [!question]- Abstand von $O$ zu $Q(4\vert4\vert4)$?
> $\sqrt{48}=4\sqrt3\approx6{,}93$.

> [!question]- Mittelpunkt von $A(2\vert0\vert4)$ und $B(0\vert6\vert0)$?
> $M(1\vert3\vert2)$.

## Bezug zu anderen Themen
- [[AG-02 Vektoren und Rechenregeln]]: Verbindungsvektor und Betrag.
- [[AG-03 Lineare Abhängigkeit]]: Seitenmitten-Aufgabe, Kollinearität.
- [[AG-12 Flächen und Volumina]]: Körper berechnen.

## Quelle
- Aufzeichnungen: [[Merk#Seite 1]], [[Merk#Seite 3]], [[Merk#Seite 4]], [[Merk#Seite 5]], [[Merk#Seite 6]], [[Merk#Seite 8]], [[Merk#Seite 13]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
