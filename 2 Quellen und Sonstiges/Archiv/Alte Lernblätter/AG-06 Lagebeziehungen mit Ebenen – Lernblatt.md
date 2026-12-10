---
typ: lernblatt
id: AG-06
thema: "[[AG-06 Lagebeziehungen mit Ebenen]]"
quellen:
  - "[[Merk#Seite 36]]"
  - "[[Merk#Seite 37]]"
  - "[[Merk#Seite 38]]"
  - "[[Merk#Seite 39]]"
  - "[[Fotos Lernzettel#Foto 1]]"
stand: 2026-12-10
---

# AG-06 Lagebeziehungen mit Ebenen – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-06 Lagebeziehungen mit Ebenen]] · Übung: [[AG-06 Lagebeziehungen mit Ebenen – Übung]] · Karten: [[AG-06 Lagebeziehungen mit Ebenen – Karteikarten]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | $\vec n$ aus Koordinatenform | $x_1+2x_2+x_3=3$ | Zahlen vor $x_1,x_2,x_3$ | $\vec n=\begin{pmatrix}1\\2\\1\end{pmatrix}$ |
> | Parameterform → Koordinatenform | $\vec x=\begin{pmatrix}1\\0\\0\end{pmatrix}+r\begin{pmatrix}1\\2\\0\end{pmatrix}+s\begin{pmatrix}0\\1\\1\end{pmatrix}$ | $\vec n=\vec u\times\vec v$, dann $e=\vec n\cdot\vec a$ | $\vec n=\begin{pmatrix}2\\-1\\1\end{pmatrix}$, $e=2$ → $2x_1-x_2+x_3=2$ |
> | Normalenform → Koordinatenform | $\left[\vec x-\begin{pmatrix}-2\\1\\4\end{pmatrix}\right]\cdot\begin{pmatrix}2\\4\\3\end{pmatrix}=0$ | $\vec n$ vorne hin, rechts Stützvektor $\cdot\,\vec n$ | $2x_1+4x_2+3x_3=12$ |
> | Punktprobe | $P(0\vert3\vert0)$ in $2x_1+4x_2+3x_3=12$ | Koordinaten einsetzen | $12=12$ ✓ → $P\in E$ |
> | Vielfache prüfen | $\begin{pmatrix}-2\\1\\-5\end{pmatrix}$ und $\begin{pmatrix}-6\\3\\-15\end{pmatrix}$ | gibt es ein $k$ für alle Zeilen? | $k=3$ ✓ → kollinear |
>
> Kreuzprodukt: $\vec u\times\vec v=\begin{pmatrix}u_2v_3-u_3v_2\\u_3v_1-u_1v_3\\u_1v_2-u_2v_1\end{pmatrix}$ (Reihenfolge einhalten).

## 1 · Punkt und Ebene

**anwenden →** Punktprobe.
**brauchen →** Ebene in Koordinatenform (sonst umwandeln, Kasten oben).
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | Koordinaten des Punkts für $x_1,x_2,x_3$ einsetzen | $E:2x_1+4x_2+3x_3=12$, $P(6\vert7\vert6)$: $12+28+18$ |
| 2 | Ausrechnen und mit der rechten Seite vergleichen | $58\neq12$ |
| 3 | Gleich → liegt drin, ungleich → liegt nicht drin | $P\notin E$ |

## 2 · Gerade und Ebene (Durchstoßpunkt)

**anwenden →** Gerade „zeilenweise“ in die Koordinatenform einsetzen, nach $t$ auflösen.
**brauchen →** Ebene in Koordinatenform, Gerade in Parameterform.
**machen ↓**

| # | Schritt | Beispiel ([[Merk#Seite 36]]) |
| --- | --- | --- |
| 1 | Gerade in Zeilen schreiben | $g:\vec x=\begin{pmatrix}2\\-1\\-2\end{pmatrix}+t\begin{pmatrix}-2\\1\\-2\end{pmatrix}$ → $x_1=2-2t,\ x_2=-1+t,\ x_3=-2-2t$ |
| 2 | Zeilen in $E$ einsetzen | $E:x_1-4x_2+3x_3=12$: $(2-2t)-4(-1+t)+3(-2-2t)=12$ |
| 3 | Ausmultiplizieren, nach $t$ auflösen | $-12t=12$ → $t=-1$ |
| 4 | $t$ in die Gerade einsetzen → Durchstoßpunkt | $D=\begin{pmatrix}2\\-1\\-2\end{pmatrix}-1\cdot\begin{pmatrix}-2\\1\\-2\end{pmatrix}=(4\vert-2\vert0)$ |
| 5 | **Probe:** $D$ in $E$ einsetzen | $4+8+0=12$ ✓ |

