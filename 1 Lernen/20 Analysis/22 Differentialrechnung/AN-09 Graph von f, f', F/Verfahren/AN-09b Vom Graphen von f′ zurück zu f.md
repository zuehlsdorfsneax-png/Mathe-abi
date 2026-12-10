---
typ: verfahren
id: AN-09b
titel: "Vom Graphen von f′ zurück zu f"
aliases: [AN-09b]
thema: "[[AN-09 Graph von f, f', F]]"
braucht: ["[[AN-09a Vom Graphen von f zum Graphen von f′]]"]
pdf: "[[AN-09b Vom Graphen von f′ zurück zu f.pdf]]"
tags: [verfahren/analysis]
---

# AN-09b Vom Graphen von f′ zurück zu f

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-09 Graph von f, f', F]] · A4-Blatt: [[AN-09b Vom Graphen von f′ zurück zu f.pdf|PDF]]

**braucht:** [[AN-09a Vom Graphen von f zum Graphen von f′]]

![[graph-f-fstrich.svg|300]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | $f'$ = Steigung von $f$ | $f$ steigt | $f'>0$ | Graph von $f'$ über der $x$-Achse |
> | $f$ = Steigung von $F$ | $F$ ist Stammfunktion: $F'=f$ | dieselben Regeln eine Ebene höher | |
> | Waagerechte Tangente | $f'(x_0)=0$ | Hoch-/Tief-/Sattelpunkt von $f$ | Nullstelle von $f'$ ([[Merkteil#Seite 26]]) |
> | Steilste Stelle | Wendepunkt von $f$ | Extremum von $f'$ | |

> [!important] Übersetzungstabelle (gilt für $f\to f'$ **und** $F\to f$)
> | Graph von $f$ | Graph von $f'$ |
> | --- | --- |
> | steigt | liegt **über** der $x$-Achse |
> | fällt | liegt **unter** der $x$-Achse |
> | Hochpunkt | Nullstelle mit Vorzeichenwechsel $+\to-$ |
> | Tiefpunkt | Nullstelle mit Vorzeichenwechsel $-\to+$ |
> | Wendepunkt | Extrempunkt |
> | Sattelpunkt | Nullstelle **ohne** Vorzeichenwechsel (Berührpunkt) |
> | Linkskurve | $f'$ steigt |
> | Rechtskurve | $f'$ fällt |

## 1 · Vom Graphen von $f'$ zurück zu $f$

**anwenden →** Übersetzungstabelle von rechts nach links.
**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 6]]): $f'(x)=(x+3)e^x$ |
| --- | --- | --- |
| 1 | Nullstellen von $f'$ | $x=-3$ |
| 2 | Vorzeichenwechsel? | links $-$, rechts $+$ → **Tiefpunkt** von $f$ bei $x=-3$ |
| 3 | Extrema von $f'$ → Wendestellen von $f$ | $f''=(x+4)e^x=0$ → Wendestelle $x=-4$ |
| 4 | Aussage | $f$ fällt für $x<-3$, steigt für $x>-3$ |
| 5 | **Probe** | $f(x)=(x+2)e^x$ hat $T(-3\vert-e^{-3})$ ✓ |

> [!warning] Sonderfälle
> - Nullstelle von $f'$ **ohne** Vorzeichenwechsel → Sattelpunkt, kein Extremum.
> - Den $y$-Wert von $f$ kann man aus $f'$ **nicht** ablesen: $f$ ist nur bis auf Verschiebung nach oben/unten bestimmt.
> - $f'$ kann negativ sein, obwohl $f$ positiv ist (und umgekehrt).

> [!warning] Aufpassen
> ❌ „$f'$ hat Hochpunkt → $f$ hat Hochpunkt“
> ✅ Extremum von $f'$ → **Wendepunkt** von $f$
>
> ❌ „$f$ ist negativ → $f'$ ist negativ“
> ✅ Das Vorzeichen von $f'$ sagt nur, ob $f$ steigt oder fällt
>
> ❌ Jede Nullstelle von $f'$ als Extremum
> ✅ Vorzeichenwechsel prüfen

## A4-Blatt
![[AN-09b Vom Graphen von f′ zurück zu f.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Aufgaben#Seite 6\|Aufgaben S. 6]] | [[Aufgaben.pdf#page=6\|Seite 6 ansehen]] |
| [[Merkteil#Seite 26\|Merkteil S. 26]] | [[Merkteil.pdf#page=26\|Seite 26 ansehen]] |
<!-- quellen:end -->
