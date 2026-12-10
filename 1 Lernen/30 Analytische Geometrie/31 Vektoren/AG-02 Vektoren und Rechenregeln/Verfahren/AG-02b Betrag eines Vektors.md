---
typ: verfahren
id: AG-02b
titel: "Betrag eines Vektors"
aliases: [AG-02b]
thema: "[[AG-02 Vektoren und Rechenregeln]]"
braucht: ["[[AG-02a Rechnen mit Vektoren und Vektorkette]]"]
pdf: "[[AG-02b Betrag eines Vektors.pdf]]"
tags: [verfahren/geometrie]
---

# AG-02b Betrag eines Vektors

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-02 Vektoren und Rechenregeln]] · A4-Blatt: [[AG-02b Betrag eines Vektors.pdf|PDF]]

**braucht:** [[AG-02a Rechnen mit Vektoren und Vektorkette]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Vektor | $\vec v=\begin{pmatrix}3\\2\\1\end{pmatrix}$ | Richtung **und** Länge: 3 nach vorne, 2 nach rechts, 1 hoch | ein Pfeil, überall hinschiebbar |
> | Verbindungsvektor | $P(1\vert2\vert3)$, $Q(4\vert4\vert4)$ | „Ende minus Anfang“ | $\overrightarrow{PQ}=\begin{pmatrix}3\\2\\1\end{pmatrix}$ |
> | Ortsvektor | $P(1\vert2\vert3)$ | Vektor vom Ursprung | $\overrightarrow{OP}=\begin{pmatrix}1\\2\\3\end{pmatrix}$ |
> | Betrag (Länge) | $\begin{pmatrix}1\\4\\3\end{pmatrix}$ | Wurzel aus Summe der Quadrate | $\sqrt{26}\approx5{,}10$ |

## 1 · Betrag und Einheitsvektor

**anwenden →** $\vert\vec v\vert=\sqrt{v_1^2+v_2^2+v_3^2}$
**brauchen →** den Vektor.
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | Zeilen quadrieren und addieren | $\vec v=\begin{pmatrix}2\\-1\\2\end{pmatrix}$: $4+1+4=9$ |
| 2 | Wurzel ziehen | $\vert\vec v\vert=3$ |

> [!warning] Sonderfälle
> - **Gegenvektor:** jede Zeile mit umgedrehtem Vorzeichen, $\vec u+(-\vec u)=\vec 0$.
> - **Nullvektor** $\vec 0=\begin{pmatrix}0\\0\\0\end{pmatrix}$: „keine Bewegung“, Länge 0, hat keine Richtung.
> - Vektor gesucht mit bestimmter Länge $L$ in Richtung $\vec v$: $L\cdot\vec v_0$.

> [!warning] Aufpassen
> ❌ $r\cdot(s\cdot\vec u)=(r+s)\cdot\vec u$ (stand so in [[Merk#Seite 11]])
> ✅ $r\cdot(s\cdot\vec u)=(r\cdot s)\cdot\vec u$, z. B. $2\cdot(3\vec u)=6\vec u$
>
> ❌ $\vert\vec u+\vec v\vert=\vert\vec u\vert+\vert\vec v\vert$
> ✅ Erst addieren, dann Betrag (Längen addieren sich nur bei gleicher Richtung)
>
> ❌ Betrag mit Vorzeichen: $\sqrt{(-1)^2+\dots}$ als $\sqrt{-1+\dots}$
> ✅ Quadrate sind nie negativ

## Weiter mit
- [[AG-09a Winkel zwischen Geraden]]
- [[AG-10a Abstand mit Hesse]]
- [[AG-12 Besonderes Viereck erkennen]]

## A4-Blatt
![[AG-02b Betrag eines Vektors.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Merk#Seite 11\|Merk S. 11]] | [[Merk.pdf#page=11\|Seite 11 ansehen]] |
<!-- quellen:end -->
