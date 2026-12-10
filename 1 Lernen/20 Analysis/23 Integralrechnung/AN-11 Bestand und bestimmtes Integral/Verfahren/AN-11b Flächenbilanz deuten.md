---
typ: verfahren
id: AN-11b
titel: "Flächenbilanz deuten"
aliases: [AN-11b]
thema: "[[AN-11 Bestand und bestimmtes Integral]]"
braucht: ["[[AN-12a Bestimmtes Integral mit dem Hauptsatz]]"]
pdf: "[[AN-11b Flächenbilanz deuten.pdf]]"
tags: [verfahren/analysis]
---

# AN-11b Flächenbilanz deuten

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-11 Bestand und bestimmtes Integral]] · A4-Blatt: [[AN-11b Flächenbilanz deuten.pdf|PDF]]

**braucht:** [[AN-12a Bestimmtes Integral mit dem Hauptsatz]]

![[graph-flaechenbilanz.svg|300]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Rechteckfläche | Breite · Höhe | Höhe = Funktionswert | Streifen unter dem Graphen |
> | Änderungsrate | $f(t)$ in $\frac{\text{Liter}}{\text{min}}$ | Rate · Zeit = Menge | Fläche = Änderung des Bestands |
> | Integral | $\int_a^bf(x)\,dx$ | „Summe von unendlich kleinen Teilen“ ([[Merkteil#Seite 15]]) | Zahl |
> | Hauptsatz | $\int_a^bf(x)\,dx=F(b)-F(a)$ | Stammfunktion: $F'=f$ | siehe [[AN-12 Stammfunktionen und Hauptsatz]] |

> [!important] Was das Integral bedeutet ([[Merkteil#Seite 13]])
> „Das bestimmte Integral beschreibt die **Flächenbilanz** zwischen Funktionsgraph und $x$-Achse im Intervall $[a;b]$.“
> - Flächen **über** der $x$-Achse zählen **positiv**, darunter **negativ**.
> - Ist $f$ eine Änderungsrate, ist das Integral die **Änderung des Bestands**:
> $$\text{Bestand}(b)=\text{Bestand}(a)+\int_a^bf(t)\,dt$$

## 1 · Flächenbilanz deuten

**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 11]]) |
| --- | --- | --- |
| 1 | Integral ausrechnen | $\int_0^4(x^3-6x^2+8x)\,dx=0$ |
| 2 | Vorzeichen/Wert deuten | $0$ heißt **nicht** „keine Fläche“ |
| 3 | Graph ansehen | Fläche über der Achse ($[0;2]$) und darunter ($[2;4]$) gleich groß |
| 4 | Fläche gesucht? | Nullstellen als Grenzen, Beträge addieren → [[AN-13 Flächenberechnung]] |
| 5 | **Probe** | $\int_0^2=4$, $\int_2^4=-4$ → Bilanz $0$ ✓ |

> [!warning] Sonderfälle
> - Integral $=$ Flächeninhalt nur, wenn der Graph auf $[a;b]$ **ganz oberhalb** der $x$-Achse liegt ([[Aufgaben#Seite 10]]).
> - Negative Rate: Bestand nimmt ab (z. B. Abfluss).
> - Maximaler Bestand dort, wo die Rate von $+$ nach $-$ wechselt.

> [!warning] Aufpassen
> ❌ Integral $=0$ → „keine Fläche“
> ✅ Flächen über und unter der Achse heben sich auf
>
> ❌ Anfangsbestand vergessen
> ✅ Bestand $=$ Anfang $+$ Integral
>
> ❌ Ober- und Untersumme bei fallender Funktion mit dem falschen Rand
> ✅ Fällt $f$, liefert der **linke** Rand die Obersumme

## A4-Blatt
![[AN-11b Flächenbilanz deuten.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Aufgaben#Seite 10\|Aufgaben S. 10]] | [[Aufgaben.pdf#page=10\|Seite 10 ansehen]] |
| [[Merkteil#Seite 11\|Merkteil S. 11]] | [[Merkteil.pdf#page=11\|Seite 11 ansehen]] |
| [[Merkteil#Seite 13\|Merkteil S. 13]] | [[Merkteil.pdf#page=13\|Seite 13 ansehen]] |
| [[Merkteil#Seite 15\|Merkteil S. 15]] | [[Merkteil.pdf#page=15\|Seite 15 ansehen]] |
<!-- quellen:end -->
