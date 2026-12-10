---
typ: verfahren
id: AN-19b
titel: "Stärkste Änderung"
aliases: [AN-19b]
thema: "[[AN-19 Modellieren mit Funktionen]]"
braucht: ["[[AN-07b Wendepunkte]]"]
pdf: "[[AN-19b Stärkste Änderung.pdf]]"
tags: [verfahren/analysis]
---

# AN-19b Stärkste Änderung

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-19 Modellieren mit Funktionen]] · A4-Blatt: [[AN-19b Stärkste Änderung.pdf|PDF]]

**braucht:** [[AN-07b Wendepunkte]]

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

## 1 · Stärkste Änderung

**anwenden →** Wendepunkt = Extremum der Änderungsrate.
**machen ↓**

| # | Schritt | Beispiel (gleiches Profil) |
| --- | --- | --- |
| 1 | Frage übersetzen | „Wo ist der Hang am steilsten?“ → $f''=0$ |
| 2 | Rechnen | $f''(x)=-0{,}012x+0{,}12=0$ → $x=10$ |
| 3 | Steigung dort | $f'(10)=-0{,}6+1{,}2=0{,}6$ |
| 4 | Winkel | $\tan^{-1}0{,}6\approx31°$ |
| 5 | Antwort | Bei $x=10$ m ist der Hang am steilsten, Steigung $60\,\%$ bzw. $31°$. |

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
![[AN-19b Stärkste Änderung.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Aufgaben#Seite 19\|Aufgaben S. 19]] | [[Aufgaben.pdf#page=19\|Seite 19 ansehen]] |
<!-- quellen:end -->
