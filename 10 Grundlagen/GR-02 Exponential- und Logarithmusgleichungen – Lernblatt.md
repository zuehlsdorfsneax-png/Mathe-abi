---
typ: lernblatt
id: GR-02
thema: "[[GR-02 Exponential- und Logarithmusgleichungen]]"
quellen:
  - "[[Merkteil#Seite 4]]"
  - "[[Merkteil#Seite 5]]"
  - "[[Merkteil#Seite 22]]"
stand: 2026-12-10
---

# GR-02 Exponential- und Logarithmusgleichungen – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[GR-02 Exponential- und Logarithmusgleichungen]] · Übung: [[GR-02 Exponential- und Logarithmusgleichungen – Übung]] · Karten: [[GR-02 Exponential- und Logarithmusgleichungen – Karteikarten]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Definition | $b^y=x\Leftrightarrow y=\log_b(x)$ | „Hoch was gibt $x$?“ | $\log_2 8=3$ ([[Merkteil#Seite 5]]) |
> | Sonderwerte | $\log_b1=0$, $\log_bb=1$ | | $\ln1=0$, $\ln e=1$ |
> | Natürlicher Log | $\ln a=\log_e a$ | TR-Taste ln | |
> | Basiswechsel | $\log_b x=\frac{\ln x}{\ln b}$ *(Ergänzung)* | für TR ohne $\log_b$ | $\log_2 50\approx5{,}64$ |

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

## 2 · Gleichung mit $e$

**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 4]]) |
| --- | --- | --- |
| 1 | $e$-Term allein | $e^{2x}=5$ |
| 2 | $\vert\ln$ | $2x=\ln5$ |
| 3 | Auflösen | $x=\frac{\ln5}{2}\approx0{,}80$ |
| 4 | **Probe** | $e^{1{,}6}\approx4{,}95\approx5$ ✓ |

## 3 · Logarithmusgleichung

**anwenden →** Log allein stellen, dann „Basis hoch“.
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | Log allein | $\log_2(x)+1=6$ → $\log_2x=5$ |
| 2 | Basis hoch beide Seiten | $x=2^5$ |
| 3 | Ergebnis | $x=32$ |
| 4 | Definitionsbereich | $32>0$ ✓ |
| 5 | **Probe** | $\log_2 32+1=5+1=6$ ✓ |

```mermaid
flowchart LR
  A{"Wo steht x?"} -->|"im Exponenten"| B["Potenz allein → ln → Exponent nach vorn"]
  A -->|"im Logarithmus"| C["log allein → Basis hoch"]
  B --> D["Probe"]
  C --> E["Argument > 0 prüfen"] --> D
```

> [!warning] Sonderfälle
> - $b^x=$ negative Zahl oder $0$: **keine** Lösung.
> - Gleiche Basis: $3^x=81=3^4$ → $x=4$ direkt (ohne TR).
> - $\log(x-3)$: Lösungen mit $x\le3$ streichen.

## Bild dazu
$y=2^x$ (blau) und $y=\log_2 x$ (lila) mit Wertetabelle-Punkten aus [[Merkteil#Seite 5]].

```desmos-graph
left=-3; right=9; top=5; bottom=-3;
---
y=2^{x}|blue
y=\log_{2}(x)|purple
y=x|black|dashed
(8,3)|purple
(4,2)|purple
(0.5,-1)|purple
```

## Typische Fehler

> [!warning] Fehler
> ❌ $\ln(a+b)=\ln a+\ln b$
> ✅ Nur bei Produkten
>
> ❌ $1{,}08^x=2{,}5$ → $x=\frac{2{,}5}{1{,}08}$
> ✅ Logarithmieren: $x=\frac{\ln2{,}5}{\ln1{,}08}$
>
> ❌ Erst logarithmiert, dann $200$ abgezogen
> ✅ Erst Potenz allein stellen

## Selbsttest

> [!question]- $\log_{10}1000$?
> $3$ ([[Merkteil#Seite 22]])

> [!question]- $2^x=50$?
> $x=\frac{\ln50}{\ln2}\approx5{,}64$

> [!question]- $\log_b(x^3)$?
> $3\log_bx$

## Bezug zu anderen Themen
- [[AN-02 e- und ln-Funktion]]: $e$ und $\ln$.
- [[GR-05 Umkehrfunktionen]]: $\log_b$ ist Umkehrfunktion von $b^x$.
- [[AN-19 Modellieren mit Funktionen]]: Wachstumsaufgaben.

## Quelle
- Aufzeichnungen: [[Merkteil#Seite 4]], [[Merkteil#Seite 5]], [[Merkteil#Seite 22]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
