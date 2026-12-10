---
typ: verfahren
id: AG-02a
titel: "Rechnen mit Vektoren und Vektorkette"
aliases: [AG-02a]
thema: "[[AG-02 Vektoren und Rechenregeln]]"
braucht: ["[[AG-01a Punkte im Koordinatensystem]]"]
pdf: "[[AG-02a Rechnen mit Vektoren und Vektorkette.pdf]]"
tags: [verfahren/geometrie]
---

# AG-02a Rechnen mit Vektoren und Vektorkette

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-02 Vektoren und Rechenregeln]] · A4-Blatt: [[AG-02a Rechnen mit Vektoren und Vektorkette.pdf|PDF]]

**braucht:** [[AG-01a Punkte im Koordinatensystem]]

![[Merk-s10-1.png|300]]
*Merkheft S. 10*

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Vektor | $\vec v=\begin{pmatrix}3\\2\\1\end{pmatrix}$ | Richtung **und** Länge: 3 nach vorne, 2 nach rechts, 1 hoch | ein Pfeil, überall hinschiebbar |
> | Verbindungsvektor | $P(1\vert2\vert3)$, $Q(4\vert4\vert4)$ | „Ende minus Anfang“ | $\overrightarrow{PQ}=\begin{pmatrix}3\\2\\1\end{pmatrix}$ |
> | Ortsvektor | $P(1\vert2\vert3)$ | Vektor vom Ursprung | $\overrightarrow{OP}=\begin{pmatrix}1\\2\\3\end{pmatrix}$ |
> | Betrag (Länge) | $\begin{pmatrix}1\\4\\3\end{pmatrix}$ | Wurzel aus Summe der Quadrate | $\sqrt{26}\approx5{,}10$ |

## 1 · Rechnen mit Vektoren

**anwenden →** Zeilenweise rechnen.
**brauchen →** Vektoren mit gleich vielen Zeilen.
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | Addieren: Zeile + Zeile | $\begin{pmatrix}2\\-1\\3\end{pmatrix}+\begin{pmatrix}1\\4\\-2\end{pmatrix}=\begin{pmatrix}3\\3\\1\end{pmatrix}$ |
| 2 | Subtrahieren: Zeile − Zeile | $\begin{pmatrix}3\\2\\1\end{pmatrix}-\begin{pmatrix}4\\4\\4\end{pmatrix}=\begin{pmatrix}-1\\-2\\-3\end{pmatrix}$ ([[Merk#Seite 9]]) |
| 3 | Vielfaches: jede Zeile mal $r$ | $3\cdot\begin{pmatrix}1\\4\\3\end{pmatrix}=\begin{pmatrix}3\\12\\9\end{pmatrix}$ |
| 4 | **Probe:** Ergebnis ist wieder ein Vektor mit 3 Zeilen | ✓ |

> [!important] Rechengesetze ([[Merk#Seite 11]])
> - $\vec u+\vec v=\vec v+\vec u$ (kommutativ), $(\vec u+\vec v)+\vec w=\vec u+(\vec v+\vec w)$ (assoziativ)
> - $\vec u+(-\vec u)=\vec 0$, $1\cdot\vec u=\vec u$, $0\cdot\vec u=\vec 0$
> - $r\cdot(s\cdot\vec u)=(r\cdot s)\cdot\vec u$ und $r(\vec u+\vec v)=r\vec u+r\vec v$ (distributiv)
> - $\vert r\cdot\vec u\vert=\vert r\vert\cdot\vert\vec u\vert$

## 2 · Vektorkette (Weg über Zwischenpunkte)

**anwenden →** Pfeile hintereinander hängen: Ende des einen = Anfang des nächsten.
**brauchen →** die Punkte oder die Teilvektoren.
**machen ↓**

| # | Schritt | Beispiel ([[Merk#Seite 10]]) |
| --- | --- | --- |
| 1 | Weg aufschreiben | $O\to P\to Q\to R$: $\overrightarrow{OP}+\overrightarrow{PQ}+\overrightarrow{QR}$ |
| 2 | Teilvektoren berechnen | $\begin{pmatrix}1\\2\\3\end{pmatrix}+\begin{pmatrix}3\\2\\1\end{pmatrix}+\begin{pmatrix}-6\\-6\\-6\end{pmatrix}$ |
| 3 | Addieren | $=\begin{pmatrix}-2\\-2\\-2\end{pmatrix}$ |
| 4 | **Probe:** muss der direkte Vektor sein | $\overrightarrow{OR}=\begin{pmatrix}-2\\-2\\-2\end{pmatrix}$ ✓ |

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
- [[AG-02b Betrag eines Vektors]]
- [[AG-03a Kollinearität und drei Punkte auf einer Geraden]]
- [[AG-04a Geradengleichung und Punktprobe]]
- [[AG-05b Kreuzprodukt]]
- [[AG-08a Orthogonalität prüfen]]
- [[AG-12 Besonderes Viereck erkennen]]

## A4-Blatt
![[AG-02a Rechnen mit Vektoren und Vektorkette.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Merk#Seite 9\|Merk S. 9]] | [[Merk.pdf#page=9\|Seite 9 ansehen]] |
| [[Merk#Seite 10\|Merk S. 10]] | [[Merk.pdf#page=10\|Seite 10 ansehen]] |
| [[Merk#Seite 11\|Merk S. 11]] | [[Merk.pdf#page=11\|Seite 11 ansehen]] |
<!-- quellen:end -->
