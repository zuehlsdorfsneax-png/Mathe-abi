---
typ: lernblatt
id: AG-02
thema: "[[AG-02 Vektoren und Rechenregeln]]"
quellen:
  - "[[Merk#Seite 7]]"
  - "[[Merk#Seite 8]]"
  - "[[Merk#Seite 9]]"
  - "[[Merk#Seite 10]]"
  - "[[Merk#Seite 11]]"
  - "[[Merk#Seite 13]]"
stand: 2026-12-10
---

# AG-02 Vektoren und Rechenregeln – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-02 Vektoren und Rechenregeln]] · Übung: [[AG-02 Vektoren und Rechenregeln – Übung]] · Karten: [[AG-02 Vektoren und Rechenregeln – Karteikarten]]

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

```mermaid
flowchart LR
  O["O"] -->|"OP"| P["P(1|2|3)"] -->|"PQ"| Q["Q(4|4|4)"] -->|"QR"| R["R(-2|-2|-2)"]
  O -.->|"OR = Summe"| R
```

## 3 · Betrag und Einheitsvektor

**anwenden →** $\vert\vec v\vert=\sqrt{v_1^2+v_2^2+v_3^2}$; Einheitsvektor *(Ergänzung)*: $\vec v$ durch seine Länge teilen.
**brauchen →** den Vektor.
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | Zeilen quadrieren und addieren | $\vec v=\begin{pmatrix}2\\-1\\2\end{pmatrix}$: $4+1+4=9$ |
| 2 | Wurzel ziehen | $\vert\vec v\vert=3$ |
| 3 | Einheitsvektor: jede Zeile durch $\vert\vec v\vert$ | $\vec v_0=\frac13\begin{pmatrix}2\\-1\\2\end{pmatrix}$ |
| 4 | **Probe:** Länge von $\vec v_0$ ist 1 | $\sqrt{\frac49+\frac19+\frac49}=1$ ✓ |

> [!warning] Sonderfälle
> - **Gegenvektor:** jede Zeile mit umgedrehtem Vorzeichen, $\vec u+(-\vec u)=\vec 0$.
> - **Nullvektor** $\vec 0=\begin{pmatrix}0\\0\\0\end{pmatrix}$: „keine Bewegung“, Länge 0, hat keine Richtung.
> - Vektor gesucht mit bestimmter Länge $L$ in Richtung $\vec v$: $L\cdot\vec v_0$.

## Bild dazu
Vektorkette $\overrightarrow{OP}+\overrightarrow{PQ}=\overrightarrow{OQ}$ (Skizze in 2D):

```tikz
\begin{document}
\begin{tikzpicture}[scale=1]
\draw[->,gray] (-0.5,0) -- (5,0) node[right] {$x$};
\draw[->,gray] (0,-0.5) -- (0,4.5) node[above] {$y$};
\draw[->,red,thick] (0,0) -- (1,3) node[midway,left] {$\vec{OP}$};
\draw[->,blue,thick] (1,3) -- (4,4) node[midway,above] {$\vec{PQ}$};
\draw[->,green!60!black,thick] (0,0) -- (4,4) node[midway,below right] {$\vec{OQ}$};
\fill (1,3) circle (1.5pt) node[above left] {$P$};
\fill (4,4) circle (1.5pt) node[right] {$Q$};
\end{tikzpicture}
\end{document}
```

## Typische Fehler

> [!warning] Fehler
> ❌ $r\cdot(s\cdot\vec u)=(r+s)\cdot\vec u$ (stand so in [[Merk#Seite 11]])
> ✅ $r\cdot(s\cdot\vec u)=(r\cdot s)\cdot\vec u$, z. B. $2\cdot(3\vec u)=6\vec u$
>
> ❌ $\vert\vec u+\vec v\vert=\vert\vec u\vert+\vert\vec v\vert$
> ✅ Erst addieren, dann Betrag (Längen addieren sich nur bei gleicher Richtung)
>
> ❌ Betrag mit Vorzeichen: $\sqrt{(-1)^2+\dots}$ als $\sqrt{-1+\dots}$
> ✅ Quadrate sind nie negativ

## Selbsttest

> [!question]- $\overrightarrow{PQ}$ für $P(2\vert0\vert1)$ und $Q(5\vert-1\vert4)$?
> $\begin{pmatrix}3\\-1\\3\end{pmatrix}$

> [!question]- Ist $\vert3\vec v\vert=3\vert\vec v\vert$?
> Ja, $\vert r\vec v\vert=\vert r\vert\cdot\vert\vec v\vert$.

> [!question]- Welcher Vektor hat Länge 0?
> Nur der Nullvektor.

## Bezug zu anderen Themen
- [[AG-01 Koordinatensystem und Körper]]: Abstand und Mittelpunkt.
- [[AG-03 Lineare Abhängigkeit]]: Vielfache und Linearkombinationen.
- [[AG-04 Geraden]]: Stützvektor = Ortsvektor, Richtungsvektor = Verbindungsvektor.

## Quelle
- Aufzeichnungen: [[Merk#Seite 7]], [[Merk#Seite 8]], [[Merk#Seite 9]], [[Merk#Seite 10]], [[Merk#Seite 11]], [[Merk#Seite 13]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
