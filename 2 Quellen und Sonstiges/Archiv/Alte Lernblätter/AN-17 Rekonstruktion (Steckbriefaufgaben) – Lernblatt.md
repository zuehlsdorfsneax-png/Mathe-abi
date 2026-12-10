---
typ: lernblatt
id: AN-17
thema: "[[AN-17 Rekonstruktion (Steckbriefaufgaben)]]"
quellen:
  - "[[Merkteil#Seite 19]]"
  - "[[Merkteil#Seite 49]]"
  - "[[Merkteil#Seite 53]]"
  - "[[Aufgaben#Seite 18]]"
  - "[[Aufgaben#Seite 21]]"
  - "[[Aufgaben#Seite 22]]"
stand: 2026-12-10
---

# AN-17 Rekonstruktion (Steckbriefaufgaben) – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-17 Rekonstruktion (Steckbriefaufgaben)]] · Übung: [[AN-17 Rekonstruktion (Steckbriefaufgaben) – Übung]] · Karten: [[AN-17 Rekonstruktion (Steckbriefaufgaben) – Karteikarten]]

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

## 2 · Parabel durch drei Punkte

**anwenden →** $f(x)=ax^2+bx+c$, Punkte einsetzen ([[Merkteil#Seite 49]]).
**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 49]]) |
| --- | --- | --- |
| 1 | Punkte einsetzen | $P(-1\vert5)$: $a-b+c=5$; $Q(1\vert1)$: $a+b+c=1$; $R(2\vert2)$: $4a+2b+c=2$ |
| 2 | I − II | $-2b=4$ → $b=-2$ |
| 3 | Rest | $a+c=3$, $4a+c=6$ → $a=1$, $c=2$ |
| 4 | Funktion | $f(x)=x^2-2x+2$ |
| 5 | **Probe** | $f(2)=4-4+2=2$ ✓ |

## 3 · Mit Symmetrie

**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 21]]) |
| --- | --- | --- |
| 1 | Symmetrie → weniger Unbekannte | achsensymmetrisch, Grad 4, $f(0)=0$: $f(x)=ax^4+cx^2$ |
| 2 | Bedingungen | Tangente $y=-1$ in $P(1\vert-1)$: $f(1)=-1$, $f'(1)=0$ |
| 3 | Gleichungen | $a+c=-1$; $4a+2c=0$ |
| 4 | Lösen | $c=-2a$ → $-a=-1$ → $a=1$, $c=-2$ |
| 5 | **Probe** | $f(x)=x^4-2x^2$: $f(1)=-1$ ✓, $f'(1)=4-4=0$ ✓ |

```mermaid
flowchart LR
  A["Text lesen"] --> B["Grad → allgemeine Form"]
  B --> C["Symmetrie? → Terme streichen"]
  C --> D["Bedingungen übersetzen"]
  D --> E["LGS lösen"]
  E --> F["Probe: alle Bedingungen"]
```

> [!warning] Sonderfälle
> - Eine Tangente liefert **zwei** Bedingungen (Punkt und Steigung).
> - Ein Extrempunkt $H(2\vert3)$ liefert **zwei** Bedingungen: $f(2)=3$ und $f'(2)=0$.
> - Scheitelpunkt bekannt: Scheitelpunktform $a(x-x_s)^2+y_s$, nur $a$ fehlt ([[Merkteil#Seite 53]]).
> - Mehr Bedingungen als Unbekannte: Rest dient als Probe.

## Bild dazu
$f(x)=x^3+3x^2-2x$ (blau) mit Wendepunkt $W(-1\vert4)$ und Wendetangente $y=-5x-1$ (rot).

```desmos-graph
left=-4; right=2; top=10; bottom=-3;
---
y=x^3+3x^2-2x|blue
y=-5x-1|red
(-1,4)|black
(0,0)|black
```

## Typische Fehler

> [!warning] Fehler
> ❌ Wendetangente nur als $f'(-1)=-5$ übersetzt
> ✅ Auch der Punkt: $f(-1)=4$
>
> ❌ Ableitung allgemein falsch: $(bx^2)'=2x$
> ✅ $(bx^2)'=2bx$
>
> ❌ Probe weggelassen
> ✅ Alle Bedingungen am Ende einsetzen

## Selbsttest

> [!question]- Wie viele Bedingungen braucht eine Funktion 4. Grades?
> 5 (bei Symmetrie weniger).

> [!question]- „Hochpunkt bei $H(2\vert3)$“ als Gleichungen?
> $f(2)=3$ und $f'(2)=0$

> [!question]- Achsensymmetrische Funktion 4. Grades, allgemeine Form?
> $f(x)=ax^4+cx^2+e$

## Bezug zu anderen Themen
- [[GR-04 Lineare Gleichungssysteme (Gauß)]]: LGS lösen.
- [[AN-07 Kurvendiskussion]]: Bedingungen für Extrem- und Wendepunkte.
- [[AN-10 Tangenten, Normalen, Schnittwinkel]]: Tangenten.
- [[AN-19 Modellieren mit Funktionen]]: Profile, Brücken, Straßen.

## Quelle
- Aufzeichnungen: [[Merkteil#Seite 19]], [[Merkteil#Seite 49]], [[Merkteil#Seite 53]], [[Aufgaben#Seite 18]], [[Aufgaben#Seite 21]], [[Aufgaben#Seite 22]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
