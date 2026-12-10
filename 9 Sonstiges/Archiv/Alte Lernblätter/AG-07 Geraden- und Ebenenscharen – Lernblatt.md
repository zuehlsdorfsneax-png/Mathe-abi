---
typ: lernblatt
id: AG-07
thema: "[[AG-07 Geraden- und Ebenenscharen]]"
quellen:
  - "[[Merk#Seite 31]]"
  - "[[Unbenannt#Seite 2]]"
stand: 2026-12-10
---

# AG-07 Geraden- und Ebenenscharen – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-07 Geraden- und Ebenenscharen]] · Übung: [[AG-07 Geraden- und Ebenenscharen – Übung]] · Karten: [[AG-07 Geraden- und Ebenenscharen – Karteikarten]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Schar | $g_a$: Gerade, in der ein Parameter $a$ steckt | für jedes $a$ eine andere Gerade | ganze „Familie“ |
> | $\vec n$ der Ebene | $E:3x_1-x_2+x_3=5$ | Zahlen vor $x_1,x_2,x_3$ | $\vec n=\begin{pmatrix}3\\-1\\1\end{pmatrix}$ |
> | Parameterform → Koordinatenform | $\vec u\times\vec v$, Punkt einsetzen | siehe [[AG-05 Ebenen und Ebenenformen]] | $E$ in $x_1,x_2,x_3$ |
> | $a$ wie eine Zahl behandeln | $(4-a)\cdot3$ | ausmultiplizieren, $a$ bleibt stehen | Ergebnis „in Abhängigkeit von $a$“ |

