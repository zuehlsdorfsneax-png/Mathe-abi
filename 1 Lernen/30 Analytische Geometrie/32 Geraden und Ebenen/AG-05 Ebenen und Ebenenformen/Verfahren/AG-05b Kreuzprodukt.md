---
typ: verfahren
id: AG-05b
titel: "Kreuzprodukt"
aliases: [AG-05b]
thema: "[[AG-05 Ebenen und Ebenenformen]]"
braucht: ["[[AG-02a Rechnen mit Vektoren und Vektorkette]]", "[[AG-08a Orthogonalität prüfen]]"]
pdf: "[[AG-05b Kreuzprodukt.pdf]]"
tags: [verfahren/geometrie]
---

# AG-05b Kreuzprodukt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-05 Ebenen und Ebenenformen]] · A4-Blatt: [[AG-05b Kreuzprodukt.pdf|PDF]]

**braucht:** [[AG-02a Rechnen mit Vektoren und Vektorkette]] · [[AG-08a Orthogonalität prüfen]]

![[skizze-kreuzprodukt.svg|300]]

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

> [!warning] Sonderfälle
> - Kreuzprodukt $=\vec 0$: Vektoren kollinear, die Punkte liegen auf einer Geraden (kein Dreieck).

> [!warning] Aufpassen
> ❌ Reihenfolge im Kreuzschema vertauscht → falsches Vorzeichen in einer Zeile
> ✅ Immer Probe mit Skalarprodukt
>
> ❌ Beim Kürzen nur eine Zeile geteilt
> ✅ Alle drei Koordinaten durch dieselbe Zahl: $(36\vert28\vert68):4=(9\vert7\vert17)$

## Weiter mit
- [[AG-05c Parameterform in Koordinatenform]]

## Siehe auch
- [[AG-08b Senkrechten Vektor finden]]

## A4-Blatt
![[AG-05b Kreuzprodukt.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Merk#Seite 32\|Merk S. 32]] | [[Merk.pdf#page=32\|Seite 32 ansehen]] |
| [[Unbenannt#Seite 3\|Unbenannt S. 3]] | [[Unbenannt.pdf#page=3\|Seite 3 ansehen]] |
| [[Übung#Seite 8\|Übung S. 8]] | [[Übung.pdf#page=8\|Seite 8 ansehen]] |
<!-- quellen:end -->
