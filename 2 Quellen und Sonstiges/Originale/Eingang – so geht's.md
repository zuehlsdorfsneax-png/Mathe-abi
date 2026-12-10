---
typ: übersicht
---
# Eingang für GoodNotes-PDFs

Hier kommen die **unveränderten** PDF-Exporte aus GoodNotes hinein.

1. In GoodNotes das Notizbuch als **PDF** exportieren (mit Seitenhintergrund, ohne Kommentare reicht).
2. Datei sinnvoll benennen: `JJJJ-MM Fach-Thema.pdf`, z. B. `2025-09 Q1 Analysis.pdf`. Keine Sonderzeichen außer Bindestrich nötig.
3. Datei in diesen Ordner legen und synchronisieren (Git: *Commit-and-sync*).

> [!warning] Dateigröße
> GitHub nimmt keine Dateien über **100 MB** an (ab 50 MB gibt es eine Warnung). Große Notizbücher in GoodNotes vorher aufteilen oder die PDF direkt im Chat hochladen.

Was danach passiert: Claude transkribiert jede PDF einmal nach `2 Quellen und Sonstiges/Transkripte/` und ordnet jede Seite einem Thema zu. Die PDFs bleiben hier als Original liegen.
