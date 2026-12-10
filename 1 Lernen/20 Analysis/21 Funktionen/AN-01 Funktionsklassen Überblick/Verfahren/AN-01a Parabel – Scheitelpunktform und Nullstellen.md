---
typ: verfahren
id: AN-01a
titel: "Parabel – Scheitelpunktform und Nullstellen"
aliases: [AN-01a]
thema: "[[AN-01 Funktionsklassen Überblick]]"
braucht: ["[[GR-01a pq-Formel]]"]
pdf: "[[AN-01a Parabel – Scheitelpunktform und Nullstellen.pdf]]"
tags: [verfahren/analysis]
---

# AN-01a Parabel – Scheitelpunktform und Nullstellen

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-01 Funktionsklassen Überblick]] · A4-Blatt: [[AN-01a Parabel – Scheitelpunktform und Nullstellen.pdf|PDF]]

**braucht:** [[GR-01a pq-Formel]]

![[graph-parabel.svg|300]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Funktion | jedem $x$ genau ein $y$ | $f(2)$: $2$ für $x$ einsetzen | $f(x)=2x$: $f(2)=4$ ([[Grundkursfunktionstypen#Seite 5]]) |
> | Wurzel/Bruch als Potenz | $\sqrt x$, $\frac1{x^3}$, $\frac1{\sqrt x}$ | $x^{1/2}$, $x^{-3}$, $x^{-1/2}$ | Potenzregel geht ([[Grundkursfunktionstypen#Seite 4]]) |
> | Grad | höchste Potenz $n$ | bestimmt Form und max. Nullstellen | $n$ Nullstellen höchstens |
> | $D$ und $W$ | erlaubte $x$ / mögliche $y$ | Bruch: Nenner $\neq0$; Wurzel, $\ln$: Argument $\ge0$ bzw. $>0$ | |

> [!important] Die Funktionstypen auf einen Blick ([[Aufgaben#Seite 33]], [[Aufgaben#Seite 29]])
> | Typ | Term | $D$ | Typisch |
> | --- | --- | --- | --- |
> | ganzrational | $a_nx^n+\ldots+a_1x+a_0$ | $\mathbb R$ | $n$ gerade: beide Enden gleich; $n$ ungerade: Enden entgegengesetzt |
> | quadratisch | $a(x-x_s)^2+y_s$ | $\mathbb R$ | Scheitel $S(x_s\vert y_s)$, $a>0$ nach oben offen |
> | Potenz | $x^r$ | je nach $r$ | $x^{-1}$: Hyperbel, Asymptoten |
> | Wurzel | $\sqrt x$ | $x\ge0$ | Umkehrung von $x^2$ ([[Merkteil#Seite 6]]) |
> | exponentiell | $a\cdot b^x$ | $\mathbb R$ | $f(0)=a$ Startwert, $b$ Wachstumsfaktor; $W=\mathbb R^+$ |
> | $e$/$\ln$ | $a\cdot e^{kx}$, $\ln x$ | $\mathbb R$ / $x>0$ | siehe [[AN-02 e- und ln-Funktion]] |
> | trigonometrisch | $a\sin(bx+c)+d$ | $\mathbb R$ | periodisch, siehe [[AN-03 Trigonometrische Funktionen]] |

## 1 · Parabel: Scheitelpunktform und Nullstellen

**anwenden →** $f(x)=a(x-x_s)^2+y_s$ ([[Merkteil#Seite 55]]).
**brauchen →** quadratische Ergänzung oder Scheitel ablesen.
**machen ↓**

| # | Schritt | Beispiel ([[Grundkursfunktionstypen#Seite 4]]) |
| --- | --- | --- |
| 1 | $a$ ausklammern | $f(x)=2x^2+2x-4=2(x^2+x-2)$ |
| 2 | Quadratisch ergänzen | $2\left((x+0{,}5)^2-0{,}25-2\right)$ |
| 3 | Ausmultiplizieren → Scheitelpunktform | $2(x+0{,}5)^2-4{,}5$, $S(-0{,}5\vert-4{,}5)$ |
| 4 | Nullstellen-Anzahl ablesen | $a>0$, $y_s<0$ → **zwei** Nullstellen |
| 5 | Nullstellen ($pq$-Formel) | $x^2+x-2=0$ → $x=1$, $x=-2$ |
| 6 | **Probe:** Scheitel in der Mitte der Nullstellen | $\frac{1+(-2)}{2}=-0{,}5$ ✓ |

> [!tip] Anzahl der Nullstellen ohne Rechnung ([[Merkteil#Seite 58]])
> | $a$ | $y_s$ | Nullstellen |
> | --- | --- | --- |
> | $>0$ | $>0$ | keine |
> | $<0$ | $<0$ | keine |
> | egal | $=0$ | genau eine |
> | $>0$ | $<0$ | zwei |
> | $<0$ | $>0$ | zwei |

> [!warning] Sonderfälle
> - $0<b<1$: Exponentialfunktion **fällt** (z. B. $(\frac12)^x$).
> - $x^{-1}=\frac1x$: $D=\mathbb R\setminus\{0\}$, $x$- und $y$-Achse sind Asymptoten.
> - Parabel mit $a<0$: nach unten offen, Scheitel ist Hochpunkt.

> [!warning] Aufpassen
> ❌ Scheitelpunktform $f(x)=(x+0{,}5)^2-4{,}5$ → Scheitel bei $x=+0{,}5$
> ✅ $(x-x_s)^2$: bei $(x+0{,}5)^2$ ist $x_s=-0{,}5$
>
> ❌ Beim Ausklammern das $a$ beim Absolutglied vergessen
> ✅ $2(\ldots-0{,}25-2)$ → $-4{,}5$, nicht $-2{,}25$
>
> ❌ $a$ und $b$ bei $a\cdot b^x$ vertauscht
> ✅ $a$ = Startwert $f(0)$, $b$ = Faktor pro Schritt

## A4-Blatt
![[AN-01a Parabel – Scheitelpunktform und Nullstellen.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Aufgaben#Seite 29\|Aufgaben S. 29]] | [[Aufgaben.pdf#page=29\|Seite 29 ansehen]] |
| [[Aufgaben#Seite 33\|Aufgaben S. 33]] | [[Aufgaben.pdf#page=33\|Seite 33 ansehen]] |
| [[Grundkursfunktionstypen#Seite 4\|Grundkursfunktionstypen S. 4]] | [[Grundkursfunktionstypen.pdf#page=4\|Seite 4 ansehen]] |
| [[Grundkursfunktionstypen#Seite 5\|Grundkursfunktionstypen S. 5]] | [[Grundkursfunktionstypen.pdf#page=5\|Seite 5 ansehen]] |
| [[Merkteil#Seite 6\|Merkteil S. 6]] | [[Merkteil.pdf#page=6\|Seite 6 ansehen]] |
| [[Merkteil#Seite 55\|Merkteil S. 55]] | [[Merkteil.pdf#page=55\|Seite 55 ansehen]] |
| [[Merkteil#Seite 58\|Merkteil S. 58]] | [[Merkteil.pdf#page=58\|Seite 58 ansehen]] |
<!-- quellen:end -->
