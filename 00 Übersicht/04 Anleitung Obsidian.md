---
typ: übersicht
---
# Anleitung: Vault in Obsidian öffnen

Dieser Vault liegt im privaten GitHub-Repository **zuehlsdorfsneax-png/mathe-abi**. Synchronisiert wird über das Plugin **Git** (Obsidian Git). Es ist bereits im Vault enthalten und vorkonfiguriert.

## Benötigte Plugins
| Plugin | Art | Wozu |
| --- | --- | --- |
| **Git** (Obsidian Git) | Community-Plugin, schon im Vault | Holt neue Blätter von GitHub und lädt deine Änderungen hoch |
| Bases | Kern-Plugin, schon aktiv | Fortschrittstabelle auf der Startseite |
| Vorlagen | Kern-Plugin, schon aktiv | Vorlagen aus `98 Vorlagen` |

Mehr braucht es nicht. Formeln (LaTeX, `$...$`) zeigt Obsidian ohne Plugin an. Voraussetzung: eine aktuelle Obsidian-Version (mind. 1.13).

## Am Mac oder PC
1. [Obsidian](https://obsidian.md) installieren.
2. **Git** muss auf dem Rechner vorhanden sein. Mac: im Terminal `git --version` eingeben und die Installation der Entwicklerwerkzeuge bestätigen. Windows: [git-scm.com](https://git-scm.com) installieren.
3. Repository klonen, am einfachsten mit [GitHub Desktop](https://desktop.github.com): *File → Clone repository → mathe-abi*. Den Ordner merken.
4. In Obsidian: *Ordner als Vault öffnen* → den geklonten Ordner `mathe-abi` wählen.
5. Obsidian fragt, ob du dem Vault vertraust: **Vertrauen und Plugins aktivieren** wählen. Falls nicht: *Einstellungen → Community-Plugins → Eingeschränkten Modus ausschalten*, dann **Git** aktivieren.
6. Startseite öffnen: links unter *Lesezeichen* → **Start**.

## Am iPad oder iPhone
1. Obsidian aus dem App Store installieren und einen **neuen leeren Vault** `mathe-abi` anlegen (nicht in iCloud speichern, sonst gibt es Konflikte mit Git).
2. *Einstellungen → Community-Plugins* → eingeschränkten Modus ausschalten → *Durchsuchen* → **Git** installieren und aktivieren.
3. Auf GitHub einen Zugangsschlüssel anlegen: *Settings → Developer settings → Personal access tokens → Fine-grained tokens*, nur für das Repository `mathe-abi`, Berechtigung *Contents: Read and write*.
4. In den Plugin-Einstellungen von Git unter *Authentication* deinen GitHub-Benutzernamen und den Schlüssel als Passwort eintragen.
5. Befehlspalette (nach unten wischen) → **Git: Clone an existing remote repo** → URL `https://github.com/zuehlsdorfsneax-png/mathe-abi.git` → als Ordner das Vault-Hauptverzeichnis wählen → Obsidian danach neu starten.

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
- `90 Nicht prüfungsrelevant`: aussortierte Inhalte
- `91 Eingang`: deine GoodNotes-PDFs (siehe [[Eingang – so geht's]])
- `92 Transkripte`: abgetippte Aufzeichnungen, eine Datei pro PDF
- `98 Vorlagen`, `99 Anhänge`: Vorlagen und Bilder

## Tipps
- In der Fortschrittstabelle auf der Startseite kannst du Status und Häkchen direkt anklicken und ändern.
- Strg/Cmd-Klick auf einen Link öffnet ihn in einem neuen Tab. Die Graph-Ansicht zeigt, wie die Themen zusammenhängen.
- Lernblätter lassen sich über *⋯ → Als PDF exportieren* ausdrucken.
