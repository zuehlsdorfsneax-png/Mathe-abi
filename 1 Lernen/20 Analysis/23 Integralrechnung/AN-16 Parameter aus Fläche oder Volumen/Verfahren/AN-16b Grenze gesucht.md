---
typ: verfahren
id: AN-16b
titel: "Grenze gesucht"
aliases: [AN-16b]
thema: "[[AN-16 Parameter aus Fläche oder Volumen]]"
braucht: ["[[AN-12a Bestimmtes Integral mit dem Hauptsatz]]", "[[GR-01a pq-Formel]]"]
pdf: "[[AN-16b Grenze gesucht.pdf]]"
tags: [verfahren/analysis]
---

# AN-16b Grenze gesucht

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-16 Parameter aus Fläche oder Volumen]] · A4-Blatt: [[AN-16b Grenze gesucht.pdf|PDF]]

**braucht:** [[AN-12a Bestimmtes Integral mit dem Hauptsatz]] · [[GR-01a pq-Formel]]

![[graph-grenze.svg|300]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Integral mit Parameter | $\int_0^8-kx(x-8)\,dx$ | $k$ wie eine Zahl behandeln | $\frac{256k}{3}$ |
> | Integral mit Variable als Grenze | $\int_0^bx^2\,dx$ | $b$ einsetzen wie eine Zahl | $\frac{b^3}{3}$ |
> | Gleichung lösen | $\frac{b^3}3=9$ | umstellen, Wurzel | $b=3$ |
> | Fläche | Beträge, Nullstellen | siehe [[AN-13 Flächenberechnung]] | |

> [!important] Grundidee ([[Aufgaben#Seite 5]])
> 1. Fläche (bzw. Volumen) **allgemein** mit dem Parameter ausrechnen.
> 2. Mit dem gegebenen Wert **gleichsetzen**.
> 3. Nach dem Parameter **auflösen** und prüfen, ob die Lösung passt (z. B. $k>0$, Grenze im Intervall).

## 1 · Grenze gesucht

**anwenden →** Integral mit Variable $b$ als Grenze.
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | Integral mit Grenze $b$ | $\int_0^b(4-x)\,dx=4b-\frac{b^2}{2}$ |
| 2 | Gleichsetzen | $4b-\frac{b^2}{2}=6$ → $b^2-8b+12=0$ |
| 3 | Lösen | $b=2$ oder $b=6$ |
| 4 | Prüfen: Fläche oder Bilanz? | Nullstelle bei $4$ → nur $b=2$ liefert **Fläche** $6$; bei $b=6$ ist nur die Bilanz $6$ (Fläche $10$) |
| 5 | **Probe** | $\int_0^2(4-x)\,dx=8-2=6$ ✓ |

> [!warning] Sonderfälle
> - Mehrere Lösungen: Bedingungen prüfen ($k>0$, Grenze rechts von der unteren Grenze, Fläche statt Bilanz).
> - Gleichung 3. Grades in $b$: oft nur eine positive Lösung.
> - Parabelsegment-Formel $A=\frac23bh$ ([[Aufgaben#Seite 5]]) spart Rechnung.

> [!warning] Aufpassen
> ❌ Fläche $=$ Integral gesetzt, obwohl der Graph die Achse schneidet
> ✅ Erst Nullstellen im Intervall prüfen
>
> ❌ Negative Lösung für eine Länge übernommen
> ✅ Nur Lösungen, die zur Aufgabe passen
>
> ❌ $k$ beim Integrieren „mitintegriert“: $\int kx\,dx=\frac{k^2x^2}{2}$
> ✅ $k$ ist ein Faktor: $\frac{kx^2}{2}$

## A4-Blatt
![[AN-16b Grenze gesucht.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Aufgaben#Seite 5\|Aufgaben S. 5]] | [[Aufgaben.pdf#page=5\|Seite 5 ansehen]] |
<!-- quellen:end -->
