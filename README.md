# EasyRep Bedarfsanalyse

Internes Verkaufstool der EasyRep AG: standardisierte Bedarfsanalyse im Kundengespräch und daraus ein individueller Vorschlag als PDF.

- Läuft komplett im Browser, ohne Server und ohne Login.
- Analysen werden nur im Browser der Person gespeichert, die das Tool nutzt (localStorage).
- Sicherung und Weitergabe über «Sicherung speichern» und «Datei laden» (JSON-Datei).
- PDF wird im Browser erzeugt (pdfmake, Schrift Schibsted Grotesk eingebettet).

## Dateien

- `index.html`: das ganze Tool
- `vendor/pdfmake.min.js`, `vendor/fonts.js`: PDF-Erzeugung mit eingebetteter Schrift
- `vendor/xlsx.full.min.js`: Fahrzeuglisten aus Excel lesen
- `beispiele/*.json`: eine ausgefüllte, erfundene Beispielanalyse pro Branche im Format der Sicherung. In der Liste über «Beispiel laden», oder direkt mit «Datei laden». Eine neue Analyse startet immer leer.

## Hosting

GitHub Pages, Branch `main`, Ordner `/ (root)`. Die Seite ist für Suchmaschinen gesperrt (`robots.txt`, `noindex`).

## Preise und Inhalte anpassen

In `index.html`: `PRICES` (Standardpreise; `asset` ist der Preis pro Tracker, leer = «gemäss Offerte»), `PAINS` (Themen, Fragen, Lösungstexte), `SECTIONS` (Fragen im Gespräch), `ASSUME` (Annahmen fürs Rechenbeispiel), `INDUSTRY_FIRST` (Reihenfolge der Themen pro Branche), `EXAMPLES` (Beispieldateien pro Branche).
