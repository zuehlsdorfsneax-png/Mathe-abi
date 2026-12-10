---
typ: verfahren
id: AN-17c
titel: "Steckbrief mit Symmetrie"
aliases: [AN-17c]
thema: "[[AN-17 Rekonstruktion (Steckbriefaufgaben)]]"
braucht: ["[[AN-17a Steckbrief – Funktion 3. Grades]]", "[[AN-07c Nullstellen und Symmetrie]]"]
pdf: "[[AN-17c Steckbrief mit Symmetrie.pdf]]"
tags: [verfahren/analysis]
---

# AN-17c Steckbrief mit Symmetrie

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-17 Rekonstruktion (Steckbriefaufgaben)]] · A4-Blatt: [[AN-17c Steckbrief mit Symmetrie.pdf|PDF]]

**braucht:** [[AN-17a Steckbrief – Funktion 3. Grades]] · [[AN-07c Nullstellen und Symmetrie]]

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

## 1 · Mit Symmetrie

**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 21]]) |
| --- | --- | --- |
| 1 | Symmetrie → weniger Unbekannte | achsensymmetrisch, Grad 4, $f(0)=0$: $f(x)=ax^4+cx^2$ |
| 2 | Bedingungen | Tangente $y=-1$ in $P(1\vert-1)$: $f(1)=-1$, $f'(1)=0$ |
| 3 | Gleichungen | $a+c=-1$; $4a+2c=0$ |
| 4 | Lösen | $c=-2a$ → $-a=-1$ → $a=1$, $c=-2$ |
| 5 | **Probe** | $f(x)=x^4-2x^2$: $f(1)=-1$ ✓, $f'(1)=4-4=0$ ✓ |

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
![[AN-17c Steckbrief mit Symmetrie.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Aufgaben#Seite 21\|Aufgaben S. 21]] | [[Aufgaben.pdf#page=21\|Seite 21 ansehen]] |
| [[Merkteil#Seite 19\|Merkteil S. 19]] | [[Merkteil.pdf#page=19\|Seite 19 ansehen]] |
| [[Merkteil#Seite 53\|Merkteil S. 53]] | [[Merkteil.pdf#page=53\|Seite 53 ansehen]] |
<!-- quellen:end -->
