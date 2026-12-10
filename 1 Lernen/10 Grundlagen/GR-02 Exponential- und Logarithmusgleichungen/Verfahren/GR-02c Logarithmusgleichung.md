---
typ: verfahren
id: GR-02c
titel: "Logarithmusgleichung"
aliases: [GR-02c]
thema: "[[GR-02 Exponential- und Logarithmusgleichungen]]"
braucht: ["[[GR-02a Exponentialgleichung a·bˣ = c]]"]
pdf: "[[GR-02c Logarithmusgleichung.pdf]]"
tags: [verfahren/grundlagen]
---

# GR-02c Logarithmusgleichung

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[GR-02 Exponential- und Logarithmusgleichungen]] · A4-Blatt: [[GR-02c Logarithmusgleichung.pdf|PDF]]

**braucht:** [[GR-02a Exponentialgleichung a·bˣ = c]]

![[graph-log-gleichung.svg|300]]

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

## 1 · Logarithmusgleichung

**anwenden →** Log allein stellen, dann „Basis hoch“.
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | Log allein | $\log_2(x)+1=6$ → $\log_2x=5$ |
| 2 | Basis hoch beide Seiten | $x=2^5$ |
| 3 | Ergebnis | $x=32$ |
| 4 | Definitionsbereich | $32>0$ ✓ |
| 5 | **Probe** | $\log_2 32+1=5+1=6$ ✓ |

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
- [[GR-05b Umkehrfunktion von Exponentialfunktionen]]

## Siehe auch
- [[AN-02b Logarithmusgleichung lösen]]

## A4-Blatt
![[GR-02c Logarithmusgleichung.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Merkteil#Seite 4\|Merkteil S. 4]] | [[Merkteil.pdf#page=4\|Seite 4 ansehen]] |
| [[Merkteil#Seite 5\|Merkteil S. 5]] | [[Merkteil.pdf#page=5\|Seite 5 ansehen]] |
<!-- quellen:end -->
