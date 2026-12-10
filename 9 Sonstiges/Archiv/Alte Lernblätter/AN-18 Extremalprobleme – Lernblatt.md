---
typ: lernblatt
id: AN-18
thema: "[[AN-18 Extremalprobleme]]"
quellen:
  - "[[Aufgaben#Seite 24]]"
stand: 2026-12-10
---

# AN-18 Extremalprobleme – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-18 Extremalprobleme]] · Übung: [[AN-18 Extremalprobleme – Übung]] · Karten: [[AN-18 Extremalprobleme – Karteikarten]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Formeln für Figuren | Rechteck $A=a\cdot b$, $u=2a+2b$; Quader $V=a\cdot b\cdot c$; Zylinder $V=\pi r^2h$ | | aus der Mittelstufe |
> | Nach einer Variablen umstellen | $2x+2y=28$ | | $y=14-x$ |
> | Extremum | $A'(x)=0$, $A''<0$ | siehe [[AN-07 Kurvendiskussion]] | Maximum |
> | Definitionsbereich | Längen $>0$ | z. B. $0<x<14$ | Randwerte prüfen |

> [!important] Extremalproblem – die vier Bausteine ([[Aufgaben#Seite 24]])
> | Baustein | Bedeutung | Beispiel Rechteck, Umfang 28 cm |
> | --- | --- | --- |
> | **Hauptbedingung** | Was soll maximal/minimal werden? | $A=x\cdot y$ |
> | **Nebenbedingung** | Was ist vorgegeben? | $2x+2y=28$ |
> | **Zielfunktion** | Nebenbedingung in Hauptbedingung → **eine** Variable | $A(x)=x(14-x)=14x-x^2$ |
> | **Definitionsbereich** | sinnvolle Werte | $0<x<14$ |

## 1 · Extremalproblem lösen

**anwenden →** Zielfunktion aufstellen, Extremum bestimmen.
**brauchen →** Skizze, Formeln, Ableitung.
**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 24]]) |
| --- | --- | --- |
| 1 | Skizze, Variablen benennen | Rechteck mit Seiten $x$ und $y$ |
| 2 | Hauptbedingung | $A=x\cdot y$ soll maximal werden |
| 3 | Nebenbedingung, nach $y$ umstellen | $2x+2y=28$ → $y=14-x$ |
| 4 | Zielfunktion + Definitionsbereich | $A(x)=14x-x^2$, $0<x<14$ |
| 5 | $A'(x)=0$ | $14-2x=0$ → $x=7$ |
| 6 | Art prüfen | $A''=-2<0$ → Maximum |
| 7 | Alle gesuchten Größen | $y=7$, $A=49\ \text{cm}^2$ (Quadrat) |
| 8 | **Probe:** Randwerte, Nachbarwert | $A(0)=A(14)=0$; $A(6)=48<49$ ✓ |

```mermaid
flowchart TD
  A["Skizze + Variablen"] --> B["Hauptbedingung: was optimieren?"]
  B --> C["Nebenbedingung: was gegeben?"]
  C --> D["Zielfunktion mit einer Variablen + Definitionsbereich"]
  D --> E["Z'(x) = 0, Z'' prüfen"]
  E --> F["Randwerte vergleichen"]
  F --> G["Antwortsatz mit allen Größen"]
```

## 2 · Rechteck unter einem Graphen

**anwenden →** Eckpunkt auf dem Graphen: Höhe $=f(x)$.
**machen ↓**

| # | Schritt | Beispiel *(Ergänzung)* |
| --- | --- | --- |
| 1 | Skizze | Rechteck unter $f(x)=9-x^2$, symmetrisch zur $y$-Achse, Ecken $(\pm x\vert0)$, $(\pm x\vert f(x))$ |
| 2 | Hauptbedingung | $A=\text{Breite}\cdot\text{Höhe}=2x\cdot f(x)$ |
| 3 | Zielfunktion | $A(x)=2x(9-x^2)=18x-2x^3$, $0<x<3$ |
| 4 | $A'=0$ | $18-6x^2=0$ → $x=\sqrt3$ |
| 5 | Art | $A''(\sqrt3)=-12\sqrt3<0$ → Maximum |
| 6 | Ergebnis | $A=2\sqrt3\cdot6=12\sqrt3\approx20{,}8$ |
| 7 | **Probe:** Randwerte | $A(0)=A(3)=0$ ✓ |

> [!warning] Sonderfälle
> - Liegt das Extremum am **Rand** des Definitionsbereichs, gibt $A'=0$ es nicht an: Randwerte immer vergleichen.
> - Minimum gesucht (Material, Umfang, Abstand): $Z''>0$.
> - Abstand minimieren: $d^2$ statt $d$ ableiten spart die Wurzel *(Ergänzung)*.

## Bild dazu
Zielfunktion $A(x)=14x-x^2$ (blau) auf $0<x<14$: Maximum bei $x=7$, $A=49$.

```desmos-graph
left=-1; right=15; top=55; bottom=-5;
---
y=14x-x^2|blue|0<x<14
(7,49)|red
x=7|black|dashed
```

## Typische Fehler

> [!warning] Fehler
> ❌ Zielfunktion mit zwei Variablen abgeleitet
> ✅ Erst mit der Nebenbedingung auf **eine** Variable bringen
>
> ❌ Nur $x$ angegeben
> ✅ Alle gefragten Größen (zweite Seite, Fläche) und Antwortsatz
>
> ❌ Definitionsbereich vergessen → negative Länge als Lösung
> ✅ Lösungen außerhalb verwerfen

## Selbsttest

> [!question]- Unterschied Haupt- und Nebenbedingung?
> Haupt: was optimiert wird. Neben: was vorgegeben ist.

> [!question]- Rechteck mit Fläche $36$, Umfang minimal?
> $U(x)=2x+\frac{72}{x}$, $U'=0$ → $x=6$: Quadrat $6\times6$.

> [!question]- Warum Randwerte prüfen?
> Das größte/kleinste Ergebnis kann am Rand liegen.

## Bezug zu anderen Themen
- [[AN-07 Kurvendiskussion]]: Extremstellen.
- [[AN-19 Modellieren mit Funktionen]]: Sachkontext.
- [[AG-12 Flächen und Volumina]]: Formeln für Körper.

## Quelle
- Aufzeichnungen: [[Aufgaben#Seite 24]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
