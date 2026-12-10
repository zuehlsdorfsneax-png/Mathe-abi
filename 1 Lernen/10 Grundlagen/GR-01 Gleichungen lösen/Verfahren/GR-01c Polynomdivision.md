---
typ: verfahren
id: GR-01c
titel: "Polynomdivision"
aliases: [GR-01c]
thema: "[[GR-01 Gleichungen lösen]]"
braucht: ["[[GR-01a pq-Formel]]"]
pdf: "[[GR-01c Polynomdivision.pdf]]"
tags: [verfahren/grundlagen]
---

# GR-01c Polynomdivision

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[GR-01 Gleichungen lösen]] · A4-Blatt: [[GR-01c Polynomdivision.pdf|PDF]]

**braucht:** [[GR-01a pq-Formel]]

![[graph-polynomdivision.svg|300]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Satz vom Nullprodukt | $a\cdot b=0$ | $a=0$ oder $b=0$ | jeden Faktor einzeln $=0$ |
> | Normalform | $2x^2+4x+8=0$ | durch $a$ teilen | $x^2+2x+4=0$ ([[Merkteil#Seite 54]]) |
> | Diskriminante | $D=\left(\frac p2\right)^2-q$ | $D>0$: zwei, $D=0$: eine, $D<0$: keine Lösung | |
> | Faktorisierte Form | $f(x)=a(x-x_1)(x-x_2)$ | Nullstellen direkt ablesen | ([[Merkteil#Seite 51]]) |

> [!important] Welches Verfahren?
> | Gleichung | Verfahren |
> | --- | --- |
> | $x^2=c$ | Wurzel ziehen, $\pm$ nicht vergessen ($x^2-2{,}25=0$ → $x=\pm1{,}5$) |
> | $x^2+px+q=0$ | $pq$-Formel: $x_{1,2}=-\frac p2\pm\sqrt{\left(\frac p2\right)^2-q}$ |
> | kein Absolutglied ($2x^3+5{,}6x^2+3{,}92x$) | $x$ ausklammern, Nullprodukt |
> | Grad 3 mit Absolutglied | Nullstelle raten, Polynomdivision |
> | nur $x^4$ und $x^2$ | |

## 1 · Polynomdivision

**anwenden →** eine Nullstelle $x_0$ raten, durch $(x-x_0)$ teilen.
**brauchen →** Teiler des Absolutglieds probieren ($\pm1,\pm2,\ldots$).
**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 30]]) |
| --- | --- | --- |
| 1 | Nullstelle raten | $f(x)=x^3-2x^2-x+2$: $f(1)=0$ ✓ |
| 2 | Teilen durch $(x-1)$ | $(x^3-2x^2-x+2):(x-1)=x^2-x-2$ |
| 3 | Restpolynom lösen | $pq$: $x=2$, $x=-1$ |
| 4 | Faktorisieren | $f(x)=(x-1)(x+1)(x-2)$ |
| 5 | **Probe:** Rest der Division $0$ | ✓ |

> [!example] Schema Polynomdivision
> $$\begin{array}{l}(x^3-2x^2-x+2):(x-1)=x^2-x-2\\ \underline{-(x^3-x^2)}\\ \quad -x^2-x\\ \quad \underline{-(-x^2+x)}\\ \qquad -2x+2\\ \qquad \underline{-(-2x+2)}\\ \qquad\qquad 0\end{array}$$

> [!warning] Sonderfälle
> - $D<0$: keine reelle Lösung ($x^2+2x+4=0$ → $x=-1\pm\sqrt{-3}$, [[Merkteil#Seite 54]]).
> - Niemals durch $x$ teilen: dabei geht die Lösung $x=0$ verloren.
> - Quadratische Ergänzung als Alternative ([[Merkteil#Seite 50]]): „Hälfte von $b$, Vorzeichen übernehmen“: $x^2+8x-4=(x+4)^2-20$.

> [!warning] Aufpassen
> ❌ $2x^2+6x+4=2(x+1{,}5)^2+1$ ([[Merkteil#Seite 52]])
> ✅ $2\left((x+1{,}5)^2-2{,}25+2\right)=2(x+1{,}5)^2-0{,}5$
>
> ❌ $pq$-Formel ohne vorher durch $a$ zu teilen
> ✅ Erst Normalform
>
> ❌ Bei $x^2=2{,}25$ nur $x=1{,}5$
> ✅ $x=\pm1{,}5$

## Siehe auch
- [[AN-07c Nullstellen und Symmetrie]]

## A4-Blatt
![[GR-01c Polynomdivision.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Aufgaben#Seite 30\|Aufgaben S. 30]] | [[Aufgaben.pdf#page=30\|Seite 30 ansehen]] |
| [[Merkteil#Seite 50\|Merkteil S. 50]] | [[Merkteil.pdf#page=50\|Seite 50 ansehen]] |
| [[Merkteil#Seite 51\|Merkteil S. 51]] | [[Merkteil.pdf#page=51\|Seite 51 ansehen]] |
| [[Merkteil#Seite 52\|Merkteil S. 52]] | [[Merkteil.pdf#page=52\|Seite 52 ansehen]] |
| [[Merkteil#Seite 54\|Merkteil S. 54]] | [[Merkteil.pdf#page=54\|Seite 54 ansehen]] |
<!-- quellen:end -->
