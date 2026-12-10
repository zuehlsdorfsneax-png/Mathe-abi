---
typ: verfahren
id: ST-02
titel: "Verkürztes Baumdiagramm"
aliases: [ST-02]
thema: "[[ST-02 Baumdiagramme und Pfadregeln]]"
braucht: []
pdf: "[[ST-02 Verkürztes Baumdiagramm.pdf]]"
tags: [verfahren/stochastik]
---

# ST-02 Verkürztes Baumdiagramm

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[ST-02 Baumdiagramme und Pfadregeln]] · A4-Blatt: [[ST-02 Verkürztes Baumdiagramm.pdf|PDF]]

![[graph-baum-sechs.svg|300]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Teile des Baums | Wurzel, Teilast, Knoten, Pfad, Blatt | ([[Merkteil#Seite 36]]) | |
> | An jedem Knoten | Summe der Äste $=1$ | Kontrolle | |
> | Mit Zurücklegen | Wahrscheinlichkeiten bleiben gleich | | $\frac35$, $\frac35$ |
> | Ohne Zurücklegen | Anzahl im Nenner sinkt | | $\frac35$, dann $\frac24$ |
> | Gegenereignis | $1-P$ | „mindestens“ | ([[ST-01 Zufallsexperimente und Ereignisse]]) |

> [!important] Pfadregeln ([[Merkteil#Seite 36]])
> **1. Pfadregel (Produktregel):** Wahrscheinlichkeit eines Pfades = **Produkt** der Wahrscheinlichkeiten entlang des Pfades. $P(6,6)=\frac16\cdot\frac16=\frac1{36}$
> **2. Pfadregel (Summenregel):** Wahrscheinlichkeit eines Ereignisses = **Summe** der Wahrscheinlichkeiten seiner Pfade.

## 1 · Verkürztes Baumdiagramm

**anwenden →** nur die interessanten Ausgänge (z. B. „6“ / „keine 6“).
**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 37]]) |
| --- | --- | --- |
| 1 | Zwei Ausgänge pro Stufe | $6$: $\frac16$; keine 6: $\frac56$ |
| 2 | Pfade für „mindestens eine 6“ | $(6,\bar6)$, $(\bar6,6)$, $(6,6)$ |
| 3 | Summe | $\frac16\cdot\frac56+\frac56\cdot\frac16+\frac16\cdot\frac16=\frac{11}{36}$ |
| 4 | **Probe** mit Gegenereignis | $1-\frac56\cdot\frac56=\frac{11}{36}$ ✓ |

> [!warning] Sonderfälle
> - Ohne Zurücklegen: Nenner **und** Zähler der 2. Stufe hängen vom 1. Zug ab.
> - „Mindestens einmal“ bei vielen Stufen: nur den Pfad „keinmal“ rechnen, $1-P$.
> - Bei vielen gleichen Stufen: Binomialverteilung (Q4).

> [!warning] Aufpassen
> ❌ Entlang des Pfades addiert
> ✅ Entlang **multiplizieren**, verschiedene Pfade **addieren**
>
> ❌ Ohne Zurücklegen mit gleichen Wahrscheinlichkeiten gerechnet
> ✅ Nach jedem Zug Kugeln neu zählen
>
> ❌ Bei „mindestens eine 6“ den Pfad $(6,6)$ vergessen
> ✅ Alle passenden Pfade aufschreiben oder Gegenereignis

## Weiter mit
- [[ST-01 Gegenereignis nutzen]]

## A4-Blatt
![[ST-02 Verkürztes Baumdiagramm.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Merkteil#Seite 36\|Merkteil S. 36]] | [[Merkteil.pdf#page=36\|Seite 36 ansehen]] |
| [[Merkteil#Seite 37\|Merkteil S. 37]] | [[Merkteil.pdf#page=37\|Seite 37 ansehen]] |
<!-- quellen:end -->
