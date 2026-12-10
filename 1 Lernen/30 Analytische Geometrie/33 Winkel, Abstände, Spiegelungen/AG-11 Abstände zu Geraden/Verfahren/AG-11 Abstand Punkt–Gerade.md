---
typ: verfahren
id: AG-11
titel: "Abstand Punkt–Gerade"
aliases: [AG-11]
thema: "[[AG-11 Abstände zu Geraden]]"
braucht: ["[[AG-04a Geradengleichung und Punktprobe]]", "[[AG-08a Orthogonalität prüfen]]", "[[AG-01b Abstand und Mittelpunkt]]"]
pdf: "[[AG-11 Abstand Punkt–Gerade.pdf]]"
tags: [verfahren/geometrie]
---

# AG-11 Abstand Punkt–Gerade

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-11 Abstände zu Geraden]] · A4-Blatt: [[AG-11 Abstand Punkt–Gerade.pdf|PDF]]

**braucht:** [[AG-04a Geradengleichung und Punktprobe]] · [[AG-08a Orthogonalität prüfen]] · [[AG-01b Abstand und Mittelpunkt]]

![[Merk-s47-1.png|300]]
*Merkheft S. 47*

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Laufender Punkt auf $g$ | $g:\vec x=\vec p+t\vec u$ | „Gerade $g$ ist Punkt $P$ sozusagen“ | $P=\vec p+t\vec u$ |
> | Verbindungsvektor | $\overrightarrow{AP}=\overrightarrow{OP}-\overrightarrow{OA}$ | Ende minus Anfang | Vektor mit $t$ drin |
> | Senkrecht | $\vec a\cdot\vec b=0$ | Skalarprodukt null | Gleichung für $t$ |
> | Länge | $\vert\overrightarrow{AP}\vert$ | Wurzel aus Quadratsumme | Abstand |

> [!important] Idee ([[Merk#Seite 47]])
> Der Abstand ist der **kürzeste** Weg von $A$ zur Geraden. Auf diesem Weg steht $\overrightarrow{AP}$ **senkrecht** auf $\vec u$:
> $$\overrightarrow{AP}\cdot\vec u=0\quad\Rightarrow\quad t\quad\Rightarrow\quad d(g,A)=\vert\overrightarrow{AP}\vert$$

## 1 · Abstand Punkt–Gerade mit laufendem Punkt

**anwenden →** $\overrightarrow{AP}\cdot\vec u=0$.
**brauchen →** Gerade $g$ in Parameterform, Punkt $A$.
**machen ↓**

| # | Schritt | Beispiel ([[Merk#Seite 47]]) |
| --- | --- | --- |
| 1 | Laufenden Punkt $P$ auf $g$ hinschreiben | $g:\vec x=\begin{pmatrix}-4\\3\\8\end{pmatrix}+t\begin{pmatrix}9\\2\\-6\end{pmatrix}$, $A(-17\vert-17\vert2)$ |
| 2 | $\overrightarrow{AP}=\overrightarrow{OP}-\overrightarrow{OA}$ | $\begin{pmatrix}13+9t\\20+2t\\6-6t\end{pmatrix}$ |
| 3 | Mit $\vec u$ malnehmen, $=0$ setzen | $9(13+9t)+2(20+2t)-6(6-6t)=0$ → $121+121t=0$ |
| 4 | $t$ ausrechnen | $t=-1$ |
| 5 | $t$ in $\overrightarrow{AP}$ → Länge = Abstand | $\begin{pmatrix}4\\18\\12\end{pmatrix}$, $d=\sqrt{16+324+144}=22$ |
| 6 | $t$ in $g$ → Lotfußpunkt | $F(-13\vert1\vert14)$ |
| 7 | **Probe:** $\overrightarrow{AF}\cdot\vec u=0$? | $36+36-72=0$ ✓ |

> [!warning] Sonderfälle
> - $d=0$: $A$ liegt auf $g$.
> - **Parallele Geraden:** Stützpunkt der einen nehmen, Abstand Punkt–Gerade zur anderen.
> - Sich schneidende Geraden haben Abstand $0$.
> - Höhe im Dreieck $ABC$ = Abstand von $C$ zur Geraden $AB$.

> [!warning] Aufpassen
> ❌ $\overrightarrow{AP}$ mit dem Stützvektor statt mit $\vec u$ malgenommen
> ✅ Senkrecht zur **Richtung** $\vec u$
>
> ❌ Vorzeichen bei $-\overrightarrow{OA}$ vergessen: $\begin{pmatrix}-17\\-17\\2\end{pmatrix}$ addiert
> ✅ $-\overrightarrow{OA}=\begin{pmatrix}17\\17\\-2\end{pmatrix}$
>
> ❌ $t$ als Abstand angegeben
> ✅ $t$ erst einsetzen, dann Länge

## A4-Blatt
![[AG-11 Abstand Punkt–Gerade.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Merk#Seite 47\|Merk S. 47]] | [[Merk.pdf#page=47\|Seite 47 ansehen]] |
<!-- quellen:end -->
