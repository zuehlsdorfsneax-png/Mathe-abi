---
typ: verfahren
id: AN-19a
titel: "Sachaufgabe lösen"
aliases: [AN-19a]
thema: "[[AN-19 Modellieren mit Funktionen]]"
braucht: ["[[AN-07a Extrempunkte]]"]
pdf: "[[AN-19a Sachaufgabe lösen.pdf]]"
tags: [verfahren/analysis]
---

# AN-19a Sachaufgabe lösen

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-19 Modellieren mit Funktionen]] · A4-Blatt: [[AN-19a Sachaufgabe lösen.pdf|PDF]]

**braucht:** [[AN-07a Extrempunkte]]

![[graph-modell.svg|300]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Größte / kleinste Höhe | Extrempunkt | $f'=0$, $f''$ | [[AN-07 Kurvendiskussion]] |
> | Am stärksten steigend / fallend | Wendepunkt | $f''=0$ | Extremum von $f'$ |
> | Wann wird Wert $c$ erreicht? | $f(x)=c$ | Gleichung lösen | [[GR-01 Gleichungen lösen]] |
> | Gesamtmenge aus Rate | $\int f\,dt$ | Bestand | [[AN-11 Bestand und bestimmtes Integral]] |
> | Steigungswinkel | $\tan^{-1}(f'(x))$ | DEG | [[AN-10 Tangenten, Normalen, Schnittwinkel]] |

> [!important] Übersetzungstabelle Sachtext → Mathematik
> | Im Text … | in Mathe … |
> | --- | --- |
> | „höchster Punkt“, „maximal“ | Hochpunkt: $f'(x)=0$, $f''(x)<0$ |
> | „wächst am stärksten“, „steilste Stelle“ | Wendepunkt: $f''(x)=0$ |
> | „Änderungsrate“, „Geschwindigkeit“ | $f'(x)$ |
> | „setzt knickfrei/perfekt an“ | gleiche Steigung: $f'(x_0)=m$ ([[Aufgaben#Seite 19]]) |
> | „Zunahme im Zeitraum“ | $\int_a^bf'(t)\,dt$ bzw. $f(b)-f(a)$ |
> | „langfristig“ | $\lim\limits_{t\to\infty}f(t)$ |

## 1 · Sachaufgabe lösen

**anwenden →** Text übersetzen, rechnen, **im Kontext** antworten.
**brauchen →** Übersetzungstabelle, Einheiten.
**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 19]]) |
| --- | --- | --- |
| 1 | Was beschreibt $f$, welche Einheiten? | $f(x)=-0{,}002x^3+0{,}06x^2+1$: Profil eines Hangs, $x$ und $f(x)$ in m *(Einheit angenommen)* |
| 2 | Frage übersetzen | „höchster Punkt auf $[0;20]$“ → Hochpunkt |
| 3 | Rechnen | $f'(x)=-0{,}006x(x-20)=0$ → $x=20$; $f''(20)=-0{,}12<0$; $f(20)=9$ |
| 4 | Randwerte prüfen | $f(0)=1<9$ ✓ |
| 5 | Antwort im Kontext | Der höchste Punkt liegt bei $x=20$ m in $9$ m Höhe. |
| 6 | **Probe:** plausibel? | Steigung dort $0$ → eine waagerechte Ebene „setzt perfekt an“ ✓ |

> [!warning] Sonderfälle
> - Modell gilt nur im **Definitionsbereich** (z. B. Zeit $\ge0$, Höhe $\ge0$).
> - Negative Ergebnisse (Zeit, Länge) passen nicht zum Kontext: verwerfen.
> - Maximum der **Rate** ≠ Maximum des **Bestands**: Rate hat ihr Maximum im Wendepunkt des Bestands.

> [!warning] Aufpassen
> ❌ Nur Zahl angegeben, ohne Einheit und Satz
> ✅ „Nach 3 Wochen ist der Krankenstand am höchsten.“
>
> ❌ Maximum der Änderungsrate mit Maximum des Bestands verwechselt
> ✅ Bestand max: Rate $=0$ mit VZW; Rate max: Ableitung der Rate $=0$
>
> ❌ Randwerte vergessen
> ✅ Bei Intervallen immer Ränder mit vergleichen

## A4-Blatt
![[AN-19a Sachaufgabe lösen.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Aufgaben#Seite 19\|Aufgaben S. 19]] | [[Aufgaben.pdf#page=19\|Seite 19 ansehen]] |
<!-- quellen:end -->
