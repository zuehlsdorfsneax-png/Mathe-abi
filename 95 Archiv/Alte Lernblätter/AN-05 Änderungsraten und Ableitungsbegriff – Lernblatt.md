---
typ: lernblatt
id: AN-05
thema: "[[AN-05 Änderungsraten und Ableitungsbegriff]]"
quellen:
  - "[[Aufgaben#Seite 25]]"
  - "[[Aufgaben#Seite 26]]"
  - "[[Aufgaben#Seite 27]]"
  - "[[Aufgaben#Seite 28]]"
  - "[[Aufgaben#Seite 31]]"
  - "[[Aufgaben#Seite 32]]"
  - "[[Aufgaben#Seite 33]]"
  - "[[Aufgaben#Seite 34]]"
  - "[[Aufgaben#Seite 35]]"
stand: 2026-12-10
---

# AN-05 Änderungsraten und Ableitungsbegriff – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-05 Änderungsraten und Ableitungsbegriff]] · Übung: [[AN-05 Änderungsraten und Ableitungsbegriff – Übung]] · Karten: [[AN-05 Änderungsraten und Ableitungsbegriff – Karteikarten]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Steigung einer Geraden | zwei Punkte | $m=\frac{y_2-y_1}{x_2-x_1}$ | Sekantensteigung |
> | Binomische Formel | $(x_0+h)^2$ | $x_0^2+2x_0h+h^2$ | für die h-Methode |
> | $h$ kürzen | $\frac{h+h^2}{h}$ | $h$ ausklammern, kürzen | $1+h$ ([[Aufgaben#Seite 34]]) |
> | Grenzwert | $h\to0$ | $h$ durch $0$ ersetzen (erst nach dem Kürzen!) | $1$ |

> [!important] Zwei Änderungsraten ([[Aufgaben#Seite 33]])
> | | Formel | Bedeutung |
> | --- | --- | --- |
> | **mittlere** Änderungsrate | $m=\dfrac{f(b)-f(a)}{b-a}$ | Steigung der Sekante, Durchschnitt auf $[a;b]$ |
> | **lokale** (momentane) Änderungsrate | $f'(x_0)=\lim\limits_{h\to0}\dfrac{f(x_0+h)-f(x_0)}{h}$ | Steigung der Tangente an einer Stelle |
>
> Bei Weg–Zeit: mittlere Rate = Durchschnittsgeschwindigkeit, lokale Rate = Momentangeschwindigkeit.

## 1 · Mittlere Änderungsrate

**anwenden →** Differenzenquotient.
**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 26]]) |
| --- | --- | --- |
| 1 | Intervall $[a;b]$ festlegen | $s(t)=0{,}8t^2$, $[0;1]$ |
| 2 | Funktionswerte | $s(0)=0$, $s(1)=0{,}8$ |
| 3 | Differenzenquotient | $\frac{0{,}8-0}{1-0}=0{,}8$ |
| 4 | Mit Einheit deuten | mittlere Geschwindigkeit $0{,}8\ \frac{\text m}{\text s}$ |
| 5 | **Probe:** Vorzeichen passt zum Graphen | steigend → positiv ✓ |

## 2 · Lokale Änderungsrate mit der h-Methode

**anwenden →** $\lim\limits_{h\to0}\frac{f(x_0+h)-f(x_0)}{h}$.
**brauchen →** Binomische Formeln, Kürzen.
**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 35]]) |
| --- | --- | --- |
| 1 | $f(x_0+h)$ aufschreiben | $f(x)=3x^2$, $x_0=2$: $f(2+h)=3(2+h)^2$ |
| 2 | Ausmultiplizieren | $3(4+4h+h^2)=12+12h+3h^2$ |
| 3 | $f(x_0)$ abziehen | $12h+3h^2$ |
| 4 | Durch $h$ teilen (kürzen) | $12+3h$ |
| 5 | $h\to0$ | $f'(2)=12$ |
| 6 | **Probe** mit Ableitungsregel | $f'(x)=6x$, $f'(2)=12$ ✓ |

