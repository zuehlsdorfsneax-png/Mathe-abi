---
typ: lösungen
id: AN-11
thema: "[[AN-11 Bestand und bestimmtes Integral]]"
uebungsblatt: "[[AN-11 Bestand und bestimmtes Integral – Übung]]"
geprueft: true
stand: 2026-12-10
---

# AN-11 Bestand und bestimmtes Integral – Lösungen

Zu: [[AN-11 Bestand und bestimmtes Integral – Übung]]

> [!warning] Erst selbst rechnen
> Jede Lösung ist eingeklappt und wurde mit Python (sympy) nachgerechnet. Zum Prüfen aufklappen.

## Aufgabe 1

> [!success]- Lösung Aufgabe 1
> Breite 1, $f$ steigt: $U_4=f(0)+f(1)+f(2)+f(3)=16$, $O_4=f(1)+\ldots+f(4)=24$
> $\int_0^4(2x+1)\,dx=16+4=20$, liegt dazwischen.

## Aufgabe 2

> [!success]- Lösung Aufgabe 2
> $f$ fällt auf $[0;5]$ → linker Rand größer
> $O_5=f(0)+f(1)+f(2)+f(3)+f(4)=21{,}25$
> $U_5=f(1)+\ldots+f(5)=18{,}125$ (exakt: $\int_0^5f\,dx\approx19{,}79$)

## Aufgabe 3

> [!success]- Lösung Aufgabe 3
> a) $\left[\frac{x^3}3\right]_{-2}^2=\frac83+\frac83=\frac{16}3$; $x^2\ge0$ → ja, Flächeninhalt
> b) $\left[\frac{x^4}4-2x^3+4x^2\right]_0^4=64-128+64=0$; nein: Fläche über und unter der Achse heben sich auf

## Aufgabe 4

> [!success]- Lösung Aufgabe 4
> $\int_0^42t\,dt=[t^2]_0^4=16$ → $16$ m

## Aufgabe 5

> [!success]- Lösung Aufgabe 5
> a) $\int_0^{10}(-0{,}5t+4)\,dt=[-0{,}25t^2+4t]_0^{10}=-25+40=15$ → $115$ l
> b) $r(t)=0$ → $t=8$ (Wechsel $+\to-$): $100+\int_0^8r\,dt=100+(-16+32)=116$ l

## Aufgabe 6

> [!success]- Lösung Aufgabe 6
> a) $F'(t)=e^t(4{,}8-1{,}2t)+e^t\cdot(-1{,}2)=e^t(3{,}6-1{,}2t)$ ✓
> b) $F(2)-F(0)=2{,}4e^2-4{,}8\approx12{,}93$ → etwa $12\,930$ Kranke mehr
> c) $f(t)=0$ → $t=3$; $f$ wechselt von $+$ nach $-$ → nach 3 Wochen

## Aufgabe 7

> [!success]- Lösung Aufgabe 7
> $\left[-\frac19x^3+3x\right]_{-3}^{3}=(-3+9)-(3-9)=12$
> Ja: $-\frac13x^2+3\ge0$ auf $[-3;3]$ (Nullstellen bei $\pm3$).

## Aufgabe 8

> [!success]- Lösung Aufgabe 8
> $U_3=0+1+8=9$, $O_3=1+8+27=36$; $\int_0^3x^3\,dx=\frac{81}4=20{,}25$
> $O_n-U_n=\frac3n\cdot27=\frac{81}{n}<1$ → $n>81$, also mindestens $82$ Streifen
