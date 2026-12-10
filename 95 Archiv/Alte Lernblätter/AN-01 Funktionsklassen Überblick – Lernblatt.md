---
typ: lernblatt
id: AN-01
thema: "[[AN-01 Funktionsklassen Überblick]]"
quellen:
  - "[[Merkteil#Seite 6]]"
  - "[[Merkteil#Seite 33]]"
  - "[[Merkteil#Seite 55]]"
  - "[[Merkteil#Seite 58]]"
  - "[[Merkteil#Seite 60]]"
  - "[[Aufgaben#Seite 29]]"
  - "[[Aufgaben#Seite 33]]"
  - "[[Grundkursfunktionstypen#Seite 3]]"
  - "[[Grundkursfunktionstypen#Seite 4]]"
  - "[[Grundkursfunktionstypen#Seite 5]]"
stand: 2026-12-10
---

# AN-01 Funktionsklassen Überblick – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-01 Funktionsklassen Überblick]] · Übung: [[AN-01 Funktionsklassen Überblick – Übung]] · Karten: [[AN-01 Funktionsklassen Überblick – Karteikarten]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Funktion | jedem $x$ genau ein $y$ | $f(2)$: $2$ für $x$ einsetzen | $f(x)=2x$: $f(2)=4$ ([[Grundkursfunktionstypen#Seite 5]]) |
> | Wurzel/Bruch als Potenz | $\sqrt x$, $\frac1{x^3}$, $\frac1{\sqrt x}$ | $x^{1/2}$, $x^{-3}$, $x^{-1/2}$ | Potenzregel geht ([[Grundkursfunktionstypen#Seite 4]]) |
> | Grad | höchste Potenz $n$ | bestimmt Form und max. Nullstellen | $n$ Nullstellen höchstens |
> | $D$ und $W$ | erlaubte $x$ / mögliche $y$ | Bruch: Nenner $\neq0$; Wurzel, $\ln$: Argument $\ge0$ bzw. $>0$ | |

> [!important] Die Funktionstypen auf einen Blick ([[Aufgaben#Seite 33]], [[Aufgaben#Seite 29]])
> | Typ | Term | $D$ | Typisch |
> | --- | --- | --- | --- |
> | ganzrational | $a_nx^n+\ldots+a_1x+a_0$ | $\mathbb R$ | $n$ gerade: beide Enden gleich; $n$ ungerade: Enden entgegengesetzt |
> | quadratisch | $a(x-x_s)^2+y_s$ | $\mathbb R$ | Scheitel $S(x_s\vert y_s)$, $a>0$ nach oben offen |
> | Potenz | $x^r$ | je nach $r$ | $x^{-1}$: Hyperbel, Asymptoten |
> | Wurzel | $\sqrt x$ | $x\ge0$ | Umkehrung von $x^2$ ([[Merkteil#Seite 6]]) |
> | exponentiell | $a\cdot b^x$ | $\mathbb R$ | $f(0)=a$ Startwert, $b$ Wachstumsfaktor; $W=\mathbb R^+$ |
> | $e$/$\ln$ | $a\cdot e^{kx}$, $\ln x$ | $\mathbb R$ / $x>0$ | siehe [[AN-02 e- und ln-Funktion]] |
> | trigonometrisch | $a\sin(bx+c)+d$ | $\mathbb R$ | periodisch, siehe [[AN-03 Trigonometrische Funktionen]] |

## 1 · Parabel: Scheitelpunktform und Nullstellen

**anwenden →** $f(x)=a(x-x_s)^2+y_s$ ([[Merkteil#Seite 55]]).
**brauchen →** quadratische Ergänzung oder Scheitel ablesen.
**machen ↓**

| # | Schritt | Beispiel ([[Grundkursfunktionstypen#Seite 4]]) |
| --- | --- | --- |
| 1 | $a$ ausklammern | $f(x)=2x^2+2x-4=2(x^2+x-2)$ |
| 2 | Quadratisch ergänzen | $2\left((x+0{,}5)^2-0{,}25-2\right)$ |
| 3 | Ausmultiplizieren → Scheitelpunktform | $2(x+0{,}5)^2-4{,}5$, $S(-0{,}5\vert-4{,}5)$ |
| 4 | Nullstellen-Anzahl ablesen | $a>0$, $y_s<0$ → **zwei** Nullstellen |
| 5 | Nullstellen ($pq$-Formel) | $x^2+x-2=0$ → $x=1$, $x=-2$ |
| 6 | **Probe:** Scheitel in der Mitte der Nullstellen | $\frac{1+(-2)}{2}=-0{,}5$ ✓ |

> [!tip] Anzahl der Nullstellen ohne Rechnung ([[Merkteil#Seite 58]])
> | $a$ | $y_s$ | Nullstellen |
> | --- | --- | --- |
> | $>0$ | $>0$ | keine |
> | $<0$ | $<0$ | keine |
> | egal | $=0$ | genau eine |
> | $>0$ | $<0$ | zwei |
> | $<0$ | $>0$ | zwei |

## 2 · Exponentialfunktion aus zwei Punkten

**anwenden →** $f(x)=a\cdot b^x$ mit $f(0)=a$, $f(1)=a\cdot b$ ([[Aufgaben#Seite 29]]).
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | $f(0)$ ablesen → $a$ | Punkte $(0\vert3)$, $(1\vert6)$: $a=3$ |
| 2 | Zweiten Punkt einsetzen | $6=3\cdot b^1$ |
| 3 | $b$ ausrechnen | $b=2$ → $f(x)=3\cdot2^x$ |
| 4 | Wachstum oder Abnahme? | $b>1$ → Wachstum ([[Grundkursfunktionstypen#Seite 3]]) |
| 5 | **Probe** | $f(1)=3\cdot2=6$ ✓ |

## 3 · Ganzrationale Funktion: Grad und Verlauf

**machen ↓**

| # | Schritt | Beispiel ([[Grundkursfunktionstypen#Seite 4]]) |
| --- | --- | --- |
| 1 | Grad $n$ und Vorzeichen von $a_n$ | $g(x)=\frac12x^3+2x^2+x-1$: $n=3$, $a_3=\frac12>0$ |
| 2 | Verhalten im Unendlichen | $x\to\infty$: $g\to\infty$; $x\to-\infty$: $g\to-\infty$ |
| 3 | Max. Nullstellen, Wertebereich | höchstens $3$; $n$ ungerade → $W=\mathbb R$ |
| 4 | Symmetrie (gerade/ungerade Exponenten) | gemischt → keine einfache Symmetrie |
| 5 | **Probe:** $S_y$ | $g(0)=-1$ |

```mermaid
flowchart TD
  A{"Wo steht x?"} -->|"Basis, feste Hochzahl"| B["Potenz / ganzrational"]
  A -->|"im Exponenten"| C["Exponentialfunktion a·b^x"]
  A -->|"im ln / log"| D["Logarithmus, x > 0"]
  A -->|"in sin / cos"| E["trigonometrisch, periodisch"]
  A -->|"unter Wurzel"| F["Wurzelfunktion, x ≥ 0"]
```

> [!warning] Sonderfälle
> - $0<b<1$: Exponentialfunktion **fällt** (z. B. $(\frac12)^x$).
> - $x^{-1}=\frac1x$: $D=\mathbb R\setminus\{0\}$, $x$- und $y$-Achse sind Asymptoten.
> - Parabel mit $a<0$: nach unten offen, Scheitel ist Hochpunkt.

## Bild dazu
Drei Grundtypen: Parabel $2x^2+2x-4$, Exponentialfunktion $3\cdot2^x$, Wurzel $\sqrt x$.

```desmos-graph
left=-4; right=4; top=8; bottom=-5;
---
y=2x^2+2x-4|blue
y=3\cdot2^{x}|purple
y=\sqrt{x}|orange
(-0.5,-4.5)|blue
(0,3)|purple
```

## Typische Fehler

> [!warning] Fehler
> ❌ Scheitelpunktform $f(x)=(x+0{,}5)^2-4{,}5$ → Scheitel bei $x=+0{,}5$
> ✅ $(x-x_s)^2$: bei $(x+0{,}5)^2$ ist $x_s=-0{,}5$
>
> ❌ Beim Ausklammern das $a$ beim Absolutglied vergessen
> ✅ $2(\ldots-0{,}25-2)$ → $-4{,}5$, nicht $-2{,}25$
>
> ❌ $a$ und $b$ bei $a\cdot b^x$ vertauscht
> ✅ $a$ = Startwert $f(0)$, $b$ = Faktor pro Schritt

## Selbsttest

> [!question]- Wie viele Nullstellen hat $-2(x-1)^2+3$?
> Zwei ($a<0$, $y_s>0$).

> [!question]- $f(x)=200\cdot0{,}5^x$: Wachstum oder Abnahme?
> Abnahme, $b=0{,}5<1$.

> [!question]- Schreibe $\frac{1}{\sqrt x}$ als Potenz.
> $x^{-1/2}$

## Bezug zu anderen Themen
- [[AN-02 e- und ln-Funktion]], [[AN-03 Trigonometrische Funktionen]]: Funktionstypen im Detail.
- [[AN-04 Verknüpfte und verkettete Funktionen, Scharen]]: Funktionen kombinieren.
- [[GR-01 Gleichungen lösen]]: Nullstellen.

## Quelle
- Aufzeichnungen: [[Merkteil#Seite 6]], [[Merkteil#Seite 33]], [[Merkteil#Seite 55]], [[Merkteil#Seite 58]], [[Merkteil#Seite 60]], [[Aufgaben#Seite 29]], [[Aufgaben#Seite 33]], [[Grundkursfunktionstypen#Seite 3]], [[Grundkursfunktionstypen#Seite 4]], [[Grundkursfunktionstypen#Seite 5]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
