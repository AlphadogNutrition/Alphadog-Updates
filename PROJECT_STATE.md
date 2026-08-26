# Alphadog Manager – Projektstand

Stand: 2026-08-26

## Aktuelle Version

Letzte gebaute Version im Chat: **v3.11.49**

Datei: `Alphadog_Manager_v3.11.49_OHNE_INTEGRATIONEN.zip`

## Update-System

- GitHub-Repository: `AlphadogNutrition/Alphadog-Updates`
- stabile GitHub-Releases sind die Standardquelle der App
- Launcher prüft beim Start kurz auf neue stabile Releases und meldet Updates vor dem App-Start
- zusätzlicher `UPDATE_CHECKER.pyw` läuft im Windows-Autostart und prüft stündlich, auch wenn die Haupt-App geschlossen ist
- Benachrichtigungen werden pro Windows-Benutzer wiederholt; Standard-Erinnerung 6 Stunden
- All-Users-Autostart wird best-effort versucht; ohne erhöhte Rechte bleibt der aktuelle Windows-Benutzer sicher eingerichtet
- Desktop-/Startmenü-Verknüpfungen laufen über `STARTEN.pyw`, damit Update-Hinweise nicht umgangen werden
- die App kann ZIP herunterladen, SHA-256 prüfen, vor dem Update ein Backup erstellen und anschließend aktualisieren
- Release soll ZIP + passende `.sha256` enthalten
- keine Secrets/Kundendaten im Repository speichern
- die Updateprüfung wählt ausdrücklich die numerisch neueste passende stabile Version; Nutzer können mehrere ausgelassene Versionen direkt überspringen, z. B. v3.11.45 -> v3.11.49
- Einschränkung: Wenn der PC ausgeschaltet ist oder kein Windows-Benutzer angemeldet ist, kann keine sichtbare Benachrichtigung erscheinen. Beim nächsten Login/Start wird wieder geprüft.

### Automatische GitHub-Veröffentlichung

Im öffentlichen Update-Repository ist die automatische Release-Infrastruktur vorbereitet:

- `.github/workflows/release-verify.yml` prüft veröffentlichte Releases automatisch auf ZIP, passende `.zip.sha256`, korrekte Prüfsumme, ZIP-Integrität und erwartete Alphadog-Dateien.
- `AUTO_RELEASE_SETUP.md` beschreibt die sichere Zwei-Repository-Struktur.
- `PRIVATE_REPO_RELEASE_WORKFLOW.yml` ist die fertige Workflow-Vorlage für das private Quellcode-Repository.

Zielarchitektur:

- privat: `AlphadogNutrition/Alphadog-Manager` mit Quellcode und automatischem Build
- öffentlich: `AlphadogNutrition/Alphadog-Updates` nur für fertige Releases, Changelog und Projektstand

Einmalig noch erforderlich: privates Repository `Alphadog-Manager` erstellen, ChatGPT/GitHub-App dafür freigeben und dort das Action-Secret `UPDATE_REPO_TOKEN` setzen. Danach kann der vorbereitete Workflow Tags wie `v3.11.50` automatisch bauen, hashen und als stabilen Release in `Alphadog-Updates` veröffentlichen.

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

Einheitliches Alphadog-Nutrition-Layout für:

- Rechnungen
- Gutschriften
- Lieferscheine
- Shopify-Auszahlungsabrechnungen
- eBay-Auszahlungsabrechnungen
- TEMU-bezogene Rechnungen/Gutschriften
- Finanzberichte
- Buchhaltungs-Auswertungen
- relevante ausgehende E-Mails

Designregeln:

- goldenes Alphadog-Nutrition-Logo
- Firmendaten + USt-IdNr. oben links
- Titel/Belegdaten rechts
- gleiches A4-Raster: 16 mm links/rechts, 178 mm nutzbare Breite
- Header, Adressblock, Tabellen und Footer an denselben Außenkanten
- §19-UStG-Hinweis auf jeder relevanten PDF-Seite

§19-Hinweis:

`Steuerbefreiung für Kleinunternehmer gemäß § 19 UStG. Es wird keine Umsatzsteuer ausgewiesen.`

## FiBu

FiBu enthält u. a.:

- Rechnungen
- Gutschriften / Storno
- Auszahlungen
- Finanzberichte
- Betrag-Spalten bei Rechnungen/Gutschriften/Auszahlungen
- eBay- und Shopify-Auszahlungsbelege
- Finanzberichte / Auszahlungsabgleich

Scroll-/Leerflächen-Probleme wurden mehrfach korrigiert. Kurze Listen sollen oben bündig beginnen; Scrollbar nur wenn nötig.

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

- Einstellungen enthalten Developer-Portal-Daten: App ID / API Key bzw. Client ID / Secret / Contact-ID / OAuth2 / ShipIT
- neuer bevorzugter Flow: OAuth2 Client Credentials -> GLS ShipIT -> PDF-Label -> Tracking -> Shopify
- alte WebAPI bleibt als Fallback
- Versandlabel selbst bleibt im GLS-Originalformat

## Navigation / UI

- Standardanzeigeprofil WQHD 2560x1440
- Sidebar gruppiert in normale Bereiche, FINANZEN und SYSTEM
- Reiter „Sicherung“ wurde aus der Sidebar entfernt; Backup bleibt in Einstellungen
- Reiter „Integrationen“ wurde aus der Sidebar entfernt; Integrations-/API-Einstellungen bleiben in Einstellungen
- Reiter können vorgewärmt werden; FiBu/Ausgaben-Cache wurde früher in den Warmstart verschoben
- `STARTEN.pyw` startet die App direkt, zeigt aber bei einem gefundenen GitHub-Update vorher eine kompakte Update-Meldung

## Bekannte / gewünschte nächste Punkte

- Backup-Uhrzeit für tägliche Backups ergänzen
- wöchentliche Backup-Auswahl mit Wochentag + Uhrzeit
- „Nächstes Backup“-Anzeige
- privates Repository `Alphadog-Manager` einmalig erstellen und Release-Workflow aktivieren
- v3.11.49 als GitHub Release mit ZIP + `.sha256` veröffentlichen
- künftig PROJECT_STATE.md + CHANGELOG.md nach wichtigen Änderungen aktualisieren

## Wichtiger Arbeitsgrundsatz

Diese Datei ist die kompakte technische Übergabe. Sie ersetzt nicht den kompletten Chat, sondern enthält nur relevante Projektinformationen. Keine Secrets, Tokens, Passwörter, Kundendaten oder personenbezogenen Inhalte hier speichern.
