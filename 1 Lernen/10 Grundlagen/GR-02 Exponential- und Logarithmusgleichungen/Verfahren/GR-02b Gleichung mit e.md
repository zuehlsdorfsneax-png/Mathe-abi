---
typ: verfahren
id: GR-02b
titel: "Gleichung mit e"
aliases: [GR-02b]
thema: "[[GR-02 Exponential- und Logarithmusgleichungen]]"
braucht: ["[[GR-02a Exponentialgleichung a·bˣ = c]]"]
pdf: "[[GR-02b Gleichung mit e.pdf]]"
tags: [verfahren/grundlagen]
---

# GR-02b Gleichung mit e

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[GR-02 Exponential- und Logarithmusgleichungen]] · A4-Blatt: [[GR-02b Gleichung mit e.pdf|PDF]]

**braucht:** [[GR-02a Exponentialgleichung a·bˣ = c]]

![[graph-e-gleichung.svg|300]]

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

## 1 · Gleichung mit $e$

**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 4]]) |
| --- | --- | --- |
| 1 | $e$-Term allein | $e^{2x}=5$ |
| 2 | $\vert\ln$ | $2x=\ln5$ |
| 3 | Auflösen | $x=\frac{\ln5}{2}\approx0{,}80$ |
| 4 | **Probe** | $e^{1{,}6}\approx4{,}95\approx5$ ✓ |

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

## Siehe auch
- [[AN-02a Exponentialgleichung lösen]]

## A4-Blatt
![[GR-02b Gleichung mit e.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Merkteil#Seite 4\|Merkteil S. 4]] | [[Merkteil.pdf#page=4\|Seite 4 ansehen]] |
| [[Merkteil#Seite 5\|Merkteil S. 5]] | [[Merkteil.pdf#page=5\|Seite 5 ansehen]] |
<!-- quellen:end -->