```mermaid
flowchart LR
  A["Gerade in Zeilen"] --> B["in E einsetzen"] --> C{"Was kommt raus?"}
  C -->|"t = Zahl"| D["schneiden: t in g → D"]
  C -->|"wahr, z. B. 12 = 12"| E["g liegt in E"]
  C -->|"falsch, z. B. 0 = 5"| F["g parallel zu E"]
```

> [!warning] Sonderfälle
> - $t$ fällt weg und es bleibt etwas **Wahres** ($12=12$) → unendlich viele Lösungen → **$g$ liegt in $E$**.
> - $t$ fällt weg und es bleibt etwas **Falsches** ($0=5$) → keine Lösung → **$g$ parallel zu $E$**.
> - Schnellcheck *(Ergänzung)*: $\vec n\cdot\vec w=0$ → $g$ ist parallel zu $E$ oder liegt drin; dann nur noch Punktprobe mit dem Stützpunkt.

## 3 · Ebene und Ebene (Schnittgerade)

**anwenden →** Gauß-Verfahren mit beiden Koordinatengleichungen.
**brauchen →** beide Ebenen in Koordinatenform.
**machen ↓**

| # | Schritt | Beispiel ([[Fotos Lernzettel#Foto 1]]) |
| --- | --- | --- |
| 1 | $\vec n_1$, $\vec n_2$ ablesen: Vielfache? Wenn nein → sie schneiden sich | $E_1:x_1+2x_2+x_3=3$, $E_2:x_1+x_2=0$; $\begin{pmatrix}1\\2\\1\end{pmatrix}\neq k\begin{pmatrix}1\\1\\0\end{pmatrix}$ |
| 2 | Beide Gleichungen als Matrix | $\left(\begin{array}{ccc}1&2&1\\1&1&0\end{array}\,\middle\vert\,\begin{array}{c}3\\0\end{array}\right)$ |
| 3 | Eine Variable unten wegmachen (II − I) | $\left(\begin{array}{ccc}1&2&1\\0&-1&-1\end{array}\,\middle\vert\,\begin{array}{c}3\\-3\end{array}\right)$ |
| 4 | Eine Variable frei wählen: $x_3=t$ | $x_3=t$ |
| 5 | Untere Zeile nach der nächsten Variable auflösen | $-x_2-t=-3$ → $x_2=3-t$ |
| 6 | In die obere Zeile einsetzen | $x_1+2(3-t)+t=3$ → $x_1=-3+t$ |
| 7 | Als Vektor schreiben: Zahlen = Stützvektor, Zahlen vor $t$ = Richtungsvektor | $g:\vec x=\begin{pmatrix}-3\\3\\0\end{pmatrix}+t\begin{pmatrix}1\\-1\\1\end{pmatrix}$ |
| 8 | **Probe:** Stützpunkt in beide Ebenen, $\vec n_1\cdot\vec w=0$ und $\vec n_2\cdot\vec w=0$ | $-3+6+0=3$ ✓, $-3+3=0$ ✓, $1-2+1=0$ ✓, $1-1=0$ ✓ |

```mermaid
flowchart TD
  N{"n1 = k · n2 ?"} -->|nein| S["schneiden sich → Gauß → Schnittgerade"]
  N -->|ja| P{"Punkt von E1 in E2?"}
  P -->|ja| I["identisch"]
  P -->|nein| Q["parallel"]
```

