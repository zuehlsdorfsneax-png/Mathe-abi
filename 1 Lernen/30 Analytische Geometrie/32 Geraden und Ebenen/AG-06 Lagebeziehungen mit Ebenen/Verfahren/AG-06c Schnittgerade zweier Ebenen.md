---
typ: verfahren
id: AG-06c
titel: "Schnittgerade zweier Ebenen"
aliases: [AG-06c]
thema: "[[AG-06 Lagebeziehungen mit Ebenen]]"
braucht: ["[[AG-05c Parameterform in Koordinatenform]]", "[[GR-04a LGS mit drei Variablen (Gauß)]]"]
pdf: "[[AG-06c Schnittgerade zweier Ebenen.pdf]]"
tags: [verfahren/geometrie]
---

# AG-06c Schnittgerade zweier Ebenen

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-06 Lagebeziehungen mit Ebenen]] · A4-Blatt: [[AG-06c Schnittgerade zweier Ebenen.pdf|PDF]]

**braucht:** [[AG-05c Parameterform in Koordinatenform]] · [[GR-04a LGS mit drei Variablen (Gauß)]]

![[skizze-schnittgerade.svg|300]]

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

## 1 · Ebene und Ebene (Schnittgerade)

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

> [!warning] Sonderfälle
> - $t$ fällt weg und es bleibt etwas **Wahres** ($12=12$) → unendlich viele Lösungen → **$g$ liegt in $E$**.
> - $t$ fällt weg und es bleibt etwas **Falsches** ($0=5$) → keine Lösung → **$g$ parallel zu $E$**.
> - Im Gauß wird eine Zeile $0=0$ → Ebenen **identisch** ([[Merk#Seite 38]]: $-2x_1+x_2-5x_3=15$ und $-6x_1+3x_2-15x_3=45$).
> - Im Gauß wird eine Zeile $0=5$ → Ebenen **parallel**.
> - Fehlt eine Variable in einer Ebene (z. B. $x_1+x_2=0$), schreib eine $0$ in die Matrix.
> - $r$ und $s$ fallen beide weg und es bleibt etwas Wahres → identisch, etwas Falsches → parallel.
> - Fällt nur $r$ weg (z. B. $3+2s=5$), löst du nach $s$ auf und setzt $s$ ein; die Gerade hat dann $r$ als Parameter.

> [!warning] Aufpassen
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

## Weiter mit
- [[AG-06d Ebene in Parameterform trifft Koordinatenform]]

## A4-Blatt
![[AG-06c Schnittgerade zweier Ebenen.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Fotos Lernzettel#Foto 1\|Fotos Lernzettel, Foto 1]] | [[Foto-Verfahren-Schnittgerade.jpg\|Foto ansehen]] |
| [[Merk#Seite 38\|Merk S. 38]] | [[Merk.pdf#page=38\|Seite 38 ansehen]] |
<!-- quellen:end -->
