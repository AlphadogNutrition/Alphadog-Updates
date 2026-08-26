# Alphadog Manager – Projektstand

Stand: 2026-08-26

## Aktuelle Version

Letzte gebaute und veröffentlichte Version: **v3.11.51**

Release-Datei: `Alphadog_Manager_v3.11.51.zip`

## Update-System

- GitHub-Repository: `AlphadogNutrition/Alphadog-Updates`
- stabile GitHub-Releases sind die Standardquelle der App
- Launcher prüft beim Start kurz auf neue stabile Releases und meldet Updates vor dem App-Start
- zusätzlicher `UPDATE_CHECKER.pyw` läuft im Windows-Autostart und prüft stündlich, auch wenn die Haupt-App geschlossen ist
- Benachrichtigungen werden pro Windows-Benutzer wiederholt; Standard-Erinnerung 6 Stunden
- All-Users-Autostart wird best-effort versucht; ohne erhöhte Rechte bleibt der aktuelle Windows-Benutzer sicher eingerichtet
- Desktop-/Startmenü-Verknüpfungen laufen über `STARTEN.pyw`, damit Update-Hinweise nicht umgangen werden
- die App kann ZIP herunterladen, SHA-256 prüfen, vor dem Update ein Backup erstellen und anschließend aktualisieren
- Release enthält ZIP + passende `.sha256`
- keine Secrets/Kundendaten im Repository speichern
- die Updateprüfung wählt ausdrücklich die numerisch neueste passende stabile Version; Nutzer können mehrere ausgelassene Versionen direkt überspringen
- Einschränkung: Wenn der PC ausgeschaltet ist oder kein Windows-Benutzer angemeldet ist, kann keine sichtbare Benachrichtigung erscheinen. Beim nächsten Login/Start wird wieder geprüft.
- ab v3.11.51 wird beim Update nach dem bereits erstellten Pre-Update-Backup kein zweites Exit-Backup mehr erzeugt; das Hauptfenster wird sofort ausgeblendet und der Tray sauber beendet
- das Update-Fenster bleibt während des kritischen Vorgangs im Vordergrund und die frisch aktualisierte App startet direkt, ohne danach noch einmal online nach Updates zu suchen

### Automatische GitHub-Veröffentlichung

Die automatische Release-Infrastruktur ist aktiv:

- privat: `AlphadogNutrition/Alphadog-Manager` mit Build-Patch/Version und GitHub Actions
- öffentlich: `AlphadogNutrition/Alphadog-Updates` für fertige Releases, Changelog und Projektstand
- Repository-Secret `UPDATE_REPO_TOKEN` ist eingerichtet
- `.github/workflows/publish-release.yml` baut und veröffentlicht neue Versionen automatisch
- `.github/workflows/release-verify.yml` im öffentlichen Repo prüft veröffentlichte Releases auf ZIP, passende `.zip.sha256`, korrekte Prüfsumme, ZIP-Integrität und erwartete Alphadog-Dateien
- v3.11.50 und v3.11.51 wurden über diesen Ablauf automatisch veröffentlicht

## Backup

Unter Einstellungen existiert ein Backup-Bereich mit:

- automatische Backups
- Rhythmus 3h / 6h / 12h / täglich / wöchentlich
- Backup beim Beenden
- Backup vor App-Update
- Aufbewahrungsanzahl
- zusätzlicher sicherer Speicherort (z. B. OneDrive/NAS/USB)
- Backup jetzt erstellen
- Backup wiederherstellen
- Backup-Ordner öffnen

Empfohlener nächster Ausbau: feste Uhrzeit für tägliche Backups, Wochentag + Uhrzeit für wöchentliche Backups und Anzeige „Nächstes Backup“.

## Dokumentenarchiv

Dokumente werden automatisch in Jahr-/Monat-Struktur archiviert, z. B.:

- Rechnungen/YYYY/MM_Monat
- Gutschriften/YYYY/MM_Monat
- Auszahlungen/Shopify/YYYY/MM_Monat
- Auszahlungen/eBay/YYYY/MM_Monat
- Lieferscheine/YYYY/MM_Monat
- Picklisten/YYYY/MM_Monat
- Versandlabels/<Carrier>/YYYY/MM_Monat
- Finanzberichte/YYYY/MM_Monat
- Eingangsrechnungen/YYYY/MM_Monat
- Belegquellen/Shopify bzw. eBay

