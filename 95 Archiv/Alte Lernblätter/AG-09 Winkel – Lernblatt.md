---
typ: lernblatt
id: AG-09
thema: "[[AG-09 Winkel]]"
quellen:
  - "[[Merk#Seite 25]]"
  - "[[Merk#Seite 27]]"
  - "[[Merk#Seite 28]]"
  - "[[Merk#Seite 40]]"
  - "[[Merk#Seite 41]]"
  - "[[Merk#Seite 42]]"
  - "[[Fotos Lernzettel#Foto 3]]"
stand: 2026-12-10
---

# AG-09 Winkel – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-09 Winkel]] · Übung: [[AG-09 Winkel – Übung]] · Karten: [[AG-09 Winkel – Karteikarten]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Skalarprodukt | $\begin{pmatrix}4\\2\\1\end{pmatrix}\cdot\begin{pmatrix}6\\7\\6\end{pmatrix}$ | Zeile mal Zeile, addieren | $44$ |
> | Betrag | $\begin{pmatrix}6\\7\\6\end{pmatrix}$ | Wurzel aus Quadratsumme | $\sqrt{121}=11$ |
> | Welche Vektoren? | Gerade → $\vec u$, Ebene → $\vec n$ | Stützvektoren spielen keine Rolle | |
> | TR | $\cos^{-1}$ bzw. $\sin^{-1}$ | Modus **DEG** | Winkel in Grad |

