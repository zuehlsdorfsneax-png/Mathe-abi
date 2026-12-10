---
typ: verfahren
id: AN-16a
titel: "Parameter in der Funktion"
aliases: [AN-16a]
thema: "[[AN-16 Parameter aus Fläche oder Volumen]]"
braucht: ["[[AN-13a Fläche zwischen Graph und x-Achse]]"]
pdf: "[[AN-16a Parameter in der Funktion.pdf]]"
tags: [verfahren/analysis]
---

# AN-16a Parameter in der Funktion

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-16 Parameter aus Fläche oder Volumen]] · A4-Blatt: [[AN-16a Parameter in der Funktion.pdf|PDF]]

**braucht:** [[AN-13a Fläche zwischen Graph und x-Achse]]

![[graph-parameter-k.svg|300]]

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

## 1 · Parameter in der Funktion

**anwenden →** Fläche in Abhängigkeit von $k$, dann gleichsetzen.
**brauchen →** Nullstellen (meist unabhängig von $k$).
**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 8]]) |
| --- | --- | --- |
| 1 | Nullstellen | $f_k(x)=-kx(x-8)$, $k>0$: $0$ und $8$ |
| 2 | Fläche allgemein | $\int_0^8(-kx^2+8kx)\,dx=\left[-\frac k3x^3+4kx^2\right]_0^8=\frac{256k}3$ |
| 3 | Gleichsetzen | $\frac{256k}{3}=128$ |
| 4 | Auflösen | $k=\frac32$ |
| 5 | **Probe** | $\frac{256\cdot1{,}5}{3}=128$ ✓ |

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
![[AN-16a Parameter in der Funktion.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Aufgaben#Seite 5\|Aufgaben S. 5]] | [[Aufgaben.pdf#page=5\|Seite 5 ansehen]] |
| [[Aufgaben#Seite 8\|Aufgaben S. 8]] | [[Aufgaben.pdf#page=8\|Seite 8 ansehen]] |
<!-- quellen:end -->
