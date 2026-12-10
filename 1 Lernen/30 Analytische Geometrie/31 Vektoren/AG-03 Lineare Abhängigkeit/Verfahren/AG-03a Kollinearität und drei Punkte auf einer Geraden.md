---
typ: verfahren
id: AG-03a
titel: "Kollinearität und drei Punkte auf einer Geraden"
aliases: [AG-03a]
thema: "[[AG-03 Lineare Abhängigkeit]]"
braucht: ["[[AG-02a Rechnen mit Vektoren und Vektorkette]]"]
pdf: "[[AG-03a Kollinearität und drei Punkte auf einer Geraden.pdf]]"
tags: [verfahren/geometrie]
---

# AG-03a Kollinearität und drei Punkte auf einer Geraden

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-03 Lineare Abhängigkeit]] · A4-Blatt: [[AG-03a Kollinearität und drei Punkte auf einer Geraden.pdf|PDF]]

**braucht:** [[AG-02a Rechnen mit Vektoren und Vektorkette]]

![[skizze-kollinear.svg|300]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Vielfaches | $\vec u=r\cdot\vec v$ | jede Zeile durch die passende Zeile teilen | überall dasselbe $r$? |
> | Linearkombination | $\vec w=r\vec u+s\vec v$ | Vektoren mal Zahlen, addiert | z. B. $\vec u+2\vec v$ |
> | Verbindungsvektor | $A$, $B$ | Ende minus Anfang | $\overrightarrow{AB}$ |

## 1 · Kollinearität prüfen (zwei Vektoren)

**anwenden →** Ansatz $\vec u=r\cdot\vec v$, jede Zeile nach $r$ auflösen.
**brauchen →** zwei Vektoren.
**machen ↓**

| # | Schritt | Beispiel ([[Merk#Seite 12]]) |
| --- | --- | --- |
| 1 | Ansatz aufschreiben | $\begin{pmatrix}1\\2\\3\end{pmatrix}=r\cdot\begin{pmatrix}2\\4\\6\end{pmatrix}$ |
| 2 | Jede Zeile nach $r$ auflösen | $1=2r$, $2=4r$, $3=6r$ |
| 3 | Vergleichen | überall $r=\frac12$ |
| 4 | Gleiches $r$ → **kollinear** (Pfeile parallel), verschiedene → nicht kollinear | kollinear ✓ |
| 5 | **Probe:** $r\cdot\vec v$ ausrechnen | $\frac12\begin{pmatrix}2\\4\\6\end{pmatrix}=\begin{pmatrix}1\\2\\3\end{pmatrix}$ ✓ |

## 2 · Drei Punkte auf einer Geraden?

**anwenden →** $\overrightarrow{AB}$ und $\overrightarrow{AC}$ auf Kollinearität prüfen.
**brauchen →** drei Punkte.
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | Zwei Verbindungsvektoren vom selben Punkt | $A(1\vert2\vert3)$, $B(3\vert3\vert1)$, $C(7\vert5\vert-3)$: $\overrightarrow{AB}=\begin{pmatrix}2\\1\\-2\end{pmatrix}$, $\overrightarrow{AC}=\begin{pmatrix}6\\3\\-6\end{pmatrix}$ |
| 2 | Kollinear? | $\overrightarrow{AC}=3\overrightarrow{AB}$ ✓ |
| 3 | Kollinear → auf einer Geraden; sonst **spannen sie eine Ebene auf** | auf einer Geraden |
| 4 | **Probe:** $\vec A+3\overrightarrow{AB}=\vec C$ | $(7\vert5\vert-3)$ ✓ |

> [!tip] Merke ([[Übung#Seite 2]])
> „Aufspannen bedeutet, dass die Richtungsvektoren nicht kollinear sind und sich wörtlich aufspannen wie eine Schere.“

> [!warning] Sonderfälle
> - Eine Zeile ist bei beiden 0 (z. B. $\begin{pmatrix}2\\0\\4\end{pmatrix}$, $\begin{pmatrix}1\\0\\2\end{pmatrix}$) → diese Zeile liefert kein $r$, nur die anderen vergleichen.
> - Nur bei einem Vektor ist die Zeile 0 → **nicht** kollinear.
> - Der Nullvektor ist zu jedem Vektor kollinear.

> [!warning] Aufpassen
> ❌ Nur eine Zeile geprüft und „kollinear“ geschrieben
> ✅ $r$ muss in **allen** Zeilen gleich sein
>
> ❌ Bei drei Vektoren nur paarweise Kollinearität geprüft
> ✅ Drei Vektoren können komplanar sein, obwohl keine zwei kollinear sind: LGS lösen

## Weiter mit
- [[AG-03b Lineare Abhängigkeit dreier Vektoren]]
- [[AG-04b Lage zweier Geraden und Schnittpunkt]]
- [[AG-05a Ebene aus drei Punkten]]

## A4-Blatt
![[AG-03a Kollinearität und drei Punkte auf einer Geraden.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Merk#Seite 12\|Merk S. 12]] | [[Merk.pdf#page=12\|Seite 12 ansehen]] |
| [[Übung#Seite 2\|Übung S. 2]] | [[Übung.pdf#page=2\|Seite 2 ansehen]] |
<!-- quellen:end -->
