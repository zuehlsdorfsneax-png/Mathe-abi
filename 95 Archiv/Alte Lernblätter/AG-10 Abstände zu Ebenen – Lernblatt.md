---
typ: lernblatt
id: AG-10
thema: "[[AG-10 Abstände zu Ebenen]]"
quellen:
  - "[[Merk#Seite 42]]"
  - "[[Merk#Seite 43]]"
  - "[[Merk#Seite 44]]"
  - "[[Merk#Seite 45]]"
  - "[[Merk#Seite 46]]"
  - "[[Fotos Lernzettel#Foto 2]]"
stand: 2026-12-10
---

# AG-10 Abstände zu Ebenen – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-10 Abstände zu Ebenen]] · Übung: [[AG-10 Abstände zu Ebenen – Übung]] · Karten: [[AG-10 Abstände zu Ebenen – Karteikarten]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Abstand zweier Punkte | $P_1,P_2$ | $\vert\overrightarrow{P_1P_2}\vert=\sqrt{\Delta x_1^2+\Delta x_2^2+\Delta x_3^2}$ | Länge ([[Merk#Seite 42]]) |
> | $\vec n$ aus Koordinatenform | $E:2x_1+x_2-2x_3=4$ | Zahlen vor $x_1,x_2,x_3$ | $\vec n=\begin{pmatrix}2\\1\\-2\end{pmatrix}$ |
> | $\vec n$ aus Parameterform | $\vec u\times\vec v$ | Kreuzprodukt | dann Punkt einsetzen → Koordinatenform |
> | Länge von $\vec n$ | $\begin{pmatrix}2\\1\\-2\end{pmatrix}$ | $\sqrt{4+1+4}$ | $\vert\vec n\vert=3$ |

