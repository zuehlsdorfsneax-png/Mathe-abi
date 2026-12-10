---
typ: verfahren
id: AG-05c
titel: "Parameterform in Koordinatenform"
aliases: [AG-05c]
thema: "[[AG-05 Ebenen und Ebenenformen]]"
braucht: ["[[AG-05a Ebene aus drei Punkten]]", "[[AG-05b Kreuzprodukt]]"]
pdf: "[[AG-05c Parameterform in Koordinatenform.pdf]]"
tags: [verfahren/geometrie]
---

# AG-05c Parameterform in Koordinatenform

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-05 Ebenen und Ebenenformen]] · A4-Blatt: [[AG-05c Parameterform in Koordinatenform.pdf|PDF]]

**braucht:** [[AG-05a Ebene aus drei Punkten]] · [[AG-05b Kreuzprodukt]]

![[Merk-s33-1.png|300]]
*Tafelbild, Merkheft S. 33*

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

## 1 · Parameterform → Koordinatenform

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

> [!warning] Sonderfälle
> - Fehlt eine Variable (z. B. $x_2+3x_3=1$) → Ebene ist **parallel zu dieser Achse**, nur 2 Spurpunkte ([[Übung#Seite 9]]).
> - Fehlen zwei Variablen (z. B. $x_3=2$) → parallel zur Koordinatenebene ($x_1x_2$-Ebene), nur 1 Spurpunkt.
> - $e=0$ → Ebene geht durch den Ursprung, alle Spurpunkte sind $O$: dann andere Punkte wählen.
> - Kreuzprodukt ergibt $\vec 0$ → Richtungsvektoren kollinear, das ist keine Ebene.

> [!warning] Aufpassen
> ❌ Kreuzprodukt in falscher Reihenfolge oder mit „Zeile 1 · Zeile 1“ angefangen
> ✅ Für Zeile 1 die Zeilen 2 und 3 über Kreuz, für Zeile 2 die Zeilen 3 und 1, für Zeile 3 die Zeilen 1 und 2
>
> ❌ $e$ vergessen oder mit einem Richtungsvektor berechnet
> ✅ $e=\vec n\cdot$ **Stützvektor**
>
> ❌ Kreuzprodukt ohne Probe
> ✅ Immer $\vec n\cdot\vec u=0$ und $\vec n\cdot\vec v=0$ prüfen

## Weiter mit
- [[AG-05d Spurpunkte]]
- [[AG-06a Punkt in Ebene]]
- [[AG-06b Durchstoßpunkt Gerade–Ebene]]
- [[AG-06c Schnittgerade zweier Ebenen]]
- [[AG-07a Geradenschar und Ebene – Lage je nach Parameter]]
- [[AG-09b Winkel zwischen Gerade und Ebene]]
- [[AG-09c Winkel zwischen zwei Ebenen]]
- [[AG-10a Abstand mit Hesse]]
- [[AG-10b Lotfußpunktverfahren]]

## A4-Blatt
![[AG-05c Parameterform in Koordinatenform.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Merk#Seite 33\|Merk S. 33]] | [[Merk.pdf#page=33\|Seite 33 ansehen]] |
| [[Merk#Seite 34\|Merk S. 34]] | [[Merk.pdf#page=34\|Seite 34 ansehen]] |
| [[Merk#Seite 35\|Merk S. 35]] | [[Merk.pdf#page=35\|Seite 35 ansehen]] |
| [[Übung#Seite 9\|Übung S. 9]] | [[Übung.pdf#page=9\|Seite 9 ansehen]] |
<!-- quellen:end -->
