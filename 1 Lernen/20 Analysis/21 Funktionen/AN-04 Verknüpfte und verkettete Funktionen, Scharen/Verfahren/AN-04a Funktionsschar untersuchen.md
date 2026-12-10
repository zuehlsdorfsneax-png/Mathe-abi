---
typ: verfahren
id: AN-04a
titel: "Funktionsschar untersuchen"
aliases: [AN-04a]
thema: "[[AN-04 Verknüpfte und verkettete Funktionen, Scharen]]"
braucht: ["[[AN-07a Extrempunkte]]"]
pdf: "[[AN-04a Funktionsschar untersuchen.pdf]]"
tags: [verfahren/analysis]
---

# AN-04a Funktionsschar untersuchen

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-04 Verknüpfte und verkettete Funktionen, Scharen]] · A4-Blatt: [[AN-04a Funktionsschar untersuchen.pdf|PDF]]

**braucht:** [[AN-07a Extrempunkte]]

![[graph-schar.svg|300]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Verknüpfen | $e^x+x^2$, $x\cdot\sin x$ | Funktionen addieren/multiplizieren | „vermischte Funktionen“ ([[Aufgaben#Seite 33]]) |
> | Verketten | $\sin(x^2)$ | Funktion **in** Funktion: $u(v(x))$ | innen $v=x^2$, außen $u=\sin$ ([[Merkteil#Seite 7]]) |
> | Schar | $f_a(x)=ax+4$ | für jedes $a$ eine Funktion | $a$ wie eine Zahl behandeln ([[Grundkursfunktionstypen#Seite 1]]) |
> | Ergebnis „in Abhängigkeit von $a$“ | Nullstelle $x_0=-\frac4a$ | $a$ bleibt im Ergebnis stehen | |

## 1 · Funktionsschar untersuchen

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

> [!warning] Sonderfälle
> - Durch $a$ teilen nur für $a\neq0$; $a=0$ extra ansehen ($f_0(x)=4$ hat keine Nullstelle).
> - **Gemeinsame Punkte** aller Scharkurven: $a$ ausklammern, Klammer $=0$ ($f_a(x)=a(x^2-x)+1$ → $(0\vert1)$, $(1\vert1)$).
> - Ortskurven: [[AN-08 Scharen und Ortskurven]].

> [!warning] Aufpassen
> ❌ $a$ beim Ableiten wie $x$ behandelt: $(ax^2)'=x^2+2ax$
> ✅ $a$ ist eine Zahl: $(ax^2)'=2ax$
>
> ❌ Fallunterscheidung vergessen: „$x=\frac{2a}3$ ist Tiefpunkt“
> ✅ Nur für $a>0$; für $a<0$ Hochpunkt
>
> ❌ $u(v(x))$ und $v(u(x))$ verwechselt
> ✅ Die **innere** Funktion wird zuerst ausgerechnet

## Weiter mit
- [[AN-04b Bestimmtes Mitglied der Schar finden]]
- [[AN-08a Ortskurve der Wendepunkte]]
- [[AN-08b Ortskurve der Extrempunkte]]

## A4-Blatt
![[AN-04a Funktionsschar untersuchen.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Aufgaben#Seite 33\|Aufgaben S. 33]] | [[Aufgaben.pdf#page=33\|Seite 33 ansehen]] |
| [[Grundkursfunktionstypen#Seite 1\|Grundkursfunktionstypen S. 1]] | [[Grundkursfunktionstypen.pdf#page=1\|Seite 1 ansehen]] |
| [[Merkteil#Seite 7\|Merkteil S. 7]] | [[Merkteil.pdf#page=7\|Seite 7 ansehen]] |
| [[Merkteil#Seite 21\|Merkteil S. 21]] | [[Merkteil.pdf#page=21\|Seite 21 ansehen]] |
<!-- quellen:end -->
