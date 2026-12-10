---
typ: lernblatt
id: AN-03
thema: "[[AN-03 Trigonometrische Funktionen]]"
quellen:
  - "[[Merkteil#Seite 7]]"
  - "[[Merkteil#Seite 8]]"
  - "[[Merkteil#Seite 26]]"
  - "[[Merkteil#Seite 27]]"
  - "[[Merkteil#Seite 28]]"
  - "[[Merkteil#Seite 29]]"
  - "[[Merkteil#Seite 31]]"
  - "[[Merkteil#Seite 32]]"
  - "[[Merkteil#Seite 45]]"
  - "[[Grundkursfunktionstypen#Seite 2]]"
stand: 2026-12-10
---

# AN-03 Trigonometrische Funktionen – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-03 Trigonometrische Funktionen]] · Übung: [[AN-03 Trigonometrische Funktionen – Übung]] · Karten: [[AN-03 Trigonometrische Funktionen – Karteikarten]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Grad → Bogenmaß | $\alpha=135°$ | $b=\alpha\cdot\frac{\pi}{180°}$ | $\frac34\pi$ ([[Merkteil#Seite 29]]) |
> | Bogenmaß → Grad | $b=\frac{2}{3}\pi$ | $\alpha=b\cdot\frac{180°}{\pi}$ | $120°$ |
> | Einheitskreis | Punkt $P(\cos\alpha\vert\sin\alpha)$ | Werte zwischen $-1$ und $1$ | ([[Merkteil#Seite 45]]) |
> | TR | Analysis: Modus **RAD** | Geometrie: DEG | sonst falsche Werte |
> | Merkwerte | $\sin0=0$, $\sin\frac\pi2=1$, $\sin\pi=0$, $\sin\frac\pi6=0{,}5$ | | |

> [!important] Allgemeine Sinusfunktion ([[Merkteil#Seite 27]], [[Grundkursfunktionstypen#Seite 2]])
> $$f(x)=a\cdot\sin\big(b(x+c)\big)+d$$
> | Parameter | Wirkung |
> | --- | --- |
> | $a$ | Amplitude $\vert a\vert$: Streckung in $y$-Richtung ($\vert a\vert>1$ gestreckt, $0<\vert a\vert<1$ gestaucht); $a<0$ spiegelt an der $x$-Achse |
> | $b$ | Periode $p=\frac{2\pi}{b}$ *(Ergänzung)* |
> | $c$ | Verschiebung in $x$-Richtung um $-c$ ($c>0$ nach links) |
> | $d$ | Verschiebung in $y$-Richtung, Mittellinie $y=d$ |
>
> Ableitungskreis ([[Merkteil#Seite 8]]): $\sin\to\cos\to-\sin\to-\cos\to\sin$

## 1 · Eigenschaften aus dem Term ablesen

**anwenden →** $a$, $b$, $c$, $d$ ablesen.
**brauchen →** Form $a\sin(b(x+c))+d$ (ggf. $b$ ausklammern).
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | Parameter ablesen | $f(x)=3\sin(2x)+1$: $a=3$, $b=2$, $c=0$, $d=1$ |
| 2 | Amplitude | $3$ |
| 3 | Periode | $p=\frac{2\pi}{2}=\pi$ |
| 4 | Wertebereich $[d-\vert a\vert;\,d+\vert a\vert]$ | $[-2;4]$ |
| 5 | **Probe:** Wert einsetzen | $f\left(\frac\pi4\right)=3\cdot1+1=4$ = Maximum ✓ |

## 2 · Funktionsterm aus dem Graphen

**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | Mittellinie → $d$ | zwischen $-1$ und $3$ → $d=1$ |
| 2 | Abstand Max–Mittellinie → $a$ | $3-1=2$ → $a=2$ |
| 3 | Periode ablesen → $b=\frac{2\pi}{p}$ | $p=4\pi$ → $b=\frac12$ |
| 4 | Startet wie $\sin$ (auf der Mittellinie, steigend)? → $c=0$ | ✓ |
| 5 | Term | $f(x)=2\sin(0{,}5x)+1$ |
| 6 | **Probe:** Hochpunkt bei $\frac p4=\pi$ | $f(\pi)=2\cdot1+1=3$ ✓ |

## 3 · Nullstellen und Extrema

**anwenden →** $\sin x=0$ bei $x=k\pi$; $\cos x=0$ bei $x=\frac\pi2+k\pi$ ([[Merkteil#Seite 8]]).
**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 8]]) |
| --- | --- | --- |
| 1 | $f'$ bilden | $f(x)=\sin x$: $f'(x)=\cos x$ |
| 2 | $f'(x)=0$ | $x=\frac\pi2+k\pi$ |
| 3 | $f''$ einsetzen | $f''(x)=-\sin x$, $f''\left(\frac\pi2\right)=-1<0$ |
| 4 | Punkt | Hochpunkt $\left(\frac\pi2\middle\vert1\right)$ |
| 5 | **Probe:** Graph, waagerechte Tangente | ✓ ([[Merkteil#Seite 26]]) |

```mermaid
flowchart LR
  A["Graph"] --> B["Mittellinie → d"]
  B --> C["Max − d → a"]
  C --> D["Periode p → b = 2π/p"]
  D --> E["Start verschoben? → c"]
```

> [!warning] Sonderfälle
> - $\sin\left(x+\frac\pi2\right)=\cos x$ ([[Merkteil#Seite 28]]); $\sin(x+2\pi)=\sin x$ (Periode).
> - $\sin x=0{,}5$ hat in $[0;2\pi]$ **zwei** Lösungen: $\frac\pi6$ und $\pi-\frac\pi6=\frac56\pi$.
> - $2\sin(x+\pi)=-2\sin x$: Verschiebung um $\pi$ = Spiegelung ([[Grundkursfunktionstypen#Seite 2]]).

## Bild dazu
$\sin x$ (blau), $3\sin(2x)+1$ (lila) und die Ableitung $\cos x$ (rot).

```desmos-graph
left=-0.5; right=7; top=4.5; bottom=-2.5;
---
y=\sin(x)|blue
y=3\sin(2x)+1|purple
y=\cos(x)|red|dashed
y=1|black|dashed
```

## Typische Fehler

> [!warning] Fehler
> ❌ „$\cos\alpha=\sin(\alpha-90°)$“ ([[Merkteil#Seite 31]])
> ✅ $\cos\alpha=\sin(\alpha+90°)$
>
> ❌ „für $a>1$ gestaucht“ ([[Merkteil#Seite 27]])
> ✅ $\vert a\vert>1$ **gestreckt**, $0<\vert a\vert<1$ gestaucht
>
> ❌ TR in DEG bei $\sin(2)$
> ✅ In der Analysis RAD

## Selbsttest

> [!question]- Periode von $\sin(3x)$?
> $\frac{2\pi}{3}$

> [!question]- $(\cos x)'$?
> $-\sin x$

> [!question]- Wo hat $\cos x$ in $[0;2\pi]$ Nullstellen?
> $\frac\pi2$ und $\frac32\pi$

## Bezug zu anderen Themen
- [[AN-06 Ableitungsregeln]]: $\sin(ax+b)'=a\cos(ax+b)$.
- [[AN-12 Stammfunktionen und Hauptsatz]]: $\int\sin x\,dx=-\cos x+C$.
- [[AN-19 Modellieren mit Funktionen]]: periodische Vorgänge.

## Quelle
- Aufzeichnungen: [[Merkteil#Seite 7]], [[Merkteil#Seite 8]], [[Merkteil#Seite 26]], [[Merkteil#Seite 27]], [[Merkteil#Seite 28]], [[Merkteil#Seite 29]], [[Merkteil#Seite 31]], [[Merkteil#Seite 32]], [[Merkteil#Seite 45]], [[Grundkursfunktionstypen#Seite 2]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
