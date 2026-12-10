---
typ: verfahren
id: AN-07b
titel: "Wendepunkte"
aliases: [AN-07b]
thema: "[[AN-07 Kurvendiskussion]]"
braucht: ["[[AN-07a Extrempunkte]]"]
pdf: "[[AN-07b Wendepunkte.pdf]]"
tags: [verfahren/analysis]
---

# AN-07b Wendepunkte

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-07 Kurvendiskussion]] · A4-Blatt: [[AN-07b Wendepunkte.pdf|PDF]]

**braucht:** [[AN-07a Extrempunkte]]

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

## 1 · Wendepunkte

**anwenden →** $f''(x)=0$, $f^{\prime\prime\prime}$ prüfen.
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | $f''(x)=0$ | $6x-4=0$ → $x=\frac23$ |
| 2 | $f^{\prime\prime\prime}\neq0$? | $f^{\prime\prime\prime}(x)=6\neq0$ ✓ |
| 3 | $y$-Wert in $f$ | $f\left(\frac23\right)=\frac{20}{27}$ → $W\left(\frac23\middle\vert\frac{20}{27}\right)$ |
| 4 | **Probe:** liegt zwischen $H$ und $T$ | $-0{,}22<0{,}67<1{,}55$ ✓ |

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
- [[AN-08a Ortskurve der Wendepunkte]]
- [[AN-19b Stärkste Änderung]]

## A4-Blatt
![[AN-07b Wendepunkte.pdf]]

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
