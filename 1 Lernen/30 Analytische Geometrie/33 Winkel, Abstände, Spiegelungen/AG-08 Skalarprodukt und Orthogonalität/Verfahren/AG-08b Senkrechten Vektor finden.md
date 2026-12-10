---
typ: verfahren
id: AG-08b
titel: "Senkrechten Vektor finden"
aliases: [AG-08b]
thema: "[[AG-08 Skalarprodukt und Orthogonalität]]"
braucht: ["[[AG-08a Orthogonalität prüfen]]"]
pdf: "[[AG-08b Senkrechten Vektor finden.pdf]]"
tags: [verfahren/geometrie]
---

# AG-08b Senkrechten Vektor finden

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-08 Skalarprodukt und Orthogonalität]] · A4-Blatt: [[AG-08b Senkrechten Vektor finden.pdf|PDF]]

**braucht:** [[AG-08a Orthogonalität prüfen]]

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

## 1 · Senkrechten Vektor finden

**anwenden →** Zu einem Vektor: zwei Zeilen tauschen, eine Vorzeichen ändern, dritte 0. Zu zwei Vektoren: Kreuzprodukt ([[AG-05 Ebenen und Ebenenformen]]).
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | Zu einem Vektor: Trick | $\begin{pmatrix}1\\2\\3\end{pmatrix}$ → $\begin{pmatrix}2\\-1\\0\end{pmatrix}$ |
| 2 | Zu zwei Vektoren: $\vec a\times\vec b$ | $\begin{pmatrix}1\\2\\3\end{pmatrix}\times\begin{pmatrix}2\\1\\0\end{pmatrix}=\begin{pmatrix}-3\\6\\-3\end{pmatrix}$, gekürzt $\begin{pmatrix}1\\-2\\1\end{pmatrix}$ |
| 3 | **Probe:** Skalarprodukte | $1-4+3=0$ ✓, $2-2+0=0$ ✓ |

> [!important] Orthogonal bei Geraden und Ebenen
> | Objekte | orthogonal, wenn |
> | --- | --- |
> | Gerade $\perp$ Gerade | $\vec u\cdot\vec v=0$ |
> | Gerade $\perp$ Ebene | $\vec u$ ist Vielfaches von $\vec n$ |
> | Gerade parallel zur Ebene | $\vec u\cdot\vec n=0$ |
> | Ebene $\perp$ Ebene | $\vec n_1\cdot\vec n_2=0$ |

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

## Siehe auch
- [[AG-05b Kreuzprodukt]]

## A4-Blatt
![[AG-08b Senkrechten Vektor finden.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Merk#Seite 26\|Merk S. 26]] | [[Merk.pdf#page=26\|Seite 26 ansehen]] |
| [[Merk#Seite 27\|Merk S. 27]] | [[Merk.pdf#page=27\|Seite 27 ansehen]] |
<!-- quellen:end -->
