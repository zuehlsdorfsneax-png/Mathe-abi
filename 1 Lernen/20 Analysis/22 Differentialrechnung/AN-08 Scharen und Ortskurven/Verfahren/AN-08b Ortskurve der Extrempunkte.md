---
typ: verfahren
id: AN-08b
titel: "Ortskurve der Extrempunkte"
aliases: [AN-08b]
thema: "[[AN-08 Scharen und Ortskurven]]"
braucht: ["[[AN-07a Extrempunkte]]", "[[AN-04a Funktionsschar untersuchen]]"]
pdf: "[[AN-08b Ortskurve der Extrempunkte.pdf]]"
tags: [verfahren/analysis]
---

# AN-08b Ortskurve der Extrempunkte

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-08 Scharen und Ortskurven]] · A4-Blatt: [[AN-08b Ortskurve der Extrempunkte.pdf|PDF]]

**braucht:** [[AN-07a Extrempunkte]] · [[AN-04a Funktionsschar untersuchen]]

![[graph-ortskurve-extrem.svg|300]]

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

## 1 · Ortskurve der Extrempunkte

**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 21]]) |
| --- | --- | --- |
| 1 | $f_a'=0$ | $x(3x-2a)=0$ → $x_1=0$, $x_2=\frac{2a}3$ |
| 2 | Art mit $f_a''$ (Fallunterscheidung) | $f_a''\left(\frac{2a}3\right)=2a$: Tiefpunkt für $a>0$ |
| 3 | $y$-Wert | $E_2\left(\frac{2a}3\middle\vert-\frac{4a^3}{27}\right)$ |
| 4 | $x=\frac{2a}3$ → $a$ | $a=\frac{3x}2$ |
| 5 | Einsetzen | $y=-\frac4{27}\cdot\frac{27x^3}{8}=-\frac{x^3}{2}$ |
| 6 | **Probe** $a=3$ | $E_2(2\vert-4)$; $-\frac{8}{2}=-4$ ✓ |

> [!warning] Sonderfälle
> - $x$ hängt **nicht** von $a$ ab (z. B. Hochpunkt $(4\vert16k)$ bei $f_k=-kx(x-8)$, [[Aufgaben#Seite 8]]): Ortskurve ist die senkrechte Gerade $x=4$.
> - $y$ hängt nicht von $a$ ab: Ortskurve waagerecht.
> - Punkt $E_1(0\vert0)$ ist für alle $a$ gleich: keine Ortskurve nötig.
> - Einschränkung beachten: aus $a>0$ folgt z. B. $x>0$ auf der Ortskurve.

> [!warning] Aufpassen
> ❌ $a$ in die Ortskurve übernommen: $y=-\frac2{27}a^3$
> ✅ Die Ortskurve enthält **kein** $a$ mehr
>
> ❌ $(3x)^3=3x^3$
> ✅ $(3x)^3=27x^3$
>
> ❌ $y$-Wert in $f_a''$ statt in $f_a$ berechnet
> ✅ $y$ immer in der Originalfunktion

## A4-Blatt
![[AN-08b Ortskurve der Extrempunkte.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Aufgaben#Seite 8\|Aufgaben S. 8]] | [[Aufgaben.pdf#page=8\|Seite 8 ansehen]] |
| [[Merkteil#Seite 17\|Merkteil S. 17]] | [[Merkteil.pdf#page=17\|Seite 17 ansehen]] |
| [[Merkteil#Seite 20\|Merkteil S. 20]] | [[Merkteil.pdf#page=20\|Seite 20 ansehen]] |
| [[Merkteil#Seite 21\|Merkteil S. 21]] | [[Merkteil.pdf#page=21\|Seite 21 ansehen]] |
<!-- quellen:end -->
