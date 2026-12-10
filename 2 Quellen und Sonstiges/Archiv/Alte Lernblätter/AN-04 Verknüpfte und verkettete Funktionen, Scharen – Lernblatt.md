---
typ: lernblatt
id: AN-04
thema: "[[AN-04 Verknüpfte und verkettete Funktionen, Scharen]]"
quellen:
  - "[[Merkteil#Seite 21]]"
  - "[[Grundkursfunktionstypen#Seite 1]]"
  - "[[Merkteil#Seite 7]]"
  - "[[Aufgaben#Seite 6]]"
  - "[[Aufgaben#Seite 33]]"
stand: 2026-12-10
---

# AN-04 Verknüpfte und verkettete Funktionen, Scharen – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-04 Verknüpfte und verkettete Funktionen, Scharen]] · Übung: [[AN-04 Verknüpfte und verkettete Funktionen, Scharen – Übung]] · Karten: [[AN-04 Verknüpfte und verkettete Funktionen, Scharen – Karteikarten]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Verknüpfen | $e^x+x^2$, $x\cdot\sin x$ | Funktionen addieren/multiplizieren | „vermischte Funktionen“ ([[Aufgaben#Seite 33]]) |
> | Verketten | $\sin(x^2)$ | Funktion **in** Funktion: $u(v(x))$ | innen $v=x^2$, außen $u=\sin$ ([[Merkteil#Seite 7]]) |
> | Schar | $f_a(x)=ax+4$ | für jedes $a$ eine Funktion | $a$ wie eine Zahl behandeln ([[Grundkursfunktionstypen#Seite 1]]) |
> | Ergebnis „in Abhängigkeit von $a$“ | Nullstelle $x_0=-\frac4a$ | $a$ bleibt im Ergebnis stehen | |

> [!important] Verschieben, Strecken, Spiegeln *(Ergänzung, vgl. [[Aufgaben#Seite 6]])*
> | Aus $f(x)$ wird … | Wirkung |
> | --- | --- |
> | $f(x)+d$ | um $d$ nach oben |
> | $f(x-c)$ | um $c$ nach **rechts** |
> | $k\cdot f(x)$ | Streckung in $y$-Richtung mit Faktor $k$ |
> | $-f(x)$ | Spiegelung an der $x$-Achse |
> | $f(-x)$ | Spiegelung an der $y$-Achse |

## 1 · Verkettung bilden und zerlegen *(Ergänzung)*

**anwenden →** $u(v(x))$: erst $v$ ausrechnen, dann $u$.
**brauchen →** innere und äußere Funktion.
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | Innere Funktion $v$ zuerst | $u(x)=x^2$, $v(x)=2x+1$ |
| 2 | $v(x)$ für $x$ in $u$ einsetzen | $u(v(x))=(2x+1)^2$ |
| 3 | Andersherum ist es etwas anderes | $v(u(x))=2x^2+1$ |
| 4 | Zerlegen: Was wird zuletzt gerechnet? → außen | $\sqrt{4-x^2}$: innen $4-x^2$, außen $\sqrt{\ \ }$ |
| 5 | **Probe** mit Zahl | $x=1$: $u(v(1))=u(3)=9$ ✓, $v(u(1))=v(1)=3$ ✓ |

## 2 · Funktionsschar untersuchen

**anwenden →** wie bei einer normalen Funktion rechnen, $a$ mitschleppen.
**brauchen →** Ableitung, Nullstellen ([[AN-07 Kurvendiskussion]]).
**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 21]]) |
| --- | --- | --- |
| 1 | Ableitung, $a$ wie eine Zahl | $f_a(x)=x^3-ax^2$: $f_a'(x)=3x^2-2ax=x(3x-2a)$ |
| 2 | $=0$ setzen | $x_1=0$, $x_2=\frac{2a}{3}$ |
| 3 | $f_a''$ einsetzen, Fall $a>0$ / $a<0$ | $f_a''(x)=6x-2a$: $f_a''(0)=-2a$, $f_a''\left(\frac{2a}3\right)=2a$ |
| 4 | Für $a>0$: | $H(0\vert0)$, $T\left(\frac{2a}3\middle\vert-\frac{4a^3}{27}\right)$ |
| 5 | **Probe** mit $a=3$ | $f_3=x^3-3x^2$: $f_3'(2)=12-12=0$, $f_3(2)=-4=-\frac{4\cdot27}{27}$ ✓ |

## 3 · Bestimmtes Mitglied der Schar finden

**anwenden →** Bedingung einsetzen, nach $a$ auflösen.
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | Bedingung | $f_a(x)=x^2-ax$ geht durch $P(2\vert-2)$ |
| 2 | Einsetzen | $4-2a=-2$ |
| 3 | Lösen | $a=3$ → $f_3(x)=x^2-3x$ |
| 4 | **Probe** | $f_3(2)=4-6=-2$ ✓ |

```mermaid
flowchart LR
  A["Schar f_a"] --> B["rechnen wie immer, a bleibt stehen"]
  B --> C{"Fallunterscheidung nötig?"}
  C -->|"Vorzeichen von a entscheidet"| D["a > 0 / a = 0 / a < 0"]
  C -->|"nein"| E["Ergebnis in Abhängigkeit von a"]
  A --> F["bestimmtes a gesucht → Bedingung einsetzen"]
```

> [!warning] Sonderfälle
> - Durch $a$ teilen nur für $a\neq0$; $a=0$ extra ansehen ($f_0(x)=4$ hat keine Nullstelle).
> - **Gemeinsame Punkte** aller Scharkurven: $a$ ausklammern, Klammer $=0$ ($f_a(x)=a(x^2-x)+1$ → $(0\vert1)$, $(1\vert1)$).
> - Ortskurven: [[AN-08 Scharen und Ortskurven]].

## Bild dazu
Schar $f_a(x)=x^3-ax^2$ für $a=1,2,3$ (blau, immer dunkler) – alle gehen durch $(0\vert0)$.

```desmos-graph
left=-1.5; right=3.5; top=2; bottom=-5;
---
y=x^3-x^2|#90b8f8
y=x^3-2x^2|#3f7fe0
y=x^3-3x^2|#0b3a8c
(0,0)|black
```

## Typische Fehler

> [!warning] Fehler
> ❌ $a$ beim Ableiten wie $x$ behandelt: $(ax^2)'=x^2+2ax$
> ✅ $a$ ist eine Zahl: $(ax^2)'=2ax$
>
> ❌ Fallunterscheidung vergessen: „$x=\frac{2a}3$ ist Tiefpunkt“
> ✅ Nur für $a>0$; für $a<0$ Hochpunkt
>
> ❌ $u(v(x))$ und $v(u(x))$ verwechselt
> ✅ Die **innere** Funktion wird zuerst ausgerechnet

## Selbsttest

> [!question]- Nullstelle von $f_a(x)=ax+4$?
> $x_0=-\frac4a$ ($a\neq0$)

> [!question]- Wie entsteht $g(x)=(x-2)^2+3$ aus $f(x)=x^2$?
> 2 nach rechts, 3 nach oben.

> [!question]- Innere und äußere Funktion von $e^{-0{,}5x}$?
> innen $-0{,}5x$, außen $e^{(\ldots)}$

## Bezug zu anderen Themen
- [[AN-06 Ableitungsregeln]]: Kettenregel für Verkettungen.
- [[AN-08 Scharen und Ortskurven]]: Ortskurven der Scharen.
- [[AG-07 Geraden- und Ebenenscharen]]: Scharen in der Geometrie.

## Quelle
- Aufzeichnungen: [[Merkteil#Seite 21]], [[Grundkursfunktionstypen#Seite 1]], [[Merkteil#Seite 7]], [[Aufgaben#Seite 6]], [[Aufgaben#Seite 33]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
