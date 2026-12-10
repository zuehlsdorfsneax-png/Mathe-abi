---
typ: lernblatt
id: XX-00
thema: "[[XX-00 Thema]]"
quellen: []
stand: {{date}}
---

# {{title}}

Zum Thema: [[XX-00 Thema]] · Übung: [[XX-00 Thema – Übung]] · Karteikarten: [[XX-00 Thema – Karteikarten]]

> [!abstract] Kernidee
> 2–3 Sätze: Worum geht es, wofür braucht man es?

## Auf einen Blick
Ablauf oder Zusammenhang als Diagramm (Mermaid), z. B. Lösungsschritte oder Entscheidungsweg:

```mermaid
flowchart LR
  A[Gegeben] --> B{Was ist gesucht?}
  B -->|Fall 1| C[Schritt]
  B -->|Fall 2| D[Schritt]
```

## Definitionen, Regeln, Formeln

> [!important] Regel / Formel
> $$ \text{Formel} $$
> In Worten: wann sie gilt und was die Variablen bedeuten.

> [!tip] Merke
> Eselsbrücke oder Kurzform.

## Bild dazu
Funktionsgraph mit Desmos (2D, Analysis):

```desmos-graph
left=-5; right=5; top=5; bottom=-5;
---
y=x^2|blue
y=2x-1|red|dashed
(1,1)|black
```

Geometrische Skizze mit TikZ (Vektoren, 3D, Baumdiagramme):

```tikz
\begin{document}
\begin{tikzpicture}[scale=1.2]
  \draw[->] (0,0) -- (3,0) node[right] {$x$};
  \draw[->] (0,0) -- (0,2.5) node[above] {$y$};
  \draw[->, thick, blue] (0,0) -- (2,1.5) node[above right] {$\vec{a}$};
\end{tikzpicture}
\end{document}
```

## Beispiele

> [!example] Beispiel 1
> **Aufgabe:** 
>
> **Lösung:**
> 1. 
> 2. 
>
> **Ergebnis:** 

> [!example] Beispiel 2
> **Aufgabe:** 
>
> **Lösung:**
> 1. 

## Typische Fehler

> [!warning] Fehler 1
> ❌ falsch: 
> ✅ richtig: 

## Selbsttest

> [!question]- Kurzfrage 1 (zum Aufklappen)
> Antwort

## Bezug zu anderen Themen
- [[XX-00 Thema]]: 

## Quelle
- Aufzeichnungen: [[Transkript#Seite 1]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
