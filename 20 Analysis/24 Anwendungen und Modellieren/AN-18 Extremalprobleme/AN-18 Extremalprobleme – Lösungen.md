---
typ: lösungen
id: AN-18
thema: "[[AN-18 Extremalprobleme]]"
uebungsblatt: "[[AN-18 Extremalprobleme – Übung]]"
geprueft: true
stand: 2026-12-10
---

# AN-18 Extremalprobleme – Lösungen

Zu: [[AN-18 Extremalprobleme – Übung]]

> [!warning] Erst selbst rechnen
> Jede Lösung ist eingeklappt und wurde mit Python (sympy) nachgerechnet. Zum Prüfen aufklappen.

## Aufgabe 1

> [!success]- Lösung Aufgabe 1
> $A=xy$, $2x+2y=28$ → $y=14-x$; $A(x)=14x-x^2$, $0<x<14$
> $A'=14-2x=0$ → $x=7$; $A''=-2<0$ → Maximum; Quadrat $7\times7$, $A=49\ \text{cm}^2$

## Aufgabe 2

> [!success]- Lösung Aufgabe 2
> $P(x)=x(10-x)=10x-x^2$; $P'=10-2x=0$ → $x=5$; beide Zahlen $5$, $P=25$

## Aufgabe 3

> [!success]- Lösung Aufgabe 3
> $xy=36$ → $y=\frac{36}{x}$; $U(x)=2x+\frac{72}{x}$, $x>0$
> $U'=2-\frac{72}{x^2}=0$ → $x=6$; $U''=\frac{144}{x^3}>0$ → Minimum; $6\times6$, $U=24$ cm

## Aufgabe 4

> [!success]- Lösung Aufgabe 4
> $A(x)=2x(9-x^2)=18x-2x^3$, $0<x<3$
> $A'=18-6x^2=0$ → $x=\sqrt3$; $A''=-12x<0$ → Maximum
> $A=2\sqrt3\cdot6=12\sqrt3\approx20{,}8$

## Aufgabe 5

> [!success]- Lösung Aufgabe 5
> $V(x)=x(12-2x)^2$, $0<x<6$
> $V'(x)=(12-2x)^2-4x(12-2x)=(12-2x)(12-6x)=0$ → $x=2$ ($x=6$ ist Rand, $V=0$)
> $V(2)=2\cdot64=128\ \text{cm}^3$

## Aufgabe 6

> [!success]- Lösung Aufgabe 6
> $2x+y=40$ → $y=40-2x$; $A(x)=x(40-2x)=40x-2x^2$, $0<x<20$
> $A'=40-4x=0$ → $x=10$, $y=20$; $A''=-4<0$; $A=200\ \text m^2$

## Aufgabe 7

> [!success]- Lösung Aufgabe 7
> $d^2=x^4-3x^2+4$; $(d^2)'=4x^3-6x=0$ → $x^2=1{,}5$ → $x=\sqrt{1{,}5}\approx1{,}22$
> Punkt $(1{,}22\vert1{,}5)$, $d=\sqrt{1{,}75}\approx1{,}32$

## Aufgabe 8

> [!success]- Lösung Aufgabe 8
> $V=\pi r^2h=1000$ → $h=\frac{1000}{\pi r^2}$; $O(r)=2\pi r^2+2\pi rh=2\pi r^2+\frac{2000}{r}$
> $O'=4\pi r-\frac{2000}{r^2}=0$ → $r^3=\frac{500}{\pi}$ → $r\approx5{,}42$ cm, $h\approx10{,}84$ cm ($h=2r$)
> $O\approx553{,}6\ \text{cm}^2$