Unter Einstellungen gibt es direkte Buttons zum Öffnen der Belegordner.

## PDF-/E-Mail-Design

Einheitliches Alphadog-Nutrition-Layout für Rechnungen, Gutschriften, Lieferscheine, Shopify-/eBay-Auszahlungsabrechnungen, TEMU-bezogene Belege, Finanzberichte, Buchhaltungs-Auswertungen und relevante E-Mails.

Designregeln:

- goldenes Alphadog-Nutrition-Logo
- Firmendaten + USt-IdNr. oben links
- Titel/Belegdaten rechts
- gleiches A4-Raster: 16 mm links/rechts, 178 mm nutzbare Breite
- Header, Adressblock, Tabellen und Footer an denselben Außenkanten
- §19-UStG-Hinweis auf jeder relevanten PDF-Seite

## FiBu

FiBu enthält u. a. Rechnungen, Gutschriften/Storno, Auszahlungen, Finanzberichte, Betrag-Spalten und eBay-/Shopify-Auszahlungsbelege. Kurze Listen sollen oben bündig beginnen; Scrollbar nur wenn nötig.

## eBay

- Production-Key-Management-Endpunkt auf `apiz.ebay.com` korrigiert
- Application Access Token über client_credentials vorgesehen
- eBay-Auszahlungsabrechnungen mit zugehörigen Transaktionen/Kundendaten
- Quelldaten lokal verschlüsselt und Hash/Protokollierung vorgesehen

## Shopify

- Produkte werden lokal in SQLite gespiegelt
- Bilder werden begrenzt parallel geladen und gecacht
- Produktansicht soll primär aus lokalem Cache öffnen
- Shopify-Auszahlungsabrechnungen werden automatisch erzeugt/archiviert

## GLS

- Developer-Portal-Daten: App ID / API Key bzw. Client ID / Secret / Contact-ID / OAuth2 / ShipIT
- bevorzugter Flow: OAuth2 Client Credentials -> GLS ShipIT -> PDF-Label -> Tracking -> Shopify
- alte WebAPI bleibt als Fallback
- Versandlabel selbst bleibt im GLS-Originalformat

## Navigation / UI

- Anzeigeprofil-Reihenfolge: **Automatisch**, **Full HD (1920×1080)**, **WQHD (2560×1440)**
- „Automatisch“ ist der Standard für neue/ungültige Einstellungen
- Automatik erkennt den aktuell verwendeten Monitor und passt das App-Fenster an dessen tatsächliche verfügbare Arbeitsfläche an
- feste Full-HD-/WQHD-Zielgrößen bleiben auswählbar und werden auf kleineren Monitoren sicher begrenzt
- Sidebar gruppiert in normale Bereiche, FINANZEN und SYSTEM
- Reiter „Sicherung“ und „Integrationen“ wurden aus der Sidebar entfernt; Funktionen bleiben unter Einstellungen erreichbar
- ab v3.11.51 verwendet die App das echte Alphadog-Nutrition-Logo statt des bisherigen separaten Pfoten-Appsymbols in App-Fenstern, Tray/Taskleiste und relevanten Markenbereichen
- Windows-Shortcuts erzeugen ihr `.ico` direkt aus dem Alphadog-Nutrition-Logo
- `Alphadog Manager starten.lnk` wird zusätzlich direkt im Programmordner angelegt
- Einstellungen-Navigation nutzt Dienstlogos für Shopify/eBay/GLS/DPD/DHL und eigene klare Line-Icons für Systembereiche
- `STARTEN.pyw` startet die App direkt, zeigt aber bei einem gefundenen GitHub-Update vorher eine kompakte Update-Meldung

## Bekannte / gewünschte nächste Punkte

- Backup-Uhrzeit für tägliche Backups ergänzen
- wöchentliche Backup-Auswahl mit Wochentag + Uhrzeit
- „Nächstes Backup“-Anzeige
- künftig PROJECT_STATE.md + CHANGELOG.md nach wichtigen Änderungen aktualisieren

## Wichtiger Arbeitsgrundsatz

Diese Datei ist die kompakte technische Übergabe. Keine Secrets, Tokens, Passwörter, Kundendaten oder personenbezogenen Inhalte hier speichern.
