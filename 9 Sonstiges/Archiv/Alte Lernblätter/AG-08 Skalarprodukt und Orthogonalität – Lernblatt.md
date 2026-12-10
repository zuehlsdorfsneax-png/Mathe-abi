---
typ: lernblatt
id: AG-08
thema: "[[AG-08 Skalarprodukt und Orthogonalität]]"
quellen:
  - "[[Merk#Seite 26]]"
  - "[[Merk#Seite 27]]"
  - "[[Merk#Seite 28]]"
  - "[[Übung#Seite 1]]"
  - "[[Übung#Seite 2]]"
  - "[[Unbenannt#Seite 2]]"
stand: 2026-12-10
---

# AG-08 Skalarprodukt und Orthogonalität – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-08 Skalarprodukt und Orthogonalität]] · Übung: [[AG-08 Skalarprodukt und Orthogonalität – Übung]] · Karten: [[AG-08 Skalarprodukt und Orthogonalität – Karteikarten]]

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

## 3 · Senkrechten Vektor finden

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

## Bild dazu

```tikz
\begin{document}
\begin{tikzpicture}[scale=1.2]
\draw[->,blue,thick] (0,0) -- (3,1) node[right] {$\vec a$};
\draw[->,red,thick] (0,0) -- (-1,3) node[above] {$\vec b$};
\draw (0.285,0.095) -- (0.19,0.38) -- (-0.095,0.285);
\node at (1.4,2) {$\vec a\cdot\vec b=-3+3=0$};
\end{tikzpicture}
\end{document}
```

## Typische Fehler

> [!warning] Fehler
> ❌ Skalarprodukt als Vektor geschrieben: $\begin{pmatrix}a_1b_1\\a_2b_2\\a_3b_3\end{pmatrix}$
> ✅ Die drei Produkte **addieren**: eine Zahl
>
> ❌ Bei Geraden die Stützvektoren multipliziert
> ✅ Immer die **Richtungs**vektoren
>
> ❌ Gerade orthogonal zur Ebene, weil $\vec u\cdot\vec n=0$
> ✅ $\vec u\cdot\vec n=0$ heißt **parallel**; orthogonal ist $\vec u=k\vec n$

## Selbsttest

> [!question]- $\begin{pmatrix}1\\2\\3\end{pmatrix}\cdot\begin{pmatrix}4\\-2\\0\end{pmatrix}$?
> $4-4+0=0$ → orthogonal.

> [!question]- Was ist $\vec a\cdot\vec a$?
> $\vert\vec a\vert^2$.

## Bezug zu anderen Themen
- [[AG-09 Winkel]]: $\cos\alpha=\frac{\vec a\cdot\vec b}{\vert\vec a\vert\vert\vec b\vert}$, Spezialfall $90°$.
- [[AG-05 Ebenen und Ebenenformen]]: Normalenvektor, Probe beim Kreuzprodukt.
- [[AG-10 Abstände zu Ebenen]], [[AG-11 Abstände zu Geraden]]: Lotfußpunkt über Orthogonalität.

## Quelle
- Aufzeichnungen: [[Merk#Seite 26]], [[Merk#Seite 27]], [[Merk#Seite 28]], [[Übung#Seite 1]], [[Übung#Seite 2]], [[Unbenannt#Seite 2]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
