---
typ: verfahren
id: AN-09c
titel: "Stammfunktion F aus dem Graphen von f"
aliases: [AN-09c]
thema: "[[AN-09 Graph von f, f', F]]"
braucht: ["[[AN-09a Vom Graphen von f zum Graphen von f′]]", "[[AN-12a Bestimmtes Integral mit dem Hauptsatz]]"]
pdf: "[[AN-09c Stammfunktion F aus dem Graphen von f.pdf]]"
tags: [verfahren/analysis]
---

# AN-09c Stammfunktion F aus dem Graphen von f

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-09 Graph von f, f', F]] · A4-Blatt: [[AN-09c Stammfunktion F aus dem Graphen von f.pdf|PDF]]

**braucht:** [[AN-09a Vom Graphen von f zum Graphen von f′]] · [[AN-12a Bestimmtes Integral mit dem Hauptsatz]]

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

## 1 · Stammfunktion $F$ aus dem Graphen von $f$

**anwenden →** dieselbe Tabelle: $f$ spielt jetzt die Rolle von $F'$.
**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 8]]): $f_k(x)=-kx(x-8)$, $k>0$ |
| --- | --- | --- |
| 1 | Wo ist $f>0$? → $F$ steigt | $0<x<8$ |
| 2 | Nullstelle von $f$ mit $+\to-$ → Hochpunkt von $F$ | bei $x=8$ |
| 3 | Extremum von $f$ → Wendestelle von $F$ | $x=4$ |
| 4 | Monotonie von $F$ auf $[1;3]$ | $f>0$ → $F$ streng monoton steigend |
| 5 | **Probe** | $F(x)=-k\left(\frac{x^3}{3}-4x^2\right)$, $F'=f$ ✓ |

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
![[AN-09c Stammfunktion F aus dem Graphen von f.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Aufgaben#Seite 8\|Aufgaben S. 8]] | [[Aufgaben.pdf#page=8\|Seite 8 ansehen]] |
| [[Merkteil#Seite 26\|Merkteil S. 26]] | [[Merkteil.pdf#page=26\|Seite 26 ansehen]] |
<!-- quellen:end -->
