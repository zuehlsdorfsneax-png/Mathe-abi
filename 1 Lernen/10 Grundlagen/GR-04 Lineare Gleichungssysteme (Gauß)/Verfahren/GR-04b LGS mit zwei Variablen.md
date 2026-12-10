---
typ: verfahren
id: GR-04b
titel: "LGS mit zwei Variablen"
aliases: [GR-04b]
thema: "[[GR-04 Lineare Gleichungssysteme (Gauß)]]"
braucht: []
pdf: "[[GR-04b LGS mit zwei Variablen.pdf]]"
tags: [verfahren/grundlagen]
---

# GR-04b LGS mit zwei Variablen

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[GR-04 Lineare Gleichungssysteme (Gauß)]] · A4-Blatt: [[GR-04b LGS mit zwei Variablen.pdf|PDF]]

![[graph-lgs-2.svg|300]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Additionsverfahren | $4x+2y=18$, $7x-2y=4$ | addieren, $y$ fällt weg | $11x=22$ ([[Merkteil#Seite 67]]) |
> | Matrix | Koeffizienten + rechte Seite | $\left(\begin{array}{ccc}1&-3&4\\2&5&2\\4&-1&-2\end{array}\,\middle\vert\,\begin{array}{c}-5\\27\\-19\end{array}\right)$ | ([[Merk#Seite 16]]) |
> | Zeilenstufenform | unter der „Treppe“ nur Nullen | von unten nach oben auflösen | |
> | Lösungsmenge | $\mathbb L=\{(-2\vert5\vert3)\}$ | | Probe in **allen** Gleichungen |

> [!important] Gauß-Verfahren ([[Merk#Seite 16]])
> „Oberste Zeile mal die Zahl und dann auf die passende Folgezeile addieren, sodass die erste Treppe $0$ wird; minus gilt als plus.“
> 1. In Matrix schreiben 2. erste Spalte unter der 1. Zeile zu $0$ machen 3. zweite Spalte unter der 2. Zeile zu $0$ machen 4. von unten rückwärts einsetzen 5. Probe

## 1 · LGS mit zwei Variablen

**machen ↓**

| # | Schritt | Beispiel ([[Merk#Seite 14]]) |
| --- | --- | --- |
| 1 | Verfahren wählen | beide nach $y$ aufgelöst → **Gleichsetzen**: $y=-2x+19$, $y=x-2$ |
| 2 | Gleichsetzen | $-2x+19=x-2$ |
| 3 | Auflösen | $-3x=-21$ → $x=7$ |
| 4 | Einsetzen | $y=7-2=5$ |
| 5 | **Probe** | $-2\cdot7+19=5$ ✓; $\mathbb L=\{(7\vert5)\}$ = Schnittpunkt der Geraden |

> [!warning] Sonderfälle
> - Zeile $0=0$ (wahre Aussage): **unendlich viele** Lösungen → eine Variable frei wählen ($z=t$), Rest in $t$ ausdrücken.
> - Zeile $0=5$ (falsche Aussage): **keine** Lösung, $\mathbb L=\{\}$.
> - Bei 2 Variablen: Geraden schneiden sich / sind identisch / parallel.
> - Brüche vermeiden: Zeilen vorher mit passenden Zahlen multiplizieren.

> [!warning] Aufpassen
> ❌ Nur die linke Seite umgeformt, rechte Seite vergessen
> ✅ Die ganze Zeile inklusive rechter Seite
>
> ❌ Vorzeichenfehler beim Subtrahieren: $37-(-5)\cdot2$
> ✅ Zeilenweise sauber: $27-2\cdot(-5)=37$
>
> ❌ Probe nur in einer Gleichung
> ✅ In **allen** Ausgangsgleichungen

## Weiter mit
- [[GR-04a LGS mit drei Variablen (Gauß)]]

## Siehe auch
- [[AG-04b Lage zweier Geraden und Schnittpunkt]]

## A4-Blatt
![[GR-04b LGS mit zwei Variablen.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Merk#Seite 14\|Merk S. 14]] | [[Merk.pdf#page=14\|Seite 14 ansehen]] |
| [[Merk#Seite 16\|Merk S. 16]] | [[Merk.pdf#page=16\|Seite 16 ansehen]] |
| [[Merkteil#Seite 67\|Merkteil S. 67]] | [[Merkteil.pdf#page=67\|Seite 67 ansehen]] |
<!-- quellen:end -->
