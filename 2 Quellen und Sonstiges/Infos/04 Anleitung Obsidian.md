---
typ: übersicht
---
# Anleitung: Vault in Obsidian öffnen

Dieser Vault liegt im privaten GitHub-Repository **zuehlsdorfsneax-png/Mathe-abi**. Synchronisiert wird über das Plugin **Git** (Obsidian Git). Es ist, wie alle anderen Plugins, bereits im Vault enthalten und vorkonfiguriert.

## Plugins
Alle Plugins sind schon im Vault und eingestellt. Du musst sie nur einmal freigeben (siehe unten).

| Plugin | Art | Wozu |
| --- | --- | --- |
| **Git** | Community | Holt neue Blätter von GitHub und lädt deine Änderungen hoch |
| **Desmos** | Community | Zeigt Funktionsgraphen direkt im Lernblatt (Codeblock `desmos-graph`) |
| **TikZJax** | Community | Zeichnet Vektoren, 3D-Skizzen, Baumdiagramme und Histogramme (Codeblock `tikz`) |
| **Excalidraw** | Community | Eigene Skizzen zeichnen, auf dem iPad auch mit dem Stift |
| **Spaced Repetition** | Community | Karteikarten aus den Merksätzen, mit Wiederholung nach Plan |
| Bases | Kern | Fortschrittstabelle auf der Startseite |
| Vorlagen | Kern | Vorlagen aus `2 Quellen und Sonstiges/Vorlagen` |
| Mermaid, Callouts, LaTeX | eingebaut | Ablaufdiagramme, farbige Merk-Kästen, Formeln |

Voraussetzung: eine aktuelle Obsidian-Version (mind. 1.13).

> [!info] Gut zu wissen
> - **Desmos** braucht beim ersten Anzeigen eines Graphen Internet. Danach liegt der Graph als Bild in `2 Quellen und Sonstiges/Anhänge/Desmos-Cache` und geht auch offline und im PDF-Export.
> - **TikZ**-Grafiken brauchen beim Öffnen ein, zwei Sekunden zum Rendern. Im dunklen Design werden sie automatisch hell gezeichnet.
> - **Excalidraw**: neue Zeichnung über die Befehlspalette *Excalidraw: Create new drawing*. Zeichnungen landen in `2 Quellen und Sonstiges/Anhänge/Skizzen`. In ein Lernblatt einbinden mit `![[Name.excalidraw]]`.

## Am Mac oder PC
1. [Obsidian](https://obsidian.md) installieren.
2. **Git** muss auf dem Rechner vorhanden sein. Mac: im Terminal `git --version` eingeben und die Installation der Entwicklerwerkzeuge bestätigen. Windows: [git-scm.com](https://git-scm.com) installieren.
3. Repository klonen, am einfachsten mit [GitHub Desktop](https://desktop.github.com): *File → Clone repository → mathe-abi*. Den Ordner merken.
4. In Obsidian: *Ordner als Vault öffnen* → den geklonten Ordner `mathe-abi` wählen.
5. Obsidian fragt, ob du dem Vault vertraust: **Vertrauen und Plugins aktivieren** wählen. Falls nicht: *Einstellungen → Community-Plugins → Eingeschränkten Modus ausschalten*, dann alle fünf Plugins (Git, Desmos, TikZJax, Excalidraw, Spaced Repetition) aktivieren.
6. Startseite öffnen: links unter *Lesezeichen* → **Start**.

## Am iPad oder iPhone
1. Obsidian aus dem App Store installieren und einen **neuen leeren Vault** `mathe-abi` anlegen (nicht in iCloud speichern, sonst gibt es Konflikte mit Git).
2. *Einstellungen → Community-Plugins* → eingeschränkten Modus ausschalten → *Durchsuchen* → **Git** installieren und aktivieren.
3. Auf GitHub einen Zugangsschlüssel anlegen: *Settings → Developer settings → Personal access tokens → Fine-grained tokens*, nur für das Repository `mathe-abi`, Berechtigung *Contents: Read and write*.
4. In den Plugin-Einstellungen von Git unter *Authentication* deinen GitHub-Benutzernamen und den Schlüssel als Passwort eintragen.
5. Befehlspalette (nach unten wischen) → **Git: Clone an existing remote repo** → URL `https://github.com/zuehlsdorfsneax-png/Mathe-abi.git` → als Ordner das Vault-Hauptverzeichnis wählen → Obsidian danach neu starten.
6. Nach dem Neustart unter *Einstellungen → Community-Plugins* Desmos, TikZJax, Excalidraw und Spaced Repetition aktivieren (sie kommen mit dem Klonen mit).

> [!warning] Mobil ist Git langsamer
> Auf dem iPad braucht das erste Klonen mit vielen PDFs eine Weile. Die großen PDFs im Eingang lieber am Rechner hochladen.

## Synchronisieren
- Beim Öffnen holt Obsidian automatisch neue Inhalte (*Pull*), danach alle 10 Minuten.
- Deine Änderungen werden alle 10 Minuten automatisch gespeichert und hochgeladen.
- Von Hand: Befehlspalette (`Cmd/Strg + P`) → **Git: Commit-and-sync**.
- Wenn Claude neue Blätter erstellt hat: einmal *Commit-and-sync* ausführen, dann sind sie da.

## So ist der Vault aufgebaut
- `00 Übersicht`: Start, Themenlandkarte, Prüfungsformat, Operatoren, diese Anleitung
- `10`–`40`: die Themen, je Thema eine Notiz (`AN-06 Ableitungsregeln`) und später daneben `… – Lernblatt`, `… – Übung`, `… – Lösungen`
- `2 Quellen und Sonstiges/Nicht prüfungsrelevant`: aussortierte Inhalte
- `2 Quellen und Sonstiges/Originale`: deine GoodNotes-PDFs (siehe [[Eingang – so geht's]])
- `2 Quellen und Sonstiges/Transkripte`: abgetippte Aufzeichnungen, eine Datei pro PDF
- `2 Quellen und Sonstiges/Vorlagen`, `2 Quellen und Sonstiges/Anhänge`: Vorlagen und Bilder

## Karteikarten lernen
- Zu jedem Thema gibt es (sobald erstellt) eine Datei `… – Karteikarten`. Die Stapel heißen nach Sachgebiet: Grundlagen, Analysis, Geometrie, Stochastik.
- Lernen: links in der Leiste das Karten-Symbol (**Review flashcards**) oder Befehlspalette → *Spaced Repetition: Review flashcards*.
- Nach jeder Karte bewertest du mit *Schwer / Gut / Leicht*. Das Plugin plant danach, wann die Karte wiederkommt, und speichert das als unsichtbaren Kommentar in der Datei. Diese Kommentare nicht löschen.

## Tipps
- Eingeklappte Kästen (Lösungen, Tipps, Selbsttest) öffnest du mit einem Klick auf den Titel.
- In der Fortschrittstabelle auf der Startseite kannst du Status und Häkchen direkt anklicken und ändern.
- Strg/Cmd-Klick auf einen Link öffnet ihn in einem neuen Tab. Die Graph-Ansicht zeigt, wie die Themen zusammenhängen.
- Lernblätter lassen sich über *⋯ → Als PDF exportieren* ausdrucken.
