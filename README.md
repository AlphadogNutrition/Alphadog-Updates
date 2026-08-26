# Alphadog Manager Updates

Dieses Repository dient ausschließlich für Alphadog-Manager-Updates und technische Projektinformationen.

## Zweck

- Programm-Releases und Prüfsummen bereitstellen
- Änderungsverlauf dokumentieren
- Den aktuellen technischen Projektstand kompakt festhalten
- Einen sauberen Übergabepunkt für zukünftige Arbeiten schaffen

## Sicherheit

Hier werden **keine** Kundendaten, Rechnungen, E-Mail-Inhalte, Passwörter, Tokens, API-Secrets oder Backups gespeichert.

## Update-Repository

Repository: `AlphadogNutrition/Alphadog-Updates`

Die App kann GitHub Releases verwenden, um neue Versionen zu erkennen. Ein Release soll immer enthalten:

- `Alphadog_Manager_vX.Y.Z....zip`
- passende `.sha256`-Datei

Vor einem Update soll Alphadog ein verifiziertes Backup erstellen, die Prüfsumme kontrollieren und erst danach aktualisieren.

## Projektstand

Der aktuelle kompakte Projektstatus liegt in [`PROJECT_STATE.md`](PROJECT_STATE.md).

Änderungen je Version stehen in [`CHANGELOG.md`](CHANGELOG.md).
