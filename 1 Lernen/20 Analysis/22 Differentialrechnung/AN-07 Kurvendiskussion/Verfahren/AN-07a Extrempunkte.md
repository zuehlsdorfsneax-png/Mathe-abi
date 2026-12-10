---
typ: verfahren
id: AN-07a
titel: "Extrempunkte"
aliases: [AN-07a]
thema: "[[AN-07 Kurvendiskussion]]"
braucht: ["[[AN-06a Produktregel]]", "[[GR-01a pq-Formel]]"]
pdf: "[[AN-07a Extrempunkte.pdf]]"
tags: [verfahren/analysis]
---

# AN-07a Extrempunkte

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-07 Kurvendiskussion]] · A4-Blatt: [[AN-07a Extrempunkte.pdf|PDF]]

**braucht:** [[AN-06a Produktregel]] · [[GR-01a pq-Formel]]

![[graph-kurvendiskussion.svg|300]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | 1. Ableitung | $f'$ | = Steigung | $f'=0$ → mögliche Extrema |
> | 2. Ableitung | $f''$ | = Krümmung | $<0$ Hochpunkt, $>0$ Tiefpunkt |
> | $y$-Wert | immer in die **Originalfunktion** $f$ | nicht in $f'$! | Punkt $(x\vert f(x))$ |
> | Gleichung lösen | $3x^2-4x-1=0$ | $pq$-/Mitternachtsformel, Ausklammern, Satz vom Nullprodukt | $x$-Werte |
> | $e$-Term | $e^{\ldots}$ | ist **nie** $0$ | nur den Rest $=0$ setzen |

> [!important] Kurvendiskussion – Checkliste ([[Merkteil#Seite 24]], [[Aufgaben#Seite 30]])
> | Punkt | Bedingung |
> | --- | --- |
> | Symmetrie | $f(-x)=f(x)$: Achsensymmetrie (nur gerade Exponenten); $f(-x)=-f(x)$: Punktsymmetrie zum Ursprung (nur ungerade) |
> | $S_y$ | $f(0)$ |
> | Nullstellen | $f(x)=0$ |
> | Extrempunkte | $f'(x)=0$ **und** $f''(x)\neq0$ |
> | Wendepunkte | $f''(x)=0$ **und** $f^{\prime\prime\prime}(x)\neq0$ |
> | Verhalten im Unendlichen | $x\to\pm\infty$: höchste Potenz bzw. „$e$-Funktion gewinnt“ |

## 1 · Extrempunkte

**anwenden →** $f'(x)=0$ (notwendig), $f''$ prüfen (hinreichend).
**brauchen →** $f'$, $f''$ ([[AN-06 Ableitungsregeln]]).
**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 30]]) |
| --- | --- | --- |
| 1 | $f'$ und $f''$ bilden | $f(x)=x^3-2x^2-x+2$: $f'(x)=3x^2-4x-1$, $f''(x)=6x-4$ |
| 2 | $f'(x)=0$ lösen | $x=\frac{2\pm\sqrt7}{3}$, also $x_1\approx-0{,}22$, $x_2\approx1{,}55$ |
| 3 | In $f''$ einsetzen | $f''(x_1)\approx-5{,}29<0$ → **Hochpunkt**; $f''(x_2)\approx5{,}29>0$ → **Tiefpunkt** |
| 4 | $y$-Werte in $f$ | $H(-0{,}22\vert2{,}11)$, $T(1{,}55\vert-0{,}63)$ |
| 5 | **Probe:** Graph / Wertetabelle | $f(-1)=0<2{,}11$, $f(0)=2<2{,}11$ ✓ |

> [!warning] Sonderfälle
> - $f(x)=4x^2e^{-x}$: $f'(x)=(8x-4x^2)e^{-x}$ → nur die Klammer $=0$ setzen ([[Aufgaben#Seite 17]]).
> - Wendepunkt mit $f'=0$ heißt **Sattelpunkt**.

> [!warning] Aufpassen
> ❌ $f''$ falsch abgeleitet: $(-0{,}006x^2+0{,}12x)'=-0{,}012x+0{,}24$ ([[Aufgaben#Seite 19]])
> ✅ $-0{,}012x+0{,}12$ (die $0{,}12$ bleibt, nichts verdoppeln)
>
> ❌ Wendepunkt: „2. Ableitung $>0$“ ([[Merkteil#Seite 17]])
> ✅ $f''(x)=0$ und $f^{\prime\prime\prime}(x)\neq0$
>
> ❌ $y$-Wert in $f'$ eingesetzt
> ✅ Immer in $f$

## Weiter mit
- [[AN-03c Sinus – Nullstellen und Extrema]]
- [[AN-04a Funktionsschar untersuchen]]
- [[AN-07b Wendepunkte]]
- [[AN-08b Ortskurve der Extrempunkte]]
- [[AN-09a Vom Graphen von f zum Graphen von f′]]
- [[AN-17a Steckbrief – Funktion 3. Grades]]
- [[AN-18 Extremalproblem lösen]]
- [[AN-19a Sachaufgabe lösen]]

## A4-Blatt
![[AN-07a Extrempunkte.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Aufgaben#Seite 17\|Aufgaben S. 17]] | [[Aufgaben.pdf#page=17\|Seite 17 ansehen]] |
| [[Aufgaben#Seite 19\|Aufgaben S. 19]] | [[Aufgaben.pdf#page=19\|Seite 19 ansehen]] |
| [[Aufgaben#Seite 30\|Aufgaben S. 30]] | [[Aufgaben.pdf#page=30\|Seite 30 ansehen]] |
| [[Merkteil#Seite 17\|Merkteil S. 17]] | [[Merkteil.pdf#page=17\|Seite 17 ansehen]] |
| [[Merkteil#Seite 24\|Merkteil S. 24]] | [[Merkteil.pdf#page=24\|Seite 24 ansehen]] |
<!-- quellen:end -->
