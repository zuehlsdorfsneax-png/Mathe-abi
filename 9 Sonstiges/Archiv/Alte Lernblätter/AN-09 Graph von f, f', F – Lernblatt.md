---
typ: lernblatt
id: AN-09
thema: "[[AN-09 Graph von f, f', F]]"
quellen:
  - "[[Merkteil#Seite 16]]"
  - "[[Merkteil#Seite 26]]"
  - "[[Aufgaben#Seite 6]]"
  - "[[Aufgaben#Seite 8]]"
stand: 2026-12-10
---

# AN-09 Graph von f, f', F – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-09 Graph von f, f', F]] · Übung: [[AN-09 Graph von f, f', F – Übung]] · Karten: [[AN-09 Graph von f, f', F – Karteikarten]]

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

## 2 · Vom Graphen von $f'$ zurück zu $f$

**anwenden →** Übersetzungstabelle von rechts nach links.
**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 6]]): $f'(x)=(x+3)e^x$ |
| --- | --- | --- |
| 1 | Nullstellen von $f'$ | $x=-3$ |
| 2 | Vorzeichenwechsel? | links $-$, rechts $+$ → **Tiefpunkt** von $f$ bei $x=-3$ |
| 3 | Extrema von $f'$ → Wendestellen von $f$ | $f''=(x+4)e^x=0$ → Wendestelle $x=-4$ |
| 4 | Aussage | $f$ fällt für $x<-3$, steigt für $x>-3$ |
| 5 | **Probe** | $f(x)=(x+2)e^x$ hat $T(-3\vert-e^{-3})$ ✓ |

## 3 · Stammfunktion $F$ aus dem Graphen von $f$

**anwenden →** dieselbe Tabelle: $f$ spielt jetzt die Rolle von $F'$.
**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 8]]): $f_k(x)=-kx(x-8)$, $k>0$ |
| --- | --- | --- |
| 1 | Wo ist $f>0$? → $F$ steigt | $0<x<8$ |
| 2 | Nullstelle von $f$ mit $+\to-$ → Hochpunkt von $F$ | bei $x=8$ |
| 3 | Extremum von $f$ → Wendestelle von $F$ | $x=4$ |
| 4 | Monotonie von $F$ auf $[1;3]$ | $f>0$ → $F$ streng monoton steigend |
| 5 | **Probe** | $F(x)=-k\left(\frac{x^3}{3}-4x^2\right)$, $F'=f$ ✓ |

```mermaid
flowchart LR
  F["F"] -->|"ableiten"| f["f"]
  f -->|"ableiten"| fs["f'"]
  f -.->|"Extremum von f = Wendepunkt von F"| F
  fs -.->|"Nullstelle mit VZW = Extremum von f"| f
```

> [!warning] Sonderfälle
> - Nullstelle von $f'$ **ohne** Vorzeichenwechsel → Sattelpunkt, kein Extremum.
> - Den $y$-Wert von $f$ kann man aus $f'$ **nicht** ablesen: $f$ ist nur bis auf Verschiebung nach oben/unten bestimmt.
> - $f'$ kann negativ sein, obwohl $f$ positiv ist (und umgekehrt).

## Bild dazu
$f(x)=x^3-3x$ (blau) und $f'(x)=3x^2-3$ (rot): Nullstellen von $f'$ unter den Extrempunkten, Tiefpunkt von $f'$ unter dem Wendepunkt.

```desmos-graph
left=-2.5; right=2.5; top=4; bottom=-4;
---
y=x^3-3x|blue
y=3x^2-3|red
x=-1|black|dashed
x=1|black|dashed
(0,0)|blue
(0,-3)|red
```

## Typische Fehler

> [!warning] Fehler
> ❌ „$f'$ hat Hochpunkt → $f$ hat Hochpunkt“
> ✅ Extremum von $f'$ → **Wendepunkt** von $f$
>
> ❌ „$f$ ist negativ → $f'$ ist negativ“
> ✅ Das Vorzeichen von $f'$ sagt nur, ob $f$ steigt oder fällt
>
> ❌ Jede Nullstelle von $f'$ als Extremum
> ✅ Vorzeichenwechsel prüfen

## Selbsttest

> [!question]- $f'$ hat bei $x=2$ eine Nullstelle mit Wechsel von $+$ nach $-$. Was hat $f$ dort?
> Einen Hochpunkt.

> [!question]- $f$ hat bei $x=1$ einen Tiefpunkt. Was hat eine Stammfunktion $F$ dort?
> Einen Wendepunkt.

> [!question]- $f>0$ auf $[1;3]$. Was gilt für $F$?
> $F$ ist dort streng monoton steigend.

## Bezug zu anderen Themen
- [[AN-07 Kurvendiskussion]]: Extrem- und Wendepunkte rechnerisch.
- [[AN-12 Stammfunktionen und Hauptsatz]]: $F'=f$.
- [[AN-06 Ableitungsregeln]]: $f'$ ausrechnen zur Probe.

## Quelle
- Aufzeichnungen: [[Merkteil#Seite 16]], [[Merkteil#Seite 26]], [[Aufgaben#Seite 6]], [[Aufgaben#Seite 8]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
