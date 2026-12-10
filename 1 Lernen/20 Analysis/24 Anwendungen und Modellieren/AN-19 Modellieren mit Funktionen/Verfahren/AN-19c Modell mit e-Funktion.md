---
typ: verfahren
id: AN-19c
titel: "Modell mit e-Funktion"
aliases: [AN-19c]
thema: "[[AN-19 Modellieren mit Funktionen]]"
braucht: ["[[AN-06a Produktregel]]", "[[AN-02c Verhalten im Unendlichen]]"]
pdf: "[[AN-19c Modell mit e-Funktion.pdf]]"
tags: [verfahren/analysis]
---

# AN-19c Modell mit e-Funktion

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-19 Modellieren mit Funktionen]] · A4-Blatt: [[AN-19c Modell mit e-Funktion.pdf|PDF]]

**braucht:** [[AN-06a Produktregel]] · [[AN-02c Verhalten im Unendlichen]]

![[graph-modell-e.svg|300]]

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

## 1 · Modell mit $e$-Funktion

**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 16]]) |
| --- | --- | --- |
| 1 | Funktion | $f(x)=(0{,}16-0{,}015x)e^{0{,}5x}$ *(aus $f'$ der Mitschrift rekonstruiert)* |
| 2 | Ableitung (Produktregel) | $f'(x)=\left(-\frac{3}{400}x+\frac{13}{200}\right)e^{0{,}5x}$ |
| 3 | Maximum | $f'=0$ → $x=\frac{26}3\approx8{,}67$, $f\approx2{,}29$ |
| 4 | Ende des Modells | $f(x)=0$ → $x=\frac{32}{3}\approx10{,}67$ |
| 5 | **Probe:** $f''\left(\frac{26}3\right)<0$ | $f''=\left(-\frac{3}{800}x+\frac1{40}\right)e^{0{,}5x}$: $\left(-\frac{26}{800}+\frac{20}{800}\right)e^{13/3}=-\frac{3}{400}e^{13/3}<0$ ✓ |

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
![[AN-19c Modell mit e-Funktion.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Aufgaben#Seite 16\|Aufgaben S. 16]] | [[Aufgaben.pdf#page=16\|Seite 16 ansehen]] |
| [[Aufgaben#Seite 19\|Aufgaben S. 19]] | [[Aufgaben.pdf#page=19\|Seite 19 ansehen]] |
<!-- quellen:end -->
