---
typ: lernblatt
id: AN-13
thema: "[[AN-13 Flächenberechnung]]"
quellen:
  - "[[Merkteil#Seite 12]]"
  - "[[Aufgaben#Seite 2]]"
  - "[[Aufgaben#Seite 5]]"
  - "[[Aufgaben#Seite 8]]"
  - "[[Aufgaben#Seite 10]]"
stand: 2026-12-10
---

# AN-13 Flächenberechnung – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-13 Flächenberechnung]] · Übung: [[AN-13 Flächenberechnung – Übung]] · Karten: [[AN-13 Flächenberechnung – Karteikarten]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Nullstellen | $f(x)=0$ | Ausklammern, $pq$-Formel | Grenzen der Teilflächen |
> | Hauptsatz | $\int_a^bf\,dx=F(b)-F(a)$ | | siehe [[AN-12 Stammfunktionen und Hauptsatz]] |
> | Betrag | $\vert-4\vert=4$ | Flächen sind nie negativ | |
> | Differenzfunktion | $d(x)=f(x)-g(x)$ | Schnittstellen = Nullstellen von $d$ | Fläche zwischen Graphen |

> [!important] Fläche ≠ Integral ([[Aufgaben#Seite 10]])
> Integral = **Bilanz** (unter der Achse negativ). Fläche = **Summe der Beträge** der Teilintegrale zwischen den Nullstellen:
> $$A=\left\vert\int_{x_1}^{x_2}f\,dx\right\vert+\left\vert\int_{x_2}^{x_3}f\,dx\right\vert+\ldots$$
> Zwischen zwei Graphen: dasselbe mit $f-g$ und den **Schnittstellen**.

## 1 · Fläche zwischen Graph und $x$-Achse

**anwenden →** an den Nullstellen aufteilen, Beträge addieren.
**brauchen →** Nullstellen im Intervall.
**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 11]]) |
| --- | --- | --- |
| 1 | Nullstellen | $f(x)=x^3-6x^2+8x=x(x-2)(x-4)$: $0$, $2$, $4$ |
| 2 | Stammfunktion | $F(x)=\frac14x^4-2x^3+4x^2$ |
| 3 | Teilintegrale | $\int_0^2f\,dx=4$, $\int_2^4f\,dx=-4$ |
| 4 | Beträge addieren | $A=4+4=8$ |
| 5 | **Probe:** Bilanz | $4+(-4)=0=\int_0^4f\,dx$ ✓ |

## 2 · Fläche zwischen zwei Graphen

**anwenden →** $\int(f-g)\,dx$ zwischen den Schnittstellen.
**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 5]], ohne Hilfsmittel) |
| --- | --- | --- |
| 1 | Gleichsetzen → Schnittstellen | $\frac13x^2=3$ → $x=\pm3$ |
| 2 | Wer liegt oben? (Testwert) | $x=0$: $g(0)=3>f(0)=0$ → $g$ oben |
| 3 | Differenz | $d(x)=3-\frac13x^2$ |
| 4 | Integrieren | $\left[3x-\frac19x^3\right]_{-3}^{3}=6-(-6)=12$ |
| 5 | **Probe:** Formel $A=\frac23\cdot b\cdot h$ | $\frac23\cdot6\cdot3=12$ ✓ |

> [!tip] Mehr als zwei Schnittstellen ([[Aufgaben#Seite 2]])
> $f(x)=\frac1{50}x^3-\frac25x^2+2x$, $g(x)=-\frac1{10}x^2+x$: Schnittstellen $0$, $5$, $10$.
> $\int_0^5(f-g)\,dx=\frac{25}8$, $\int_5^{10}(f-g)\,dx=-\frac{25}8$ → $A=\frac{25}4=6{,}25$.

```mermaid
flowchart TD
  A{"Fläche zwischen …"} -->|"Graph und x-Achse"| B["Nullstellen von f"]
  A -->|"zwei Graphen"| C["Schnittstellen: f = g"]
  B --> D["Teilintegrale zwischen den Stellen"]
  C --> E["Teilintegrale von f − g"]
  D --> F["Beträge addieren"]
  E --> F
```

> [!warning] Sonderfälle
> - Doppelte Nullstelle (Berührpunkt): **kein** Vorzeichenwechsel, nicht aufteilen ($\frac1{50}x(x-10)^2\ge0$ auf $[0;10]$ → $A_1=\frac{50}3$).
> - Symmetrie nutzen: punktsymmetrischer Graph auf $[-a;a]$ → Bilanz $0$, Fläche $=2\cdot$ halbe Fläche.
> - Intervallgrenzen vorgegeben: zusätzlich Nullstellen **innerhalb** des Intervalls suchen.

## Bild dazu
Fläche zwischen $f(x)=\frac13x^2$ (blau) und $g(x)=3$ (schwarz): $A=12$.

```desmos-graph
left=-4.5; right=4.5; top=5; bottom=-1;
---
y=\frac{1}{3}x^2|blue
y=3|black
\frac{1}{3}x^2<y<3|green|-3<x<3
```

## Typische Fehler

> [!warning] Fehler
> ❌ Einfach von der ersten bis zur letzten Nullstelle integriert
> ✅ An jeder Nullstelle mit Vorzeichenwechsel aufteilen
>
> ❌ Negative Fläche angegeben
> ✅ Beträge
>
> ❌ Bei zwei Graphen die Schnittstellen vergessen und von $0$ an integriert
> ✅ Grenzen = Schnittstellen (falls nicht anders vorgegeben)

## Selbsttest

> [!question]- $\int_0^{2\pi}\sin x\,dx=0$. Wie groß ist die Fläche?
> $2\cdot\int_0^\pi\sin x\,dx=4$

> [!question]- Fläche zwischen $x^2$ und $x+2$?
> Schnittstellen $-1$, $2$; $\int_{-1}^{2}(x+2-x^2)\,dx=4{,}5$

> [!question]- Muss man bei $f(x)=x(x-10)^2$ bei $x=10$ aufteilen?
> Nein, doppelte Nullstelle, kein Vorzeichenwechsel.

## Bezug zu anderen Themen
- [[AN-11 Bestand und bestimmtes Integral]]: Integral als Bilanz.
- [[AN-12 Stammfunktionen und Hauptsatz]]: Integrale ausrechnen.
- [[AN-16 Parameter aus Fläche oder Volumen]]: Grenze oder Parameter gesucht.
- [[GR-01 Gleichungen lösen]]: Nullstellen und Schnittstellen.

## Quelle
- Aufzeichnungen: [[Merkteil#Seite 12]], [[Aufgaben#Seite 2]], [[Aufgaben#Seite 5]], [[Aufgaben#Seite 8]], [[Aufgaben#Seite 10]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
