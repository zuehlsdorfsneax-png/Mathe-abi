---
typ: verfahren
id: GR-01b
titel: "Ausklammern und Nullprodukt"
aliases: [GR-01b]
thema: "[[GR-01 Gleichungen lösen]]"
braucht: ["[[GR-01a pq-Formel]]"]
pdf: "[[GR-01b Ausklammern und Nullprodukt.pdf]]"
tags: [verfahren/grundlagen]
---

# GR-01b Ausklammern und Nullprodukt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[GR-01 Gleichungen lösen]] · A4-Blatt: [[GR-01b Ausklammern und Nullprodukt.pdf|PDF]]

**braucht:** [[GR-01a pq-Formel]]

![[graph-ausklammern.svg|300]]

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

## 1 · Ausklammern und Nullprodukt

**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 27]]) |
| --- | --- | --- |
| 1 | Gemeinsamen Faktor ausklammern | $2x^3+5{,}6x^2+3{,}92x=x(2x^2+5{,}6x+3{,}92)$ |
| 2 | Erster Faktor $=0$ | $x=0$ |
| 3 | Klammer: durch 2, $pq$-Formel | $x^2+2{,}8x+1{,}96=0$, $D=1{,}96-1{,}96=0$ |
| 4 | Lösung | $x=-1{,}4$ (doppelt) |
| 5 | **Probe** | $x^2+2{,}8x+1{,}96=(x+1{,}4)^2$ ✓ |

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
![[GR-01b Ausklammern und Nullprodukt.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Aufgaben#Seite 27\|Aufgaben S. 27]] | [[Aufgaben.pdf#page=27\|Seite 27 ansehen]] |
| [[Merkteil#Seite 50\|Merkteil S. 50]] | [[Merkteil.pdf#page=50\|Seite 50 ansehen]] |
| [[Merkteil#Seite 51\|Merkteil S. 51]] | [[Merkteil.pdf#page=51\|Seite 51 ansehen]] |
| [[Merkteil#Seite 52\|Merkteil S. 52]] | [[Merkteil.pdf#page=52\|Seite 52 ansehen]] |
| [[Merkteil#Seite 54\|Merkteil S. 54]] | [[Merkteil.pdf#page=54\|Seite 54 ansehen]] |
<!-- quellen:end -->
