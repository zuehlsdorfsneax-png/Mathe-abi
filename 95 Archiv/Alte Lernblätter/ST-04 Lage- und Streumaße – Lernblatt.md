---
typ: lernblatt
id: ST-04
thema: "[[ST-04 Lage- und Streumaße]]"
quellen:
  - "[[Merkteil#Seite 1]]"
  - "[[Merkteil#Seite 2]]"
  - "[[Merkteil#Seite 38]]"
  - "[[Merkteil#Seite 39]]"
  - "[[Merkteil#Seite 40]]"
  - "[[Aufgaben#Seite 1]]"
stand: 2026-12-10
---

# ST-04 Lage- und Streumaße – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[ST-04 Lage- und Streumaße]] · Übung: [[ST-04 Lage- und Streumaße – Übung]] · Karten: [[ST-04 Lage- und Streumaße – Karteikarten]]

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

## 2 · Mit Häufigkeitstabelle

**anwenden →** jeden Wert mit seiner Häufigkeit gewichten ([[Merkteil#Seite 40]]).
**machen ↓**

| # | Schritt | Beispiel *(Zahlen erfunden)*: Noten einer Klasse |
| --- | --- | --- |
| 1 | Tabelle | Note $1,2,3,4,5,6$ mit $H=3,6,7,8,3,1$; $n=28$ |
| 2 | Mittelwert | $\bar x=\frac{1\cdot3+2\cdot6+3\cdot7+4\cdot8+5\cdot3+6\cdot1}{28}=\frac{89}{28}\approx3{,}18$ |
| 3 | Varianz | $V=\frac{\sum(x_i-\bar x)^2H(x_i)}{n}\approx1{,}65$ |
| 4 | Standardabweichung | $s\approx1{,}28$ |
| 5 | Intervall $[\bar x-s;\bar x+s]$ | $[1{,}90;4{,}46]$: Noten 2, 3, 4 → $21$ von $28$ ($75\,\%$) |
| 6 | **Probe:** Summe der $H$ | $28$ ✓ |

## 3 · Boxplot

**machen ↓**

| # | Schritt | Beispiel (Liste aus 1) |
| --- | --- | --- |
| 1 | Median | $5$ |
| 2 | Untere Hälfte → unteres Quartil | $2,3,3,4,5$ → $Q_1=3$ |
| 3 | Obere Hälfte → oberes Quartil | $5,5,6,8,9$ → $Q_3=6$ |
| 4 | Zeichnen | Box von $3$ bis $6$, Strich bei $5$, Antennen bis $2$ und $9$ |
| 5 | **Probe:** in der Box liegt etwa die Hälfte | ✓ |

```mermaid
flowchart LR
  A["Urliste"] --> B["ordnen"]
  B --> C["Min, Max, Spannweite"]
  B --> D["Median, Quartile → Boxplot"]
  A --> E["Mittelwert"]
  E --> F["Varianz → Standardabweichung"]
```

> [!warning] Sonderfälle
> - **Ausreißer**: Mittelwert ist anfällig, Median nicht ([[Merkteil#Seite 39]]): $9,11,12,13,14,15,30$ → $\bar x\approx14{,}9$, Median $13$.
> - Mehrere Modalwerte möglich ([[Merkteil#Seite 2]]: 6, 1 und 4).
> - Standardabweichung hat wieder die Einheit der Daten, Varianz nicht.

## Bild dazu
Boxplot der Liste aus Verfahren 1.

```tikz
\begin{document}
\begin{tikzpicture}[x=0.9cm]
\draw[->] (0,0) -- (10.5,0);
\foreach \x in {0,...,10} \draw (\x,0.1) -- (\x,-0.1) node[below] {\small \x};
\draw[thick,blue,fill=blue!15] (3,0.6) rectangle (6,1.6);
\draw[very thick,red] (5,0.6) -- (5,1.6);
\draw[thick] (2,1.1) -- (3,1.1); \draw[thick] (6,1.1) -- (9,1.1);
\draw[thick] (2,0.85) -- (2,1.35); \draw[thick] (9,0.85) -- (9,1.35);
\node[above] at (3,1.6) {\small $Q_1$}; \node[above] at (5,1.6) {\small Median}; \node[above] at (6.3,1.6) {\small $Q_3$};
\end{tikzpicture}
\end{document}
```

## Typische Fehler

> [!warning] Fehler
> ❌ Median aus der **ungeordneten** Liste
> ✅ Erst ordnen
>
> ❌ Varianz ohne Quadrat (Abweichungen heben sich auf)
> ✅ Abweichungen **quadrieren**
>
> ❌ Standardabweichung $=$ Varianz
> ✅ $\sigma=\sqrt{\sigma^2}$

## Selbsttest

> [!question]- Median von $9,11,12,13,14,15,30$?
> $13$

> [!question]- Warum ist der Median robust gegen Ausreißer?
> Er hängt nur von der Mitte der geordneten Liste ab, nicht von extremen Werten.

> [!question]- $\sigma^2=2{,}25$. $\sigma$?
> $1{,}5$

## Bezug zu anderen Themen
- [[ST-01 Zufallsexperimente und Ereignisse]]: relative Häufigkeit ↔ Wahrscheinlichkeit.
- Zufallsgrößen (Q4): Erwartungswert und Standardabweichung.

## Quelle
- Aufzeichnungen: [[Merkteil#Seite 1]], [[Merkteil#Seite 2]], [[Merkteil#Seite 38]], [[Merkteil#Seite 39]], [[Merkteil#Seite 40]], [[Aufgaben#Seite 1]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