> [!tip] Momentangeschwindigkeit ([[Aufgaben#Seite 26]])
> $s(t)=0{,}8t^2$: $\frac{0{,}8(t+h)^2-0{,}8t^2}{h}=1{,}6t+0{,}8h\to1{,}6t$.
> Wo ist $s=4$? $t=\sqrt5\approx2{,}24$ → $v\approx1{,}6\cdot2{,}24\approx3{,}58\ \frac{\text m}{\text s}$.

## 3 · Lokale Rate näherungsweise (Tabelle)

**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 28]]) |
| --- | --- | --- |
| 1 | Kleine $h$ wählen | $f(x)=2^x$, $x_0=0$: $h=0{,}1;\ 0{,}01;\ 0{,}001$ |
| 2 | Differenzenquotienten | $\frac{2^{0{,}1}-1}{0{,}1}\approx0{,}718$, $\frac{2^{0{,}01}-1}{0{,}01}\approx0{,}696$, $\approx0{,}693$ |
| 3 | Wert, dem sie sich nähern | $f'(0)\approx0{,}693=\ln2$ |
| 4 | **Probe** mit Regel | $(2^x)'=\ln2\cdot2^x$, bei $0$: $\ln2$ ✓ |

```mermaid
flowchart LR
  A{"Was ist gefragt?"} -->|"Durchschnitt / zwischen a und b"| B["(f(b) − f(a)) / (b − a)"]
  A -->|"momentan / an der Stelle"| C["f'(x0): h-Methode oder Ableitungsregel"]
```

> [!warning] Sonderfälle
> - Mittlere Rate $=0$: gleiche Werte an beiden Enden, die Funktion kann dazwischen trotzdem steigen und fallen.
> - $h$ erst gegen $0$ gehen lassen, **nachdem** gekürzt wurde (sonst $\frac00$).
> - Bei Wachstum $N(t)=200\cdot1{,}08^t$ wachsen die Zuwächse: $16$; $17{,}28$; $18{,}66$ ([[Aufgaben#Seite 26]]).

## Bild dazu
$f(x)=x^2$ (blau): Sekante durch $(0{,}5\vert0{,}25)$ und $(2\vert4)$ (schwarz gestrichelt, Steigung $2{,}5$) und Tangente bei $x_0=0{,}5$ (rot, Steigung $1$).

```desmos-graph
left=-1; right=3; top=5; bottom=-1;
---
y=x^2|blue
y=2.5x-1|black|dashed
y=x-0.25|red
(0.5,0.25)|black
(2,4)|black
```

## Typische Fehler

> [!warning] Fehler
> ❌ Bei $s(t)=0{,}8t^2$ im Zähler $-t_0$ statt $-0{,}8t_0^2$ abgezogen ([[Aufgaben#Seite 31]]) → falsches Ergebnis $1{,}4$
> ✅ Immer den **ganzen** Funktionswert $f(x_0)$ abziehen: $s'(1)=1{,}6$
>
> ❌ $h=0$ sofort eingesetzt → $\frac00$
> ✅ Erst kürzen
>
> ❌ Mittlere und lokale Rate verwechselt
> ✅ „durchschnittlich, im Zeitraum“ → mittlere; „im Moment, zum Zeitpunkt“ → lokale

## Selbsttest

> [!question]- Mittlere Änderungsrate von $x^3+2x$ auf $[1;2]$?
> $\frac{12-3}{1}=9$

> [!question]- Was ist $\lim\limits_{h\to0}\frac{h+h^2}{h}$?
> $1$

> [!question]- Momentangeschwindigkeit bei $s(t)=\frac12t^2$ nach $5$ s?
> $s'(t)=t$ → $5\ \frac{\text m}{\text s}$

## Bezug zu anderen Themen
- [[AN-06 Ableitungsregeln]]: schneller als die h-Methode.
- [[AN-10 Tangenten, Normalen, Schnittwinkel]]: Tangentensteigung.
- [[AN-11 Bestand und bestimmtes Integral]]: aus der Änderungsrate zurück zum Bestand.

## Quelle
- Aufzeichnungen: [[Aufgaben#Seite 25]], [[Aufgaben#Seite 26]], [[Aufgaben#Seite 27]], [[Aufgaben#Seite 28]], [[Aufgaben#Seite 31]], [[Aufgaben#Seite 32]], [[Aufgaben#Seite 33]], [[Aufgaben#Seite 34]], [[Aufgaben#Seite 35]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
