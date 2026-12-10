---
typ: verfahren
id: AG-09c
titel: "Winkel zwischen zwei Ebenen"
aliases: [AG-09c]
thema: "[[AG-09 Winkel]]"
braucht: ["[[AG-09a Winkel zwischen Geraden]]", "[[AG-05c Parameterform in Koordinatenform]]"]
pdf: "[[AG-09c Winkel zwischen zwei Ebenen.pdf]]"
tags: [verfahren/geometrie]
---

# AG-09c Winkel zwischen zwei Ebenen

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-09 Winkel]] · A4-Blatt: [[AG-09c Winkel zwischen zwei Ebenen.pdf|PDF]]

**braucht:** [[AG-09a Winkel zwischen Geraden]] · [[AG-05c Parameterform in Koordinatenform]]

![[Merk-s41-2.png|300]]
*Merkheft S. 41*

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

## 1 · Winkel zwischen zwei Ebenen

**anwenden →** cos-Formel mit den Normalenvektoren.
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | Normalenvektoren | $E_1:x_1+2x_2+x_3=3$, $E_2:x_1+x_2=0$: $\begin{pmatrix}1\\2\\1\end{pmatrix}$, $\begin{pmatrix}1\\1\\0\end{pmatrix}$ |
| 2 | $\vert\vec n_1\cdot\vec n_2\vert$ | $3$ |
| 3 | Längen | $\sqrt6$, $\sqrt2$ |
| 4 | $\cos^{-1}$ | $\alpha=\cos^{-1}\frac{3}{\sqrt{12}}=30°$ |
| 5 | **Probe:** $\le90°$ | ✓ |

> [!warning] Sonderfälle
> - Skalarprodukt $=0$: Gerade/Gerade oder Ebene/Ebene **orthogonal** (90°); Gerade/Ebene: **parallel** (0°).
> - Vektoren kollinear: Geraden parallel (0°); bei Gerade/Ebene $\vec u=k\vec n$: Gerade **senkrecht** zur Ebene (90°).
> - Windschiefe Geraden haben keinen Schnittwinkel ([[Merk#Seite 40]]).

> [!warning] Aufpassen
> ❌ Bei Gerade–Ebene cos genommen → Winkel zum Normalenvektor
> ✅ Gerade–Ebene immer **sin**
>
> ❌ Ohne Betrag gerechnet, $129°$ als Schnittwinkel angegeben ([[Merk#Seite 28]], 8b)
> ✅ $180°-129°=51°$ oder gleich mit Betrag rechnen
>
> ❌ TR im Bogenmaß (RAD)
> ✅ Auf DEG stellen

## Siehe auch
- [[AG-09b Winkel zwischen Gerade und Ebene]]

## A4-Blatt
![[AG-09c Winkel zwischen zwei Ebenen.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Fotos Lernzettel#Foto 3\|Fotos Lernzettel, Foto 3]] | [[Foto-Winkel.jpg\|Foto ansehen]] |
| [[Merk#Seite 28\|Merk S. 28]] | [[Merk.pdf#page=28\|Seite 28 ansehen]] |
| [[Merk#Seite 40\|Merk S. 40]] | [[Merk.pdf#page=40\|Seite 40 ansehen]] |
| [[Merk#Seite 41\|Merk S. 41]] | [[Merk.pdf#page=41\|Seite 41 ansehen]] |
| [[Merk#Seite 42\|Merk S. 42]] | [[Merk.pdf#page=42\|Seite 42 ansehen]] |
<!-- quellen:end -->
