---
typ: verfahren
id: AN-17a
titel: "Steckbrief – Funktion 3. Grades"
aliases: [AN-17a]
thema: "[[AN-17 Rekonstruktion (Steckbriefaufgaben)]]"
braucht: ["[[GR-04a LGS mit drei Variablen (Gauß)]]", "[[AN-07a Extrempunkte]]"]
pdf: "[[AN-17a Steckbrief – Funktion 3. Grades.pdf]]"
tags: [verfahren/analysis]
---

# AN-17a Steckbrief – Funktion 3. Grades

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-17 Rekonstruktion (Steckbriefaufgaben)]] · A4-Blatt: [[AN-17a Steckbrief – Funktion 3. Grades.pdf|PDF]]

**braucht:** [[GR-04a LGS mit drei Variablen (Gauß)]] · [[AN-07a Extrempunkte]]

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

## 1 · Steckbrief: Funktion 3. Grades

**anwenden →** 4 Bedingungen → 4 Gleichungen → LGS.
**brauchen →** Übersetzungstabelle, $f$, $f'$, $f''$ allgemein.
**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 22]]) |
| --- | --- | --- |
| 1 | Allgemeine Form + Ableitungen | $f(x)=ax^3+bx^2+cx+d$, $f'=3ax^2+2bx+c$, $f''=6ax+2b$ |
| 2 | Text übersetzen | durch $O$: $f(0)=0$; Wendepunkt bei $-1$: $f''(-1)=0$; Wendetangente $y=-5x-1$: $f'(-1)=-5$, $f(-1)=4$ |
| 3 | Einsetzen → Gleichungen | $d=0$; $-6a+2b=0$; $3a-2b+c=-5$; $-a+b-c+d=4$ |
| 4 | LGS lösen | $b=3a$; $c=-5-3a+6a=3a-5$; $-a+3a-3a+5=4$ → $a=1$, $b=3$, $c=-2$ |
| 5 | Funktion | $f(x)=x^3+3x^2-2x$ |
| 6 | **Probe:** alle Bedingungen | $f(-1)=-1+3+2=4$ ✓, $f'(-1)=3-6-2=-5$ ✓, $f''(-1)=-6+6=0$ ✓ |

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

## Weiter mit
- [[AN-17c Steckbrief mit Symmetrie]]

## A4-Blatt
![[AN-17a Steckbrief – Funktion 3. Grades.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Aufgaben#Seite 21\|Aufgaben S. 21]] | [[Aufgaben.pdf#page=21\|Seite 21 ansehen]] |
| [[Aufgaben#Seite 22\|Aufgaben S. 22]] | [[Aufgaben.pdf#page=22\|Seite 22 ansehen]] |
| [[Merkteil#Seite 19\|Merkteil S. 19]] | [[Merkteil.pdf#page=19\|Seite 19 ansehen]] |
| [[Merkteil#Seite 53\|Merkteil S. 53]] | [[Merkteil.pdf#page=53\|Seite 53 ansehen]] |
<!-- quellen:end -->
