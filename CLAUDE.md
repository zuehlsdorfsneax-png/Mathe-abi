# Arbeitsanleitung für Claude: Mathe-Abi-Vault

Dieses Repository ist ein **Obsidian-Vault** für Louis (Mathe-Leistungskurs, Brandenburg, Abitur vermutlich 2027, Stoff bis Ende Q3 plus Vorschau Q4). Louis synchronisiert mit dem Plugin Obsidian Git. Alles auf **Deutsch**.

Referenz für alle Themen: [Abi-Themenliste](https://claude.ai/artifact/SobYW7AsiHruvHasfgn3wt) (Claude Doc) und `00 Übersicht/01 Themenlandkarte.md`. Offen und unbestätigt: Abiturjahrgang 2027, Prüfung mit/ohne CAS.

## Ziel
Aus Louis' GoodNotes-Aufzeichnungen (PDF-Exporte, 1,5 Jahre, mit Bildern, evtl. unvollständig) pro Thema erstellen:
1. **Lernblatt** (1–2 Seiten)
2. **Übungsblatt** (8–12 Aufgaben, AFB I–III)
3. **Lösungen** (separate Datei, mit Rechenweg, nachgerechnet)

## Ordner
| Ordner | Inhalt |
| --- | --- |
| `00 Übersicht/` | Start (mit `Fortschritt.base`), Themenlandkarte, Prüfungsformat, Operatoren, Anleitung |
| `10 Grundlagen/` … `40 Stochastik/` | Themen-Notizen (`GR-`, `AN-`, `AG-`, `ST-`) und ihre Blätter |
| `90 Nicht prüfungsrelevant/` | Aussortiertes, nicht gelöscht |
| `91 Eingang/` | Original-PDFs von Louis, **nie verändern oder umbenennen** |
| `92 Transkripte/` | Ein Transkript pro PDF, gleicher Dateiname wie die PDF |
| `98 Vorlagen/` | Vorlagen: Themen-Notiz, Lernblatt, Übungsblatt, Lösungen, Transkript |
| `99 Anhänge/` | Bilder; Name `<PDF-Name>-s<Seite>-<n>.png` |

## Dateinamen (verbindlich)
Alle Blätter liegen im selben Ordner wie die Themen-Notiz:
- `AN-06 Ableitungsregeln.md` (Themen-Notiz, existiert schon, Name nie ändern)
- `AN-06 Ableitungsregeln – Lernblatt.md`
- `AN-06 Ableitungsregeln – Übung.md`
- `AN-06 Ableitungsregeln – Lösungen.md`

Trennzeichen ist ` – ` (Halbgeviertstrich mit Leerzeichen). Links als Wikilinks ohne Pfad: `[[AN-06 Ableitungsregeln]]`. Die ID allein geht als Alias: `[[AN-06]]`.

## Frontmatter der Themen-Notiz
`typ: thema`, `id`, `titel`, `aliases`, `sachgebiet`, `thema` (Unterordner), `semester`, `lk` (ja | teilweise | nein), `lk_hinweis`, `status`, `lernblatt` (bool), `uebungsblatt` (bool), `quellen` (Liste von Links, z. B. `"[[2025-09 Q1 Analysis#Seite 12]]"`).

`status`-Werte, genau so geschrieben:
- `offen`: noch nichts zugeordnet
- `transkribiert`: Quellen zugeordnet, Blätter fehlen
- `in Arbeit`: Blätter teilweise da
- `fertig`: Lernblatt, Übung und Lösungen vorhanden
- `lücke`: keine Aufzeichnungen vorhanden; Blatt aus anderen Quellen, Ergänzungen kennzeichnen

Nach dem Erstellen eines Blatts: in der Themen-Notiz `lernblatt`/`uebungsblatt` auf `true`, `status` anpassen und im Abschnitt *Blätter* den Platzhalter durch den Link ersetzen.

## Ablauf (Effizienzplan)
**Schritt 1: Transkribieren, einmal pro PDF.** Jede PDF in `91 Eingang/` genau einmal lesen und nach `92 Transkripte/<PDF-Name>.md` übertragen (Vorlage `Vorlage Transkript`):
- Pro Seite ein Abschnitt `## Seite N` mit Datum (falls sichtbar), Themen-ID, Relevanz und Inhalt in Markdown/LaTeX.
- Unleserliches als `[unleserlich]` markieren, nicht raten.
- Relevante Bilder (Graphen, Skizzen, eingeklebte Blätter) ausschneiden nach `99 Anhänge/` und einbetten; einfache Graphen alternativ neu zeichnen (z. B. matplotlib, als PNG).
- Seitenübersicht-Tabelle oben ausfüllen.

**Schritt 2: Zuordnen und filtern.** Jede Seite gegen die Themenliste prüfen. Passt sie zu keiner ID: nach `90 Nicht prüfungsrelevant/` (Filterhilfe in `00 Was gehört hierher.md`). In jeder betroffenen Themen-Notiz `quellen` und den Abschnitt *Quellen in den Aufzeichnungen* füllen, `status: transkribiert` setzen.

**Schritt 3: Lücken markieren.** Themen ohne Quellen nach Abschluss aller PDFs auf `status: lücke` setzen und Louis die Liste zeigen.

**Schritt 4: Blätter erzeugen, Thema für Thema.** Nur noch aus den Transkript-Abschnitten arbeiten, die PDFs nicht erneut lesen. Themen sind unabhängig voneinander und können parallel bearbeitet werden. Reihenfolge: zuerst Q3 (Analytische Geometrie, läuft gerade), dann nach Louis' Wunsch.

## Inhalt der Blätter (aus dem Skill „mathe-lernblaetter“)
**Lernblatt:** Kernidee in 2–3 Sätzen · Definitionen, Regeln, Formeln eingerahmt (Callout `> [!important]`) · 1–2 vollständig durchgerechnete Beispiele · typische Fehler · Bezug zu anderen Themen (Wikilinks) · Quelle (Links auf Transkript-Seiten).

**Übungsblatt:** 8–12 Aufgaben, gestuft leicht/mittel/schwer (AFB I–III), Stil an die Aufzeichnungen anlehnen, hilfsmittelfreie Aufgaben mit **(ohne TR)** markieren (Teil A des Abiturs).

**Lösungen:** eigene Datei, Rechenweg + Ergebnis. **Jede Lösung vor dem Schreiben mit Python nachrechnen** (z. B. sympy), dann `geprueft: true`.

## Qualitätsregeln
- Nur Inhalte auf dem Niveau der Aufzeichnungen. Alles, was nicht aus den Aufzeichnungen stammt, als *(Ergänzung)* kennzeichnen.
- Keine Inhalte erfinden; Unsicheres als offene Frage in der Themen-Notiz notieren.
- Einheitliches Layout: immer die Vorlagen aus `98 Vorlagen/` verwenden.
- LaTeX: inline `$...$`, abgesetzt `$$...$$` (Obsidian/MathJax). Kein `\(`…`\)`.
- Nicht geprüft 2027: Beweise (K1), Simulationen (L5) → nur Ergebnisse behalten.

## Git
- Louis arbeitet parallel in Obsidian (Auto-Commit alle 10 min). Vor jeder Arbeit `git pull`, kleine thematische Commits, danach pushen.
- `.obsidian/` nur bewusst ändern; `workspace*.json` ist ignoriert.
- PDFs über 100 MB lehnt GitHub ab; dann um Upload im Chat bitten.
