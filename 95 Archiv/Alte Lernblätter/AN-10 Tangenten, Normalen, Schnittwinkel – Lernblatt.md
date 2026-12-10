---
typ: lernblatt
id: AN-10
thema: "[[AN-10 Tangenten, Normalen, Schnittwinkel]]"
quellen:
  - "[[Merkteil#Seite 16]]"
  - "[[Merkteil#Seite 17]]"
  - "[[Merkteil#Seite 18]]"
  - "[[Aufgaben#Seite 17]]"
stand: 2026-12-10
---

# AN-10 Tangenten, Normalen, Schnittwinkel – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-10 Tangenten, Normalen, Schnittwinkel]] · Übung: [[AN-10 Tangenten, Normalen, Schnittwinkel – Übung]] · Karten: [[AN-10 Tangenten, Normalen, Schnittwinkel – Karteikarten]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Geradengleichung | $y=mx+n$ | $m$ Steigung, $n$ $y$-Achsenabschnitt | |
> | Steigung an $x_0$ | $f'(x_0)$ | $x_0$ in $f'$ | $m$ |
> | Punkt | $f(x_0)$ | $x_0$ in $f$ | $B(x_0\vert f(x_0))$ |
> | Steigungswinkel | $\tan\alpha=m$ | $\alpha=\tan^{-1}(m)$ (TR in DEG) | $m=\frac12$ → $26{,}57°$ ([[Merkteil#Seite 16]]) |
> | Senkrecht | $m_1\cdot m_2=-1$ | $m_n=-\frac1m$ | *(Ergänzung)* |

> [!important] Tangente und Normale ([[Merkteil#Seite 18]])
> Die Tangente berührt den Graphen in $B(x_0\vert f(x_0))$ und hat dort dieselbe Steigung:
> $$t(x_0)=f(x_0),\qquad m_t=f'(x_0)$$
> Die **Normale** steht in $B$ senkrecht auf der Tangente: $m_n=-\frac{1}{f'(x_0)}$ *(Ergänzung)*.
> In Extrempunkten ist $m=0$, in Wendepunkten ist $\vert m\vert$ maximal.

## 1 · Tangente an einer Stelle

**anwenden →** „gesuchte Stelle $x$ in $f'$ → $m$; $x$ in $f$ → $y$; in $y=mx+n$ einsetzen, $n$ allein stellen“ ([[Merkteil#Seite 17]]).
**brauchen →** $f'$.
**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 18]]) |
| --- | --- | --- |
| 1 | $f'$ bilden | $h(x)=x^3-4x$: $h'(x)=3x^2-4$ |
| 2 | $x_0$ in $f'$ → $m$ | $m=h'(1)=-1$ |
| 3 | $x_0$ in $f$ → Punkt | $h(1)=-3$, $B(1\vert-3)$ |
| 4 | In $y=mx+n$ einsetzen, $n$ ausrechnen | $-3=-1\cdot1+n$ → $n=-2$ |
| 5 | Tangente | $t(x)=-x-2$ |
| 6 | **Probe:** $t(1)=h(1)$? | $-1-2=-3$ ✓ |

## 2 · Normale *(Ergänzung)*

**anwenden →** $m_n=-\frac1m$, dann wie bei der Tangente.
**machen ↓**

| # | Schritt | Beispiel (gleiche Funktion) |
| --- | --- | --- |
| 1 | Tangentensteigung | $m=-1$ |
| 2 | Normalensteigung | $m_n=-\frac{1}{-1}=1$ |
| 3 | Punkt einsetzen | $-3=1\cdot1+n$ → $n=-4$ |
| 4 | Normale | $y=x-4$ |
| 5 | **Probe:** $m\cdot m_n=-1$ | $(-1)\cdot1=-1$ ✓ |

## 3 · Steigungs- und Schnittwinkel

**anwenden →** $\alpha=\tan^{-1}(m)$; Schnittwinkel = Differenz der Steigungswinkel.
**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 16]]) |
| --- | --- | --- |
| 1 | Steigungen an der Schnittstelle | $f(x)=(x+1)e^{-0{,}5x}$ bei $x=0$: $m_1=f'(0)=\frac12$; Gerade $y=x+1$: $m_2=1$ |
| 2 | Steigungswinkel | $\alpha=\tan^{-1}\frac12\approx26{,}57°$, $\beta=\tan^{-1}1=45°$ |
| 3 | Differenz | $\beta-\alpha\approx18{,}43°$ |
| 4 | Größer als $90°$? → $180°$ minus | nein |
| 5 | **Probe:** Skizze, spitzer Winkel | ✓ |

```mermaid
flowchart LR
  A["x0"] --> B["m = f'(x0)"]
  A --> C["y0 = f(x0)"]
  B --> D["y0 = m·x0 + n → n"]
  C --> D
  D --> E["t(x) = mx + n"]
  B --> F["Normale: m_n = −1/m"]
```

> [!warning] Sonderfälle
> - $f'(x_0)=0$: Tangente waagerecht $y=f(x_0)$; Normale senkrecht $x=x_0$.
> - Schnittwinkel $>90°$: $180°$ minus Ergebnis.
> - Tangente durch einen Punkt **außerhalb** des Graphen *(Ergänzung)*: Berührstelle $a$ unbekannt, $t$ allgemein aufstellen, Punkt einsetzen, nach $a$ lösen.

## Bild dazu
$h(x)=x^3-4x$ (blau) mit Tangente $t(x)=-x-2$ (rot) und Normale $y=x-4$ (schwarz gestrichelt) in $B(1\vert-3)$.

```desmos-graph
left=-3; right=4; top=4; bottom=-6;
---
y=x^3-4x|blue
y=-x-2|red
y=x-4|black|dashed
(1,-3)|black
```

## Typische Fehler

> [!warning] Fehler
> ❌ $x_0$ in $f$ für die Steigung eingesetzt
> ✅ Steigung aus $f'$, Punkt aus $f$
>
> ❌ Normalensteigung $-m$ oder $\frac1m$
> ✅ $-\frac1m$ (Kehrwert **und** Vorzeichen)
>
> ❌ TR in RAD beim $\tan^{-1}$
> ✅ Für Winkel in Grad auf DEG

## Selbsttest

> [!question]- Tangente an $f(x)=x^2$ bei $x_0=1$?
> $m=2$, $B(1\vert1)$ → $t(x)=2x-1$

> [!question]- Steigungswinkel bei $m=1$?
> $45°$

> [!question]- Tangentensteigung $4$. Normalensteigung?
> $-\frac14$

## Bezug zu anderen Themen
- [[AN-05 Änderungsraten und Ableitungsbegriff]]: Tangentensteigung als Grenzwert.
- [[AN-06 Ableitungsregeln]]: $f'$ bilden.
- [[AN-08 Scharen und Ortskurven]]: Tangentenscharen.
- [[AG-09 Winkel]]: Winkel in der Geometrie.

## Quelle
- Aufzeichnungen: [[Merkteil#Seite 16]], [[Merkteil#Seite 17]], [[Merkteil#Seite 18]], [[Aufgaben#Seite 17]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
