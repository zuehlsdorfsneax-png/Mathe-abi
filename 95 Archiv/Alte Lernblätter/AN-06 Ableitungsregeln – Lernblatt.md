---
typ: lernblatt
id: AN-06
thema: "[[AN-06 Ableitungsregeln]]"
quellen:
  - "[[Merkteil#Seite 7]]"
  - "[[Merkteil#Seite 16]]"
  - "[[Merkteil#Seite 17]]"
  - "[[Merkteil#Seite 22]]"
  - "[[Merkteil#Seite 23]]"
  - "[[Merkteil#Seite 25]]"
  - "[[Aufgaben#Seite 4]]"
  - "[[Aufgaben#Seite 20]]"
  - "[[Aufgaben#Seite 23]]"
stand: 2026-12-10
---

# AN-06 Ableitungsregeln – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-06 Ableitungsregeln]] · Übung: [[AN-06 Ableitungsregeln – Übung]] · Karten: [[AN-06 Ableitungsregeln – Karteikarten]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Wurzel als Potenz | $\sqrt x$ | $=x^{1/2}$ | $\frac{1}{2\sqrt x}$ |
> | Bruch als Potenz | $\frac1x$ | $=x^{-1}$ | $-\frac1{x^2}$ |
> | Ausmultiplizieren statt Regel | $\frac1x(1-x^3)$ | $=\frac1x-x^2$ | $-\frac1{x^2}-2x$ ([[Merkteil#Seite 25]]) |
> | Innen / außen erkennen | $(x^3-3x)^6$ | außen $(\ldots)^6$, innen $x^3-3x$ | Kettenregel |

> [!important] Grundableitungen ([[Merkteil#Seite 25]], [[Merkteil#Seite 17]])
> | $f(x)$ | $f'(x)$ | | $f(x)$ | $f'(x)$ |
> | --- | --- | --- | --- | --- |
> | $x^n$ | $n\,x^{n-1}$ | | $e^x$ | $e^x$ |
> | $c$ (ohne $x$) | $0$ | | $b^x$ | $b^x\cdot\ln b$ |
> | $\sqrt x$ | $\frac1{2\sqrt x}$ | | $\ln x$ | $\frac1x$ |
> | $\frac1x$ | $-\frac1{x^2}$ | | $\sin x$ | $\cos x$ |
> | $a\cdot f(x)$ | $a\cdot f'(x)$ | | $\cos x$ | $-\sin x$ |

> [!important] Die drei Regeln ([[Merkteil#Seite 17]])
> | Regel | $f$ | $f'$ | Merkspruch |
> | --- | --- | --- | --- |
> | Produkt | $u\cdot v$ | $u'v+uv'$ | „eins ableiten, eins stehen lassen, dann tauschen“ |
> | Quotient | $\frac uv$ | $\frac{u'v-uv'}{v^2}$ | „NAZ minus ZAN durch N²“ *(Ergänzung)* |
> | Kette | $u(v(x))$ | $u'(v(x))\cdot v'(x)$ | „äußere Ableitung mal innere Ableitung“ |

## 1 · Produktregel

**anwenden →** $f=u\cdot v$ → $f'=u'v+uv'$.
**brauchen →** zwei Faktoren, die **beide** $x$ enthalten.
**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 20]]) |
| --- | --- | --- |
| 1 | $u$ und $v$ festlegen | $f(x)=(x+1)e^{-0{,}5x}$: $u=x+1$, $v=e^{-0{,}5x}$ |
| 2 | $u'$ und $v'$ (bei $v$ Kettenregel!) | $u'=1$, $v'=-0{,}5e^{-0{,}5x}$ |
| 3 | Einsetzen in $u'v+uv'$ | $e^{-0{,}5x}+(x+1)(-0{,}5)e^{-0{,}5x}$ |
| 4 | $e$-Term ausklammern, zusammenfassen | $f'(x)=0{,}5(1-x)e^{-0{,}5x}$ |
| 5 | **Probe:** einen Wert einsetzen | $f'(0)=0{,}5$ ✓ (passt zu [[Merkteil#Seite 16]]) |

## 2 · Kettenregel

**anwenden →** äußere Ableitung (innen stehen lassen) **mal** innere Ableitung.
**brauchen →** eine Funktion **in** einer Funktion.
**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 23]]) |
| --- | --- | --- |
| 1 | Innen und außen bestimmen | $f(x)=(x^3-3x)^6$: außen $u=(\ldots)^6$, innen $v=x^3-3x$ |
| 2 | Äußere ableiten, innen unverändert lassen | $6(x^3-3x)^5$ |
| 3 | Innere ableiten | $v'=3x^2-3$ |
| 4 | Multiplizieren | $f'(x)=6(x^3-3x)^5(3x^2-3)$ |
| 5 | **Probe** an einfachem Fall: ausmultiplizieren | $(1+2x)^2$: Kette $2(1+2x)\cdot2=8x+4$; ausmultipliziert $1+4x+4x^2$ → $4+8x$ ✓ ([[Aufgaben#Seite 23]]) |

> [!tip] Kurzformen der Kettenregel
> - $e^{v(x)}$ → $v'(x)\cdot e^{v(x)}$, z. B. $e^{2x^2}\to4x\,e^{2x^2}$ ([[Merkteil#Seite 16]])
> - $\ln(v(x))$ → $\frac{v'(x)}{v(x)}$, z. B. $\ln(7x-5)\to\frac{7}{7x-5}$ ([[Aufgaben#Seite 4]])
> - $\sin(ax+b)$ → $a\cos(ax+b)$

## 3 · Quotientenregel

**anwenden →** $\frac{u'v-uv'}{v^2}$.
**brauchen →** $x$ im Nenner (und im Zähler).
**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 23]]) |
| --- | --- | --- |
| 1 | $u$ (Zähler), $v$ (Nenner) | $f(x)=\frac{2x}{1+3x}$: $u=2x$, $v=1+3x$ |
| 2 | $u'$, $v'$ | $u'=2$, $v'=3$ |
| 3 | Einsetzen | $\frac{2(1+3x)-2x\cdot3}{(1+3x)^2}$ |
| 4 | Nur den **Zähler** vereinfachen | $\frac{2}{(1+3x)^2}$ |
| 5 | **Probe:** $f'(0)$ mit Steigungsdreieck/TR | $f'(0)=2$ ✓ |

```mermaid
flowchart TD
  A{"Wie ist f gebaut?"} -->|"Summe / Faktor"| B["Grundableitungen einzeln"]
  A -->|"Produkt u·v"| C["u'v + uv'"]
  A -->|"Bruch u/v"| D["(u'v − uv') / v²"]
  A -->|"Funktion in Funktion"| E["außen' · innen'"]
  C --> F["Teile mit Klammer? → Kettenregel dazu"]
  D --> F
```

> [!warning] Sonderfälle
> - Nur **ein** Faktor hat $x$ ($3\cdot x^2$): Faktorregel reicht, keine Produktregel.
> - Konstante im Nenner ($\frac{x^2}{4}$): $=\frac14x^2$, keine Quotientenregel.
> - $b^x$ mit $b\neq e$: $6^x\to6^x\ln6$ ([[Merkteil#Seite 22]]).
> - $\ln(e^x)=x$ → Ableitung $1$: erst vereinfachen!

## Bild dazu
$f(x)=\sin x$ (blau) und $f'(x)=\cos x$ (rot): Wo $f$ waagerechte Tangenten hat, ist $f'=0$ ([[Merkteil#Seite 26]]).

```desmos-graph
left=-0.5; right=7; top=1.6; bottom=-1.6;
---
y=\sin(x)|blue
y=\cos(x)|red
y=1|black|dashed|0<x<3.14
(1.5708,1)|blue
(1.5708,0)|red
```

## Typische Fehler

> [!warning] Fehler
> ❌ Produktregel „Potenzregel“ genannt ([[Merkteil#Seite 25]]) → Regel verwechselt
> ✅ $u\cdot v$ → **Produkt**regel; $x^n$ → **Potenz**regel
>
> ❌ Innere Ableitung vergessen: $(1+2x)^2\to2(1+2x)$
> ✅ $\cdot2$ nicht vergessen: $4(1+2x)$
>
> ❌ Innere Ableitung uneinheitlich ($9x$ statt $3x$, [[Merkteil#Seite 23]])
> ✅ $(x^3-3x)'=3x^2-3$
>
> ❌ $(\cos x)'=\sin x$
> ✅ $(\cos x)'=-\sin x$; aber $\cos(1-t)\to\sin(1-t)$, weil innen $-1$ ([[Aufgaben#Seite 23]])

## Selbsttest

> [!question]- $(x^2e^x)'$?
> $2xe^x+x^2e^x=x(x+2)e^x$

> [!question]- $(\ln(x^2+1))'$?
> $\frac{2x}{x^2+1}$

> [!question]- $(6^x)'$?
> $6^x\cdot\ln6$

## Bezug zu anderen Themen
- [[AN-05 Änderungsraten und Ableitungsbegriff]]: Ableitung = Steigung.
- [[AN-07 Kurvendiskussion]]: $f'$, $f''$ für Extrema und Wendepunkte.
- [[AN-02 e- und ln-Funktion]], [[AN-03 Trigonometrische Funktionen]]: Grundableitungen.
- [[AN-12 Stammfunktionen und Hauptsatz]]: Ableiten rückwärts.

## Quelle
- Aufzeichnungen: [[Merkteil#Seite 7]], [[Merkteil#Seite 16]], [[Merkteil#Seite 17]], [[Merkteil#Seite 22]], [[Merkteil#Seite 23]], [[Merkteil#Seite 25]], [[Aufgaben#Seite 4]], [[Aufgaben#Seite 20]], [[Aufgaben#Seite 23]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
