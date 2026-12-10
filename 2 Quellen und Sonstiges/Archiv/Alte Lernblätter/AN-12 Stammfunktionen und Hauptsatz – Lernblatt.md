---
typ: lernblatt
id: AN-12
thema: "[[AN-12 Stammfunktionen und Hauptsatz]]"
quellen:
  - "[[Merkteil#Seite 6]]"
  - "[[Merkteil#Seite 7]]"
  - "[[Merkteil#Seite 9]]"
  - "[[Merkteil#Seite 10]]"
  - "[[Merkteil#Seite 11]]"
  - "[[Merkteil#Seite 12]]"
  - "[[Merkteil#Seite 14]]"
  - "[[Aufgaben#Seite 7]]"
stand: 2026-12-10
---

# AN-12 Stammfunktionen und Hauptsatz – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-12 Stammfunktionen und Hauptsatz]] · Übung: [[AN-12 Stammfunktionen und Hauptsatz – Übung]] · Karten: [[AN-12 Stammfunktionen und Hauptsatz – Karteikarten]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Als Potenz schreiben | $\frac1{x^2}$, $\sqrt x$, $\frac1{\sqrt x}$ | $x^{-2}$, $x^{1/2}$, $x^{-1/2}$ | ([[Merkteil#Seite 10]]) |
> | Stammfunktion | $F'(x)=f(x)$ | „Ableiten rückwärts“ | Probe: $F$ ableiten |
> | $+C$ | $F(x)=\frac13x^3+1$ | Konstante fällt beim Ableiten weg | beim bestimmten Integral egal ([[Merkteil#Seite 12]]) |
> | Eckige Klammer | $[F(x)]_a^b$ | $F(b)-F(a)$ | Hauptsatz |

> [!important] Stammfunktionen ([[Merkteil#Seite 10]], [[Merkteil#Seite 7]])
> | $f(x)$ | $F(x)$ | | $f(x)$ | $F(x)$ |
> | --- | --- | --- | --- | --- |
> | $x^n$ ($n\neq-1$) | $\frac{1}{n+1}x^{n+1}$ | | $e^x$ | $e^x$ |
> | $\sqrt x$ | $\frac23x^{3/2}$ | | $\sin x$ | $-\cos x$ |
> | $\frac1{\sqrt x}$ | $2\sqrt x$ | | $\cos x$ | $\sin x$ |
> | $\frac1x$ | $\ln x$ *(Ergänzung, $x>0$)* | | $k$ (Zahl) | $kx$ |
>
> **Lineare Kette** („nur für lineare innere Funktion“): $f(ax+b)$ → $\frac1a F(ax+b)$, z. B. $e^{2x+1}\to\frac12e^{2x+1}$, $\sin(3x)\to-\frac13\cos(3x)$.
> **Hauptsatz:** $\displaystyle\int_a^bf(x)\,dx=F(b)-F(a)$

## 1 · Bestimmtes Integral mit dem Hauptsatz

**anwenden →** Stammfunktion, obere minus untere Grenze.
**brauchen →** Stammfunktionsregeln (Potenz-, Faktor-, Summenregel).
**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 7]]) |
| --- | --- | --- |
| 1 | Summanden einzeln aufleiten | $\int_1^2(x^4-6x^2+9)\,dx$: $F(x)=\frac15x^5-2x^3+9x$ |
| 2 | Eckige Klammer | $\left[\frac15x^5-2x^3+9x\right]_1^2$ |
| 3 | Obere Grenze einsetzen | $F(2)=6{,}4-16+18=8{,}4$ |
| 4 | Untere Grenze einsetzen | $F(1)=0{,}2-2+9=7{,}2$ |
| 5 | Subtrahieren | $8{,}4-7{,}2=1{,}2$ |
| 6 | **Probe:** $F$ ableiten | $x^4-6x^2+9$ ✓ |

## 2 · Lineare Verkettung aufleiten

**anwenden →** äußere Stammfunktion, **durch** die innere Ableitung teilen.
**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 7]]) |
| --- | --- | --- |
| 1 | Innere Funktion linear? | $\sin(0{,}5x)$: innen $0{,}5x$ ✓ |
| 2 | Äußere aufleiten | $\sin\to-\cos$ |
| 3 | Durch innere Ableitung teilen | $-\frac{1}{0{,}5}\cos(0{,}5x)=-2\cos(0{,}5x)$ |
| 4 | Grenzen einsetzen | $\int_0^{2\pi}\sin(0{,}5x)\,dx=-2\cos\pi+2\cos0=4$ |
| 5 | **Probe:** ableiten | $(-2\cos(0{,}5x))'=2\cdot0{,}5\sin(0{,}5x)$ ✓ |

