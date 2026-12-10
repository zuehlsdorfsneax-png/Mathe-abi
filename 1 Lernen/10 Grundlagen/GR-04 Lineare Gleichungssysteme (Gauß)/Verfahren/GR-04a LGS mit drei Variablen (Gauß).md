---
typ: verfahren
id: GR-04a
titel: "LGS mit drei Variablen (Gauß)"
aliases: [GR-04a]
thema: "[[GR-04 Lineare Gleichungssysteme (Gauß)]]"
braucht: ["[[GR-04b LGS mit zwei Variablen]]"]
pdf: "[[GR-04a LGS mit drei Variablen (Gauß).pdf]]"
tags: [verfahren/grundlagen]
---

# GR-04a LGS mit drei Variablen (Gauß)

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[GR-04 Lineare Gleichungssysteme (Gauß)]] · A4-Blatt: [[GR-04a LGS mit drei Variablen (Gauß).pdf|PDF]]

**braucht:** [[GR-04b LGS mit zwei Variablen]]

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

## 1 · LGS mit drei Variablen (Gauß)

**anwenden →** Zeilenstufenform, dann rückwärts einsetzen.
**brauchen →** Gleichungen geordnet: $x$, $y$, $z$ links, Zahl rechts.
**machen ↓**

| # | Schritt | Beispiel ([[Merk#Seite 15]], [[Merk#Seite 16]]) |
| --- | --- | --- |
| 1 | Matrix aufschreiben | $\left(\begin{array}{ccc}1&-3&4\\2&5&2\\4&-1&-2\end{array}\,\middle\vert\,\begin{array}{c}-5\\27\\-19\end{array}\right)$ |
| 2 | II $-2\cdot$I, III $-4\cdot$I | $\left(\begin{array}{ccc}1&-3&4\\0&11&-6\\0&11&-18\end{array}\,\middle\vert\,\begin{array}{c}-5\\37\\1\end{array}\right)$ |
| 3 | III $-$ II | $\left(\begin{array}{ccc}1&-3&4\\0&11&-6\\0&0&-12\end{array}\,\middle\vert\,\begin{array}{c}-5\\37\\-36\end{array}\right)$ |
| 4 | Letzte Zeile → $z$ | $-12z=-36$ → $z=3$ |
| 5 | Rückwärts einsetzen | $11y-18=37$ → $y=5$; $x-15+12=-5$ → $x=-2$ |
| 6 | **Probe** in allen drei | $-2-15+12=-5$ ✓, $-4+25+6=27$ ✓, $-8-5-6=-19$ ✓ |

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
- [[AG-03b Lineare Abhängigkeit dreier Vektoren]]
- [[AG-04b Lage zweier Geraden und Schnittpunkt]]
- [[AG-06c Schnittgerade zweier Ebenen]]
- [[AN-17a Steckbrief – Funktion 3. Grades]]
- [[AN-17b Parabel durch drei Punkte]]

## A4-Blatt
![[GR-04a LGS mit drei Variablen (Gauß).pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Merk#Seite 15\|Merk S. 15]] | [[Merk.pdf#page=15\|Seite 15 ansehen]] |
| [[Merk#Seite 16\|Merk S. 16]] | [[Merk.pdf#page=16\|Seite 16 ansehen]] |
| [[Merkteil#Seite 67\|Merkteil S. 67]] | [[Merkteil.pdf#page=67\|Seite 67 ansehen]] |
<!-- quellen:end -->
