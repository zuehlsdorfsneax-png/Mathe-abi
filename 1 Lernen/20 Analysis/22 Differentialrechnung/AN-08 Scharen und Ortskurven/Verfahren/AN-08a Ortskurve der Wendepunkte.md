---
typ: verfahren
id: AN-08a
titel: "Ortskurve der Wendepunkte"
aliases: [AN-08a]
thema: "[[AN-08 Scharen und Ortskurven]]"
braucht: ["[[AN-07b Wendepunkte]]", "[[AN-04a Funktionsschar untersuchen]]"]
pdf: "[[AN-08a Ortskurve der Wendepunkte.pdf]]"
tags: [verfahren/analysis]
---

# AN-08a Ortskurve der Wendepunkte

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-08 Scharen und Ortskurven]] · A4-Blatt: [[AN-08a Ortskurve der Wendepunkte.pdf|PDF]]

**braucht:** [[AN-07b Wendepunkte]] · [[AN-04a Funktionsschar untersuchen]]

![[graph-ortskurve.svg|300]]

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
![[AN-08a Ortskurve der Wendepunkte.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Aufgaben#Seite 8\|Aufgaben S. 8]] | [[Aufgaben.pdf#page=8\|Seite 8 ansehen]] |
| [[Merkteil#Seite 17\|Merkteil S. 17]] | [[Merkteil.pdf#page=17\|Seite 17 ansehen]] |
| [[Merkteil#Seite 20\|Merkteil S. 20]] | [[Merkteil.pdf#page=20\|Seite 20 ansehen]] |
<!-- quellen:end -->
