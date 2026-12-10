---
typ: verfahren
id: AN-11a
titel: "Ober- und Untersumme"
aliases: [AN-11a]
thema: "[[AN-11 Bestand und bestimmtes Integral]]"
braucht: []
pdf: "[[AN-11a Ober- und Untersumme.pdf]]"
tags: [verfahren/analysis]
---

# AN-11a Ober- und Untersumme

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-11 Bestand und bestimmtes Integral]] · A4-Blatt: [[AN-11a Ober- und Untersumme.pdf|PDF]]

![[graph-obersumme.svg|300]]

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

## 1 · Ober- und Untersumme (Idee)

**anwenden →** Fläche mit Rechtecken annähern ([[Aufgaben#Seite 12]]).
**brauchen →** Monotonie von $f$ (bei Monotoniewechsel wechselt die Rechteckseite).
**machen ↓**

| # | Schritt | Beispiel: $f(x)=2x+1$ auf $[0;4]$, $n=4$ |
| --- | --- | --- |
| 1 | Breite $\frac{b-a}{n}$ | $1$ |
| 2 | Untersumme: kleinster Wert je Streifen | $f$ steigt → linker Rand: $1+3+5+7=16$ |
| 3 | Obersumme: größter Wert je Streifen | rechter Rand: $3+5+7+9=24$ |
| 4 | Mehr Streifen → $U_n$ und $O_n$ rücken zusammen | Grenzwert = Integral |
| 5 | **Probe** mit Hauptsatz | $\int_0^4(2x+1)\,dx=[x^2+x]_0^4=20$, liegt zwischen 16 und 24 ✓ |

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

## Weiter mit
- [[AN-12a Bestimmtes Integral mit dem Hauptsatz]]

## A4-Blatt
![[AN-11a Ober- und Untersumme.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Aufgaben#Seite 10\|Aufgaben S. 10]] | [[Aufgaben.pdf#page=10\|Seite 10 ansehen]] |
| [[Aufgaben#Seite 12\|Aufgaben S. 12]] | [[Aufgaben.pdf#page=12\|Seite 12 ansehen]] |
| [[Merkteil#Seite 13\|Merkteil S. 13]] | [[Merkteil.pdf#page=13\|Seite 13 ansehen]] |
| [[Merkteil#Seite 15\|Merkteil S. 15]] | [[Merkteil.pdf#page=15\|Seite 15 ansehen]] |
<!-- quellen:end -->
