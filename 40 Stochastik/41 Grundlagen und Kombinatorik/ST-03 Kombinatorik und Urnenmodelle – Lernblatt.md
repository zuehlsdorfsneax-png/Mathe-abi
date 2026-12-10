---
typ: lernblatt
id: ST-03
thema: "[[ST-03 Kombinatorik und Urnenmodelle]]"
quellen:
  - "[[Merkteil#Seite 34]]"
  - "[[Merkteil#Seite 35]]"
stand: 2026-12-10
---

# ST-03 Kombinatorik und Urnenmodelle – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[ST-03 Kombinatorik und Urnenmodelle]] · Übung: [[ST-03 Kombinatorik und Urnenmodelle – Übung]] · Karten: [[ST-03 Kombinatorik und Urnenmodelle – Karteikarten]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Fakultät | $n!=n\cdot(n-1)\cdots1$ | $0!=1$ | $5!=120$, $3!=6$ ([[Merkteil#Seite 35]]) |
> | Binomialkoeffizient | $\binom nk=\frac{n!}{k!(n-k)!}$ | TR: **nCr** (z. B. 5C3) | $\binom53=10$ |
> | Zwei Fragen | Mit Zurücklegen? Reihenfolge wichtig? | | Formel aus der Tabelle |
> | Wahrscheinlichkeit | $\frac{\text{günstige}}{\text{mögliche}}$ | beides mit Kombinatorik zählen | |

> [!important] Urnenmodelle: $k$ Kugeln aus $n$ ziehen ([[Merkteil#Seite 34]])
> | | Reihenfolge wichtig | Reihenfolge egal |
> | --- | --- | --- |
> | **mit** Zurücklegen | $n^k$ | $\binom{n+k-1}{k}$ |
> | **ohne** Zurücklegen | $\frac{n!}{(n-k)!}$ | $\binom nk=\frac{n!}{k!(n-k)!}$ |

## 1 · Anzahl bestimmen

**anwenden →** passendes Feld der Tabelle.
**brauchen →** $n$, $k$; zwei Ja/Nein-Fragen.
**machen ↓**

| # | Schritt | Beispiel *(Ergänzung)* |
| --- | --- | --- |
| 1 | Was wird gezogen, aus wie vielen? | 3 Läufer aus 8 aufs Podest: $n=8$, $k=3$ |
| 2 | Zurücklegen? | nein (ein Läufer nur einmal) |
| 3 | Reihenfolge? | ja (Gold, Silber, Bronze) |
| 4 | Formel | $\frac{8!}{5!}=8\cdot7\cdot6=336$ |
| 5 | **Probe:** Plausibilität | 8 für Gold, 7 für Silber, 6 für Bronze ✓ |

## 2 · Wahrscheinlichkeit mit Kombinatorik (Lotto-Modell)

**anwenden →** günstige / mögliche, beides mit $\binom nk$.
**machen ↓**

| # | Schritt | Beispiel *(Ergänzung)* |
| --- | --- | --- |
| 1 | Mögliche Ziehungen | 3 Kugeln aus 10 (4 rot, 6 weiß): $\binom{10}3=120$ |
| 2 | Günstige: aus jeder Sorte getrennt | genau 2 rot: $\binom42\cdot\binom61=6\cdot6=36$ |
| 3 | Teilen | $P=\frac{36}{120}=0{,}3$ |
| 4 | **Probe:** Summe über alle Fälle $=1$ | $\binom63+\binom41\binom62+36+\binom43=20+60+36+4=120$ ✓ |

```mermaid
flowchart TD
  A{"Zurücklegen?"} -->|"ja"| B{"Reihenfolge wichtig?"}
  A -->|"nein"| C{"Reihenfolge wichtig?"}
  B -->|"ja"| D["n^k (z. B. PIN)"]
  B -->|"nein"| E["(n+k−1 über k)"]
  C -->|"ja"| F["n! / (n−k)! (Podest)"]
  C -->|"nein"| G["(n über k) (Lotto)"]
```

> [!warning] Sonderfälle
> - Alle $n$ Objekte anordnen: $n!$ (z. B. 5 Bücher ins Regal: $120$).
> - $\binom n0=\binom nn=1$, $\binom n1=n$.
> - „Mit Zurücklegen, ohne Reihenfolge“ ist selten (Eiskugeln mit gleicher Sorte erlaubt).

## Bild dazu
Pascalsches Dreieck: Jede Zahl ist $\binom nk$ und die Summe der beiden darüber (vgl. [[Aufgaben#Seite 30]]).

```tikz
\begin{document}
\begin{tikzpicture}[x=0.8cm,y=0.7cm]
\foreach \n in {0,...,5} {
  \foreach \k in {0,...,\n} {
    \pgfmathtruncatemacro{\c}{factorial(\n)/(factorial(\k)*factorial(\n-\k))}
    \node at (\k-\n/2,-\n) {\c};
  }
  \node[left] at (-3.6,-\n) {\small $n=\n$};
}
\draw[red,thick] (0.5,-5) circle (0.35);
\node[red,right] at (1.2,-5.6) {\small $\binom{5}{3}=10$};
\end{tikzpicture}
\end{document}
```

## Typische Fehler

> [!warning] Fehler
> ❌ Lotto mit $49^6$ gerechnet
> ✅ Ohne Zurücklegen, ohne Reihenfolge: $\binom{49}6$
>
> ❌ $\binom53=\frac{5!}{3!}$
> ✅ $\frac{5!}{3!\cdot2!}=10$
>
> ❌ Reihenfolge-Frage falsch beantwortet
> ✅ Ändert Vertauschen das Ergebnis? Ja → Reihenfolge wichtig

## Selbsttest

> [!question]- Wie viele vierstellige PINs (0–9) gibt es?
> $10^4=10\,000$

> [!question]- $\binom{49}{6}$?
> $13\,983\,816$

> [!question]- Wie viele Möglichkeiten, 5 Personen in eine Reihe zu stellen?
> $5!=120$

## Bezug zu anderen Themen
- [[ST-01 Zufallsexperimente und Ereignisse]]: Laplace-Wahrscheinlichkeit.
- [[ST-02 Baumdiagramme und Pfadregeln]]: Alternative bei wenigen Stufen.
- Binomialverteilung (Q4): $\binom nk$ als Anzahl der Pfade.

## Quelle
- Aufzeichnungen: [[Merkteil#Seite 34]], [[Merkteil#Seite 35]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
