---
typ: lernblatt
id: ST-01
thema: "[[ST-01 Zufallsexperimente und Ereignisse]]"
quellen:
  - "[[Merkteil#Seite 36]]"
  - "[[Merkteil#Seite 37]]"
stand: 2026-12-10
---

# ST-01 Zufallsexperimente und Ereignisse – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[ST-01 Zufallsexperimente und Ereignisse]] · Übung: [[ST-01 Zufallsexperimente und Ereignisse – Übung]] · Karten: [[ST-01 Zufallsexperimente und Ereignisse – Karteikarten]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Ergebnismenge $\Omega$ | alle möglichen Ergebnisse | Würfel: $\{1,2,3,4,5,6\}$ | $\vert\Omega\vert=6$ |
> | Ereignis | Teilmenge von $\Omega$ | „gerade Zahl“ $=\{2,4,6\}$ | |
> | Laplace-Wahrscheinlichkeit *(Ergänzung)* | alle Ergebnisse gleich wahrscheinlich | $P(E)=\frac{\text{günstige}}{\text{mögliche}}$ | $P(\text{gerade})=\frac36=\frac12$ |
> | Gegenereignis | $\bar E$: $E$ tritt **nicht** ein | $P(\bar E)=1-P(E)$ | $P(\text{keine }6)=\frac56$ ([[Merkteil#Seite 37]]) |

> [!important] Grundbegriffe
> | Begriff | Bedeutung | Beispiel (zweimal Würfeln) |
> | --- | --- | --- |
> | Zufallsexperiment | Ausgang nicht vorhersagbar | zweimal würfeln |
> | Ergebnis | ein möglicher Ausgang | $(6,6)$ |
> | Ergebnismenge $\Omega$ | alle Ergebnisse | $36$ Paare |
> | Ereignis $E$ | Menge von Ergebnissen | „mindestens eine 6“ |
> | Gegenereignis $\bar E$ | alle anderen Ergebnisse | „keine 6“ |
> | $P(\Omega)=1$, $P(\emptyset)=0$ | sicheres / unmögliches Ereignis | |

## 1 · Wahrscheinlichkeit durch Abzählen *(Ergänzung)*

**anwenden →** $P(E)=\frac{\vert E\vert}{\vert\Omega\vert}$ (Laplace).
**brauchen →** gleich wahrscheinliche Ergebnisse.
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | $\Omega$ und $\vert\Omega\vert$ | zweimal würfeln: $\vert\Omega\vert=6\cdot6=36$ |
| 2 | Ereignis als Menge | Augensumme 7: $\{(1,6),(2,5),(3,4),(4,3),(5,2),(6,1)\}$ |
| 3 | Abzählen | $\vert E\vert=6$ |
| 4 | Teilen | $P(E)=\frac{6}{36}=\frac16$ |
| 5 | **Probe:** $0\le P\le1$ | ✓ |

## 2 · Gegenereignis nutzen

**anwenden →** $P(E)=1-P(\bar E)$, wenn $\bar E$ leichter ist („mindestens eins“).
**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 37]]) |
| --- | --- | --- |
| 1 | Ereignis | $E$: „mindestens eine 6“ bei zweimal Würfeln |
| 2 | Gegenereignis | $\bar E$: „keine 6“ |
| 3 | $P(\bar E)$ | $\frac56\cdot\frac56=\frac{25}{36}$ |
| 4 | $P(E)=1-P(\bar E)$ | $\frac{11}{36}\approx0{,}31$ |
| 5 | **Probe:** direkt über Pfade | $\frac56\cdot\frac16+\frac16\cdot\frac16+\frac16\cdot\frac56=\frac{11}{36}$ ✓ |

```mermaid
flowchart LR
  A{"Ereignis enthält 'mindestens'?"} -->|"ja"| B["Gegenereignis: 'keins' → 1 − P"]
  A -->|"nein"| C{"gleich wahrscheinlich?"}
  C -->|"ja"| D["günstige / mögliche"]
  C -->|"nein"| E["Baumdiagramm, Pfadregeln"]
```

> [!warning] Sonderfälle
> - Gegenereignis von „mindestens eine 6“ ist „**keine** 6“, nicht „genau eine 6“.
> - Laplace nur bei gleich wahrscheinlichen Ergebnissen (Augensumme 2 und 7 sind **nicht** gleich wahrscheinlich).
> - Und/oder *(Ergänzung)*: $P(A\cup B)=P(A)+P(B)-P(A\cap B)$.

## Bild dazu
Alle 36 Ergebnisse beim zweimaligen Würfeln; grün: Augensumme 7, rot umrandet: mindestens eine 6.

```tikz
\begin{document}
\begin{tikzpicture}[scale=0.6]
\foreach \i in {1,...,6} { \foreach \j in {1,...,6} {
  \pgfmathtruncatemacro{\s}{\i+\j}
  \ifnum\s=7 \fill[green!30] (\i-0.5,\j-0.5) rectangle (\i+0.5,\j+0.5); \fi
  \draw[gray] (\i-0.5,\j-0.5) rectangle (\i+0.5,\j+0.5);
} }
\draw[red,very thick] (5.5,0.5) rectangle (6.5,6.5);
\draw[red,very thick] (0.5,5.5) rectangle (6.5,6.5);
\foreach \i in {1,...,6} { \node at (\i,0) {\small \i}; \node at (0,\i) {\small \i}; }
\node at (3.5,-0.8) {1. Wurf}; \node[rotate=90] at (-0.8,3.5) {2. Wurf};
\end{tikzpicture}
\end{document}
```

## Typische Fehler

> [!warning] Fehler
> ❌ „mindestens eine 6“ $=\frac16+\frac16=\frac26$
> ✅ $1-\left(\frac56\right)^2=\frac{11}{36}$
>
> ❌ Augensummen 2 bis 12 als gleich wahrscheinlich gezählt ($P=\frac1{11}$)
> ✅ Mit den 36 Paaren zählen
>
> ❌ Gegenereignis falsch gebildet
> ✅ $\bar E$ = alles, was **nicht** $E$ ist

## Selbsttest

> [!question]- $P(E)=0{,}3$. $P(\bar E)$?
> $0{,}7$

> [!question]- Wie viele Ergebnisse hat dreimaliges Münzwerfen?
> $2^3=8$

> [!question]- Gegenereignis von „höchstens eine 6“?
> „mindestens zwei 6en“

## Bezug zu anderen Themen
- [[ST-02 Baumdiagramme und Pfadregeln]]: mehrstufige Experimente.
- [[ST-03 Kombinatorik und Urnenmodelle]]: große Ergebnismengen abzählen.

## Quelle
- Aufzeichnungen: [[Merkteil#Seite 36]], [[Merkteil#Seite 37]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
