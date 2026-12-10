---
typ: verfahren
id: AN-04b
titel: "Bestimmtes Mitglied der Schar finden"
aliases: [AN-04b]
thema: "[[AN-04 Verknüpfte und verkettete Funktionen, Scharen]]"
braucht: ["[[AN-04a Funktionsschar untersuchen]]"]
pdf: "[[AN-04b Bestimmtes Mitglied der Schar finden.pdf]]"
tags: [verfahren/analysis]
---

# AN-04b Bestimmtes Mitglied der Schar finden

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-04 Verknüpfte und verkettete Funktionen, Scharen]] · A4-Blatt: [[AN-04b Bestimmtes Mitglied der Schar finden.pdf|PDF]]

**braucht:** [[AN-04a Funktionsschar untersuchen]]

![[graph-schar-punkt.svg|300]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Verknüpfen | $e^x+x^2$, $x\cdot\sin x$ | Funktionen addieren/multiplizieren | „vermischte Funktionen“ ([[Aufgaben#Seite 33]]) |
> | Verketten | $\sin(x^2)$ | Funktion **in** Funktion: $u(v(x))$ | innen $v=x^2$, außen $u=\sin$ ([[Merkteil#Seite 7]]) |
> | Schar | $f_a(x)=ax+4$ | für jedes $a$ eine Funktion | $a$ wie eine Zahl behandeln ([[Grundkursfunktionstypen#Seite 1]]) |
> | Ergebnis „in Abhängigkeit von $a$“ | Nullstelle $x_0=-\frac4a$ | $a$ bleibt im Ergebnis stehen | |

## 1 · Bestimmtes Mitglied der Schar finden

**anwenden →** Bedingung einsetzen, nach $a$ auflösen.
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | Bedingung | $f_a(x)=x^2-ax$ geht durch $P(2\vert-2)$ |
| 2 | Einsetzen | $4-2a=-2$ |
| 3 | Lösen | $a=3$ → $f_3(x)=x^2-3x$ |
| 4 | **Probe** | $f_3(2)=4-6=-2$ ✓ |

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

## A4-Blatt
![[AN-04b Bestimmtes Mitglied der Schar finden.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Aufgaben#Seite 33\|Aufgaben S. 33]] | [[Aufgaben.pdf#page=33\|Seite 33 ansehen]] |
| [[Grundkursfunktionstypen#Seite 1\|Grundkursfunktionstypen S. 1]] | [[Grundkursfunktionstypen.pdf#page=1\|Seite 1 ansehen]] |
| [[Merkteil#Seite 7\|Merkteil S. 7]] | [[Merkteil.pdf#page=7\|Seite 7 ansehen]] |
<!-- quellen:end -->
