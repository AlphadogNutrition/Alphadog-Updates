# Automatische Alphadog-Releases

Ziel: Zukünftige Alphadog-Versionen sollen ohne manuelles Anlegen eines GitHub-Releases veröffentlicht werden.

## Zielarchitektur

- **Privates Quellcode-Repository:** `AlphadogNutrition/Alphadog-Manager`
  - enthält Quellcode und Assets
  - baut die ZIP
  - erzeugt die `.sha256`
  - veröffentlicht beides automatisch im öffentlichen Update-Repository
- **Öffentliches Update-Repository:** `AlphadogNutrition/Alphadog-Updates`
  - enthält README / Projektstatus / Changelog
  - enthält nur fertige Releases
  - wird von installierten Alphadog-Apps zur Update-Prüfung verwendet

## Warum zwei Repositories?

Der Programmquellcode soll nicht öffentlich werden. Die installierte App muss die fertigen Update-Dateien aber ohne GitHub-Login abrufen können.

## Einmalige manuelle Einrichtung

1. Neues **privates** Repository erstellen: `Alphadog-Manager`.
2. ChatGPT/GitHub-App für dieses Repository freigeben.
3. Im privaten Repository unter `Settings -> Secrets and variables -> Actions` ein Secret anlegen:
   - Name: `UPDATE_REPO_TOKEN`
   - Wert: ein fein abgestufter GitHub-Token, der **nur** auf `AlphadogNutrition/Alphadog-Updates` Schreibzugriff auf Contents/Releases hat.
4. Danach kann im privaten Repository ein Release-Workflow eingerichtet werden.

## Geplanter automatischer Ablauf

```text
Version im Quellcode erhöhen
        ↓
Tag v3.11.50 setzen
        ↓
GitHub Actions startet
        ↓
Python-Dateien testen / ZIP bauen
        ↓
SHA-256 erzeugen
        ↓
Release v3.11.50 in Alphadog-Updates anlegen
        ↓
ZIP + .sha256 hochladen
        ↓
Alphadog-Installationen erkennen das neue Update
```

## Release-Sicherheitsprüfung

Im öffentlichen Repository existiert `.github/workflows/release-verify.yml`.
Der Workflow prüft bei veröffentlichten Releases automatisch:

- genau eine `.zip`
- genau eine dazu passende `.zip.sha256`
- SHA-256 stimmt mit der ZIP überein
- ZIP ist nicht beschädigt
- erwartete Alphadog-Dateien sind enthalten

## Sicherheitsregeln

Niemals im öffentlichen Repository speichern:

- Kundendaten
- Rechnungen oder Backups
- Shopify-/eBay-/GLS-Tokens
- API-Secrets
- E-Mail-Passwörter
- vollständigen internen Programmquellcode

Das öffentliche Repository bleibt ausschließlich für Update-Artefakte und bereinigte technische Dokumentation.
