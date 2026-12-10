# Arbeitsanleitung für Claude: Mathe-Abi-Vault

Dieses Repository ist ein **Obsidian-Vault** für Louis (Mathe-Leistungskurs, Brandenburg, Abitur vermutlich 2027, Stoff bis Ende Q3 plus Vorschau Q4). Louis synchronisiert mit dem Plugin Obsidian Git. Alles auf **Deutsch**.

Referenz für alle Themen: [Abi-Themenliste](https://claude.ai/artifact/SobYW7AsiHruvHasfgn3wt) (Claude Doc) und `2 Quellen und Sonstiges/Infos/01 Themenlandkarte.md`. Offen und unbestätigt: Abiturjahrgang 2027, Prüfung mit/ohne CAS.

## Ziel
Aus Louis' GoodNotes-Aufzeichnungen (PDF-Exporte, 1,5 Jahre, mit Bildern, evtl. unvollständig) pro Thema erstellen:
1. **Lernblatt** (1–2 Seiten)
2. **Übungsblatt** (8–12 Aufgaben, AFB I–III)
3. **Lösungen** (separate Datei, mit Rechenweg, nachgerechnet)
4. **Karteikarten** (separate Datei, für das Plugin Spaced Repetition)

Louis will die Blätter **so visuell wie möglich** (siehe Abschnitt *Visuelle Gestaltung*).

## Ordner
Oben strikt zwei Hauptbäume (Louis' Wunsch 2026-12-10), sonst nichts: **`1 Lernen/`** nur von Claude erstelltes Lernmaterial (Übersichten, Verfahren, Übungen, Lösungen, Karteikarten), **`2 Quellen und Sonstiges/`** alles andere, gegenseitig verlinkt. Diese Datei liegt deshalb in `.claude/`, die README in `.github/` (in Obsidian unsichtbar). Neue Dateien nie auf die oberste Ebene legen.

| Ordner | Inhalt |
| --- | --- |
| `1 Lernen/00 Übersicht/` | Start, Alle Verfahren, `Verfahren.base` |
| `1 Lernen/10 Grundlagen/` … `1 Lernen/40 Stochastik/` | Je Sachgebiet `<Sachgebiet> – Übersicht.md` + A4-PDF; je Thema ein Ordner `<ID> <Titel>/` mit Themen-Notiz, A4-Übersicht, Übung, Lösungen, Karteikarten und Unterordner `Verfahren/` |
| `2 Quellen und Sonstiges/Quellen – Übersicht.md` | Einstieg in die Quellen |
| `2 Quellen und Sonstiges/Originale/` | PDFs von Louis, **nie verändern oder umbenennen**. Große GoodNotes-Exporte liegen hier als verkleinerte Kopie (Seiten als JPEG, ca. 190 dpi); die Originale sind die ZIPs in den Projektdateien (`Mathe.zip`, `Mathe 2.zip`). Unterordner `Fotos/` (Fotos seiner Lernzettel) und `Ausschnitte/` (Bildausschnitte aus den PDFs, Name `<PDF-Name>-s<Seite>-<n>.png`) |
| `2 Quellen und Sonstiges/Transkripte/` | Ein Transkript pro PDF, gleicher Dateiname wie die PDF. Je Seite eine Zeile `**Original:** … · **Verwendet in:** …` (automatisch, siehe unten) |
| `2 Quellen und Sonstiges/Lücken (keine Aufzeichnungen)/` | Themen-Ordner mit `status: lücke` (noch kein Material); bekommt ein Thema Material, Ordner zurück nach `1 Lernen/<Sachgebiet>/<Unterordner>/` |
| `2 Quellen und Sonstiges/Infos/` | Themenlandkarte, Prüfungsformat, Operatoren, Anleitung Obsidian, `Fortschritt.base` |
| `2 Quellen und Sonstiges/Nicht prüfungsrelevant/` | Aussortiertes, nicht gelöscht |
| `2 Quellen und Sonstiges/Vorlagen/` | Vorlagen: Themen-Notiz, Lernblatt, Übungsblatt, Lösungen, Transkript |
| `2 Quellen und Sonstiges/Anhänge/` | Erzeugte Grafiken (graph-*.svg, skizze-*.svg). Unterordner `Skizzen/` (Excalidraw) und `Desmos-Cache/` (vom Plugin, nicht anfassen) |
| `2 Quellen und Sonstiges/Archiv/` | Überholtes, z. B. `Alte Lernblätter/` (durch Verfahrens-Notizen ersetzt) |

**Verlinkung Lernen ↔ Quellen:** Jede Verfahrens-Notiz endet mit `## Quellen` (Transkript-Seite + Originalseite `[[Merk.pdf#page=45]]`), zwischen `<!-- quellen:start -->` und `<!-- quellen:end -->`. Jede Transkript-Seite hat die Zeile mit `**Verwendet in:**`. Beides erzeugt das Skript `links.py` im Generator (`lernblaetter-pdf/_generator/`), nach jedem Neuerzeugen der Verfahren erneut ausführen.

## Dateinamen (verbindlich)
Alle Blätter liegen im Themen-Ordner `<ID> <Titel>/` neben der Themen-Notiz (alte Lernblätter im Archiv):
- `AN-06 Ableitungsregeln.md` (Themen-Notiz, existiert schon, Name nie ändern)
- `AN-06 Ableitungsregeln – Lernblatt.md`
- `AN-06 Ableitungsregeln – Übung.md`
- `AN-06 Ableitungsregeln – Lösungen.md`
- `AN-06 Ableitungsregeln – Karteikarten.md`

Trennzeichen ist ` – ` (Halbgeviertstrich mit Leerzeichen). Links als Wikilinks ohne Pfad: `[[AN-06 Ableitungsregeln]]`. Die ID allein geht als Alias: `[[AN-06]]`.

## Frontmatter der Themen-Notiz
`typ: thema`, `id`, `titel`, `aliases`, `sachgebiet`, `thema` (Unterordner), `semester`, `lk` (ja | teilweise | nein), `lk_hinweis`, `status`, `lernblatt` (bool), `uebungsblatt` (bool), `karteikarten` (bool), `quellen` (Liste von Links, z. B. `"[[2025-09 Q1 Analysis#Seite 12]]"`).

`status`-Werte, genau so geschrieben:
- `offen`: noch nichts zugeordnet
- `transkribiert`: Quellen zugeordnet, Blätter fehlen
- `in Arbeit`: Blätter teilweise da
- `fertig`: Lernblatt, Übung, Lösungen und Karteikarten vorhanden
- `lücke`: keine Aufzeichnungen vorhanden; Blatt aus anderen Quellen, Ergänzungen kennzeichnen

Nach dem Erstellen eines Blatts: in der Themen-Notiz `lernblatt`/`uebungsblatt`/`karteikarten` auf `true`, `status` anpassen und im Abschnitt *Blätter* den Platzhalter durch den Link ersetzen.

## Ablauf (Effizienzplan)
**Schritt 1: Transkribieren, einmal pro PDF.** Jede PDF in `2 Quellen und Sonstiges/Originale/` genau einmal lesen und nach `2 Quellen und Sonstiges/Transkripte/<PDF-Name>.md` übertragen (Vorlage `Vorlage Transkript`):
- Pro Seite ein Abschnitt `## Seite N` mit Datum (falls sichtbar), Themen-ID, Relevanz und Inhalt in Markdown/LaTeX.
- Unleserliches als `[unleserlich]` markieren, nicht raten.
- Relevante Bilder (Graphen, Skizzen, eingeklebte Blätter) ausschneiden nach `2 Quellen und Sonstiges/Originale/Ausschnitte/` und einbetten; einfache Graphen alternativ neu zeichnen (z. B. matplotlib, als PNG).
- Seitenübersicht-Tabelle oben ausfüllen.

**Schritt 2: Zuordnen und filtern.** Jede Seite gegen die Themenliste prüfen. Passt sie zu keiner ID: nach `2 Quellen und Sonstiges/Nicht prüfungsrelevant/` (Filterhilfe in `00 Was gehört hierher.md`). In jeder betroffenen Themen-Notiz `quellen` und den Abschnitt *Quellen in den Aufzeichnungen* füllen, `status: transkribiert` setzen.

**Schritt 3: Lücken markieren.** Themen ohne Quellen nach Abschluss aller PDFs auf `status: lücke` setzen und Louis die Liste zeigen.

**Schritt 4: Blätter erzeugen, Thema für Thema.** Nur noch aus den Transkript-Abschnitten arbeiten, die PDFs nicht erneut lesen. Themen sind unabhängig voneinander und können parallel bearbeitet werden. Reihenfolge: zuerst Q3 (Analytische Geometrie, läuft gerade), dann nach Louis' Wunsch.

## Inhalt der Blätter (aus dem Skill „mathe-lernblaetter“)
**Lernblatt im Format „Verfahren – Schritt für Schritt“** (Louis' Wunschformat, Vorbild: sein Blatt zur Schnittgeraden zweier Ebenen):
- Untertitel: *Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* Keine Beweise, keine langen Erklärtexte.
- Oben ein Kasten **„Brauchst du überall“** (`> [!abstract]`): das Handwerkszeug, das alle Verfahren des Blatts brauchen, je als Zeile *Was → Mini-Beispiel → Ergebnis* (z. B. Normalenvektor aus Koordinaten-, Normalen-, Parameterform).
- Danach je Verfahren ein Abschnitt `## 1 · Name` mit drei Zeilen **anwenden →** (Verfahren/Formel), **brauchen →** (Voraussetzungen), **machen ↓**, gefolgt von einer **Schritt-Tabelle** `| # | Schritt | Beispiel |`: links nummerierte, kurze Arbeitsanweisungen, rechts daneben dasselbe Beispiel Schritt für Schritt durchgerechnet. Letzter Schritt immer **Probe**.
- Zur Tabelle ein kurzer Mermaid-Ablauf der Schritte und ein Kasten **Sonderfälle** (`> [!warning]`), z. B. „Zeile wird 0 = 0 → Ebenen identisch“.
- Sprache wie in Louis' eigenen Notizen: kurz, umgangssprachlich-präzise („Zahlen vor $x_1,x_2,x_3$ → $\vec n$“, „Punkt einsetzen, Ergebnis ist Abstand“), Formel plus Beispiel statt Fließtext. Beispiele möglichst aus seinen Aufzeichnungen (Aufgabennummer nennen).
- Danach: Bild dazu (Graph/Skizze), typische Fehler, Selbsttest, Bezug zu anderen Themen, Quelle.

**Übungsblatt:** 8–12 Aufgaben, gestuft leicht/mittel/schwer (AFB I–III), Stil an die Aufzeichnungen anlehnen, hilfsmittelfreie Aufgaben mit **(ohne TR)** markieren (Teil A des Abiturs).

**Lösungen:** eigene Datei, Rechenweg + Ergebnis. **Jede Lösung vor dem Schreiben mit Python nachrechnen** (z. B. sympy), dann `geprueft: true`.

**Karteikarten:** eigene Datei nach `Vorlage Karteikarten`, Tag in der ersten Zeile nach dem Frontmatter: `#karteikarten/grundlagen`, `#karteikarten/analysis`, `#karteikarten/geometrie` oder `#karteikarten/stochastik` (ein Stapel je Sachgebiet). 8–15 Karten aus den Merksätzen und Formeln des Lernblatts. Einzeilig `Frage::Antwort`, mehrzeilig Frage, Zeile mit `?`, Antwort. LaTeX in Karten ist erlaubt. Keine `==Markierungen==` als Lückentext (abgeschaltet). Das Plugin schreibt Wiederholungsdaten als `<!--SR:...-->` in die Datei: diese Kommentare nie löschen oder ändern.

## Verfahrens-Notizen (seit 2026-12-10, Louis' Wunsch)
- Ein Verfahren = eine Notiz in `<Themen-Ordner>/Verfahren/`, z. B. `AG-10a Abstand mit Hesse.md` (`typ: verfahren`, `braucht:` Wikilinks, Abschnitte *Weiter mit* und *Siehe auch*), daneben das A4-PDF gleichen Namens im Layout „Verfahren – Schritt für Schritt“ (eine Seite).
- Nur Louis' eigene Inhalte, keine *(Ergänzung)*-Teile. Die Themen-Notiz listet ihre Verfahren zwischen `<!-- verfahren:start -->` und `<!-- verfahren:end -->`.
- Erzeugt aus den Lernblatt-Dateien mit dem Generator in den Projektdateien (`lernblaetter-pdf/_generator/`).

## Visuelle Gestaltung (verbindlich)
Jedes Lernblatt nutzt die Darstellungsmittel, die zum Thema passen. Faustregel: **mindestens ein Bild pro Lernblatt**, bei Analysis und Geometrie meist mehrere.

| Mittel | Wofür | Syntax |
| --- | --- | --- |
| Callouts | Kernidee `abstract`, Regel/Formel `important`, Merke `tip`, Beispiel `example`, Fehler `warning`, Selbsttest `question` (eingeklappt mit `-`), Aufgabe `todo`, Tipp `hint`, Lösung `success` (eingeklappt) | `> [!important] Titel` |
| Desmos (Plugin) | 2D-Funktionsgraphen: Kurvendiskussion, Tangenten, Flächen, Scharen, Dichtefunktionen | Codeblock `desmos-graph` |
| TikZ (Plugin TikZJax) | Vektoren, Geraden/Ebenen in 3D (`tikz-3dplot`), Baumdiagramme, Vierfeldertafel-Skizzen, Histogramme (`pgfplots`), Flächen mit Schraffur | Codeblock `tikz` mit `\begin{document}…\end{document}` |
| Mermaid (eingebaut) | Lösungsschemata, Entscheidungswege (z. B. Lagebeziehungen prüfen), Themenzusammenhänge | Codeblock `mermaid` |
| Tabellen | Vorzeichentabellen, Wertetabellen, Verteilungen, Vierfeldertafeln | Markdown-Tabelle |
| Excalidraw | Louis' eigene Handskizzen (iPad); Claude erzeugt keine Excalidraw-Dateien, bettet aber vorhandene aus `2 Quellen und Sonstiges/Anhänge/Skizzen/` ein | `![[Name.excalidraw]]` |
| Bilder aus den Aufzeichnungen | Wenn eine Original-Skizze besser ist als eine neue | `![[Bild.png]]` |

Regeln dazu:
- Desmos: Einstellungen vor `---` (`left`, `right`, `top`, `bottom`, `width`, `height`), danach eine Gleichung pro Zeile, Farbe/Stil/Einschränkung mit `|` (z. B. `y=x^2|blue|dashed`, `y=2x|0<x<3|red`). LaTeX-Schreibweise (`\frac`, `\sin`, `e^{x}`).
- TikZ: Pakete per `\usepackage{pgfplots}` bzw. `\usepackage{tikz-3dplot}` vor `\begin{document}`; verfügbar sind nur chemfig, tikz-cd, circuitikz, pgfplots, array, amsmath, amssymb, tikz-3dplot. Einfach halten, kein externes Laden. Jede Grafik vorher auf Plausibilität prüfen (Koordinaten nachrechnen).
- Mermaid: `flowchart` (LR oder TD) bevorzugen; Umlaute und Formeln in Knoten in Anführungszeichen setzen.
- In Callouts eingebettete Codeblöcke jede Zeile mit `> ` beginnen.
- Farben einheitlich: Funktion blau, Ableitung rot, Stammfunktion/Fläche grün, Hilfslinien gestrichelt schwarz.
- Lösungen: Graph zur Kontrolle, wo es hilft (z. B. Schnittpunkt, Extrempunkt markiert).

## Qualitätsregeln
- Nur Inhalte auf dem Niveau der Aufzeichnungen. Alles, was nicht aus den Aufzeichnungen stammt, als *(Ergänzung)* kennzeichnen.
- Keine Inhalte erfinden; Unsicheres als offene Frage in der Themen-Notiz notieren.
- Einheitliches Layout: immer die Vorlagen aus `2 Quellen und Sonstiges/Vorlagen/` verwenden.
- LaTeX: inline `$...$`, abgesetzt `$$...$$` (Obsidian/MathJax). Kein `\(`…`\)`.
- Nicht geprüft 2027: Beweise (K1), Simulationen (L5) → nur Ergebnisse behalten.

## Git
- Louis arbeitet parallel in Obsidian (Auto-Commit alle 10 min). Vor jeder Arbeit `git pull`, kleine thematische Commits, danach pushen.
- `.obsidian/` nur bewusst ändern; `workspace*.json` ist ignoriert.
- PDFs über 100 MB lehnt GitHub ab; dann um Upload im Chat bitten.
