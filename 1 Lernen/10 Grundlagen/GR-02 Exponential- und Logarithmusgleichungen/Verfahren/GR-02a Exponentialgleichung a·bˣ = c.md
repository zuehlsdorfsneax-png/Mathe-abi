---
typ: verfahren
id: GR-02a
titel: "Exponentialgleichung a·bˣ = c"
aliases: [GR-02a]
thema: "[[GR-02 Exponential- und Logarithmusgleichungen]]"
braucht: []
pdf: "[[GR-02a Exponentialgleichung a·bˣ = c.pdf]]"
tags: [verfahren/grundlagen]
---

# GR-02a Exponentialgleichung a·bˣ = c

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[GR-02 Exponential- und Logarithmusgleichungen]] · A4-Blatt: [[GR-02a Exponentialgleichung a·bˣ = c.pdf|PDF]]

![[graph-exp-wachstum.svg|300]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Definition | $b^y=x\Leftrightarrow y=\log_b(x)$ | „Hoch was gibt $x$?“ | $\log_2 8=3$ ([[Merkteil#Seite 5]]) |
> | Sonderwerte | $\log_b1=0$, $\log_bb=1$ | | $\ln1=0$, $\ln e=1$ |
> | Natürlicher Log | $\ln a=\log_e a$ | TR-Taste ln | |

> [!important] Logarithmusgesetze ([[Merkteil#Seite 4]])
> | Gesetz | Formel |
> | --- | --- |
> | Produkt | $\log_b(x\cdot y)=\log_bx+\log_by$ |
> | Quotient | $\log_b\frac xy=\log_bx-\log_by$ |
> | Potenz | $\log_b(x^r)=r\cdot\log_bx$ |
> | Wurzel | $\log_b\sqrt[n]{x^m}=\frac mn\log_bx$ |
> Der Logarithmus ist nur für **positive** Zahlen definiert.

## 1 · Exponentialgleichung $a\cdot b^x=c$

**anwenden →** Potenz allein stellen, logarithmieren, Potenzgesetz.
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | Potenz allein stellen | $200\cdot1{,}08^x=500$ → $1{,}08^x=2{,}5$ |
| 2 | Logarithmieren | $\ln(1{,}08^x)=\ln2{,}5$ |
| 3 | Potenzgesetz: Exponent nach vorn | $x\cdot\ln1{,}08=\ln2{,}5$ |
| 4 | Teilen | $x=\frac{\ln2{,}5}{\ln1{,}08}\approx11{,}9$ |
| 5 | **Probe** | $200\cdot1{,}08^{11{,}9}\approx499{,}8\approx500$ ✓ (gerundet) |

> [!warning] Sonderfälle
> - $b^x=$ negative Zahl oder $0$: **keine** Lösung.
> - Gleiche Basis: $3^x=81=3^4$ → $x=4$ direkt (ohne TR).
> - $\log(x-3)$: Lösungen mit $x\le3$ streichen.

> [!warning] Aufpassen
> ❌ $\ln(a+b)=\ln a+\ln b$
> ✅ Nur bei Produkten
>
> ❌ $1{,}08^x=2{,}5$ → $x=\frac{2{,}5}{1{,}08}$
> ✅ Logarithmieren: $x=\frac{\ln2{,}5}{\ln1{,}08}$
>
> ❌ Erst logarithmiert, dann $200$ abgezogen
> ✅ Erst Potenz allein stellen

## Weiter mit
- [[AN-01b Exponentialfunktion aus zwei Punkten]]
- [[AN-02a Exponentialgleichung lösen]]
- [[GR-02b Gleichung mit e]]
- [[GR-02c Logarithmusgleichung]]

## A4-Blatt
![[GR-02a Exponentialgleichung a·bˣ = c.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Merkteil#Seite 4\|Merkteil S. 4]] | [[Merkteil.pdf#page=4\|Seite 4 ansehen]] |
| [[Merkteil#Seite 5\|Merkteil S. 5]] | [[Merkteil.pdf#page=5\|Seite 5 ansehen]] |
<!-- quellen:end -->
