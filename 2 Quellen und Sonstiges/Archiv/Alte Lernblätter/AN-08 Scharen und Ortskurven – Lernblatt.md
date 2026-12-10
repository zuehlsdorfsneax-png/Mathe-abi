---
typ: lernblatt
id: AN-08
thema: "[[AN-08 Scharen und Ortskurven]]"
quellen:
  - "[[Merkteil#Seite 17]]"
  - "[[Merkteil#Seite 18]]"
  - "[[Merkteil#Seite 20]]"
  - "[[Merkteil#Seite 21]]"
  - "[[Aufgaben#Seite 8]]"
  - "[[Grundkursfunktionstypen#Seite 1]]"
stand: 2026-12-10
---

# AN-08 Scharen und Ortskurven – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-08 Scharen und Ortskurven]] · Übung: [[AN-08 Scharen und Ortskurven – Übung]] · Karten: [[AN-08 Scharen und Ortskurven – Karteikarten]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Schar | $f_a(x)=x^3-ax^2$ | $a$ wie eine Zahl behandeln | ([[AN-04 Verknüpfte und verkettete Funktionen, Scharen]]) |
> | Besonderer Punkt mit $a$ | $W\left(\frac a3\middle\vert-\frac{2}{27}a^3\right)$ | $x$ und $y$ hängen von $a$ ab | Punkt „wandert“ mit $a$ |
> | Nach $a$ umstellen | $x=\frac a3$ | $\cdot3$ | $a=3x$ |
> | Einsetzen | $a=3x$ in $y=-\frac2{27}a^3$ | $(3x)^3=27x^3$ | $y=-2x^3$ |

> [!important] Ortskurve ([[Merkteil#Seite 17]], [[Merkteil#Seite 20]])
> Die Ortskurve ist der Graph, auf dem **alle** besonderen Punkte (Extrem-, Wendepunkte …) einer Schar liegen.
> **$x$-Punkt so umformen, dass $a$ allein steht, dann in den $y$-Punkt einsetzen.**

## 1 · Ortskurve der Wendepunkte

**anwenden →** Wendepunkt in Abhängigkeit von $a$, dann $a$ eliminieren.
**brauchen →** $f_a''$, $f_a^{\prime\prime\prime}$ ([[AN-07 Kurvendiskussion]]).
**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 20]]) |
| --- | --- | --- |
| 1 | Ableitungen | $f_a(x)=x^3-ax^2$: $f_a'=3x^2-2ax$, $f_a''=6x-2a$, $f_a^{\prime\prime\prime}=6$ |
| 2 | $f_a''=0$, $f_a^{\prime\prime\prime}\neq0$ | $x=\frac a3$, $6\neq0$ ✓ |
| 3 | $y$-Wert in $f_a$ | $f_a\left(\frac a3\right)=\frac{a^3}{27}-\frac{a^3}{9}=-\frac2{27}a^3$ |
| 4 | $x=\frac a3$ nach $a$ | $a=3x$ |
| 5 | In $y$ einsetzen | $y=-\frac{2}{27}(3x)^3=-2x^3$ |
| 6 | **Probe** mit einem $a$ | $a=3$: $W(1\vert-2)$; $-2\cdot1^3=-2$ ✓ |

## 2 · Ortskurve der Extrempunkte

**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 21]]) |
| --- | --- | --- |
| 1 | $f_a'=0$ | $x(3x-2a)=0$ → $x_1=0$, $x_2=\frac{2a}3$ |
| 2 | Art mit $f_a''$ (Fallunterscheidung) | $f_a''\left(\frac{2a}3\right)=2a$: Tiefpunkt für $a>0$ |
| 3 | $y$-Wert | $E_2\left(\frac{2a}3\middle\vert-\frac{4a^3}{27}\right)$ |
| 4 | $x=\frac{2a}3$ → $a$ | $a=\frac{3x}2$ |
| 5 | Einsetzen | $y=-\frac4{27}\cdot\frac{27x^3}{8}=-\frac{x^3}{2}$ |
| 6 | **Probe** $a=3$ | $E_2(2\vert-4)$; $-\frac{8}{2}=-4$ ✓ |

```mermaid
flowchart LR
  A["besonderer Punkt P(x(a) | y(a))"] --> B["x = … nach a umstellen"]
  B --> C["a in y einsetzen"]
  C --> D["Ortskurve y = … (ohne a)"]
  D --> E["Probe mit einem a"]
```

> [!warning] Sonderfälle
> - $x$ hängt **nicht** von $a$ ab (z. B. Hochpunkt $(4\vert16k)$ bei $f_k=-kx(x-8)$, [[Aufgaben#Seite 8]]): Ortskurve ist die senkrechte Gerade $x=4$.
> - $y$ hängt nicht von $a$ ab: Ortskurve waagerecht.
> - Punkt $E_1(0\vert0)$ ist für alle $a$ gleich: keine Ortskurve nötig.
> - Einschränkung beachten: aus $a>0$ folgt z. B. $x>0$ auf der Ortskurve.

## Bild dazu
Schar $f_a(x)=x^3-ax^2$ für $a=1,2,3$ (blau) und die Ortskurve der Wendepunkte $y=-2x^3$ (schwarz gestrichelt).

```desmos-graph
left=-0.5; right=3.5; top=1.5; bottom=-5;
---
y=x^3-x^2|#90b8f8
y=x^3-2x^2|#3f7fe0
y=x^3-3x^2|#0b3a8c
y=-2x^3|black|dashed
(0.333,-0.074)|black
(0.667,-0.593)|black
(1,-2)|black
```

## Typische Fehler

> [!warning] Fehler
> ❌ $a$ in die Ortskurve übernommen: $y=-\frac2{27}a^3$
> ✅ Die Ortskurve enthält **kein** $a$ mehr
>
> ❌ $(3x)^3=3x^3$
> ✅ $(3x)^3=27x^3$
>
> ❌ $y$-Wert in $f_a''$ statt in $f_a$ berechnet
> ✅ $y$ immer in der Originalfunktion

## Selbsttest

> [!question]- Scheitel $S\left(\frac a2\middle\vert-\frac{a^2}{4}\right)$. Ortskurve?
> $a=2x$ → $y=-x^2$

> [!question]- Hochpunkt $H(4\vert16k)$. Ortskurve?
> Die Gerade $x=4$.

> [!question]- Was beschreibt eine Ortskurve?
> Den Weg, auf dem sich ein besonderer Punkt bewegt, wenn sich $a$ ändert.

## Bezug zu anderen Themen
- [[AN-04 Verknüpfte und verkettete Funktionen, Scharen]]: Scharen untersuchen.
- [[AN-07 Kurvendiskussion]]: Extrem- und Wendepunkte.
- [[AN-10 Tangenten, Normalen, Schnittwinkel]]: Tangentenscharen.

## Quelle
- Aufzeichnungen: [[Merkteil#Seite 17]], [[Merkteil#Seite 18]], [[Merkteil#Seite 20]], [[Merkteil#Seite 21]], [[Aufgaben#Seite 8]], [[Grundkursfunktionstypen#Seite 1]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
