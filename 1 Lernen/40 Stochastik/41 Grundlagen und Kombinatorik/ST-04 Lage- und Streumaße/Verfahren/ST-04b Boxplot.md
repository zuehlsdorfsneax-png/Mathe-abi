---
typ: verfahren
id: ST-04b
titel: "Boxplot"
aliases: [ST-04b]
thema: "[[ST-04 Lage- und Streumaße]]"
braucht: ["[[ST-04a Lage- und Streumaße einer Liste]]"]
pdf: "[[ST-04b Boxplot.pdf]]"
tags: [verfahren/stochastik]
---

# ST-04b Boxplot

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[ST-04 Lage- und Streumaße]] · A4-Blatt: [[ST-04b Boxplot.pdf|PDF]]

**braucht:** [[ST-04a Lage- und Streumaße einer Liste]]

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

## 1 · Boxplot

**machen ↓**

| # | Schritt | Beispiel (Liste aus 1) |
| --- | --- | --- |
| 1 | Median | $5$ |
| 2 | Untere Hälfte → unteres Quartil | $2,3,3,4,5$ → $Q_1=3$ |
| 3 | Obere Hälfte → oberes Quartil | $5,5,6,8,9$ → $Q_3=6$ |
| 4 | Zeichnen | Box von $3$ bis $6$, Strich bei $5$, Antennen bis $2$ und $9$ |
| 5 | **Probe:** in der Box liegt etwa die Hälfte | ✓ |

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

## A4-Blatt
![[ST-04b Boxplot.pdf]]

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
