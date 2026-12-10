---
typ: lernblatt
id: GR-04
thema: "[[GR-04 Lineare Gleichungssysteme (Gauß)]]"
quellen:
  - "[[Merk#Seite 14]]"
  - "[[Merk#Seite 15]]"
  - "[[Merk#Seite 16]]"
  - "[[Merkteil#Seite 49]]"
  - "[[Merkteil#Seite 63]]"
  - "[[Merkteil#Seite 65]]"
  - "[[Merkteil#Seite 67]]"
  - "[[Übung#Seite 5]]"
  - "[[Fotos Lernzettel#Foto 1]]"
stand: 2026-12-10
---

# GR-04 Lineare Gleichungssysteme (Gauß) – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[GR-04 Lineare Gleichungssysteme (Gauß)]] · Übung: [[GR-04 Lineare Gleichungssysteme (Gauß) – Übung]] · Karten: [[GR-04 Lineare Gleichungssysteme (Gauß) – Karteikarten]]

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

## 2 · LGS mit zwei Variablen

**machen ↓**

| # | Schritt | Beispiel ([[Merk#Seite 14]]) |
| --- | --- | --- |
| 1 | Verfahren wählen | beide nach $y$ aufgelöst → **Gleichsetzen**: $y=-2x+19$, $y=x-2$ |
| 2 | Gleichsetzen | $-2x+19=x-2$ |
| 3 | Auflösen | $-3x=-21$ → $x=7$ |
| 4 | Einsetzen | $y=7-2=5$ |
| 5 | **Probe** | $-2\cdot7+19=5$ ✓; $\mathbb L=\{(7\vert5)\}$ = Schnittpunkt der Geraden |

```mermaid
flowchart TD
  A["LGS"] --> B{"Variablen?"}
  B -->|"2"| C["Gleichsetzen / Einsetzen / Addieren"]
  B -->|"3"| D["Matrix → Gauß"]
  D --> E{"letzte Zeile"}
  E -->|"az = b, a ≠ 0"| F["genau eine Lösung"]
  E -->|"0 = 0"| G["unendlich viele: z = t"]
  E -->|"0 = b ≠ 0"| H["keine Lösung"]
```

> [!warning] Sonderfälle ([[Merkteil#Seite 63]], [[Merkteil#Seite 65]])
> - Zeile $0=0$ (wahre Aussage): **unendlich viele** Lösungen → eine Variable frei wählen ($z=t$), Rest in $t$ ausdrücken.
> - Zeile $0=5$ (falsche Aussage): **keine** Lösung, $\mathbb L=\{\}$.
> - Bei 2 Variablen: Geraden schneiden sich / sind identisch / parallel.
> - Brüche vermeiden: Zeilen vorher mit passenden Zahlen multiplizieren.

## Bild dazu
LGS mit zwei Variablen grafisch: $y=-2x+19$ und $y=x-2$ schneiden sich in der Lösung $(7\vert5)$ ([[Merk#Seite 14]]).

```desmos-graph
left=-1; right=11; top=20; bottom=-3;
---
y=-2x+19|blue
y=x-2|red
(7,5)|black
```

## Typische Fehler

> [!warning] Fehler
> ❌ Nur die linke Seite umgeformt, rechte Seite vergessen
> ✅ Die ganze Zeile inklusive rechter Seite
>
> ❌ Vorzeichenfehler beim Subtrahieren: $37-(-5)\cdot2$
> ✅ Zeilenweise sauber: $27-2\cdot(-5)=37$
>
> ❌ Probe nur in einer Gleichung
> ✅ In **allen** Ausgangsgleichungen

## Selbsttest

> [!question]- Letzte Zeile $\left(0\ 0\ 0\,\middle\vert\,4\right)$. Lösung?
> Keine, $\mathbb L=\{\}$.

> [!question]- Letzte Zeile $\left(0\ 0\ 0\,\middle\vert\,0\right)$. Lösung?
> Unendlich viele, $z=t$ frei.

> [!question]- Ziel der Zeilenstufenform?
> Unter der Treppe nur Nullen, letzte Zeile hat nur noch eine Variable.

## Bezug zu anderen Themen
- [[AN-17 Rekonstruktion (Steckbriefaufgaben)]]: Bedingungen → LGS.
- [[AG-06 Lagebeziehungen mit Ebenen]]: Schnittgerade mit Gauß.
- [[AG-04 Geraden]]: Schnittpunkt zweier Geraden.

## Quelle
- Aufzeichnungen: [[Merk#Seite 14]], [[Merk#Seite 15]], [[Merk#Seite 16]], [[Merkteil#Seite 49]], [[Merkteil#Seite 63]], [[Merkteil#Seite 65]], [[Merkteil#Seite 67]], [[Übung#Seite 5]], [[Fotos Lernzettel#Foto 1]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
