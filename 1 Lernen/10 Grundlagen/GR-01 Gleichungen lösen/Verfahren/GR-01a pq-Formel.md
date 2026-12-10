---
typ: verfahren
id: GR-01a
titel: "pq-Formel"
aliases: [GR-01a]
thema: "[[GR-01 Gleichungen lösen]]"
braucht: []
pdf: "[[GR-01a pq-Formel.pdf]]"
tags: [verfahren/grundlagen]
---

# GR-01a pq-Formel

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[GR-01 Gleichungen lösen]] · A4-Blatt: [[GR-01a pq-Formel.pdf|PDF]]

![[graph-pq.svg|300]]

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

## 1 · $pq$-Formel

**anwenden →** $x_{1,2}=-\frac p2\pm\sqrt{\left(\frac p2\right)^2-q}$ ([[Merkteil#Seite 54]]).
**brauchen →** Normalform $x^2+px+q=0$.
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | Alles auf eine Seite, durch $a$ teilen | $2x^2-8x-10=0$ → $x^2-4x-5=0$ |
| 2 | $p$ und $q$ ablesen (mit Vorzeichen!) | $p=-4$, $q=-5$ |
| 3 | Diskriminante | $D=4+5=9>0$ → zwei Lösungen |
| 4 | Einsetzen | $x=2\pm3$ → $x_1=5$, $x_2=-1$ |
| 5 | **Probe** | $25-20-5=0$ ✓, $1+4-5=0$ ✓ |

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

## Weiter mit
- [[AN-01a Parabel – Scheitelpunktform und Nullstellen]]
- [[AN-07a Extrempunkte]]
- [[AN-07c Nullstellen und Symmetrie]]
- [[AN-16b Grenze gesucht]]
- [[GR-01b Ausklammern und Nullprodukt]]
- [[GR-01c Polynomdivision]]

## A4-Blatt
![[GR-01a pq-Formel.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Merkteil#Seite 50\|Merkteil S. 50]] | [[Merkteil.pdf#page=50\|Seite 50 ansehen]] |
| [[Merkteil#Seite 51\|Merkteil S. 51]] | [[Merkteil.pdf#page=51\|Seite 51 ansehen]] |
| [[Merkteil#Seite 52\|Merkteil S. 52]] | [[Merkteil.pdf#page=52\|Seite 52 ansehen]] |
| [[Merkteil#Seite 54\|Merkteil S. 54]] | [[Merkteil.pdf#page=54\|Seite 54 ansehen]] |
<!-- quellen:end -->
