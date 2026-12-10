---
typ: verfahren
id: AG-06d
titel: "Ebene in Parameterform trifft Koordinatenform"
aliases: [AG-06d]
thema: "[[AG-06 Lagebeziehungen mit Ebenen]]"
braucht: ["[[AG-06c Schnittgerade zweier Ebenen]]", "[[AG-06b Durchstoßpunkt Gerade–Ebene]]"]
pdf: "[[AG-06d Ebene in Parameterform trifft Koordinatenform.pdf]]"
tags: [verfahren/geometrie]
---

# AG-06d Ebene in Parameterform trifft Koordinatenform

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-06 Lagebeziehungen mit Ebenen]] · A4-Blatt: [[AG-06d Ebene in Parameterform trifft Koordinatenform.pdf|PDF]]

**braucht:** [[AG-06c Schnittgerade zweier Ebenen]] · [[AG-06b Durchstoßpunkt Gerade–Ebene]]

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

## 1 · Ebene in Parameterform trifft Ebene in Koordinatenform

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

## A4-Blatt
![[AG-06d Ebene in Parameterform trifft Koordinatenform.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Merk#Seite 38\|Merk S. 38]] | [[Merk.pdf#page=38\|Seite 38 ansehen]] |
<!-- quellen:end -->
