---
typ: lernblatt
id: AG-05
thema: "[[AG-05 Ebenen und Ebenenformen]]"
quellen:
  - "[[Merk#Seite 30]]"
  - "[[Merk#Seite 32]]"
  - "[[Merk#Seite 33]]"
  - "[[Merk#Seite 34]]"
  - "[[Merk#Seite 35]]"
  - "[[Unbenannt#Seite 2]]"
  - "[[Unbenannt#Seite 3]]"
  - "[[Übung#Seite 8]]"
  - "[[Fotos Lernzettel#Foto 1]]"
stand: 2026-12-10
---

# AG-05 Ebenen und Ebenenformen – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-05 Ebenen und Ebenenformen]] · Übung: [[AG-05 Ebenen und Ebenenformen – Übung]] · Karten: [[AG-05 Ebenen und Ebenenformen – Karteikarten]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Kreuzprodukt | $\begin{pmatrix}1\\1\\1\end{pmatrix}\times\begin{pmatrix}4\\5\\6\end{pmatrix}$ | Zeile 2·3 − 3·2, Zeile 3·1 − 1·3, Zeile 1·2 − 2·1 | $\begin{pmatrix}1\\-2\\1\end{pmatrix}$ |
> | Probe Kreuzprodukt | $\begin{pmatrix}1\\-2\\1\end{pmatrix}\cdot\begin{pmatrix}4\\5\\6\end{pmatrix}$ | Skalarprodukt muss 0 sein | $4-10+6=0$ ✓ |
> | $\vec n$ aus Koordinatenform | $-x_1+3x_2+2x_3=6$ | Zahlen vor $x_1,x_2,x_3$ | $\begin{pmatrix}-1\\3\\2\end{pmatrix}$ |
> | Rechte Seite $e$ | $\vec n$ und Stützvektor $\vec a$ | $e=\vec n\cdot\vec a$ | Zahl |
>
> $\vec a\times\vec b=\begin{pmatrix}a_2b_3-a_3b_2\\a_3b_1-a_1b_3\\a_1b_2-a_2b_1\end{pmatrix}$, Reihenfolge einhalten. Kollineare Vektoren → $\vec 0$.

