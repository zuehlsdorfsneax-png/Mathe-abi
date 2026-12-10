---
typ: verfahren
id: AN-07c
titel: "Nullstellen und Symmetrie"
aliases: [AN-07c]
thema: "[[AN-07 Kurvendiskussion]]"
braucht: ["[[GR-01a pq-Formel]]"]
pdf: "[[AN-07c Nullstellen und Symmetrie.pdf]]"
tags: [verfahren/analysis]
---

# AN-07c Nullstellen und Symmetrie

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-07 Kurvendiskussion]] · A4-Blatt: [[AN-07c Nullstellen und Symmetrie.pdf|PDF]]

**braucht:** [[GR-01a pq-Formel]]

![[graph-nullstellen.svg|300]]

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

## 1 · Nullstellen und Symmetrie

**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 30]]) |
| --- | --- | --- |
| 1 | Symmetrie prüfen | $x^3-2x^2-x+2$: gerade **und** ungerade Exponenten → keine einfache Symmetrie |
| 2 | Nullstelle raten (Teiler des Absolutglieds) | $f(1)=1-2-1+2=0$ ✓ |
| 3 | Polynomdivision | $(x^3-2x^2-x+2):(x-1)=x^2-x-2$ |
| 4 | Rest mit $pq$-Formel | $x=-1$, $x=2$ |
| 5 | **Probe:** Linearfaktoren ausmultiplizieren | $(x-1)(x+1)(x-2)=x^3-2x^2-x+2$ ✓ |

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
- [[AN-13a Fläche zwischen Graph und x-Achse]]
- [[AN-17c Steckbrief mit Symmetrie]]

## Siehe auch
- [[GR-01b Ausklammern und Nullprodukt]]
- [[GR-01c Polynomdivision]]

## A4-Blatt
![[AN-07c Nullstellen und Symmetrie.pdf]]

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
