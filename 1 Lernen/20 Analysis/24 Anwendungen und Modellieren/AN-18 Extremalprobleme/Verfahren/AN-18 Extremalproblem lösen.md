---
typ: verfahren
id: AN-18
titel: "Extremalproblem lösen"
aliases: [AN-18]
thema: "[[AN-18 Extremalprobleme]]"
braucht: ["[[AN-07a Extrempunkte]]"]
pdf: "[[AN-18 Extremalproblem lösen.pdf]]"
tags: [verfahren/analysis]
---

# AN-18 Extremalproblem lösen

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-18 Extremalprobleme]] · A4-Blatt: [[AN-18 Extremalproblem lösen.pdf|PDF]]

**braucht:** [[AN-07a Extrempunkte]]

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

> [!warning] Sonderfälle
> - Liegt das Extremum am **Rand** des Definitionsbereichs, gibt $A'=0$ es nicht an: Randwerte immer vergleichen.
> - Minimum gesucht (Material, Umfang, Abstand): $Z''>0$.

> [!warning] Aufpassen
> ❌ Zielfunktion mit zwei Variablen abgeleitet
> ✅ Erst mit der Nebenbedingung auf **eine** Variable bringen
>
> ❌ Nur $x$ angegeben
> ✅ Alle gefragten Größen (zweite Seite, Fläche) und Antwortsatz
>
> ❌ Definitionsbereich vergessen → negative Länge als Lösung
> ✅ Lösungen außerhalb verwerfen

## A4-Blatt
![[AN-18 Extremalproblem lösen.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Aufgaben#Seite 24\|Aufgaben S. 24]] | [[Aufgaben.pdf#page=24\|Seite 24 ansehen]] |
<!-- quellen:end -->
