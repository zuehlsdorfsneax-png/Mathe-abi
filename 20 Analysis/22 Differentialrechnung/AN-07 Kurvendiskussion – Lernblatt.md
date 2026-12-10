---
typ: lernblatt
id: AN-07
thema: "[[AN-07 Kurvendiskussion]]"
quellen:
  - "[[Merkteil#Seite 17]]"
  - "[[Merkteil#Seite 24]]"
  - "[[Aufgaben#Seite 6]]"
  - "[[Aufgaben#Seite 17]]"
  - "[[Aufgaben#Seite 19]]"
  - "[[Aufgaben#Seite 20]]"
  - "[[Aufgaben#Seite 30]]"
stand: 2026-12-10
---

# AN-07 Kurvendiskussion – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-07 Kurvendiskussion]] · Übung: [[AN-07 Kurvendiskussion – Übung]] · Karten: [[AN-07 Kurvendiskussion – Karteikarten]]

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

## 2 · Wendepunkte

**anwenden →** $f''(x)=0$, $f^{\prime\prime\prime}$ prüfen.
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | $f''(x)=0$ | $6x-4=0$ → $x=\frac23$ |
| 2 | $f^{\prime\prime\prime}\neq0$? | $f^{\prime\prime\prime}(x)=6\neq0$ ✓ |
| 3 | $y$-Wert in $f$ | $f\left(\frac23\right)=\frac{20}{27}$ → $W\left(\frac23\middle\vert\frac{20}{27}\right)$ |
| 4 | **Probe:** liegt zwischen $H$ und $T$ | $-0{,}22<0{,}67<1{,}55$ ✓ |

## 3 · Nullstellen und Symmetrie

**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 30]]) |
| --- | --- | --- |
| 1 | Symmetrie prüfen | $x^3-2x^2-x+2$: gerade **und** ungerade Exponenten → keine einfache Symmetrie |
| 2 | Nullstelle raten (Teiler des Absolutglieds) | $f(1)=1-2-1+2=0$ ✓ |
| 3 | Polynomdivision | $(x^3-2x^2-x+2):(x-1)=x^2-x-2$ |
| 4 | Rest mit $pq$-Formel | $x=-1$, $x=2$ |
| 5 | **Probe:** Linearfaktoren ausmultiplizieren | $(x-1)(x+1)(x-2)=x^3-2x^2-x+2$ ✓ |

```mermaid
flowchart TD
  A["f, f', f'' bilden"] --> B["Symmetrie, Sy, Nullstellen"]
  B --> C["f' = 0 → Kandidaten"]
  C --> D{"f'' an der Stelle"}
  D -->|"< 0"| H["Hochpunkt"]
  D -->|"> 0"| T["Tiefpunkt"]
  D -->|"= 0"| V["Vorzeichenwechsel von f' prüfen"]
  A --> W["f'' = 0 und f′′′ ≠ 0 → Wendepunkt"]
  H --> Y["y-Wert immer in f"]
  T --> Y
  W --> Y
```

> [!warning] Sonderfälle
> - $f''(x_0)=0$ bei $f'(x_0)=0$: keine Aussage, **Vorzeichenwechsel** von $f'$ prüfen (Sattelpunkt möglich, z. B. $x^3$ bei $0$) *(Ergänzung)*.
> - $f(x)=4x^2e^{-x}$: $f'(x)=(8x-4x^2)e^{-x}$ → nur die Klammer $=0$ setzen ([[Aufgaben#Seite 17]]).
> - Wendepunkt mit $f'=0$ heißt **Sattelpunkt**.

## Bild dazu
$f(x)=x^3-2x^2-x+2$ (blau) mit $f'$ (rot): Nullstellen von $f'$ liegen unter $H$ und $T$, der Tiefpunkt von $f'$ unter $W$.

```desmos-graph
left=-2; right=3; top=4; bottom=-3;
---
y=x^3-2x^2-x+2|blue
y=3x^2-4x-1|red
(-0.215,2.113)|blue
(1.549,-0.631)|blue
(0.667,0.741)|black
x=-0.215|black|dashed
x=1.549|black|dashed
```

## Typische Fehler

> [!warning] Fehler
> ❌ $f''$ falsch abgeleitet: $(-0{,}006x^2+0{,}12x)'=-0{,}012x+0{,}24$ ([[Aufgaben#Seite 19]])
> ✅ $-0{,}012x+0{,}12$ (die $0{,}12$ bleibt, nichts verdoppeln)
>
> ❌ Wendepunkt: „2. Ableitung $>0$“ ([[Merkteil#Seite 17]])
> ✅ $f''(x)=0$ und $f^{\prime\prime\prime}(x)\neq0$
>
> ❌ $y$-Wert in $f'$ eingesetzt
> ✅ Immer in $f$

## Selbsttest

> [!question]- $f'(2)=0$, $f''(2)=-3$. Was liegt bei $x=2$ vor?
> Ein Hochpunkt.

> [!question]- Ist $f(x)=x^4-4x^2$ symmetrisch?
> Ja, nur gerade Exponenten → achsensymmetrisch zur $y$-Achse.

> [!question]- Warum reicht bei $(8x-4x^2)e^{-x}=0$ die Klammer?
> $e^{-x}$ ist nie $0$.

## Bezug zu anderen Themen
- [[AN-06 Ableitungsregeln]]: $f'$, $f''$.
- [[AN-09 Graph von f, f', F]]: Zusammenhang der Graphen.
- [[AN-10 Tangenten, Normalen, Schnittwinkel]]: Steigung in einem Punkt.
- [[GR-01 Gleichungen und Polynomdivision]]: Nullstellen.

## Quelle
- Aufzeichnungen: [[Merkteil#Seite 17]], [[Merkteil#Seite 24]], [[Aufgaben#Seite 6]], [[Aufgaben#Seite 17]], [[Aufgaben#Seite 19]], [[Aufgaben#Seite 20]], [[Aufgaben#Seite 30]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