> [!important] Die drei Formeln ([[Merk#Seite 42]], [[Fotos Lernzettel#Foto 3]])
> | Winkel zwischen | Formel | Merkhilfe |
> | --- | --- | --- |
> | Gerade und Gerade | $\cos\alpha=\dfrac{\vert\vec u\cdot\vec v\vert}{\vert\vec u\vert\cdot\vert\vec v\vert}$ | zwei Richtungen → cos |
> | Ebene und Ebene | $\cos\alpha=\dfrac{\vert\vec n_1\cdot\vec n_2\vert}{\vert\vec n_1\vert\cdot\vert\vec n_2\vert}$ | zwei Normalen → cos |
> | Gerade und Ebene | $\sin\alpha=\dfrac{\vert\vec u\cdot\vec n\vert}{\vert\vec u\vert\cdot\vert\vec n\vert}$ | gemischt → **sin** |
>
> Der Betrag oben sorgt dafür, dass du den **kleineren** Winkel (≤ 90°) bekommst.

## 1 · Schnittwinkel zweier Geraden

**anwenden →** cos-Formel mit den Richtungsvektoren.
**brauchen →** Geraden, die sich schneiden (sonst gibt es keinen Schnittwinkel).
**machen ↓**

| # | Schritt | Beispiel ([[Merk#Seite 28]]) |
| --- | --- | --- |
| 1 | Richtungsvektoren | $\vec u=\begin{pmatrix}3\\0\\-1\end{pmatrix}$, $\vec v=\begin{pmatrix}1\\-2\\1\end{pmatrix}$ |
| 2 | Skalarprodukt (Betrag) | $\vert3+0-1\vert=2$ |
| 3 | Längen | $\sqrt{10}$, $\sqrt6$ |
| 4 | In die Formel, $\cos^{-1}$ | $\alpha=\cos^{-1}\frac{2}{\sqrt{60}}\approx75{,}0°$ |
| 5 | **Probe:** Ergebnis zwischen 0° und 90° | ✓ (ohne Betrag käme mit Gegenvektor $105°=180°-75°$) |

## 2 · Winkel zwischen Gerade und Ebene

**anwenden →** **sin**-Formel mit $\vec u$ und $\vec n$.
**brauchen →** Richtungsvektor der Geraden, Normalenvektor der Ebene.
**machen ↓**

| # | Schritt | Beispiel ([[Merk#Seite 41]]) |
| --- | --- | --- |
| 1 | $\vec n$ ablesen, $\vec u$ rausschreiben | $E:x_1-2x_2+x_3=5$: $\vec n=\begin{pmatrix}1\\-2\\1\end{pmatrix}$; $\vec u=\begin{pmatrix}0\\1\\-1\end{pmatrix}$ |
| 2 | $\vert\vec n\cdot\vec u\vert$ | $\vert0-2-1\vert=3$ |
| 3 | Längen | $\sqrt6$, $\sqrt2$ |
| 4 | $\sin^{-1}$ | $\alpha=\sin^{-1}\frac{3}{\sqrt{12}}=\sin^{-1}\frac{\sqrt3}{2}=60°$ |
| 5 | **Probe:** $0°\le\alpha\le90°$ | ✓ |

> [!tip] Warum sin?
> Der Normalenvektor steht senkrecht auf der Ebene. Der Winkel zwischen $\vec n$ und $g$ ist $90°-\alpha$, und $\cos(90°-\alpha)=\sin\alpha$ ([[Merk#Seite 41]]).

## 3 · Winkel zwischen zwei Ebenen

**anwenden →** cos-Formel mit den Normalenvektoren.
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | Normalenvektoren | $E_1:x_1+2x_2+x_3=3$, $E_2:x_1+x_2=0$: $\begin{pmatrix}1\\2\\1\end{pmatrix}$, $\begin{pmatrix}1\\1\\0\end{pmatrix}$ |
| 2 | $\vert\vec n_1\cdot\vec n_2\vert$ | $3$ |
| 3 | Längen | $\sqrt6$, $\sqrt2$ |
| 4 | $\cos^{-1}$ | $\alpha=\cos^{-1}\frac{3}{\sqrt{12}}=30°$ |
| 5 | **Probe:** $\le90°$ | ✓ |

```mermaid
flowchart TD
  A{"Was schneidet sich?"} -->|"Gerade / Gerade"| B["u, v → cos"]
  A -->|"Ebene / Ebene"| C["n1, n2 → cos"]
  A -->|"Gerade / Ebene"| D["u, n → sin"]
```

> [!warning] Sonderfälle
> - Skalarprodukt $=0$: Gerade/Gerade oder Ebene/Ebene **orthogonal** (90°); Gerade/Ebene: **parallel** (0°).
> - Vektoren kollinear: Geraden parallel (0°); bei Gerade/Ebene $\vec u=k\vec n$: Gerade **senkrecht** zur Ebene (90°).
> - Windschiefe Geraden haben keinen Schnittwinkel ([[Merk#Seite 40]]).

## Bild dazu
Winkel zwischen Gerade und Ebene: $\alpha$ zur Ebene, $90°-\alpha$ zum Normalenvektor.

```tikz
\begin{document}
\begin{tikzpicture}[scale=1.2]
\fill[blue!15] (-2.5,-0.4) -- (2.5,-0.4) -- (3.2,0.4) -- (-1.8,0.4) -- cycle;
\draw[blue] (-2.5,-0.4) -- (2.5,-0.4) -- (3.2,0.4) -- (-1.8,0.4) -- cycle;
\draw[->,violet,thick] (0,0) -- (0,2.2) node[above] {$\vec n$};
\draw[red,thick] (-1.5,-0.9) -- (2.25,1.35) node[right] {$g$};
\draw[dashed] (0,0) -- (2.25,0);
\draw (0.8,0) arc (0:31:0.8); \node at (1.1,0.2) {$\alpha$};
\draw (0,0.9) arc (90:31:0.9); \node at (0.35,1.05) {\small $90^\circ-\alpha$};
\fill (0,0) circle (1.5pt);
\end{tikzpicture}
\end{document}
```

## Typische Fehler

> [!warning] Fehler
> ❌ Bei Gerade–Ebene cos genommen → Winkel zum Normalenvektor
> ✅ Gerade–Ebene immer **sin**
>
> ❌ Ohne Betrag gerechnet, $129°$ als Schnittwinkel angegeben ([[Merk#Seite 28]], 8b)
> ✅ $180°-129°=51°$ oder gleich mit Betrag rechnen
>
> ❌ TR im Bogenmaß (RAD)
> ✅ Auf DEG stellen

## Selbsttest

> [!question]- Welche Formel für Gerade und Ebene?
> $\sin\alpha=\frac{\vert\vec u\cdot\vec n\vert}{\vert\vec u\vert\vert\vec n\vert}$

> [!question]- $\vec n_1\cdot\vec n_2=0$. Winkel der Ebenen?
> $90°$.

> [!question]- Winkel zwischen $\begin{pmatrix}1\\0\\0\end{pmatrix}$ und $\begin{pmatrix}1\\1\\0\end{pmatrix}$?
> $\cos\alpha=\frac{1}{\sqrt2}$ → $45°$.

## Bezug zu anderen Themen
- [[AG-08 Skalarprodukt und Orthogonalität]]: Skalarprodukt, 90°-Fall.
- [[AG-04 Geraden]]: erst prüfen, ob sich die Geraden schneiden.
- [[AG-06 Lagebeziehungen mit Ebenen]]: Durchstoßpunkt, Schnittgerade.

## Quelle
- Aufzeichnungen: [[Merk#Seite 25]], [[Merk#Seite 27]], [[Merk#Seite 28]], [[Merk#Seite 40]], [[Merk#Seite 41]], [[Merk#Seite 42]], [[Fotos Lernzettel#Foto 3]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
