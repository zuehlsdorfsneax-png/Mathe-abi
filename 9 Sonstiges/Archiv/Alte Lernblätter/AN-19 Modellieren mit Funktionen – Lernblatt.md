---
typ: lernblatt
id: AN-19
thema: "[[AN-19 Modellieren mit Funktionen]]"
quellen:
  - "[[Merkteil#Seite 9]]"
  - "[[Aufgaben#Seite 16]]"
  - "[[Aufgaben#Seite 17]]"
  - "[[Aufgaben#Seite 19]]"
stand: 2026-12-10
---

# AN-19 Modellieren mit Funktionen – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-19 Modellieren mit Funktionen]] · Übung: [[AN-19 Modellieren mit Funktionen – Übung]] · Karten: [[AN-19 Modellieren mit Funktionen – Karteikarten]]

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

## 2 · Stärkste Änderung

**anwenden →** Wendepunkt = Extremum der Änderungsrate.
**machen ↓**

| # | Schritt | Beispiel (gleiches Profil) |
| --- | --- | --- |
| 1 | Frage übersetzen | „Wo ist der Hang am steilsten?“ → $f''=0$ |
| 2 | Rechnen | $f''(x)=-0{,}012x+0{,}12=0$ → $x=10$ |
| 3 | Steigung dort | $f'(10)=-0{,}6+1{,}2=0{,}6$ |
| 4 | Winkel | $\tan^{-1}0{,}6\approx31°$ |
| 5 | Antwort | Bei $x=10$ m ist der Hang am steilsten, Steigung $60\,\%$ bzw. $31°$. |

## 3 · Modell mit $e$-Funktion

**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 16]]) |
| --- | --- | --- |
| 1 | Funktion | $f(x)=(0{,}16-0{,}015x)e^{0{,}5x}$ *(aus $f'$ der Mitschrift rekonstruiert)* |
| 2 | Ableitung (Produktregel) | $f'(x)=\left(-\frac{3}{400}x+\frac{13}{200}\right)e^{0{,}5x}$ |
| 3 | Maximum | $f'=0$ → $x=\frac{26}3\approx8{,}67$, $f\approx2{,}29$ |
| 4 | Ende des Modells | $f(x)=0$ → $x=\frac{32}{3}\approx10{,}67$ |
| 5 | **Probe:** $f''\left(\frac{26}3\right)<0$ | $f''=\left(-\frac{3}{800}x+\frac1{40}\right)e^{0{,}5x}$: $\left(-\frac{26}{800}+\frac{20}{800}\right)e^{13/3}=-\frac{3}{400}e^{13/3}<0$ ✓ |

```mermaid
flowchart LR
  A["Sachtext"] --> B["Übersetzen: f, f', f'', Integral?"]
  B --> C["Rechnen"]
  C --> D["Definitionsbereich / Randwerte"]
  D --> E["Antwortsatz mit Einheit"]
  E --> F["Plausibel?"]
```

> [!warning] Sonderfälle
> - Modell gilt nur im **Definitionsbereich** (z. B. Zeit $\ge0$, Höhe $\ge0$).
> - Negative Ergebnisse (Zeit, Länge) passen nicht zum Kontext: verwerfen.
> - Maximum der **Rate** ≠ Maximum des **Bestands**: Rate hat ihr Maximum im Wendepunkt des Bestands.

## Bild dazu
Hangprofil $f(x)=-0{,}002x^3+0{,}06x^2+1$ (blau) mit Hochpunkt $(20\vert9)$, steilster Stelle $(10\vert5)$ und Tangente dort (rot).

```desmos-graph
left=-1; right=22; top=11; bottom=-1;
---
y=-0.002x^3+0.06x^2+1|blue|0<x<20
y=0.6x-1|red|dashed|5<x<15
(20,9)|black
(10,5)|black
y=9|black|dashed|20<x<22
```

## Typische Fehler

> [!warning] Fehler
> ❌ Nur Zahl angegeben, ohne Einheit und Satz
> ✅ „Nach 3 Wochen ist der Krankenstand am höchsten.“
>
> ❌ Maximum der Änderungsrate mit Maximum des Bestands verwechselt
> ✅ Bestand max: Rate $=0$ mit VZW; Rate max: Ableitung der Rate $=0$
>
> ❌ Randwerte vergessen
> ✅ Bei Intervallen immer Ränder mit vergleichen

## Selbsttest

> [!question]- „Wann wächst die Pflanze am schnellsten?“ Welche Bedingung?
> $h''(t)=0$ (Wendepunkt von $h$).

> [!question]- „Langfristig“ in Mathe?
> Grenzwert $t\to\infty$.

> [!question]- „Knickfreier Übergang“ bei $x_0$?
> Gleicher Funktionswert und gleiche Steigung.

## Bezug zu anderen Themen
- [[AN-07 Kurvendiskussion]], [[AN-10 Tangenten, Normalen, Schnittwinkel]]: Werkzeuge.
- [[AN-11 Bestand und bestimmtes Integral]]: Bestand aus Rate.
- [[AN-17 Rekonstruktion (Steckbriefaufgaben)]]: Modell aufstellen.
- [[AN-18 Extremalprobleme]]: optimieren.

## Quelle
- Aufzeichnungen: [[Merkteil#Seite 9]], [[Aufgaben#Seite 16]], [[Aufgaben#Seite 17]], [[Aufgaben#Seite 19]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
