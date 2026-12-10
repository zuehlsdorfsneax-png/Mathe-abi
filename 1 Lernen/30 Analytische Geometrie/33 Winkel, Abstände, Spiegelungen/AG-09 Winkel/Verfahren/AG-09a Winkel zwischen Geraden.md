---
typ: verfahren
id: AG-09a
titel: "Winkel zwischen Geraden"
aliases: [AG-09a]
thema: "[[AG-09 Winkel]]"
braucht: ["[[AG-04a Geradengleichung und Punktprobe]]", "[[AG-02b Betrag eines Vektors]]", "[[AG-08a Orthogonalität prüfen]]"]
pdf: "[[AG-09a Winkel zwischen Geraden.pdf]]"
tags: [verfahren/geometrie]
---

# AG-09a Winkel zwischen Geraden

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-09 Winkel]] · A4-Blatt: [[AG-09a Winkel zwischen Geraden.pdf|PDF]]

**braucht:** [[AG-04a Geradengleichung und Punktprobe]] · [[AG-02b Betrag eines Vektors]] · [[AG-08a Orthogonalität prüfen]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Skalarprodukt | $\begin{pmatrix}4\\2\\1\end{pmatrix}\cdot\begin{pmatrix}6\\7\\6\end{pmatrix}$ | Zeile mal Zeile, addieren | $44$ |
> | Betrag | $\begin{pmatrix}6\\7\\6\end{pmatrix}$ | Wurzel aus Quadratsumme | $\sqrt{121}=11$ |
> | Welche Vektoren? | Gerade → $\vec u$, Ebene → $\vec n$ | Stützvektoren spielen keine Rolle | |
> | TR | $\cos^{-1}$ bzw. $\sin^{-1}$ | Modus **DEG** | Winkel in Grad |

> [!important] Die drei Formeln ([[Merk#Seite 42]], [[Fotos Lernzettel#Foto 3]])
> | Winkel zwischen | Formel | Merkhilfe |
> | --- | --- | --- |
> | Gerade und Gerade | $\cos\alpha=\dfrac{\vert\vec u\cdot\vec v\vert}{\vert\vec u\vert\cdot\vert\vec v\vert}$ | zwei Richtungen → cos |
> | Ebene und Ebene | $\cos\alpha=\dfrac{\vert\vec n_1\cdot\vec n_2\vert}{\vert\vec n_1\vert\cdot\vert\vec n_2\vert}$ | zwei Normalen → cos |
> | Gerade und Ebene | $\sin\alpha=\dfrac{\vert\vec u\cdot\vec n\vert}{\vert\vec u\vert\cdot\vert\vec n\vert}$ | gemischt → **sin** |
> 
> Der Betrag oben sorgt dafür, dass du den **kleineren** Winkel (≤ 90°) bekommst.

## 1 · Schnittwinkel zweier Geraden

**anwenden →** cos-Formel mit den Richtungsvektoren.
**brauchen →** Geraden, die sich schneiden (sonst gibt es keinen Schnittwinkel).
**machen ↓**

| # | Schritt | Beispiel ([[Merk#Seite 28]]) |
| --- | --- | --- |
| 1 | Richtungsvektoren | $\vec u=\begin{pmatrix}3\\0\\-1\end{pmatrix}$, $\vec v=\begin{pmatrix}1\\-2\\1\end{pmatrix}$ |
| 2 | Skalarprodukt (Betrag) | $\vert3+0-1\vert=2$ |
| 3 | Längen | $\sqrt{10}$, $\sqrt6$ |
| 4 | In die Formel, $\cos^{-1}$ | $\alpha=\cos^{-1}\frac{2}{\sqrt{60}}\approx75{,}0°$ |
| 5 | **Probe:** Ergebnis zwischen 0° und 90° | ✓ (ohne Betrag käme mit Gegenvektor $105°=180°-75°$) |

> [!warning] Sonderfälle
> - Skalarprodukt $=0$: Gerade/Gerade oder Ebene/Ebene **orthogonal** (90°); Gerade/Ebene: **parallel** (0°).
> - Vektoren kollinear: Geraden parallel (0°); bei Gerade/Ebene $\vec u=k\vec n$: Gerade **senkrecht** zur Ebene (90°).
> - Windschiefe Geraden haben keinen Schnittwinkel ([[Merk#Seite 40]]).

> [!warning] Aufpassen
> ❌ Bei Gerade–Ebene cos genommen → Winkel zum Normalenvektor
> ✅ Gerade–Ebene immer **sin**
>
> ❌ Ohne Betrag gerechnet, $129°$ als Schnittwinkel angegeben ([[Merk#Seite 28]], 8b)
> ✅ $180°-129°=51°$ oder gleich mit Betrag rechnen
>
> ❌ TR im Bogenmaß (RAD)
> ✅ Auf DEG stellen

## Weiter mit
- [[AG-09b Winkel zwischen Gerade und Ebene]]
- [[AG-09c Winkel zwischen zwei Ebenen]]

## Siehe auch
- [[AN-10b Steigungs- und Schnittwinkel]]

## A4-Blatt
![[AG-09a Winkel zwischen Geraden.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Fotos Lernzettel#Foto 3\|Fotos Lernzettel, Foto 3]] | [[Foto-Winkel.jpg\|Foto ansehen]] |
| [[Merk#Seite 28\|Merk S. 28]] | [[Merk.pdf#page=28\|Seite 28 ansehen]] |
| [[Merk#Seite 40\|Merk S. 40]] | [[Merk.pdf#page=40\|Seite 40 ansehen]] |
| [[Merk#Seite 42\|Merk S. 42]] | [[Merk.pdf#page=42\|Seite 42 ansehen]] |
<!-- quellen:end -->
