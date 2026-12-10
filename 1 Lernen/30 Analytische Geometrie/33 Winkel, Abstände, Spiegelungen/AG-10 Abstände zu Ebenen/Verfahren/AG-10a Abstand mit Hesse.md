---
typ: verfahren
id: AG-10a
titel: "Abstand mit Hesse"
aliases: [AG-10a]
thema: "[[AG-10 Abstände zu Ebenen]]"
braucht: ["[[AG-05c Parameterform in Koordinatenform]]", "[[AG-02b Betrag eines Vektors]]"]
pdf: "[[AG-10a Abstand mit Hesse.pdf]]"
tags: [verfahren/geometrie]
---

# AG-10a Abstand mit Hesse

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-10 Abstände zu Ebenen]] · A4-Blatt: [[AG-10a Abstand mit Hesse.pdf|PDF]]

**braucht:** [[AG-05c Parameterform in Koordinatenform]] · [[AG-02b Betrag eines Vektors]]

![[Merk-s45-1.png|300]]
*Merkheft S. 45*

> [!note] Bemerkung
> Rechte Seite der Koordinatengleichung $=$ Skalarprodukt Stützvektor $\cdot\,\vec n$ (dein Lernzettel)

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

## 1 · Abstand mit Hesse (nur Abstand gefragt)

**anwenden →** Hessesche Normalform.
**brauchen →** $E$ in Koordinatenform, Punkt $A$.
**machen ↓**

| # | Schritt | Beispiel ([[Fotos Lernzettel#Foto 2]]) |
| --- | --- | --- |
| 1 | Länge von $\vec n$ | $E:2x_1+x_2-2x_3=4$, $\vert\vec n\vert=\sqrt{4+1+4}=3$ |
| 2 | Koordinatengleichung nach $0$ umstellen | $2x_1+x_2-2x_3-4=0$ |
| 3 | Durch $\vert\vec n\vert$ teilen | $\frac{2x_1+x_2-2x_3-4}{3}=0$ |
| 4 | Punkt einsetzen, Betrag = Abstand | $A(2\vert2\vert2)$: $\frac{\vert4+2-4-4\vert}{3}=\frac23$ |
| 5 | **Probe:** Ergebnis $0$? | dann liegt $A$ in $E$; hier $\frac23>0$ ✓ |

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
- [[AG-10b Lotfußpunktverfahren]]

## A4-Blatt
![[AG-10a Abstand mit Hesse.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Fotos Lernzettel#Foto 2\|Fotos Lernzettel, Foto 2]] | [[Foto-Hesse-Abstand-Lotfuss.jpg\|Foto ansehen]] |
| [[Merk#Seite 42\|Merk S. 42]] | [[Merk.pdf#page=42\|Seite 42 ansehen]] |
| [[Merk#Seite 45\|Merk S. 45]] | [[Merk.pdf#page=45\|Seite 45 ansehen]] |
| [[Merk#Seite 46\|Merk S. 46]] | [[Merk.pdf#page=46\|Seite 46 ansehen]] |
<!-- quellen:end -->
