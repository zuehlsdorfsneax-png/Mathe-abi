---
typ: lösungen
id: AN-13
thema: "[[AN-13 Flächenberechnung]]"
uebungsblatt: "[[AN-13 Flächenberechnung – Übung]]"
geprueft: true
stand: 2026-12-10
---

# AN-13 Flächenberechnung – Lösungen

Zu: [[AN-13 Flächenberechnung – Übung]]

> [!warning] Erst selbst rechnen
> Jede Lösung ist eingeklappt und wurde mit Python (sympy) nachgerechnet. Zum Prüfen aufklappen.

## Aufgabe 1

> [!success]- Lösung Aufgabe 1
> a) Nullstellen $\pm3$: $\left[-\frac19x^3+3x\right]_{-3}^{3}=12$ → $A=12$
> b) Nullstellen $\pm2$: $\int_{-2}^2(x^2-4)\,dx=\left[\frac{x^3}3-4x\right]_{-2}^2=-\frac{32}3$ → $A=\frac{32}3$

## Aufgabe 2

> [!success]- Lösung Aufgabe 2
> Nullstellen $0,2,4$; $\int_0^2=4$, $\int_2^4=-4$
> Bilanz $0$, Fläche $8$

## Aufgabe 3

> [!success]- Lösung Aufgabe 3
> $\frac13x^2=3$ → $x=\pm3$; $\int_{-3}^3\left(3-\frac13x^2\right)dx=12$

## Aufgabe 4

> [!success]- Lösung Aufgabe 4
> $x^2=x+2$ → $x=-1$, $x=2$; $g$ oben
> $\int_{-1}^{2}(x+2-x^2)\,dx=\left[\frac{x^2}2+2x-\frac{x^3}3\right]_{-1}^2=\frac{10}3-\left(-\frac76\right)=4{,}5$

## Aufgabe 5

> [!success]- Lösung Aufgabe 5
> Nullstellen $-1,0,1$; Graph punktsymmetrisch
> $\int_0^1(x^3-x)\,dx=\frac14-\frac12=-\frac14$ → $A=2\cdot\frac14=\frac12$

## Aufgabe 6

> [!success]- Lösung Aufgabe 6
> a) $f(x)=\frac1{50}x(x-10)^2$: Nullstellen $0$ und $10$ (doppelt) → $f\ge0$ auf $[0;10]$; $A_1=\int_0^{10}f\,dx=\frac{50}3$
> b) $f=g$ → $x=0,5,10$; $\int_0^5(f-g)\,dx=\frac{25}8$, $\int_5^{10}(f-g)\,dx=-\frac{25}8$ → $A_2=\frac{25}4=6{,}25$

## Aufgabe 7

> [!success]- Lösung Aufgabe 7
> $A=\int_{-\sqrt{h/a}}^{\sqrt{h/a}}(h-ax^2)\,dx=2\left[hx-\frac a3x^3\right]_0^{\sqrt{h/a}}=2\left(h\sqrt{\tfrac ha}-\tfrac h3\sqrt{\tfrac ha}\right)=\frac43h\sqrt{\tfrac ha}$
> $\frac23\cdot b\cdot h=\frac23\cdot2\sqrt{\tfrac ha}\cdot h=\frac43h\sqrt{\tfrac ha}$ ✓

## Aufgabe 8

> [!success]- Lösung Aufgabe 8
> $\int_0^8(-kx^2+8kx)\,dx=\left[-\frac k3x^3+4kx^2\right]_0^8=-\frac{512k}3+256k=\frac{256k}{3}$