## 3 · Partielle Integration (Produktintegration)

**anwenden →** $\int u'v\,dx=uv-\int uv'\,dx$ ([[Merkteil#Seite 9]]).
**brauchen →** ein Faktor, der beim Ableiten einfacher wird ($v$ = Polynom).
**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 9]]) |
| --- | --- | --- |
| 1 | $u'$ und $v$ wählen | $\int e^x(x+1)\,dx$: $u'=e^x$, $v=x+1$ |
| 2 | $u$ und $v'$ | $u=e^x$, $v'=1$ |
| 3 | Formel | $e^x(x+1)-\int e^x\cdot1\,dx$ |
| 4 | Restintegral | $e^x(x+1)-e^x=xe^x$ |
| 5 | **Probe:** ableiten | $(xe^x)'=e^x+xe^x=e^x(x+1)$ ✓ |

```mermaid
flowchart TD
  A{"Wie ist f gebaut?"} -->|"Summe von Potenzen"| B["Potenzregel je Summand"]
  A -->|"f(ax+b)"| C["äußere Stammfkt. · 1/a"]
  A -->|"Polynom · e^x oder · sin/cos"| D["partielle Integration, v = Polynom"]
  B --> E["Probe: ableiten"]
  C --> E
  D --> E
```

> [!warning] Sonderfälle
> - $\int\frac1x\,dx$: Potenzregel geht **nicht** ($n=-1$), sondern $\ln x$ *(Ergänzung)*.
> - Lineare Kette nur bei **linearer** innerer Funktion: $e^{x^2}$ hat keine einfache Stammfunktion.
> - $x^2e^x$: zweimal partiell integrieren → $e^x(x^2-2x+2)$ ([[Merkteil#Seite 10]]).

## Bild dazu
$f(x)=x^2$ (blau) und zwei Stammfunktionen $F(x)=\frac13x^3$ und $F(x)=\frac13x^3+1$ (grün): gleiche Form, nur verschoben ([[Merkteil#Seite 12]]).

```desmos-graph
left=-2.5; right=2.5; top=4; bottom=-3;
---
y=x^2|blue
y=\frac{1}{3}x^3|green
y=\frac{1}{3}x^3+1|green|dashed
```

## Typische Fehler

> [!warning] Fehler
> ❌ $\int\cos(ax+b)\,dx=-\frac1a\sin(ax+b)$ ([[Merkteil#Seite 7]])
> ✅ $+\frac1a\sin(ax+b)+C$ – nur $\sin$ bekommt beim Aufleiten ein Minus
>
> ❌ Lineare Kette: mit der inneren Ableitung **multipliziert**
> ✅ Beim Aufleiten **durch** $a$ teilen
>
> ❌ $F(a)-F(b)$
> ✅ obere minus untere Grenze

## Selbsttest

> [!question]- Stammfunktion von $\frac{1}{x^2}$?
> $-\frac1x$

> [!question]- $\int e^{2x+3}\,dx$?
> $\frac12e^{2x+3}+C$

> [!question]- $\int_0^\pi\cos(2x)\,dx$?
> $\left[\frac12\sin(2x)\right]_0^\pi=0$

## Bezug zu anderen Themen
- [[AN-06 Ableitungsregeln]]: Probe durch Ableiten.
- [[AN-11 Bestand und bestimmtes Integral]]: Bedeutung des Integrals.
- [[AN-13 Flächenberechnung]]: Flächen mit dem Hauptsatz.

## Quelle
- Aufzeichnungen: [[Merkteil#Seite 6]], [[Merkteil#Seite 7]], [[Merkteil#Seite 9]], [[Merkteil#Seite 10]], [[Merkteil#Seite 11]], [[Merkteil#Seite 12]], [[Merkteil#Seite 14]], [[Aufgaben#Seite 7]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
