---
typ: lernblatt
id: AG-03
thema: "[[AG-03 Lineare Abhängigkeit]]"
quellen:
  - "[[Merk#Seite 12]]"
  - "[[Merk#Seite 13]]"
  - "[[Übung#Seite 2]]"
stand: 2026-12-10
---

# AG-03 Lineare Abhängigkeit – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-03 Lineare Abhängigkeit]] · Übung: [[AG-03 Lineare Abhängigkeit – Übung]] · Karten: [[AG-03 Lineare Abhängigkeit – Karteikarten]]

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

## 3 · Linearkombination und lineare Abhängigkeit (drei Vektoren)

**anwenden →** Ansatz $\vec w=r\vec u+s\vec v$ als LGS lösen.
**brauchen →** drei Vektoren, Gauß ([[GR-04 Lineare Gleichungssysteme (Gauß)]]).
**machen ↓**

| # | Schritt | Beispiel ([[Merk#Seite 13]]) |
| --- | --- | --- |
| 1 | Ansatz | $\begin{pmatrix}5\\4\\3\end{pmatrix}=r\begin{pmatrix}1\\2\\3\end{pmatrix}+s\begin{pmatrix}2\\1\\0\end{pmatrix}$ |
| 2 | Zeilen als Gleichungen | $r+2s=5$, $2r+s=4$, $3r=3$ |
| 3 | Lösen | $r=1$, $s=2$ |
| 4 | **Probe:** in alle 3 Zeilen | $1+4=5$ ✓, $2+2=4$ ✓, $3=3$ ✓ |
| 5 | Lösung da → $\vec w$ ist Linearkombination, die drei sind **linear abhängig** (komplanar, liegen in einer Ebene) | linear abhängig |

> [!important] Begriffe *(Komplanar/unabhängig: Ergänzung)*
> - **kollinear:** $\vec u=r\vec v$ (parallel)
> - **komplanar / linear abhängig:** einer ist Linearkombination der anderen
> - **linear unabhängig:** $r\vec u+s\vec v+t\vec w=\vec 0$ geht nur mit $r=s=t=0$; dann lässt sich jeder Vektor im Raum daraus kombinieren (wie aus $\begin{pmatrix}1\\0\\0\end{pmatrix},\begin{pmatrix}0\\1\\0\end{pmatrix},\begin{pmatrix}0\\0\\1\end{pmatrix}$)

> [!warning] Sonderfälle
> - Eine Zeile ist bei beiden 0 (z. B. $\begin{pmatrix}2\\0\\4\end{pmatrix}$, $\begin{pmatrix}1\\0\\2\end{pmatrix}$) → diese Zeile liefert kein $r$, nur die anderen vergleichen.
> - Nur bei einem Vektor ist die Zeile 0 → **nicht** kollinear.
> - Der Nullvektor ist zu jedem Vektor kollinear.

```mermaid
flowchart TD
  A{"Wie viele Vektoren?"} -->|"2"| B["u = r·v ? → kollinear oder nicht"]
  A -->|"3"| C["w = r·u + s·v als LGS"]
  C -->|"Lösung"| D["linear abhängig / komplanar"]
  C -->|"keine Lösung"| E["linear unabhängig"]
```

## Bild dazu
Seitenmitten im Dreieck ([[Merk#Seite 13]], Aufgabe 3): $\overrightarrow{M_aM_b}$ ist kollinear zu $\overrightarrow{AB}$ und halb so lang.

```tikz
\begin{document}
\begin{tikzpicture}[scale=1.2]
\coordinate (A) at (0,0); \coordinate (B) at (4,0); \coordinate (C) at (1.5,3);
\draw[thick] (A) -- (B) -- (C) -- cycle;
\coordinate (Ma) at (2.75,1.5); \coordinate (Mb) at (0.75,1.5);
\draw[->,red,thick] (Ma) -- (Mb);
\draw[->,blue,thick] (A) -- (B);
\fill (Ma) circle (1.5pt) node[right] {$M_a$};
\fill (Mb) circle (1.5pt) node[left] {$M_b$};
\node[below left] at (A) {$A$}; \node[below right] at (B) {$B$}; \node[above] at (C) {$C$};
\end{tikzpicture}
\end{document}
```

## Typische Fehler

> [!warning] Fehler
> ❌ Nur eine Zeile geprüft und „kollinear“ geschrieben
> ✅ $r$ muss in **allen** Zeilen gleich sein
>
> ❌ Bei drei Vektoren nur paarweise Kollinearität geprüft
> ✅ Drei Vektoren können komplanar sein, obwohl keine zwei kollinear sind: LGS lösen

## Selbsttest

> [!question]- Sind $\begin{pmatrix}2\\-1\\4\end{pmatrix}$ und $\begin{pmatrix}-4\\2\\-7\end{pmatrix}$ kollinear?
> Nein: $r=-2$, $r=-2$, aber $r=-\frac47$.

> [!question]- Was heißt „Punkte spannen eine Ebene auf“?
> Die Verbindungsvektoren sind nicht kollinear.

## Bezug zu anderen Themen
- [[AG-02 Vektoren und Rechenregeln]]: Vielfache.
- [[AG-04 Geraden]]: parallele Geraden = kollineare Richtungsvektoren.
- [[AG-05 Ebenen und Ebenenformen]]: Ebene braucht zwei nicht kollineare Richtungsvektoren.

## Quelle
- Aufzeichnungen: [[Merk#Seite 12]], [[Merk#Seite 13]], [[Übung#Seite 2]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
