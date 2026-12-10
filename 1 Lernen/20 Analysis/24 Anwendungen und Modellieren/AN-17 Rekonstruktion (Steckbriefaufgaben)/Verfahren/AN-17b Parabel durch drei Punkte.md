---
typ: verfahren
id: AN-17b
titel: "Parabel durch drei Punkte"
aliases: [AN-17b]
thema: "[[AN-17 Rekonstruktion (Steckbriefaufgaben)]]"
braucht: ["[[GR-04a LGS mit drei Variablen (Gauß)]]"]
pdf: "[[AN-17b Parabel durch drei Punkte.pdf]]"
tags: [verfahren/analysis]
---

# AN-17b Parabel durch drei Punkte

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-17 Rekonstruktion (Steckbriefaufgaben)]] · A4-Blatt: [[AN-17b Parabel durch drei Punkte.pdf|PDF]]

**braucht:** [[GR-04a LGS mit drei Variablen (Gauß)]]

![[graph-steckbrief-parabel.svg|300]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Allgemeine Form | Grad 3 | $f(x)=ax^3+bx^2+cx+d$ | 4 Unbekannte → 4 Bedingungen |
> | Ableitungen allgemein | $f'(x)=3ax^2+2bx+c$, $f''(x)=6ax+2b$ | | vorher hinschreiben |
> | Symmetrie spart Arbeit | achsensymmetrisch | nur gerade Potenzen: $ax^4+cx^2+e$ | ([[Aufgaben#Seite 21]]) |
> | LGS lösen | Additionsverfahren / Gauß | siehe [[GR-04 Lineare Gleichungssysteme (Gauß)]] | $a,b,c,\ldots$ |

> [!important] Übersetzen: Text → Gleichung
> | Im Text steht … | Gleichung |
> | --- | --- |
> | Punkt $P(2\vert3)$ liegt auf dem Graphen | $f(2)=3$ |
> | geht durch den Ursprung | $f(0)=0$ |
> | Extrempunkt / waagerechte Tangente bei $x=2$ | $f'(2)=0$ |
> | Wendepunkt bei $x=-1$ | $f''(-1)=0$ |
> | Tangente $y=-5x-1$ bei $x=-1$ | $f'(-1)=-5$ **und** $f(-1)=-5\cdot(-1)-1=4$ |
> | Steigung $m$ bei $x_0$ | $f'(x_0)=m$ |
> 
> Ablauf ([[Merkteil#Seite 19]]): 1. Bedingungen erfassen und übersetzen 2. allgemeine Form einsetzen 3. LGS lösen 4. Ergebnis interpretieren/prüfen.

## 1 · Parabel durch drei Punkte

**anwenden →** $f(x)=ax^2+bx+c$, Punkte einsetzen ([[Merkteil#Seite 49]]).
**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 49]]) |
| --- | --- | --- |
| 1 | Punkte einsetzen | $P(-1\vert5)$: $a-b+c=5$; $Q(1\vert1)$: $a+b+c=1$; $R(2\vert2)$: $4a+2b+c=2$ |
| 2 | I − II | $-2b=4$ → $b=-2$ |
| 3 | Rest | $a+c=3$, $4a+c=6$ → $a=1$, $c=2$ |
| 4 | Funktion | $f(x)=x^2-2x+2$ |
| 5 | **Probe** | $f(2)=4-4+2=2$ ✓ |

> [!warning] Sonderfälle
> - Eine Tangente liefert **zwei** Bedingungen (Punkt und Steigung).
> - Ein Extrempunkt $H(2\vert3)$ liefert **zwei** Bedingungen: $f(2)=3$ und $f'(2)=0$.
> - Scheitelpunkt bekannt: Scheitelpunktform $a(x-x_s)^2+y_s$, nur $a$ fehlt ([[Merkteil#Seite 53]]).
> - Mehr Bedingungen als Unbekannte: Rest dient als Probe.

> [!warning] Aufpassen
> ❌ Wendetangente nur als $f'(-1)=-5$ übersetzt
> ✅ Auch der Punkt: $f(-1)=4$
>
> ❌ Ableitung allgemein falsch: $(bx^2)'=2x$
> ✅ $(bx^2)'=2bx$
>
> ❌ Probe weggelassen
> ✅ Alle Bedingungen am Ende einsetzen

## A4-Blatt
![[AN-17b Parabel durch drei Punkte.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Aufgaben#Seite 21\|Aufgaben S. 21]] | [[Aufgaben.pdf#page=21\|Seite 21 ansehen]] |
| [[Merkteil#Seite 19\|Merkteil S. 19]] | [[Merkteil.pdf#page=19\|Seite 19 ansehen]] |
| [[Merkteil#Seite 49\|Merkteil S. 49]] | [[Merkteil.pdf#page=49\|Seite 49 ansehen]] |
| [[Merkteil#Seite 53\|Merkteil S. 53]] | [[Merkteil.pdf#page=53\|Seite 53 ansehen]] |
<!-- quellen:end -->
