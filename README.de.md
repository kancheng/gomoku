# Gomoku (Fünf-in-einer-Reihe) – HTML Canvas Demo

![Demo](demo.png)

Ein leichtgewichtiges **Gomoku**-Spiel mit **HTML + JavaScript + Canvas**:

- PvP (Mensch vs Mensch) und PvE (Mensch vs KI)
- Einfache KI (Scoring): blockiert Bedrohungen und baut eigene Chancen auf
- Replay-Steuerung (Zurück/Weiter + Slider)
- Export/Import als JSON (inkl. Summary + Verbots-Logs)
- Mehrsprachige Oberfläche mit Speicherung der Sprache (localStorage)

## Demo starten

Öffne `index.html` direkt im Browser.

## Ausführen

1. Repo klonen (oder Dateien herunterladen)
2. `index.html` im Browser öffnen
3. Modus, Farbe und Sprache im UI auswählen

## Regeln (Renju-ähnliche Einschränkungen für Schwarz)

- Schwarz verboten: Overline (6+), Doppel-Drei, Doppel-Vier
- Schwarz gewinnt nur mit **exakt 5**
- Weiß gewinnt mit **5 oder mehr**

## Export / Import

- Export JSON: `moves`, `summary`, `forbidden_events`
- Import JSON: JSON einfügen und laden