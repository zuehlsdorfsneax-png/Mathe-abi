---
typ: verfahren
id: AG-10b
titel: "Lotfußpunktverfahren"
aliases: [AG-10b]
thema: "[[AG-10 Abstände zu Ebenen]]"
braucht: ["[[AG-05c Parameterform in Koordinatenform]]", "[[AG-06b Durchstoßpunkt Gerade–Ebene]]", "[[AG-01b Abstand und Mittelpunkt]]"]
pdf: "[[AG-10b Lotfußpunktverfahren.pdf]]"
tags: [verfahren/geometrie]
---

# AG-10b Lotfußpunktverfahren

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-10 Abstände zu Ebenen]] · A4-Blatt: [[AG-10b Lotfußpunktverfahren.pdf|PDF]]

**braucht:** [[AG-05c Parameterform in Koordinatenform]] · [[AG-06b Durchstoßpunkt Gerade–Ebene]] · [[AG-01b Abstand und Mittelpunkt]]

![[skizze-lotfusspunkt.svg|300]]

> [!note] Bemerkung
> $E$ in Parameterform? Erst $\vec n$ bilden, dann Koordinatengleichung (Merkheft S. 43)

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Abstand zweier Punkte | $P_1,P_2$ | $\vert\overrightarrow{P_1P_2}\vert=\sqrt{\Delta x_1^2+\Delta x_2^2+\Delta x_3^2}$ | Länge ([[Merk#Seite 42]]) |
> | $\vec n$ aus Koordinatenform | $E:2x_1+x_2-2x_3=4$ | Zahlen vor $x_1,x_2,x_3$ | $\vec n=\begin{pmatrix}2\\1\\-2\end{pmatrix}$ |
> | $\vec n$ aus Parameterform | $\vec u\times\vec v$ | Kreuzprodukt | dann Punkt einsetzen → Koordinatenform |
> | Länge von $\vec n$ | $\begin{pmatrix}2\\1\\-2\end{pmatrix}$ | $\sqrt{4+1+4}$ | $\vert\vec n\vert=3$ |

> [!important] Zwei Wege ([[Merk#Seite 45]])
> **Lotfußpunktverfahren** liefert Abstand **und** Fußpunkt.
> **Hessesche Normalform** liefert nur den Abstand, aber schneller:
> $$d(A,E)=\frac{\vert n_1a_1+n_2a_2+n_3a_3-d\vert}{\vert\vec n\vert}\quad\text{für } E:n_1x_1+n_2x_2+n_3x_3=d$$

## 1 · Lotfußpunktverfahren (Abstand + Fußpunkt)

**anwenden →** Lotgerade durch $A$ mit Richtung $\vec n$, mit $E$ schneiden ([[Merk#Seite 43]]).
**brauchen →** $E$ in Koordinatenform.
**machen ↓**

| # | Schritt | Beispiel ([[Fotos Lernzettel#Foto 2]]) |
| --- | --- | --- |
| 1 | $\vec n$ bestimmen | $\vec n=\begin{pmatrix}2\\1\\-2\end{pmatrix}$ |
| 2 | Lotgerade: Punkt + $t\cdot\vec n$ | $l:\vec x=\begin{pmatrix}2\\2\\2\end{pmatrix}+t\begin{pmatrix}2\\1\\-2\end{pmatrix}$ |
| 3 | $l$ in $E$ einsetzen, $t$ ausrechnen | $2(2+2t)+(2+t)-2(2-2t)=4$ → $9t=2$ → $t=\frac29$ |
| 4 | $t$ in $l$ → Fußpunkt $F$ | $F\left(\frac{22}9\middle\vert\frac{20}9\middle\vert\frac{14}9\right)$ |
| 5 | Verbindungsvektor, Länge = Abstand | $\overrightarrow{AF}=\frac29\vec n$, $d=\frac29\cdot3=\frac23$ |
| 6 | **Probe:** $F$ in $E$ einsetzen; gleich wie Hesse? | $\frac{44}9+\frac{20}9-\frac{28}9=4$ ✓, $\frac23$ ✓ |

> [!tip] Abkürzung
> $d=\vert t\vert\cdot\vert\vec n\vert$: Du musst $\overrightarrow{AF}$ nicht extra ausrechnen.

> [!warning] Sonderfälle
> - Abstand $=0$: Punkt liegt in der Ebene (z. B. [[Merk#Seite 46]] 5c).
> - Ebenen in Normalenform $\vec x\cdot\vec n=5$: einfach ausmultiplizieren → Koordinatenform.
> - Schneiden sich Gerade und Ebene (oder zwei Ebenen), ist der Abstand $0$.
> - Parallele Ebenen mit gleichem $\vec n$: $d=\frac{\vert d_2-d_1\vert}{\vert\vec n\vert}$.

> [!warning] Aufpassen
> ❌ Gerade in $E$ eingesetzt und dabei Zeile vertauscht: $-3(3-3r)$ statt $-3(2-3r)$ ([[Merk#Seite 46]] 5b)
> ✅ Lotgerade Zeile für Zeile abschreiben: $x_3=2-3r$ → $r=\frac57$, $d=\frac{10}{\sqrt{14}}\approx2{,}67$
>
> ❌ Beim Umstellen falsch geteilt: aus $14r=13$ wird $r=\frac{14}{13}$
> ✅ $r=\frac{13}{14}$
>
> ❌ Betrag vergessen → negativer Abstand
> ✅ Abstand ist immer $\ge0$
>
> ❌ Nicht durch $\vert\vec n\vert$ geteilt
> ✅ Nur wenn $\vert\vec n\vert=1$, darf das wegfallen

## Siehe auch
- [[AG-10a Abstand mit Hesse]]

## A4-Blatt
![[AG-10b Lotfußpunktverfahren.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Fotos Lernzettel#Foto 2\|Fotos Lernzettel, Foto 2]] | [[Foto-Hesse-Abstand-Lotfuss.jpg\|Foto ansehen]] |
| [[Merk#Seite 42\|Merk S. 42]] | [[Merk.pdf#page=42\|Seite 42 ansehen]] |
| [[Merk#Seite 43\|Merk S. 43]] | [[Merk.pdf#page=43\|Seite 43 ansehen]] |
| [[Merk#Seite 45\|Merk S. 45]] | [[Merk.pdf#page=45\|Seite 45 ansehen]] |
| [[Merk#Seite 46\|Merk S. 46]] | [[Merk.pdf#page=46\|Seite 46 ansehen]] |
<!-- quellen:end -->
