---
typ: lernblatt
id: ST-02
thema: "[[ST-02 Baumdiagramme und Pfadregeln]]"
quellen:
  - "[[Merkteil#Seite 36]]"
  - "[[Merkteil#Seite 37]]"
stand: 2026-12-10
---

# ST-02 Baumdiagramme und Pfadregeln – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[ST-02 Baumdiagramme und Pfadregeln]] · Übung: [[ST-02 Baumdiagramme und Pfadregeln – Übung]] · Karten: [[ST-02 Baumdiagramme und Pfadregeln – Karteikarten]]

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

## 1 · Baumdiagramm aufstellen und auswerten

**anwenden →** Pfadregeln.
**brauchen →** Stufen und Ausgänge pro Stufe; mit oder ohne Zurücklegen.
**machen ↓**

| # | Schritt | Beispiel *(Ergänzung)*: Urne mit 3 roten, 2 blauen Kugeln, 2× ohne Zurücklegen |
| --- | --- | --- |
| 1 | Stufen zeichnen | 1. Zug: r, b; 2. Zug: r, b |
| 2 | Äste beschriften | 1. Zug: $\frac35$, $\frac25$; nach r: $\frac24$, $\frac24$; nach b: $\frac34$, $\frac14$ |
| 3 | Gesuchte Pfade markieren | „gleiche Farbe“: rr, bb |
| 4 | 1. Pfadregel | $P(rr)=\frac35\cdot\frac24=\frac3{10}$, $P(bb)=\frac25\cdot\frac14=\frac1{10}$ |
| 5 | 2. Pfadregel | $P(\text{gleiche Farbe})=\frac3{10}+\frac1{10}=\frac25$ |
| 6 | **Probe:** alle Pfade zusammen $=1$ | $\frac3{10}+\frac3{10}+\frac3{10}+\frac1{10}=1$ ✓ |

## 2 · Verkürztes Baumdiagramm

**anwenden →** nur die interessanten Ausgänge (z. B. „6“ / „keine 6“).
**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 37]]) |
| --- | --- | --- |
| 1 | Zwei Ausgänge pro Stufe | $6$: $\frac16$; keine 6: $\frac56$ |
| 2 | Pfade für „mindestens eine 6“ | $(6,\bar6)$, $(\bar6,6)$, $(6,6)$ |
| 3 | Summe | $\frac16\cdot\frac56+\frac56\cdot\frac16+\frac16\cdot\frac16=\frac{11}{36}$ |
| 4 | **Probe** mit Gegenereignis | $1-\frac56\cdot\frac56=\frac{11}{36}$ ✓ |

```mermaid
flowchart LR
  A["Baum zeichnen"] --> B["Äste beschriften (Summe je Knoten = 1)"]
  B --> C["passende Pfade suchen"]
  C --> D["entlang multiplizieren"]
  D --> E["Pfade addieren"]
  E --> F["Probe: Gegenereignis"]
```

> [!warning] Sonderfälle
> - Ohne Zurücklegen: Nenner **und** Zähler der 2. Stufe hängen vom 1. Zug ab.
> - „Mindestens einmal“ bei vielen Stufen: nur den Pfad „keinmal“ rechnen, $1-P$.
> - Bei vielen gleichen Stufen: Binomialverteilung (Q4).

## Bild dazu
Baumdiagramm: 3 rote, 2 blaue Kugeln, zweimal ohne Zurücklegen.

```tikz
\begin{document}
\begin{tikzpicture}[grow=right,level distance=2.6cm,level 1/.style={sibling distance=2.8cm},level 2/.style={sibling distance=1.4cm},every node/.style={font=\small}]
\node[circle,draw] {}
  child {node[circle,draw,fill=blue!20] {b}
    child {node[circle,draw,fill=blue!20] {b} edge from parent node[midway,fill=white] {$\frac14$}}
    child {node[circle,draw,fill=red!20] {r} edge from parent node[midway,fill=white] {$\frac34$}}
    edge from parent node[midway,fill=white] {$\frac25$}}
  child {node[circle,draw,fill=red!20] {r}
    child {node[circle,draw,fill=blue!20] {b} edge from parent node[midway,fill=white] {$\frac24$}}
    child {node[circle,draw,fill=red!20] {r} edge from parent node[midway,fill=white] {$\frac24$}}
    edge from parent node[midway,fill=white] {$\frac35$}};
\end{tikzpicture}
\end{document}
```

## Typische Fehler

> [!warning] Fehler
> ❌ Entlang des Pfades addiert
> ✅ Entlang **multiplizieren**, verschiedene Pfade **addieren**
>
> ❌ Ohne Zurücklegen mit gleichen Wahrscheinlichkeiten gerechnet
> ✅ Nach jedem Zug Kugeln neu zählen
>
> ❌ Bei „mindestens eine 6“ den Pfad $(6,6)$ vergessen
> ✅ Alle passenden Pfade aufschreiben oder Gegenereignis

## Selbsttest

> [!question]- Was ist die 1. Pfadregel?
> Wahrscheinlichkeit eines Pfades = Produkt der Ast-Wahrscheinlichkeiten.

> [!question]- Urne 3 r, 2 b, zweimal **mit** Zurücklegen: $P(rr)$?
> $\frac35\cdot\frac35=\frac9{25}$

> [!question]- Dreimal würfeln, mindestens eine 6?
> $1-\left(\frac56\right)^3=\frac{91}{216}\approx0{,}42$

## Bezug zu anderen Themen
- [[ST-01 Zufallsexperimente und Ereignisse]]: Gegenereignis.
- [[ST-03 Kombinatorik und Urnenmodelle]]: Abzählen statt Baum.

## Quelle
- Aufzeichnungen: [[Merkteil#Seite 36]], [[Merkteil#Seite 37]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
