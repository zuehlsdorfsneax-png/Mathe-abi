---
typ: lösungen
id: ST-03
thema: "[[ST-03 Kombinatorik und Urnenmodelle]]"
uebungsblatt: "[[ST-03 Kombinatorik und Urnenmodelle – Übung]]"
geprueft: true
stand: 2026-12-10
---

# ST-03 Kombinatorik und Urnenmodelle – Lösungen

Zu: [[ST-03 Kombinatorik und Urnenmodelle – Übung]]

> [!warning] Erst selbst rechnen
> Jede Lösung ist eingeklappt und wurde mit Python (sympy) nachgerechnet. Zum Prüfen aufklappen.

## Aufgabe 1

> [!success]- Lösung Aufgabe 1
> a) $120$  b) $7\cdot6=42$  c) $\frac{120}{6\cdot2}=10$  d) $1$

## Aufgabe 2

> [!success]- Lösung Aufgabe 2
> a) mit Zurücklegen, mit Reihenfolge: $10^4=10\,000$
> b) $5!=120$
> c) ohne Zurücklegen, mit Reihenfolge: $8\cdot7\cdot6=336$

## Aufgabe 3

> [!success]- Lösung Aufgabe 3
> $\binom{49}6=13\,983\,816$; $P=\frac{1}{13\,983\,816}\approx7{,}2\cdot10^{-8}$

## Aufgabe 4

> [!success]- Lösung Aufgabe 4
> Team: Reihenfolge egal: $\binom53=10$
> Ämter: Reihenfolge wichtig: $5\cdot4\cdot3=60$

## Aufgabe 5

> [!success]- Lösung Aufgabe 5
> $P(2\text{ rot})=\frac{\binom42\binom61}{\binom{10}3}=\frac{36}{120}=0{,}3$
> $P(\text{kein rot})=\frac{\binom63}{120}=\frac{20}{120}$ → mindestens 1 rot: $\frac{100}{120}=\frac56$

## Aufgabe 6

> [!success]- Lösung Aufgabe 6
> mit Zurücklegen, ohne Reihenfolge: $\binom{5+3-1}{3}=\binom73=35$

## Aufgabe 7

> [!success]- Lösung Aufgabe 7
> $\frac{\binom63\binom{43}3}{\binom{49}6}=\frac{20\cdot12\,341}{13\,983\,816}\approx0{,}0177$

## Aufgabe 8

> [!success]- Lösung Aufgabe 8
> $\binom52=10=\binom53$
> Wer 2 auswählt, legt gleichzeitig die 3 fest, die übrig bleiben.
