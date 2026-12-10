---
typ: verfahren
id: ST-04a
titel: "Lage- und Streumaße einer Liste"
aliases: [ST-04a]
thema: "[[ST-04 Lage- und Streumaße]]"
braucht: []
pdf: "[[ST-04a Lage- und Streumaße einer Liste.pdf]]"
tags: [verfahren/stochastik]
---

# ST-04a Lage- und Streumaße einer Liste

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[ST-04 Lage- und Streumaße]] · A4-Blatt: [[ST-04a Lage- und Streumaße einer Liste.pdf|PDF]]

![[graph-boxplot.svg|300]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Urliste → geordnete Liste | Werte der Größe nach | | Grundlage für Median, Quartile |
> | Absolute Häufigkeit $H(x_i)$ | wie oft kommt $x_i$ vor | | |
> | Relative Häufigkeit | $h_i=\frac{n_i}{n}$ | Anteil | Summe $=1$ ([[Merkteil#Seite 1]]) |
> | $n$ | Anzahl der Werte (Mächtigkeit) | | ([[Merkteil#Seite 39]]) |

> [!important] Kenngrößen ([[Merkteil#Seite 1]], [[Merkteil#Seite 2]], [[Merkteil#Seite 40]])
> | Lagemaß | Bedeutung |
> | --- | --- |
> | Modus | häufigster Wert |
> | Median | mittlerer Wert der geordneten Liste (bei gerader Anzahl: Mittel der beiden mittleren) |
> | arithmetisches Mittel | $\bar x=\frac1n\sum x_i$ |
> 
> | Streumaß | Bedeutung |
> | --- | --- |
> | Spannweite | Maximum − Minimum |
> | Varianz | $\sigma^2=\frac{(x_1-\bar x)^2+\ldots+(x_n-\bar x)^2}{n}$ („mittlere quadratische Abweichung“) |
> | Standardabweichung | $\sigma=\sqrt{\sigma^2}$; in $[\bar x-\sigma;\bar x+\sigma]$ liegen die meisten Werte |
> | Quartile | Mediane der unteren und oberen Hälfte → Boxplot ([[Merkteil#Seite 38]]) |

## 1 · Lage- und Streumaße einer Liste

**anwenden →** ordnen, Kenngrößen nacheinander.
**machen ↓**

| # | Schritt | Beispiel: $3,\,8,\,5,\,2,\,5,\,9,\,4,\,5,\,6,\,3$ |
| --- | --- | --- |
| 1 | Geordnete Liste, $n$ | $2,3,3,4,5,5,5,6,8,9$; $n=10$ |
| 2 | Min, Max, Spannweite | $2$, $9$, $7$ |
| 3 | Modus, Median | Modus $5$; Median $\frac{5+5}2=5$ |
| 4 | Mittelwert | $\bar x=\frac{50}{10}=5$ |
| 5 | Varianz | $\frac{9+4+4+1+0+0+0+1+9+16}{10}=4{,}4$ |
| 6 | Standardabweichung | $\sigma=\sqrt{4{,}4}\approx2{,}10$ |
| 7 | **Probe:** Summe der Abweichungen $=0$ | $-3-2-2-1+0+0+0+1+3+4=0$ ✓ |

> [!warning] Sonderfälle
> - **Ausreißer**: Mittelwert ist anfällig, Median nicht ([[Merkteil#Seite 39]]): $9,11,12,13,14,15,30$ → $\bar x\approx14{,}9$, Median $13$.
> - Mehrere Modalwerte möglich ([[Merkteil#Seite 2]]: 6, 1 und 4).
> - Standardabweichung hat wieder die Einheit der Daten, Varianz nicht.

> [!warning] Aufpassen
> ❌ Median aus der **ungeordneten** Liste
> ✅ Erst ordnen
>
> ❌ Varianz ohne Quadrat (Abweichungen heben sich auf)
> ✅ Abweichungen **quadrieren**
>
> ❌ Standardabweichung $=$ Varianz
> ✅ $\sigma=\sqrt{\sigma^2}$

## Weiter mit
- [[ST-04b Boxplot]]

## A4-Blatt
![[ST-04a Lage- und Streumaße einer Liste.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Merkteil#Seite 1\|Merkteil S. 1]] | [[Merkteil.pdf#page=1\|Seite 1 ansehen]] |
| [[Merkteil#Seite 2\|Merkteil S. 2]] | [[Merkteil.pdf#page=2\|Seite 2 ansehen]] |
| [[Merkteil#Seite 38\|Merkteil S. 38]] | [[Merkteil.pdf#page=38\|Seite 38 ansehen]] |
| [[Merkteil#Seite 39\|Merkteil S. 39]] | [[Merkteil.pdf#page=39\|Seite 39 ansehen]] |
| [[Merkteil#Seite 40\|Merkteil S. 40]] | [[Merkteil.pdf#page=40\|Seite 40 ansehen]] |
<!-- quellen:end -->