> [!important] Die drei Formen ([[Merk#Seite 34]])
> | Form | Gleichung | gut für |
> | --- | --- | --- |
> | Parameterform | $\vec x=\vec a+r\vec u+s\vec v$ | aus 3 Punkten aufstellen |
> | Normalenform | $[\vec x-\vec a]\cdot\vec n=0$ | Zwischenschritt |
> | Koordinatenform | $ax_1+bx_2+cx_3=e$ | Punktprobe, Schnitte, Abstände |

```mermaid
flowchart LR
  P["Parameterform"] -->|"n = u × v"| N["Normalenform"]
  N -->|"ausmultiplizieren, e = n · a"| K["Koordinatenform"]
  K -->|"Spurpunkte"| P
```

## 1 · Parameterform aus drei Punkten

**anwenden →** $E:\vec x=\overrightarrow{OA}+r\overrightarrow{AB}+s\overrightarrow{AC}$.
**brauchen →** drei Punkte, die nicht auf einer Geraden liegen ($\overrightarrow{AB}$, $\overrightarrow{AC}$ nicht kollinear).
**machen ↓**

| # | Schritt | Beispiel ([[Merk#Seite 30]]) |
| --- | --- | --- |
| 1 | Stützvektor $\overrightarrow{OA}$ | $A(1\vert-5\vert1)$ |
| 2 | Richtungsvektoren $\overrightarrow{AB}$, $\overrightarrow{AC}$ | $B(3\vert1\vert0)$, $C(0\vert4\vert-8)$: $\begin{pmatrix}2\\6\\-1\end{pmatrix}$, $\begin{pmatrix}-1\\9\\-9\end{pmatrix}$ |
| 3 | Nicht kollinear? | ✓ |
| 4 | Hinschreiben | $E:\vec x=\begin{pmatrix}1\\-5\\1\end{pmatrix}+r\begin{pmatrix}2\\6\\-1\end{pmatrix}+s\begin{pmatrix}-1\\9\\-9\end{pmatrix}$ |
| 5 | **Probe:** $r=1,s=0$ gibt $B$, $r=0,s=1$ gibt $C$ | ✓ |

## 2 · Parameterform → Koordinatenform

**anwenden →** Kreuzprodukt für $\vec n$, dann $e=\vec n\cdot\vec a$.
**brauchen →** Parameterform.
**machen ↓**

| # | Schritt | Beispiel ([[Merk#Seite 35]]) |
| --- | --- | --- |
| 1 | $\vec n=\vec u\times\vec v$ | $\begin{pmatrix}1\\-1\\2\end{pmatrix}\times\begin{pmatrix}8\\2\\1\end{pmatrix}=\begin{pmatrix}-5\\15\\10\end{pmatrix}$ |
| 2 | Kürzen, wenn möglich | $\vec n=\begin{pmatrix}-1\\3\\2\end{pmatrix}$ |
| 3 | $e=\vec n\cdot\vec a$ | $\vec a=\begin{pmatrix}-3\\1\\0\end{pmatrix}$: $3+3+0=6$ |
| 4 | Zahlen von $\vec n$ vor $x_1,x_2,x_3$ | $E:-x_1+3x_2+2x_3=6$ |
| 5 | **Probe:** $\vec n\cdot\vec u=0$, $\vec n\cdot\vec v=0$, Stützpunkt einsetzen | $-1-3+4=0$ ✓, $-8+6+2=0$ ✓, $3+3=6$ ✓ |

> [!tip] Normalenform → Koordinatenform ([[Merk#Seite 34]])
> $\left[\vec x-\begin{pmatrix}-2\\1\\4\end{pmatrix}\right]\cdot\begin{pmatrix}2\\4\\3\end{pmatrix}=0$ → $2x_1+4x_2+3x_3=\underbrace{-4+4+12}_{\vec a\cdot\vec n}=12$

## 3 · Spurpunkte

**anwenden →** Zwei Koordinaten 0 setzen, dritte ausrechnen.
**brauchen →** Koordinatenform.
**machen ↓**

| # | Schritt | Beispiel ([[Merk#Seite 35]]) |
| --- | --- | --- |
| 1 | $x_2=x_3=0$ → $S_1$ | $-x_1=6$ → $S_1(-6\vert0\vert0)$ |
| 2 | $x_1=x_3=0$ → $S_2$ | $3x_2=6$ → $S_2(0\vert2\vert0)$ |
| 3 | $x_1=x_2=0$ → $S_3$ | $2x_3=6$ → $S_3(0\vert0\vert3)$ |
| 4 | **Probe:** jeden Spurpunkt in $E$ einsetzen | $6=6$ ✓ |

## 4 · Koordinatenform → Parameterform

**anwenden →** Drei Punkte der Ebene (am einfachsten die Spurpunkte), dann wie Verfahren 1.
**machen ↓**

| # | Schritt | Beispiel ([[Merk#Seite 35]]) |
| --- | --- | --- |
| 1 | Spurpunkte | $S_1(-6\vert0\vert0)$, $S_2(0\vert2\vert0)$, $S_3(0\vert0\vert3)$ |
| 2 | Stützvektor $S_1$, Richtungen $\overrightarrow{S_1S_2}$, $\overrightarrow{S_1S_3}$ | $\begin{pmatrix}6\\2\\0\end{pmatrix}$, $\begin{pmatrix}6\\0\\3\end{pmatrix}$ |
| 3 | Hinschreiben | $E:\vec x=\begin{pmatrix}-6\\0\\0\end{pmatrix}+r\begin{pmatrix}6\\2\\0\end{pmatrix}+s\begin{pmatrix}6\\0\\3\end{pmatrix}$ |
| 4 | **Probe:** $\vec n\cdot$ Richtungsvektoren $=0$ | $-6+6=0$ ✓, $-6+6=0$ ✓ |

> [!warning] Sonderfälle
> - Fehlt eine Variable (z. B. $x_2+3x_3=1$) → Ebene ist **parallel zu dieser Achse**, nur 2 Spurpunkte ([[Übung#Seite 9]]).
> - Fehlen zwei Variablen (z. B. $x_3=2$) → parallel zur Koordinatenebene ($x_1x_2$-Ebene), nur 1 Spurpunkt.
> - $e=0$ → Ebene geht durch den Ursprung, alle Spurpunkte sind $O$: dann andere Punkte wählen.
> - Kreuzprodukt ergibt $\vec 0$ → Richtungsvektoren kollinear, das ist keine Ebene.

## Bild dazu
Spurpunkte und Spurgeraden von $E:-x_1+3x_2+2x_3=6$ (Schrägbild, $x_1$ nach vorne):

```tikz
\begin{document}
\begin{tikzpicture}[x={(-0.4cm,-0.4cm)},y={(1cm,0cm)},z={(0cm,1cm)},scale=0.8]
\draw[->] (0,0,0) -- (3,0,0) node[below left] {$x_1$};
\draw[dashed] (0,0,0) -- (-7,0,0);
\draw[->] (0,0,0) -- (0,3.5,0) node[right] {$x_2$};
\draw[->] (0,0,0) -- (0,0,4) node[above] {$x_3$};
\fill[blue!20,opacity=0.7] (-6,0,0) -- (0,2,0) -- (0,0,3) -- cycle;
\draw[blue,thick] (-6,0,0) -- (0,2,0) -- (0,0,3) -- cycle;
\fill (-6,0,0) circle (2pt) node[above] {$S_1$};
\fill (0,2,0) circle (2pt) node[below] {$S_2$};
\fill (0,0,3) circle (2pt) node[left] {$S_3$};
\end{tikzpicture}
\end{document}
```

## Typische Fehler

> [!warning] Fehler
> ❌ Kreuzprodukt in falscher Reihenfolge oder mit „Zeile 1 · Zeile 1“ angefangen
> ✅ Für Zeile 1 die Zeilen 2 und 3 über Kreuz, für Zeile 2 die Zeilen 3 und 1, für Zeile 3 die Zeilen 1 und 2
>
> ❌ $e$ vergessen oder mit einem Richtungsvektor berechnet
> ✅ $e=\vec n\cdot$ **Stützvektor**
>
> ❌ Kreuzprodukt ohne Probe
> ✅ Immer $\vec n\cdot\vec u=0$ und $\vec n\cdot\vec v=0$ prüfen

## Selbsttest

> [!question]- Was kommt bei $\vec a\times\vec b$ heraus, wenn $\vec b=2\vec a$?
> Der Nullvektor.

> [!question]- Ist $\vec b\times\vec a=\vec a\times\vec b$?
> Nein, $\vec b\times\vec a=-(\vec a\times\vec b)$ (antikommutativ).

> [!question]- Spurpunkte von $x_1+2x_2+4x_3=4$?
> $(4\vert0\vert0)$, $(0\vert2\vert0)$, $(0\vert0\vert1)$.

## Bezug zu anderen Themen
- [[AG-03 Lineare Abhängigkeit]]: Richtungsvektoren nicht kollinear.
- [[AG-08 Skalarprodukt und Orthogonalität]]: Probe des Normalenvektors.
- [[AG-06 Lagebeziehungen mit Ebenen]]: fast alles läuft über die Koordinatenform.
- [[AG-10 Abstände zu Ebenen]]: Hessesche Normalform.

## Quelle
- Aufzeichnungen: [[Merk#Seite 30]], [[Merk#Seite 32]], [[Merk#Seite 33]], [[Merk#Seite 34]], [[Merk#Seite 35]], [[Unbenannt#Seite 2]], [[Unbenannt#Seite 3]], [[Übung#Seite 8]], [[Fotos Lernzettel#Foto 1]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
