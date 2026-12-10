---
typ: verfahren
id: AN-03c
titel: "Sinus – Nullstellen und Extrema"
aliases: [AN-03c]
thema: "[[AN-03 Trigonometrische Funktionen]]"
braucht: ["[[AN-03a Sinus – Eigenschaften aus dem Term]]", "[[AN-07a Extrempunkte]]"]
pdf: "[[AN-03c Sinus – Nullstellen und Extrema.pdf]]"
tags: [verfahren/analysis]
---

# AN-03c Sinus – Nullstellen und Extrema

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-03 Trigonometrische Funktionen]] · A4-Blatt: [[AN-03c Sinus – Nullstellen und Extrema.pdf|PDF]]

**braucht:** [[AN-03a Sinus – Eigenschaften aus dem Term]] · [[AN-07a Extrempunkte]]

![[graph-sinus-extrema.svg|300]]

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
> | $b$ | |
> | $c$ | Verschiebung in $x$-Richtung um $-c$ ($c>0$ nach links) |
> | $d$ | Verschiebung in $y$-Richtung, Mittellinie $y=d$ |
> 
> Ableitungskreis ([[Merkteil#Seite 8]]): $\sin\to\cos\to-\sin\to-\cos\to\sin$

## 1 · Nullstellen und Extrema

**anwenden →** $\sin x=0$ bei $x=k\pi$; $\cos x=0$ bei $x=\frac\pi2+k\pi$ ([[Merkteil#Seite 8]]).
**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 8]]) |
| --- | --- | --- |
| 1 | $f'$ bilden | $f(x)=\sin x$: $f'(x)=\cos x$ |
| 2 | $f'(x)=0$ | $x=\frac\pi2+k\pi$ |
| 3 | $f''$ einsetzen | $f''(x)=-\sin x$, $f''\left(\frac\pi2\right)=-1<0$ |
| 4 | Punkt | Hochpunkt $\left(\frac\pi2\middle\vert1\right)$ |
| 5 | **Probe:** Graph, waagerechte Tangente | ✓ ([[Merkteil#Seite 26]]) |

> [!warning] Sonderfälle
> - $\sin\left(x+\frac\pi2\right)=\cos x$ ([[Merkteil#Seite 28]]); $\sin(x+2\pi)=\sin x$ (Periode).
> - $\sin x=0{,}5$ hat in $[0;2\pi]$ **zwei** Lösungen: $\frac\pi6$ und $\pi-\frac\pi6=\frac56\pi$.
> - $2\sin(x+\pi)=-2\sin x$: Verschiebung um $\pi$ = Spiegelung ([[Grundkursfunktionstypen#Seite 2]]).

> [!warning] Aufpassen
> ❌ „$\cos\alpha=\sin(\alpha-90°)$“ ([[Merkteil#Seite 31]])
> ✅ $\cos\alpha=\sin(\alpha+90°)$
>
> ❌ „für $a>1$ gestaucht“ ([[Merkteil#Seite 27]])
> ✅ $\vert a\vert>1$ **gestreckt**, $0<\vert a\vert<1$ gestaucht
>
> ❌ TR in DEG bei $\sin(2)$
> ✅ In der Analysis RAD

## A4-Blatt
![[AN-03c Sinus – Nullstellen und Extrema.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Grundkursfunktionstypen#Seite 2\|Grundkursfunktionstypen S. 2]] | [[Grundkursfunktionstypen.pdf#page=2\|Seite 2 ansehen]] |
| [[Merkteil#Seite 8\|Merkteil S. 8]] | [[Merkteil.pdf#page=8\|Seite 8 ansehen]] |
| [[Merkteil#Seite 26\|Merkteil S. 26]] | [[Merkteil.pdf#page=26\|Seite 26 ansehen]] |
| [[Merkteil#Seite 27\|Merkteil S. 27]] | [[Merkteil.pdf#page=27\|Seite 27 ansehen]] |
| [[Merkteil#Seite 28\|Merkteil S. 28]] | [[Merkteil.pdf#page=28\|Seite 28 ansehen]] |
| [[Merkteil#Seite 29\|Merkteil S. 29]] | [[Merkteil.pdf#page=29\|Seite 29 ansehen]] |
| [[Merkteil#Seite 31\|Merkteil S. 31]] | [[Merkteil.pdf#page=31\|Seite 31 ansehen]] |
| [[Merkteil#Seite 45\|Merkteil S. 45]] | [[Merkteil.pdf#page=45\|Seite 45 ansehen]] |
<!-- quellen:end -->