> [!important] Zwei Wege ([[Merk#Seite 45]])
> **Lotfußpunktverfahren** liefert Abstand **und** Fußpunkt.
> **Hessesche Normalform** liefert nur den Abstand, aber schneller:
> $$d(A,E)=\frac{\vert n_1a_1+n_2a_2+n_3a_3-d\vert}{\vert\vec n\vert}\quad\text{für } E:n_1x_1+n_2x_2+n_3x_3=d$$

## 1 · Abstand mit Hesse (nur Abstand gefragt)

**anwenden →** Hessesche Normalform.
**brauchen →** $E$ in Koordinatenform, Punkt $A$.
**machen ↓**

| # | Schritt | Beispiel ([[Fotos Lernzettel#Foto 2]]) |
| --- | --- | --- |
| 1 | Länge von $\vec n$ | $E:2x_1+x_2-2x_3=4$, $\vert\vec n\vert=\sqrt{4+1+4}=3$ |
| 2 | Koordinatengleichung nach $0$ umstellen | $2x_1+x_2-2x_3-4=0$ |
| 3 | Durch $\vert\vec n\vert$ teilen | $\frac{2x_1+x_2-2x_3-4}{3}=0$ |
| 4 | Punkt einsetzen, Betrag = Abstand | $A(2\vert2\vert2)$: $\frac{\vert4+2-4-4\vert}{3}=\frac23$ |
| 5 | **Probe:** Ergebnis $0$? | dann liegt $A$ in $E$; hier $\frac23>0$ ✓ |

## 2 · Lotfußpunktverfahren (Abstand + Fußpunkt)

**anwenden →** Lotgerade durch $A$ mit Richtung $\vec n$, mit $E$ schneiden ([[Merk#Seite 43]]).
**brauchen →** $E$ in Koordinatenform.
**machen ↓**

| # | Schritt | Beispiel ([[Fotos Lernzettel#Foto 2]]) |
| --- | --- | --- |
| 1 | $\vec n$ bestimmen | $\vec n=\begin{pmatrix}2\\1\\-2\end{pmatrix}$ |
| 2 | Lotgerade: Punkt + $t\cdot\vec n$ | $l:\vec x=\begin{pmatrix}2\\2\\2\end{pmatrix}+t\begin{pmatrix}2\\1\\-2\end{pmatrix}$ |
| 3 | $l$ in $E$ einsetzen, $t$ ausrechnen | $2(2+2t)+(2+t)-2(2-2t)=4$ → $9t=2$ → $t=\frac29$ |
| 4 | $t$ in $l$ → Fußpunkt $F$ | $F\left(\frac{22}9\middle\vert\frac{20}9\middle\vert\frac{14}9\right)$ |
| 5 | Verbindungsvektor, Länge = Abstand | $\overrightarrow{AF}=\frac29\vec n$, $d=\frac29\cdot3=\frac23$ |
| 6 | **Probe:** $F$ in $E$ einsetzen; gleich wie Hesse? | $\frac{44}9+\frac{20}9-\frac{28}9=4$ ✓, $\frac23$ ✓ |

> [!tip] Abkürzung
> $d=\vert t\vert\cdot\vert\vec n\vert$: Du musst $\overrightarrow{AF}$ nicht extra ausrechnen.

```mermaid
flowchart TD
  A{"Was ist gefragt?"} -->|"nur Abstand"| B["Hesse: einsetzen, durch Länge von n"]
  A -->|"auch Fußpunkt"| C["Lotgerade A + t·n"]
  C --> D["in E einsetzen → t"]
  D --> E["t in Lotgerade → F"]
  E --> G["d = |t| · |n|"]
```

## 3 · Abstand paralleler Objekte *(Ergänzung)*

**anwenden →** auf Punkt–Ebene zurückführen.
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | Prüfen: wirklich parallel? | $g:\vec x=\begin{pmatrix}1\\0\\5\end{pmatrix}+t\begin{pmatrix}1\\0\\1\end{pmatrix}$, $E:2x_1+x_2-2x_3=4$: $\vec n\cdot\vec u=2+0-2=0$ ✓ |
| 2 | Einen Punkt nehmen (Stützpunkt) | $(1\vert0\vert5)$ |
| 3 | Abstand Punkt–Ebene | $\frac{\vert2+0-10-4\vert}3=4$ |
| 4 | **Probe:** zweiten Punkt nehmen | $t=1$: $(2\vert0\vert6)$: $\frac{\vert4-12-4\vert}3=4$ ✓ |

> [!warning] Sonderfälle
> - Abstand $=0$: Punkt liegt in der Ebene (z. B. [[Merk#Seite 46]] 5c).
> - Ebenen in Normalenform $\vec x\cdot\vec n=5$: einfach ausmultiplizieren → Koordinatenform.
> - Schneiden sich Gerade und Ebene (oder zwei Ebenen), ist der Abstand $0$.
> - Parallele Ebenen mit gleichem $\vec n$: $d=\frac{\vert d_2-d_1\vert}{\vert\vec n\vert}$.

## Bild dazu
Lot von $A$ auf $E$: Fußpunkt $F$, Abstand $d=\vert\overrightarrow{AF}\vert$.

```tikz
\begin{document}
\begin{tikzpicture}[scale=1.1]
\fill[blue!12] (-3,-0.6) -- (2.2,-0.6) -- (3.2,0.6) -- (-2,0.6) -- cycle;
\draw[blue] (-3,-0.6) -- (2.2,-0.6) -- (3.2,0.6) -- (-2,0.6) -- cycle;
\node[blue] at (2.9,-0.3) {$E$};
\fill (0,2.3) circle (1.6pt) node[left] {$A$};
\fill (0,0) circle (1.6pt) node[below left] {$F$};
\draw[dashed,thick] (0,0) -- (0,2.3) node[midway,right] {$d$};
\draw[->,red,thick] (0.9,0) -- (0.9,1.1) node[right] {$\vec n$};
\draw (0,0.25) -- (0.25,0.25) -- (0.25,0);
\draw[->,gray] (-1.8,0) -- (0,2.3);
\fill (-1.8,0) circle (1.3pt) node[below] {$P$};
\end{tikzpicture}
\end{document}
```

Eigener Lernzettel dazu:

![[Foto-Hesse-Abstand-Lotfuss.jpg|400]]

## Typische Fehler

> [!warning] Fehler
> ❌ Gerade in $E$ eingesetzt und dabei Zeile vertauscht: $-3(3-3r)$ statt $-3(2-3r)$ ([[Merk#Seite 46]] 5b)
> ✅ Lotgerade Zeile für Zeile abschreiben: $x_3=2-3r$ → $r=\frac57$, $d=\frac{10}{\sqrt{14}}\approx2{,}67$
>
> ❌ Beim Umstellen falsch geteilt: aus $14r=13$ wird $r=\frac{14}{13}$
> ✅ $r=\frac{13}{14}$
>
> ❌ Betrag vergessen → negativer Abstand
> ✅ Abstand ist immer $\ge0$
>
> ❌ Nicht durch $\vert\vec n\vert$ geteilt
> ✅ Nur wenn $\vert\vec n\vert=1$, darf das wegfallen

## Selbsttest

> [!question]- $E:x_1+2x_2+2x_3=6$, $S(4\vert5\vert6)$. Abstand?
> $\frac{\vert4+10+12-6\vert}{3}=\frac{20}{3}$

> [!question]- Wozu Lotfußpunktverfahren, wenn Hesse schneller ist?
> Wenn der Fußpunkt $F$ gefragt ist (z. B. für Spiegelung oder Pyramidenhöhe mit Fußpunkt).

> [!question]- Hesse liefert $0$. Was heißt das?
> Der Punkt liegt in der Ebene.

## Bezug zu anderen Themen
- [[AG-05 Ebenen und Ebenenformen]]: Koordinatenform, $\vec n$.
- [[AG-11 Abstände zu Geraden]]: Abstand Punkt–Gerade.
- [[AG-12 Flächen und Volumina]]: Pyramidenhöhe = Abstand Spitze–Grundfläche.
- [[AG-06 Lagebeziehungen mit Ebenen]]: Durchstoßpunkt (gleiche Rechnung wie Schritt 3).

## Quelle
- Aufzeichnungen: [[Merk#Seite 42]], [[Merk#Seite 43]], [[Merk#Seite 44]], [[Merk#Seite 45]], [[Merk#Seite 46]], [[Fotos Lernzettel#Foto 2]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
