---
typ: verfahren
id: AG-12
titel: "Besonderes Viereck erkennen"
aliases: [AG-12]
thema: "[[AG-12 Flächen und Volumina]]"
braucht: ["[[AG-02a Rechnen mit Vektoren und Vektorkette]]", "[[AG-02b Betrag eines Vektors]]", "[[AG-08a Orthogonalität prüfen]]"]
pdf: "[[AG-12 Besonderes Viereck erkennen.pdf]]"
tags: [verfahren/geometrie]
---

# AG-12 Besonderes Viereck erkennen

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-12 Flächen und Volumina]] · A4-Blatt: [[AG-12 Besonderes Viereck erkennen.pdf|PDF]]

**braucht:** [[AG-02a Rechnen mit Vektoren und Vektorkette]] · [[AG-02b Betrag eines Vektors]] · [[AG-08a Orthogonalität prüfen]]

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

## 1 · Besonderes Viereck erkennen ([[Merk#Seite 46]] Aufgabe 10)

**anwenden →** Seitenvektoren vergleichen, Längen, Skalarprodukte.
**machen ↓**

| # | Schritt | Beispiel a) $A(1\vert-8\vert-4)$, $B(5\vert0\vert4)$, $C(13\vert-8\vert8)$, $D(9\vert-16\vert0)$ |
| --- | --- | --- |
| 1 | $\overrightarrow{AB}=\overrightarrow{DC}$? → Parallelogramm | $\begin{pmatrix}4\\8\\8\end{pmatrix}=\begin{pmatrix}4\\8\\8\end{pmatrix}$ ✓ |
| 2 | $\overrightarrow{AB}\cdot\overrightarrow{AD}=0$? → Rechteck | $\overrightarrow{AD}=\begin{pmatrix}8\\-8\\4\end{pmatrix}$: $32-64+32=0$ ✓ |
| 3 | $\vert\overrightarrow{AB}\vert=\vert\overrightarrow{AD}\vert$? → Raute | $12=12$ ✓ → **Quadrat** |
| 4 | Fläche | $12\cdot12=144$ |
| 5 | **Probe:** $\vert\overrightarrow{AB}\times\overrightarrow{AD}\vert$ | $144$ ✓ |

> [!warning] Sonderfälle
> - Kreuzprodukt $=\vec 0$: Vektoren kollinear, die Punkte liegen auf einer Geraden (kein Dreieck).
> - Beim Dreieck die $\frac12$ nicht vergessen, bei der Dreieckspyramide $\frac16$.
> - Viereck: erst prüfen, ob es überhaupt ein Parallelogramm ist, sonst gilt $\vert\vec a\times\vec b\vert$ nicht.

> [!warning] Aufpassen
> ❌ Reihenfolge im Kreuzschema vertauscht → falsches Vorzeichen in einer Zeile
> ✅ Immer Probe mit Skalarprodukt
>
> ❌ Seitenvektoren wild gemischt ($\overrightarrow{AB}$ und $\overrightarrow{CD}$ beim Dreieck)
> ✅ Beide Vektoren vom selben Eckpunkt aus
>
> ❌ Beim Kürzen nur eine Zeile geteilt
> ✅ Alle drei Koordinaten durch dieselbe Zahl: $(36\vert28\vert68):4=(9\vert7\vert17)$

## A4-Blatt
![[AG-12 Besonderes Viereck erkennen.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Merk#Seite 32\|Merk S. 32]] | [[Merk.pdf#page=32\|Seite 32 ansehen]] |
| [[Merk#Seite 46\|Merk S. 46]] | [[Merk.pdf#page=46\|Seite 46 ansehen]] |
| [[Unbenannt#Seite 3\|Unbenannt S. 3]] | [[Unbenannt.pdf#page=3\|Seite 3 ansehen]] |
<!-- quellen:end -->
