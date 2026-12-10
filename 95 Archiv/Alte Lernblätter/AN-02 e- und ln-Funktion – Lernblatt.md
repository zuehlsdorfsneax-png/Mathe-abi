---
typ: lernblatt
id: AN-02
thema: "[[AN-02 e- und ln-Funktion]]"
quellen:
  - "[[Merkteil#Seite 3]]"
  - "[[Merkteil#Seite 4]]"
  - "[[Merkteil#Seite 5]]"
  - "[[Merkteil#Seite 16]]"
  - "[[Merkteil#Seite 22]]"
  - "[[Merkteil#Seite 33]]"
  - "[[Aufgaben#Seite 4]]"
  - "[[Aufgaben#Seite 25]]"
  - "[[Aufgaben#Seite 28]]"
  - "[[Grundkursfunktionstypen#Seite 3]]"
stand: 2026-12-10
---

# AN-02 e- und ln-Funktion – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-02 e- und ln-Funktion]] · Übung: [[AN-02 e- und ln-Funktion – Übung]] · Karten: [[AN-02 e- und ln-Funktion – Karteikarten]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | $\ln$ macht $e$ weg | $e^{2x}=5$ | $\vert\ln$ | $2x=\ln5$ |
> | $e$ macht $\ln$ weg | $\ln x=-1$ | „e hoch, um ln wegzubekommen“ | $x=e^{-1}=\frac1e$ ([[Merkteil#Seite 3]]) |
> | Basiswechsel | $b^x$ | $=e^{\ln(b)\cdot x}$ | „wichtigster Grundsatz“ ([[Merkteil#Seite 4]]) |
> | Sonderwerte | $e^0=1$, $\ln1=0$, $\ln e=1$ | | |
> | $e$-Term | $e^{\ldots}>0$ | nie $0$, nie negativ | Satz vom Nullprodukt: nur den Rest $=0$ |

> [!important] Steckbrief ([[Merkteil#Seite 3]], [[Grundkursfunktionstypen#Seite 3]])
> | | $f(x)=e^x$ | $f(x)=\ln x$ |
> | --- | --- | --- |
> | Definitionsbereich | $\mathbb R$ | $x>0$ |
> | Wertebereich | $y>0$ | $\mathbb R$ |
> | besonderer Punkt | $(0\vert1)$ | $(1\vert0)$ |
> | Ableitung | $e^x$ | $\frac1x$ |
> | Asymptote | $x$-Achse ($x\to-\infty$) | $y$-Achse ($x\to0$) |
> | Extrema / Wendepunkte | keine | keine ($\frac1x=0$ unlösbar) |
>
> $e^x$ und $\ln x$ sind **Umkehrfunktionen**: Graphen an $y=x$ gespiegelt.

> [!important] Logarithmusgesetze ([[Merkteil#Seite 4]])
> $\ln(x\cdot y)=\ln x+\ln y$ · $\ln\frac xy=\ln x-\ln y$ · $\ln(x^r)=r\cdot\ln x$

## 1 · Exponentialgleichung lösen

**anwenden →** $e$-Term allein stellen, dann $\ln$.
**brauchen →** Logarithmusgesetze.
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | $e$-Term allein stellen | $3e^{x-1}=12$ → $e^{x-1}=4$ |
| 2 | $\vert\ln$ auf beiden Seiten | $x-1=\ln4$ |
| 3 | nach $x$ auflösen | $x=1+\ln4\approx2{,}39$ |
| 4 | **Probe** | $3e^{\ln4}=3\cdot4=12$ ✓ |

> [!tip] Substitution *(Ergänzung)*
> $e^{2x}-3e^x+2=0$: $z=e^x$ → $z^2-3z+2=0$ → $z=1$ oder $z=2$ → $x=0$ oder $x=\ln2$.

## 2 · Logarithmusgleichung lösen

**anwenden →** $\ln$-Term allein stellen, dann „$e$ hoch“.
**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 3]]) |
| --- | --- | --- |
| 1 | $\ln$ allein stellen | $\ln(x)+1=0$ → $\ln x=-1$ |
| 2 | $e$ hoch | $x=e^{-1}$ |
| 3 | Definitionsbereich prüfen | $x=\frac1e>0$ ✓ |
| 4 | **Probe** | $\ln(e^{-1})+1=-1+1=0$ ✓ |

> [!tip] Nullstelle von $\ln(\ldots)$
> $\ln(\text{Term})=0$ ⇔ $\text{Term}=1$: $\ln(2x+1)=0$ → $x=0$; $\ln(x^2)=0$ → $x=\pm1$.

## 3 · Verhalten im Unendlichen

**anwenden →** „Die $e$-Funktion gewinnt“ gegen jede Potenz von $x$.
**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 16]]) |
| --- | --- | --- |
| 1 | Faktoren einzeln betrachten | $f(x)=(x+1)e^{-0{,}5x}$, $x\to\infty$: $x+1\to\infty$, $e^{-0{,}5x}\to0$ |
| 2 | $e$ gewinnt | $f(x)\to0$ |
| 3 | Andere Richtung | $x\to-\infty$: $x+1\to-\infty$, $e^{-0{,}5x}\to\infty$ → $f(x)\to-\infty$ |
| 4 | **Probe** mit TR | $f(20)=21e^{-10}\approx0{,}001$ ✓ |

```mermaid
flowchart LR
  A{"Gleichung"} -->|"x im Exponenten"| B["e-Term allein, dann ln"]
  A -->|"x im ln"| C["ln allein, dann e hoch"]
  A -->|"e-Term mal Klammer = 0"| D["nur Klammer = 0"]
  C --> E["Definitionsbereich prüfen"]
```

> [!warning] Sonderfälle
> - $e^x=-3$: **keine Lösung** ($e^x>0$).
> - $\ln$ nur für positive Argumente: Lösungen mit $\ln(\text{negativ})$ streichen.
> - $b^x$ mit anderer Basis: $(b^x)'=\ln(b)\cdot b^x$, z. B. $(2^x)'=\ln2\cdot2^x\approx0{,}69\cdot2^x$ ([[Aufgaben#Seite 28]]).

## Bild dazu
$e^x$ (blau) und $\ln x$ (lila) sind an $y=x$ gespiegelt.

```desmos-graph
left=-4; right=6; top=5; bottom=-4;
---
y=e^{x}|blue
y=\ln(x)|purple
y=x|black|dashed
(0,1)|blue
(1,0)|purple
```

## Typische Fehler

> [!warning] Fehler
> ❌ $\ln(a+b)=\ln a+\ln b$
> ✅ Nur $\ln(a\cdot b)=\ln a+\ln b$
>
> ❌ $e^{2x}=5$ → $x=\ln\frac52$
> ✅ $2x=\ln5$ → $x=\frac{\ln5}2\approx0{,}80$ ([[Merkteil#Seite 4]])
>
> ❌ Bei $\ln(x^2)=0$ nur $x=1$
> ✅ $x=\pm1$

## Selbsttest

> [!question]- $(e^{3x})'$?
> $3e^{3x}$

> [!question]- Löse $\ln x=2$.
> $x=e^2\approx7{,}39$

> [!question]- Hat $f(x)=\ln x$ Extrempunkte?
> Nein, $f'(x)=\frac1x$ wird nie $0$.

## Bezug zu anderen Themen
- [[GR-02 Exponential- und Logarithmusgleichungen]]: Gleichungen ausführlich.
- [[AN-06 Ableitungsregeln]]: $e^{v(x)}$, $\ln(v(x))$.
- [[GR-05 Umkehrfunktionen]]: $e^x$ ↔ $\ln x$.
- [[AN-19 Modellieren mit Funktionen]]: Wachstum mit $e$-Funktionen.

## Quelle
- Aufzeichnungen: [[Merkteil#Seite 3]], [[Merkteil#Seite 4]], [[Merkteil#Seite 5]], [[Merkteil#Seite 16]], [[Merkteil#Seite 22]], [[Merkteil#Seite 33]], [[Aufgaben#Seite 4]], [[Aufgaben#Seite 25]], [[Aufgaben#Seite 28]], [[Grundkursfunktionstypen#Seite 3]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
