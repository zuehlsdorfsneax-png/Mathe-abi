---
typ: verfahren
id: AG-01b
titel: "Abstand und Mittelpunkt"
aliases: [AG-01b]
thema: "[[AG-01 Koordinatensystem und Körper]]"
braucht: ["[[AG-01a Punkte im Koordinatensystem]]"]
pdf: "[[AG-01b Abstand und Mittelpunkt.pdf]]"
tags: [verfahren/geometrie]
---

# AG-01b Abstand und Mittelpunkt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-01 Koordinatensystem und Körper]] · A4-Blatt: [[AG-01b Abstand und Mittelpunkt.pdf|PDF]]

**braucht:** [[AG-01a Punkte im Koordinatensystem]]

![[skizze-mittelpunkt.svg|300]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Punkt im Raum | $P(x_1\vert x_2\vert x_3)$ | 3 Zahlen: nach vorne, nach rechts, nach oben | $P(3\vert2\vert1)$ |
> | Verbindungsvektor | $P(1\vert2\vert3)$, $Q(4\vert4\vert4)$ | „Ende minus Anfang“ | $\overrightarrow{PQ}=\begin{pmatrix}3\\2\\1\end{pmatrix}$ |
> | Länge eines Vektors | $\begin{pmatrix}3\\2\\1\end{pmatrix}$ | Wurzel aus Summe der Quadrate | $\sqrt{9+4+1}=\sqrt{14}\approx3{,}74$ |
> 
> Achsen: $x_1$ schräg nach vorne, $x_2$ nach rechts, $x_3$ nach oben. Negative $x_1$-Achse gestrichelt.

## 1 · Abstand zweier Punkte (Streckenlänge)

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

## 2 · Mittelpunkt einer Strecke

**anwenden →** Zum Anfangspunkt den halben Verbindungsvektor addieren (oder Mittelwert der Koordinaten).
**brauchen →** beide Endpunkte.
**machen ↓**

| # | Schritt | Beispiel ([[Merk#Seite 13]], Aufgabe 3) |
| --- | --- | --- |
| 1 | Verbindungsvektor | $A(-1\vert0\vert1)$, $B(3\vert8\vert-3)$: $\overrightarrow{AB}=\begin{pmatrix}4\\8\\-4\end{pmatrix}$ |
| 2 | Halbieren | $0{,}5\cdot\overrightarrow{AB}=\begin{pmatrix}2\\4\\-2\end{pmatrix}$ |
| 3 | Zu $A$ addieren | $M_c=\vec A+0{,}5\overrightarrow{AB}=(1\vert4\vert-1)$ |
| 4 | **Probe:** Mittelwert der Koordinaten | $\left(\frac{-1+3}2\middle\vert\frac{0+8}2\middle\vert\frac{1-3}2\right)=(1\vert4\vert-1)$ ✓ |

> [!warning] Aufpassen
> ❌ Verbindungsvektor „Anfang minus Ende“: $\overrightarrow{PQ}=\vec P-\vec Q$
> ✅ „Ende minus Anfang“: $\overrightarrow{PQ}=\vec Q-\vec P$ (für die Länge egal, für Richtung und Mittelpunkt nicht)
>
> ❌ Beim Betrag negative Zahlen ohne Klammer quadriert: $-4^2=-16$
> ✅ $(-4)^2=16$
>
> ❌ Punkt mit $x_3=0$ „auf der $x_3$-Achse“
> ✅ $x_3=0$ heißt: liegt **im Boden** ($x_1x_2$-Ebene)

## Weiter mit
- [[AG-10b Lotfußpunktverfahren]]
- [[AG-11 Abstand Punkt–Gerade]]

## A4-Blatt
![[AG-01b Abstand und Mittelpunkt.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Merk#Seite 8\|Merk S. 8]] | [[Merk.pdf#page=8\|Seite 8 ansehen]] |
| [[Merk#Seite 13\|Merk S. 13]] | [[Merk.pdf#page=13\|Seite 13 ansehen]] |
<!-- quellen:end -->