> [!warning] Sonderfälle
> - Im Gauß wird eine Zeile $0=0$ → Ebenen **identisch** ([[Merk#Seite 38]]: $-2x_1+x_2-5x_3=15$ und $-6x_1+3x_2-15x_3=45$).
> - Im Gauß wird eine Zeile $0=5$ → Ebenen **parallel**.
> - Fehlt eine Variable in einer Ebene (z. B. $x_1+x_2=0$), schreib eine $0$ in die Matrix.

## 4 · Ebene in Parameterform trifft Ebene in Koordinatenform

**anwenden →** Parameterform zeilenweise in die Koordinatenform einsetzen, dann $r$ durch $s$ ausdrücken.
**brauchen →** eine Ebene in Koordinatenform, die andere in Parameterform. Spart das Umwandeln.
**machen ↓**

| # | Schritt | Beispiel ([[Merk#Seite 38]]) |
| --- | --- | --- |
| 1 | Zeilen der Parameterform als $x_1,x_2,x_3$ schreiben | $E_1:\vec x=\begin{pmatrix}3\\1\\-4\end{pmatrix}+r\begin{pmatrix}1\\-3\\-1\end{pmatrix}+s\begin{pmatrix}2\\4\\0\end{pmatrix}$ → $x_1=3+r+2s$, $x_2=1-3r+4s$, $x_3=-4-r$ |
| 2 | In die Koordinatenform einsetzen, ausmultiplizieren | $E_2:3x_1+7x_2-x_3=37$: $20-17r+34s=37$ |
| 3 | Nach $r$ auflösen | $-r+2s=1$ → $r=2s-1$ |
| 4 | $r$ in die Parameterform einsetzen, ausmultiplizieren | $g:\vec x=\begin{pmatrix}2\\4\\-3\end{pmatrix}+s\begin{pmatrix}4\\-2\\-2\end{pmatrix}$ |
| 5 | **Probe:** Stützpunkt in $E_2$, $\vec n_2\cdot\vec w=0$ | $6+28+3=37$ ✓, $12-14+2=0$ ✓ |

> [!warning] Sonderfälle
> - $r$ und $s$ fallen beide weg und es bleibt etwas Wahres → identisch, etwas Falsches → parallel.
> - Fällt nur $r$ weg (z. B. $3+2s=5$), löst du nach $s$ auf und setzt $s$ ein; die Gerade hat dann $r$ als Parameter.

## Bild dazu
Die drei Fälle Gerade–Ebene (Skizze):

```tikz
\begin{document}
\begin{tikzpicture}[scale=0.9]
\fill[blue!15] (0,0) -- (3,0) -- (4,1.2) -- (1,1.2) -- cycle;
\draw[blue] (0,0) -- (3,0) -- (4,1.2) -- (1,1.2) -- cycle;
\draw[red,thick] (1.6,-1.2) -- (2.4,2.2);
\fill (2.02,0.6) circle (2pt);
\node at (2,-1.7) {schneiden: genau ein D};
\fill[blue!15] (5,0) -- (8,0) -- (9,1.2) -- (6,1.2) -- cycle;
\draw[blue] (5,0) -- (8,0) -- (9,1.2) -- (6,1.2) -- cycle;
\draw[red,thick] (5.5,2) -- (8.5,2);
\node at (7,-1.7) {parallel: keine Lsg.};
\fill[blue!15] (10,0) -- (13,0) -- (14,1.2) -- (11,1.2) -- cycle;
\draw[blue] (10,0) -- (13,0) -- (14,1.2) -- (11,1.2) -- cycle;
\draw[red,thick] (10.6,0.3) -- (13.2,0.9);
\node at (12,-1.7) {g liegt in E: unendlich viele};
\end{tikzpicture}
\end{document}
```

Dein Vorbild-Blatt zur Schnittgeraden:

![[Foto-Verfahren-Schnittgerade.jpg|400]]

## Typische Fehler

> [!warning] Fehler
> ❌ Beim Einsetzen der Geraden die Klammern vergessen: $x_1-4\cdot-1+t$
> ✅ Jede Zeile in Klammern: $-4(-1+t)=4-4t$
>
> ❌ $t$ ausgerechnet und als Ergebnis hingeschrieben
> ✅ $t$ ist nur der Weg zum Punkt: $t$ in die Gerade einsetzen → $D$
>
> ❌ Bei Ebene–Ebene nur $\vec n_1=k\vec n_2$ geprüft und „parallel“ geschrieben
> ✅ Danach immer Punktprobe: identisch oder echt parallel?
>
> ❌ Schnittgerade ohne Probe abgegeben
> ✅ Stützpunkt in **beide** Ebenen einsetzen

## Selbsttest

> [!question]- Beim Einsetzen von $g$ in $E$ kommt $0=0$ heraus. Was heißt das?
> Unendlich viele Lösungen: $g$ liegt in $E$.

> [!question]- Woran siehst du sofort, dass zwei Ebenen sich schneiden?
> Die Normalenvektoren sind keine Vielfachen voneinander.

> [!question]- Wie viele Variablen wählst du bei der Schnittgerade frei?
> Eine ($x_3=t$), weil 2 Gleichungen für 3 Unbekannte da sind.

> [!question]- $E:x_1+x_2+x_3=6$, $g:\vec x=\begin{pmatrix}0\\0\\0\end{pmatrix}+t\begin{pmatrix}1\\1\\1\end{pmatrix}$. Durchstoßpunkt?
> $3t=6$ → $t=2$ → $D(2\vert2\vert2)$.

## Bezug zu anderen Themen
- [[GR-04 Lineare Gleichungssysteme (Gauß)]]: Schnittgerade = unterbestimmtes LGS (eine Variable frei).
- [[AG-05 Ebenen und Ebenenformen]]: Umwandeln in Koordinatenform, Kreuzprodukt.
- [[AG-04 Geraden]]: dieselbe Logik (Lösung / keine / unendlich viele) bei Gerade–Gerade.
- [[AG-07 Geraden- und Ebenenscharen]]: Lage von $g_a$ zu $E$ in Abhängigkeit von $a$ ([[Merk#Seite 31]]).
- [[AG-09 Winkel]], [[AG-10 Abstände zu Ebenen]]: bauen auf Durchstoßpunkt und Lotgerade auf.

## Quelle
- Aufzeichnungen: [[Merk#Seite 36]], [[Merk#Seite 37]], [[Merk#Seite 38]], [[Merk#Seite 39]], [[Fotos Lernzettel#Foto 1]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
