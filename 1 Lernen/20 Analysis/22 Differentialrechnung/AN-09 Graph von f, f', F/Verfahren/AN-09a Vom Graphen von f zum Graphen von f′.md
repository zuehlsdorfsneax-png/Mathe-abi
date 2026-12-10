---
typ: verfahren
id: AN-09a
titel: "Vom Graphen von f zum Graphen von f′"
aliases: [AN-09a]
thema: "[[AN-09 Graph von f, f', F]]"
braucht: ["[[AN-07a Extrempunkte]]"]
pdf: "[[AN-09a Vom Graphen von f zum Graphen von f′.pdf]]"
tags: [verfahren/analysis]
---

# AN-09a Vom Graphen von f zum Graphen von f′

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-09 Graph von f, f', F]] · A4-Blatt: [[AN-09a Vom Graphen von f zum Graphen von f′.pdf|PDF]]

**braucht:** [[AN-07a Extrempunkte]]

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

## 1 · Vom Graphen von $f$ zum Graphen von $f'$

**anwenden →** Übersetzungstabelle von links nach rechts.
**brauchen →** Extrem- und Wendestellen von $f$ ablesen.
**machen ↓**

| # | Schritt | Beispiel: $f(x)=x^3-3x$ |
| --- | --- | --- |
| 1 | Extremstellen von $f$ → Nullstellen von $f'$ | $H$ bei $x=-1$, $T$ bei $x=1$ → $f'(\pm1)=0$ |
| 2 | Steigt/fällt → über/unter der Achse | $f$ fällt auf $(-1;1)$ → $f'<0$ dort |
| 3 | Wendestelle von $f$ → Extremum von $f'$ | $W$ bei $x=0$ → Tiefpunkt von $f'$ bei $x=0$ |
| 4 | Skizzieren | Parabel nach oben, Nullstellen $\pm1$, Scheitel bei $x=0$ |
| 5 | **Probe** mit Ableitung | $f'(x)=3x^2-3$ ✓ |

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

## Weiter mit
- [[AN-09b Vom Graphen von f′ zurück zu f]]
- [[AN-09c Stammfunktion F aus dem Graphen von f]]

## A4-Blatt
![[AN-09a Vom Graphen von f zum Graphen von f′.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Merkteil#Seite 26\|Merkteil S. 26]] | [[Merkteil.pdf#page=26\|Seite 26 ansehen]] |
<!-- quellen:end -->
