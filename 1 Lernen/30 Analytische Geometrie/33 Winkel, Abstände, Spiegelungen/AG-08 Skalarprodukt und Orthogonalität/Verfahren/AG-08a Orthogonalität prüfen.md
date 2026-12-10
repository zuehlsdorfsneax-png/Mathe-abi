---
typ: verfahren
id: AG-08a
titel: "Orthogonalität prüfen"
aliases: [AG-08a]
thema: "[[AG-08 Skalarprodukt und Orthogonalität]]"
braucht: ["[[AG-02a Rechnen mit Vektoren und Vektorkette]]"]
pdf: "[[AG-08a Orthogonalität prüfen.pdf]]"
tags: [verfahren/geometrie]
---

# AG-08a Orthogonalität prüfen

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-08 Skalarprodukt und Orthogonalität]] · A4-Blatt: [[AG-08a Orthogonalität prüfen.pdf|PDF]]

**braucht:** [[AG-02a Rechnen mit Vektoren und Vektorkette]]

![[skizze-orthogonal.svg|300]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Skalarprodukt | $\begin{pmatrix}-4\\1\\1\end{pmatrix}\cdot\begin{pmatrix}2\\9\\-1\end{pmatrix}$ | Zeile mal Zeile, alles addieren | $-8+9-1=0$ (eine **Zahl**) |
> | Orthogonal? | Skalarprodukt $=0$ | ja → senkrecht | $\vec a\perp\vec b$ |
> | Vektor mit sich selbst | $\vec a\cdot\vec a$ | = Länge zum Quadrat | $\vert\vec a\vert^2$ |

> [!important] Satz ([[Merk#Seite 26]])
> Zwei Vektoren $\vec a,\vec b\neq\vec 0$ sind genau dann orthogonal, wenn
> $$\vec a\cdot\vec b=a_1b_1+a_2b_2+a_3b_3=0.$$
> Allgemein gilt $\vec a\cdot\vec b=\vert\vec a\vert\cdot\vert\vec b\vert\cdot\cos\alpha$ ([[Merk#Seite 27]]).

## 1 · Orthogonalität prüfen

**anwenden →** Skalarprodukt ausrechnen.
**brauchen →** zwei Vektoren (bei Geraden: die Richtungsvektoren).
**machen ↓**

| # | Schritt | Beispiel ([[Merk#Seite 28]], 8c) |
| --- | --- | --- |
| 1 | Richtungsvektoren rausschreiben | $\vec u=\begin{pmatrix}7\\-2\\3\end{pmatrix}$, $\vec v=\begin{pmatrix}1\\2\\-1\end{pmatrix}$ |
| 2 | Zeile mal Zeile | $7\cdot1+(-2)\cdot2+3\cdot(-1)$ |
| 3 | Addieren | $7-4-3=0$ |
| 4 | $0$ → orthogonal, sonst nicht | orthogonal |
| 5 | **Probe** (bei Geraden): schneiden sie sich? Sonst nur „orthogonal windschief“ | Schnittpunkt $(-2\vert0\vert3)$ ([[Merk#Seite 40]]) ✓ |

## 2 · Fehlende Koordinate für Orthogonalität

**anwenden →** Skalarprodukt $=0$ setzen und nach der Unbekannten auflösen.
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | Ansatz | $\begin{pmatrix}2\\-1\\4\end{pmatrix}\cdot\begin{pmatrix}b_1\\4\\-1\end{pmatrix}=0$ |
| 2 | Ausrechnen | $2b_1-4-4=0$ |
| 3 | Auflösen | $b_1=4$ |
| 4 | **Probe** | $8-4-4=0$ ✓ |

> [!warning] Sonderfälle
> - Der Nullvektor ist ausgeschlossen (Skalarprodukt immer 0, aber keine Richtung).
> - Geraden mit $\vec u\cdot\vec v=0$, die sich nicht schneiden, sind windschief (stehen nur „senkrecht übereinander“).
> - Skalarprodukt ist eine Zahl, kein Vektor (Kreuzprodukt ist ein Vektor).

> [!warning] Aufpassen
> ❌ Skalarprodukt als Vektor geschrieben: $\begin{pmatrix}a_1b_1\\a_2b_2\\a_3b_3\end{pmatrix}$
> ✅ Die drei Produkte **addieren**: eine Zahl
>
> ❌ Bei Geraden die Stützvektoren multipliziert
> ✅ Immer die **Richtungs**vektoren
>
> ❌ Gerade orthogonal zur Ebene, weil $\vec u\cdot\vec n=0$
> ✅ $\vec u\cdot\vec n=0$ heißt **parallel**; orthogonal ist $\vec u=k\vec n$

## Weiter mit
- [[AG-05b Kreuzprodukt]]
- [[AG-08b Senkrechten Vektor finden]]
- [[AG-09a Winkel zwischen Geraden]]
- [[AG-11 Abstand Punkt–Gerade]]
- [[AG-12 Besonderes Viereck erkennen]]

## A4-Blatt
![[AG-08a Orthogonalität prüfen.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Merk#Seite 26\|Merk S. 26]] | [[Merk.pdf#page=26\|Seite 26 ansehen]] |
| [[Merk#Seite 27\|Merk S. 27]] | [[Merk.pdf#page=27\|Seite 27 ansehen]] |
| [[Merk#Seite 28\|Merk S. 28]] | [[Merk.pdf#page=28\|Seite 28 ansehen]] |
| [[Merk#Seite 40\|Merk S. 40]] | [[Merk.pdf#page=40\|Seite 40 ansehen]] |
<!-- quellen:end -->
