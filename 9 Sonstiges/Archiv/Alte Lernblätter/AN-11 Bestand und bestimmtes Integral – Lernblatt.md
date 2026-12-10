---
typ: lernblatt
id: AN-11
thema: "[[AN-11 Bestand und bestimmtes Integral]]"
quellen:
  - "[[Merkteil#Seite 12]]"
  - "[[Merkteil#Seite 13]]"
  - "[[Merkteil#Seite 15]]"
  - "[[Merkteil#Seite 9]]"
  - "[[Aufgaben#Seite 10]]"
  - "[[Aufgaben#Seite 11]]"
  - "[[Aufgaben#Seite 12]]"
  - "[[Aufgaben#Seite 13]]"
  - "[[Aufgaben#Seite 15]]"
stand: 2026-12-10
---

# AN-11 Bestand und bestimmtes Integral – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-11 Bestand und bestimmtes Integral]] · Übung: [[AN-11 Bestand und bestimmtes Integral – Übung]] · Karten: [[AN-11 Bestand und bestimmtes Integral – Karteikarten]]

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

## 2 · Bestand aus der Änderungsrate

**anwenden →** Anfangsbestand + Integral der Rate.
**machen ↓**

| # | Schritt | Beispiel *(Ergänzung)* |
| --- | --- | --- |
| 1 | Rate, Einheit, Anfangsbestand | Zufluss $r(t)=-0{,}5t+4$ in $\frac{\text l}{\text{min}}$, zu Beginn $100$ l |
| 2 | Integral über die Zeit | $\int_0^{10}r(t)\,dt=[-0{,}25t^2+4t]_0^{10}=15$ |
| 3 | Bestand | $100+15=115$ l nach $10$ min |
| 4 | Wann ist der Bestand maximal? | Rate wechselt von $+$ nach $-$: $r(t)=0$ → $t=8$; $100+16=116$ l |
| 5 | **Probe:** Einheiten | $\frac{\text l}{\text{min}}\cdot\text{min}=\text l$ ✓ |

## 3 · Flächenbilanz deuten

**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 11]]) |
| --- | --- | --- |
| 1 | Integral ausrechnen | $\int_0^4(x^3-6x^2+8x)\,dx=0$ |
| 2 | Vorzeichen/Wert deuten | $0$ heißt **nicht** „keine Fläche“ |
| 3 | Graph ansehen | Fläche über der Achse ($[0;2]$) und darunter ($[2;4]$) gleich groß |
| 4 | Fläche gesucht? | Nullstellen als Grenzen, Beträge addieren → [[AN-13 Flächenberechnung]] |
| 5 | **Probe** | $\int_0^2=4$, $\int_2^4=-4$ → Bilanz $0$ ✓ |

```mermaid
flowchart LR
  A{"Was ist f?"} -->|"Änderungsrate"| B["Integral = Änderung des Bestands"]
  B --> C["Bestand = Anfang + Integral"]
  A -->|"Funktion, Fläche gesucht"| D["Integral = Flächenbilanz"]
  D --> E["Vorzeichenwechsel? → aufteilen"]
```

> [!warning] Sonderfälle
> - Integral $=$ Flächeninhalt nur, wenn der Graph auf $[a;b]$ **ganz oberhalb** der $x$-Achse liegt ([[Aufgaben#Seite 10]]).
> - Negative Rate: Bestand nimmt ab (z. B. Abfluss).
> - Maximaler Bestand dort, wo die Rate von $+$ nach $-$ wechselt.

## Bild dazu
Flächenbilanz von $f(x)=x^3-6x^2+8x$ auf $[0;4]$: grüne Fläche positiv, rote negativ, zusammen $0$.

```desmos-graph
left=-0.5; right=4.5; top=4; bottom=-4;
---
y=x^3-6x^2+8x|blue
0<y<x^3-6x^2+8x|green|0<x<2
x^3-6x^2+8x<y<0|red|2<x<4
```

## Typische Fehler

> [!warning] Fehler
> ❌ Integral $=0$ → „keine Fläche“
> ✅ Flächen über und unter der Achse heben sich auf
>
> ❌ Anfangsbestand vergessen
> ✅ Bestand $=$ Anfang $+$ Integral
>
> ❌ Ober- und Untersumme bei fallender Funktion mit dem falschen Rand
> ✅ Fällt $f$, liefert der **linke** Rand die Obersumme

## Selbsttest

> [!question]- Wann ist $\int_a^bf(x)\,dx$ gleich dem Flächeninhalt?
> Wenn $f\ge0$ auf $[a;b]$.

> [!question]- $r(t)$ in $\frac{\text m^3}{\text h}$. Einheit von $\int r(t)\,dt$?
> $\text m^3$

> [!question]- $U_4=16$, $O_4=24$. Was gilt für das Integral?
> $16\le\int\le24$

## Bezug zu anderen Themen
- [[AN-05 Änderungsraten und Ableitungsbegriff]]: Ableitung = Änderungsrate.
- [[AN-12 Stammfunktionen und Hauptsatz]]: Integrale ausrechnen.
- [[AN-13 Flächenberechnung]]: echte Flächen.
- [[AN-19 Modellieren mit Funktionen]]: Sachaufgaben.

## Quelle
- Aufzeichnungen: [[Merkteil#Seite 12]], [[Merkteil#Seite 13]], [[Merkteil#Seite 15]], [[Merkteil#Seite 9]], [[Aufgaben#Seite 10]], [[Aufgaben#Seite 11]], [[Aufgaben#Seite 12]], [[Aufgaben#Seite 13]], [[Aufgaben#Seite 15]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
