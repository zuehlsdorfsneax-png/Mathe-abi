---
typ: lernblatt
id: GR-01
thema: "[[GR-01 Gleichungen lösen]]"
quellen:
  - "[[Merkteil#Seite 50]]"
  - "[[Merkteil#Seite 51]]"
  - "[[Merkteil#Seite 52]]"
  - "[[Merkteil#Seite 54]]"
  - "[[Merkteil#Seite 59]]"
  - "[[Aufgaben#Seite 27]]"
  - "[[Aufgaben#Seite 30]]"
stand: 2026-12-10
---

# GR-01 Gleichungen lösen – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[GR-01 Gleichungen lösen]] · Übung: [[GR-01 Gleichungen lösen – Übung]] · Karten: [[GR-01 Gleichungen lösen – Karteikarten]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Satz vom Nullprodukt | $a\cdot b=0$ | $a=0$ oder $b=0$ | jeden Faktor einzeln $=0$ |
> | Normalform | $2x^2+4x+8=0$ | durch $a$ teilen | $x^2+2x+4=0$ ([[Merkteil#Seite 54]]) |
> | Diskriminante | $D=\left(\frac p2\right)^2-q$ | $D>0$: zwei, $D=0$: eine, $D<0$: keine Lösung | |
> | Faktorisierte Form | $f(x)=a(x-x_1)(x-x_2)$ | Nullstellen direkt ablesen | ([[Merkteil#Seite 51]]) |

> [!important] Welches Verfahren?
> | Gleichung | Verfahren |
> | --- | --- |
> | $x^2=c$ | Wurzel ziehen, $\pm$ nicht vergessen ($x^2-2{,}25=0$ → $x=\pm1{,}5$) |
> | $x^2+px+q=0$ | $pq$-Formel: $x_{1,2}=-\frac p2\pm\sqrt{\left(\frac p2\right)^2-q}$ |
> | kein Absolutglied ($2x^3+5{,}6x^2+3{,}92x$) | $x$ ausklammern, Nullprodukt |
> | Grad 3 mit Absolutglied | Nullstelle raten, Polynomdivision |
> | nur $x^4$ und $x^2$ | Substitution $z=x^2$ *(Ergänzung)* |

## 1 · $pq$-Formel

**anwenden →** $x_{1,2}=-\frac p2\pm\sqrt{\left(\frac p2\right)^2-q}$ ([[Merkteil#Seite 54]]).
**brauchen →** Normalform $x^2+px+q=0$.
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | Alles auf eine Seite, durch $a$ teilen | $2x^2-8x-10=0$ → $x^2-4x-5=0$ |
| 2 | $p$ und $q$ ablesen (mit Vorzeichen!) | $p=-4$, $q=-5$ |
| 3 | Diskriminante | $D=4+5=9>0$ → zwei Lösungen |
| 4 | Einsetzen | $x=2\pm3$ → $x_1=5$, $x_2=-1$ |
| 5 | **Probe** | $25-20-5=0$ ✓, $1+4-5=0$ ✓ |

## 2 · Ausklammern und Nullprodukt

**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 27]]) |
| --- | --- | --- |
| 1 | Gemeinsamen Faktor ausklammern | $2x^3+5{,}6x^2+3{,}92x=x(2x^2+5{,}6x+3{,}92)$ |
| 2 | Erster Faktor $=0$ | $x=0$ |
| 3 | Klammer: durch 2, $pq$-Formel | $x^2+2{,}8x+1{,}96=0$, $D=1{,}96-1{,}96=0$ |
| 4 | Lösung | $x=-1{,}4$ (doppelt) |
| 5 | **Probe** | $x^2+2{,}8x+1{,}96=(x+1{,}4)^2$ ✓ |

## 3 · Polynomdivision

**anwenden →** eine Nullstelle $x_0$ raten, durch $(x-x_0)$ teilen.
**brauchen →** Teiler des Absolutglieds probieren ($\pm1,\pm2,\ldots$).
**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 30]]) |
| --- | --- | --- |
| 1 | Nullstelle raten | $f(x)=x^3-2x^2-x+2$: $f(1)=0$ ✓ |
| 2 | Teilen durch $(x-1)$ | $(x^3-2x^2-x+2):(x-1)=x^2-x-2$ |
| 3 | Restpolynom lösen | $pq$: $x=2$, $x=-1$ |
| 4 | Faktorisieren | $f(x)=(x-1)(x+1)(x-2)$ |
| 5 | **Probe:** Rest der Division $0$ | ✓ |

> [!example] Schema Polynomdivision
> $$\begin{array}{l}(x^3-2x^2-x+2):(x-1)=x^2-x-2\\ \underline{-(x^3-x^2)}\\ \quad -x^2-x\\ \quad \underline{-(-x^2+x)}\\ \qquad -2x+2\\ \qquad \underline{-(-2x+2)}\\ \qquad\qquad 0\end{array}$$

```mermaid
flowchart TD
  A{"Gleichung f(x) = 0"} -->|"Grad 2"| B["pq-Formel (vorher durch a)"]
  A -->|"kein Absolutglied"| C["x ausklammern, Nullprodukt"]
  A -->|"Grad 3, Absolutglied da"| D["raten → Polynomdivision → pq"]
  A -->|"nur x⁴, x², Zahl"| E["z = x², pq, zurück: x = ±√z"]
```

> [!warning] Sonderfälle
> - $D<0$: keine reelle Lösung ($x^2+2x+4=0$ → $x=-1\pm\sqrt{-3}$, [[Merkteil#Seite 54]]).
> - Niemals durch $x$ teilen: dabei geht die Lösung $x=0$ verloren.
> - Quadratische Ergänzung als Alternative ([[Merkteil#Seite 50]]): „Hälfte von $b$, Vorzeichen übernehmen“: $x^2+8x-4=(x+4)^2-20$.

## Bild dazu
$f(x)=x^3-2x^2-x+2=(x-1)(x+1)(x-2)$ (blau) mit den drei Nullstellen.

```desmos-graph
left=-2; right=3; top=3; bottom=-3;
---
y=x^3-2x^2-x+2|blue
(-1,0)|red
(1,0)|red
(2,0)|red
```

## Typische Fehler

> [!warning] Fehler
> ❌ $2x^2+6x+4=2(x+1{,}5)^2+1$ ([[Merkteil#Seite 52]])
> ✅ $2\left((x+1{,}5)^2-2{,}25+2\right)=2(x+1{,}5)^2-0{,}5$
>
> ❌ $pq$-Formel ohne vorher durch $a$ zu teilen
> ✅ Erst Normalform
>
> ❌ Bei $x^2=2{,}25$ nur $x=1{,}5$
> ✅ $x=\pm1{,}5$

## Selbsttest

> [!question]- $x^2-6x+9=0$. Wie viele Lösungen?
> $D=9-9=0$ → eine: $x=3$

> [!question]- Erster Schritt bei $x^3-4x=0$?
> $x$ ausklammern: $x(x^2-4)=0$ → $0,\pm2$

> [!question]- $f(x)=\frac12(x-1)(x-2)$. Nullstellen?
> $1$ und $2$

## Bezug zu anderen Themen
- [[AN-07 Kurvendiskussion]]: Nullstellen, Extremstellen.
- [[AN-01 Funktionsklassen Überblick]]: Scheitelpunktform.
- [[GR-02 Exponential- und Logarithmusgleichungen]]: andere Gleichungstypen.
- [[GR-04 Lineare Gleichungssysteme (Gauß)]]: mehrere Unbekannte.

## Quelle
- Aufzeichnungen: [[Merkteil#Seite 50]], [[Merkteil#Seite 51]], [[Merkteil#Seite 52]], [[Merkteil#Seite 54]], [[Merkteil#Seite 59]], [[Aufgaben#Seite 27]], [[Aufgaben#Seite 30]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