> [!important] Die Idee ([[Merk#Seite 31]], [[Unbenannt#Seite 2]])
> Gerade $g_a$ mit Richtungsvektor $\vec w$ und Ebene $E$ – drei Fälle:
> | Fall | Bedingung | Gleichung $g_a=E$ hat … |
> | --- | --- | --- |
> | ① schneiden sich | $\vec w$ ist **keine** Linearkombination von $\vec u,\vec v$ (gleichwertig: $\vec n\cdot\vec w\neq0$) | genau eine Lösung |
> | ② $g_a$ liegt in $E$ | $\vec n\cdot\vec w=0$ **und** Stützpunkt liegt in $E$ | unendlich viele Lösungen |
> | ③ parallel | $\vec n\cdot\vec w=0$, Stützpunkt **nicht** in $E$ | keine Lösung |

## 1 · Geradenschar und Ebene: welches $a$ für welche Lage?

**anwenden →** $\vec n\cdot\vec w$ in Abhängigkeit von $a$, dann Stützpunkt prüfen.
**brauchen →** $E$ in Koordinatenform (sonst erst umrechnen), $g_a$ mit Stützpunkt und $\vec w$.
**machen ↓**

| # | Schritt | Beispiel ([[Merk#Seite 31]]) |
| --- | --- | --- |
| 1 | $E$ in Koordinatenform | $E:\vec x=\begin{pmatrix}-3\\-6\\8\end{pmatrix}+r\begin{pmatrix}1\\1\\-2\end{pmatrix}+s\begin{pmatrix}4\\6\\-6\end{pmatrix}$ → $\vec u\times\vec v=\begin{pmatrix}6\\-2\\2\end{pmatrix}$ → $E:3x_1-x_2+x_3=5$ *(Ergänzung: Merk rechnet mit LGS)* |
| 2 | $\vec n\cdot\vec w$ ausrechnen | $\vec w=\begin{pmatrix}4-a\\1-3a\\-10-a^2\end{pmatrix}$: $12-3a-1+3a-10-a^2=1-a^2$ |
| 3 | $=0$ setzen → kritische $a$ | $1-a^2=0$ → $a=1$ oder $a=-1$ |
| 4 | Stützpunkt für diese $a$ einsetzen | $P_a(6\vert9\vert a-5)$: $18-9+a-5=4+a$; $a=1$: $5=5$ ✓, $a=-1$: $3\neq5$ |
| 5 | Ergebnis | $a=1$: ② in $E$; $a=-1$: ③ parallel; sonst ① Schnitt |
| 6 | Schnittpunkt allgemein | $g_a$ in $E$ einsetzen: $(4+a)+t(1-a^2)=5$ → $t=\frac{1}{a+1}$ |
| 7 | **Probe** mit einem $a$ | $a=0$: $t=1$, $S(10\vert10\vert-15)$; $30-10-15=5$ ✓ |

```mermaid
flowchart TD
  A["n · w in Abhängigkeit von a"] --> B{"= 0 ?"}
  B -->|"nein"| C["① Schnittpunkt, t von a abhängig"]
  B -->|"ja, für bestimmte a"| D{"Stützpunkt in E?"}
  D -->|"ja"| E["② g liegt in E"]
  D -->|"nein"| F["③ parallel"]
```

> [!warning] Sonderfälle
> - $\vec n\cdot\vec w$ ist für **kein** $a$ null (z. B. $a^2+1$): alle Geraden der Schar schneiden $E$.
> - $\vec n\cdot\vec w$ ist für **alle** $a$ null: alle Geraden parallel oder in $E$, nur noch Stützpunkt prüfen.
> - Beim Teilen durch einen Term mit $a$ (hier $a+1$): vorher ausschließen, dass er $0$ ist.

## 2 · Bestimmte Eigenschaft: Parameter ausrechnen

**anwenden →** Bedingung als Gleichung in $a$ aufschreiben und lösen *(Ergänzung)*.
**brauchen →** Was „senkrecht“, „parallel“, „Punkt liegt auf“ als Rechnung heißt.
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | Bedingung in Rechnung übersetzen | „$g_a$ senkrecht zu $E$“ → $\vec w=k\cdot\vec n$ |
| 2 | Gleichung(en) aufstellen | $g_a:\vec x=\begin{pmatrix}0\\1\\2\end{pmatrix}+t\begin{pmatrix}1\\a\\1\end{pmatrix}$, $E:2x_1+4x_2+2x_3=1$: $\begin{pmatrix}1\\a\\1\end{pmatrix}=k\begin{pmatrix}2\\4\\2\end{pmatrix}$ |
| 3 | Lösen | 1. Zeile: $k=\frac12$, 2. Zeile: $a=2$ |
| 4 | **Probe** | $\begin{pmatrix}1\\2\\1\end{pmatrix}=\frac12\begin{pmatrix}2\\4\\2\end{pmatrix}$ ✓ |

> [!tip] Übersetzungshilfe
> | Eigenschaft | Rechnung |
> | --- | --- |
> | Punkt $P_a$ liegt in $E$ | $P_a$ in Koordinatengleichung einsetzen |
> | $g_a\parallel E$ | $\vec n\cdot\vec w=0$ (+ Stützpunkt nicht in $E$) |
> | $g_a\perp E$ | $\vec w=k\cdot\vec n$ |
> | Ebenenschar $E_a\parallel g$ | $\vec n_a\cdot\vec u=0$ |

## Bild dazu
Drei Geraden einer Schar: eine schneidet $E$, eine liegt in $E$, eine verläuft parallel.

```tikz
\begin{document}
\begin{tikzpicture}[scale=1.1]
\fill[blue!12] (-3,-0.5) -- (2.5,-0.5) -- (3.5,0.7) -- (-2,0.7) -- cycle;
\draw[blue] (-3,-0.5) -- (2.5,-0.5) -- (3.5,0.7) -- (-2,0.7) -- cycle;
\node[blue] at (3.3,-0.2) {$E$};
\draw[red,thick] (-1.6,-1.6) -- (-0.4,1.6) node[above] {\small ① schneidet};
\fill[red] (-1.0,0) circle (1.5pt);
\draw[green!50!black,thick] (-1.5,0.1) -- (2.4,0.1) node[right] {\small ② in $E$};
\draw[orange,thick] (-2.2,1.6) -- (2.8,1.6) node[right] {\small ③ parallel};
\end{tikzpicture}
\end{document}
```

## Typische Fehler

> [!warning] Fehler
> ❌ Nur $\vec n\cdot\vec w=0$ geprüft und „liegt in $E$“ geschrieben
> ✅ Immer noch den Stützpunkt einsetzen: unterscheidet ② und ③
>
> ❌ Durch $a+1$ geteilt, ohne $a=-1$ auszuschließen
> ✅ Fall $a=-1$ extra betrachten (hier: parallel, kein Schnittpunkt)
>
> ❌ Klammer mit $a$ falsch ausmultipliziert: $-1\cdot(1-3a)=-1-3a$
> ✅ $-1\cdot(1-3a)=-1+3a$

## Selbsttest

> [!question]- $\vec n\cdot\vec w=a-2$. Für welches $a$ kann $g_a$ in $E$ liegen?
> Nur für $a=2$, und dann nur, wenn der Stützpunkt in $E$ liegt.

> [!question]- Woran erkennst du „parallel“ beim Einsetzen von $g_a$ in $E$?
> Es entsteht ein Widerspruch wie $3=5$: keine Lösung.

> [!question]- Woran erkennst du „liegt in $E$“?
> Es entsteht eine wahre Aussage wie $5=5$ für alle $t$: unendlich viele Lösungen.

## Bezug zu anderen Themen
- [[AG-06 Lagebeziehungen mit Ebenen]]: dieselben drei Fälle, nur ohne Parameter.
- [[AG-05 Ebenen und Ebenenformen]]: Koordinatenform aus Parameterform.
- [[AN-08 Scharen und Ortskurven]]: Scharen in der Analysis.

## Quelle
- Aufzeichnungen: [[Merk#Seite 31]], [[Unbenannt#Seite 2]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
