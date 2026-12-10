---
typ: lösungen
id: AN-07
thema: "[[AN-07 Kurvendiskussion]]"
uebungsblatt: "[[AN-07 Kurvendiskussion – Übung]]"
geprueft: true
stand: 2026-12-10
---

# AN-07 Kurvendiskussion – Lösungen

Zu: [[AN-07 Kurvendiskussion – Übung]]

> [!warning] Erst selbst rechnen
> Jede Lösung ist eingeklappt und wurde mit Python (sympy) nachgerechnet. Zum Prüfen aufklappen.

## Aufgabe 1

> [!success]- Lösung Aufgabe 1
> a) nur gerade Exponenten → achsensymmetrisch zur $y$-Achse
> b) nur ungerade Exponenten → punktsymmetrisch zum Ursprung
> c) gemischt → keine einfache Symmetrie

## Aufgabe 2

> [!success]- Lösung Aufgabe 2
> $f'(x)=4x^3-8x=4x(x^2-2)=0$ → $x=0$, $x=\pm\sqrt2$
> $f''(x)=12x^2-8$: $f''(0)=-8<0$ → $H(0\vert0)$; $f''(\pm\sqrt2)=16>0$ → $T_{1,2}(\pm\sqrt2\vert-4)$
> $f''(x)=0$ → $x=\pm\sqrt{\frac23}$, $f^{\prime\prime\prime}(x)=24x\neq0$ → $W_{1,2}\left(\pm\sqrt{\tfrac23}\middle\vert-\tfrac{20}{9}\right)$

## Aufgabe 3

> [!success]- Lösung Aufgabe 3
> $f(1)=0$; $(x^3-2x^2-x+2):(x-1)=x^2-x-2$ → $x=-1$, $x=2$
> Nullstellen: $-1$, $1$, $2$

## Aufgabe 4

> [!success]- Lösung Aufgabe 4
> $f'(x)=3x^2-4x-1=0$ → $x=\frac{2\pm\sqrt7}{3}$
> $f''(x)=6x-4$: $x\approx-0{,}22$: $f''<0$ → $H(-0{,}22\vert2{,}11)$; $x\approx1{,}55$: $f''>0$ → $T(1{,}55\vert-0{,}63)$
> $f''=0$ → $x=\frac23$, $W\left(\frac23\middle\vert\frac{20}{27}\right)$

## Aufgabe 5

> [!success]- Lösung Aufgabe 5
> $f'(x)=-0{,}006x^2+0{,}12x=-0{,}006x(x-20)=0$ → $x=0$, $x=20$
> $f''(x)=-0{,}012x+0{,}12$: $f''(0)=0{,}12>0$ → $T(0\vert1)$; $f''(20)=-0{,}12<0$ → $H(20\vert9)$
> $f''(x)=0$ → $x=10$, $f^{\prime\prime\prime}=-0{,}012\neq0$ → $W(10\vert5)$

## Aufgabe 6

> [!success]- Lösung Aufgabe 6
> $f'(x)=(8x-4x^2)e^{-x}=4x(2-x)e^{-x}=0$ → $x=0$, $x=2$
> $f''(x)=(4x^2-16x+8)e^{-x}$: $f''(0)=8>0$ → $T(0\vert0)$; $f''(2)=-8e^{-2}<0$ → $H(2\vert16e^{-2})\approx H(2\vert2{,}17)$

## Aufgabe 7

> [!success]- Lösung Aufgabe 7
> $S_y(0\vert2)$; $f(x)=0$ → $x=-2$ (e-Term nie 0): $N(-2\vert0)$
> $f'(x)=(x+3)e^x=0$ → $x=-3$; $f''(x)=(x+4)e^x$, $f''(-3)=e^{-3}>0$ → $T(-3\vert-e^{-3})\approx T(-3\vert-0{,}05)$
> $x\to-\infty$: $e^x\to0$ gewinnt → $f(x)\to0$ (von unten)

## Aufgabe 8

> [!success]- Lösung Aufgabe 8
> $x^2-4x+2=0$ → $x=2\pm\sqrt2$
> $W_1(0{,}59\vert0{,}76)$, $W_2(3{,}41\vert1{,}53)$ (Vorzeichenwechsel von $f''$, da einfache Nullstellen)

## Aufgabe 9

> [!success]- Lösung Aufgabe 9
> $m=\frac{f(20)-f(0)}{20}=\frac{9-1}{20}=0{,}4$
> $-0{,}006x^2+0{,}12x=0{,}4$ → $x^2-20x+66{,}\overline6=0$ → $x=10\pm\sqrt{33{,}\overline3}$
> $x\approx4{,}23$ und $x\approx15{,}77$
