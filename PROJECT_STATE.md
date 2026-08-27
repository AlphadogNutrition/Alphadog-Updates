# Alphadog Manager – Projektstand

Stand: 2026-08-27

## Aktuelle Version

Letzte gebaute und veröffentlichte Version: **v3.11.55**

Release-Datei: `Alphadog_Manager_v3.11.55.zip`

## Arbeitsregel

Neue Funktionen und Änderungen werden vor einer Veröffentlichung getestet. Eine Veröffentlichung erfolgt erst nach ausdrücklicher Update-Freigabe. Keine Secrets, Tokens, Kundendaten oder personenbezogenen Inhalte in diesen Projektstatus schreiben.

## Update-System

- öffentliches Update-Repository: `AlphadogNutrition/Alphadog-Updates`
- privates Build-Repository: `AlphadogNutrition/Alphadog-Manager`
- stabile GitHub Releases sind die Standardquelle der App
- direkte Versionssprünge auf die numerisch neueste stabile Version sind möglich
- ZIP + passende `.zip.sha256` werden automatisch gebaut und veröffentlicht
- Release-Workflow prüft Versionsstand, erforderliche Funktionen, kompiliert alle Python-/PYW-Dateien und testet die ZIP-Integrität
- öffentliche `release-verify.yml` prüft die fertigen Release-Artefakte nochmals
- v3.11.55 wurde über diesen Ablauf erfolgreich gebaut, veröffentlicht und verifiziert

## Local First / Performance

Ab v3.11.55 arbeitet Alphadog konsequenter nach dem Local-First-Prinzip:

- Produkte, Bestellungen und Kunden werden beim Start zuerst aus SQLite/RAM angezeigt
- Online-Abgleiche laufen danach im Hintergrund
- Produktbilder/Thumbnails bleiben lokal auf Datenträger gecacht
- Reiter sollen nach dem ersten Aufbau aus dem lokalen Zustand arbeiten und nicht bei jedem einfachen Wechsel vollständige Plattformdaten neu laden
- zentraler priorisierter `SyncManager` begrenzt parallele Hintergrundjobs, unterstützt Retry und verhindert unnötige Doppeljobs
- Offline-/Kurzzeitausfälle externer Plattformen blockieren die lokale Oberfläche nicht

## Alphadog Sync Hub / Mehrbenutzer

v3.11.55 enthält die Grundlage für schnelle Mehrbenutzer- und Shopify-Live-Synchronisierung:

- jeder Windows-PC behält seine eigene lokale SQLite-Datenbank
- keine gemeinsame SQLite-Datei im Netzwerk
- Geräte-ID, Änderungsjournal, Hub-Cursor und Konfliktgrundlage vorhanden
- Sync Hub kann mehrere Alphadog-PCs verbinden und Änderungen verteilen
- Sync-Hub-Daten werden verschlüsselt gespeichert
- Produktion nur über HTTPS; Hub-Token/Secrets bleiben geschützt

Wichtig: Der Local-First-Betrieb funktioniert ohne zusätzlichen Server. Für echte sofortige Shopify-Webhooks und Live-Customer-Events muss der Sync Hub einmalig auf einer öffentlich erreichbaren HTTPS-Adresse eingerichtet werden.

## Shopify Live / Bestellungen

Ab v3.11.55:

- Shopify-Webhooks `orders/create` und `orders/updated` können über den Sync Hub praktisch sofort in die lokale App übernommen werden
- Webhook-HMAC-Prüfung und Ereignis-/Doppelimport-Schutz sind vorgesehen
- neue Bestellungen werden anhand eindeutiger Shopify-IDs lokal abgeglichen
- zusätzlicher API-Abgleich bleibt als Sicherheitsnetz für verpasste Ereignisse bestehen
- Live-Events für Besucher, Warenkorb, Checkout und Kauf können über Shopify Customer Events / Custom Pixel an den Sync Hub gesendet werden
- Dashboard kann aktive Besucher sowie Warenkorb-/Checkout-/Kauf-Zustände aus der Live-Zusammenfassung anzeigen
- bei fehlendem Hub oder Internet bleiben lokale Daten nutzbar

## Datenschutz / Nachvollziehbarkeit

Technische Schutzmaßnahmen in v3.11.55:

- Live-Tracking berücksichtigt den Shopify-Consent-Status
- anonyme Live-Sitzungen werden pseudonymisiert und datensparsam behandelt
- Query-Parameter und unnötige personenbezogene Daten sollen nicht für die Live-Anzeige gespeichert werden
- Secrets/Tokens werden nicht in Projektstatus oder normale Fehlermeldungen geschrieben
- zentralere Fehlerprotokollierung reduziert das Risiko, sensible Zugangsdaten in Logs auszugeben
- steuerlich relevante Shopify-Bestellereignisse erhalten eine verkettete lokale Audit-Spur mit Hash-Prüfung
- Änderungen, Stornos und Korrekturen sollen nachvollziehbar statt still überschrieben werden

Hinweis: Diese technischen Maßnahmen ersetzen keine individuelle Rechts-/Steuerberatung und keine erforderliche betriebliche Verfahrensdokumentation. Konfiguration, Aufbewahrung und tatsächlicher Einsatz müssen zum konkreten Betrieb passen.

## Branding / Icons

Ab v3.11.53 sind Markenlogo und Windows-Appicon bewusst getrennt:

- Sidebar, Blog und PDF-/Dokumentenbranding: originales vollständiges **ALPHADOG NUTRITION** Logo
- Fenster, Taskleiste, Tray und Windows-Verknüpfungsicon: wieder das frühere goldene Pfoten-/Kronenlogo
- `Alphadog Manager starten.lnk` bleibt im Programmordner vorgesehen

## Alphadog AI / Blog Writer

Der Blog Writer erzeugt responsives ALPHADOG-Premium-HTML und pflegt SEO-Titel/Meta getrennt als Shopify-SEO-Daten.

Zusätzlich vorhanden:

- Blogformate: Ratgeber, Kaufberatung, Vergleich, FAQ, How-to
- Längen: Kompakt, Standard, Ausführlich, Deep
- automatische Veröffentlichung nach ausgewählten Wochentagen und Uhrzeit
- SEO-Titel maximal 60 Zeichen, Meta Description maximal 155 Zeichen mit sauberer Wortgrenze
- kein zusätzliches H1 im Artikelkörper; Shopify-Artikeltitel bleibt das Seiten-H1
- Produktbilder mit ALT-Texten und internen Produktlinks/CTA
- HTML kann separat kopiert werden

## Alphadog SEO Master

- SEO-Titel und Meta Descriptions prüfen
- fehlende/zu kurze/zu lange Metadaten erkennen
- ALT-Texte prüfen
- dünne Produkttexte erkennen
- doppelte Produkttitel, SEO-Titel und Meta Descriptions erkennen
- URL-/Handle-Probleme und weitere technische Hinweise
- Filter für Kritisch, Meta, ALT, Content, Duplikate und Technik
- Produktsuche und Vorschläge
- SEO-Audit-Export als CSV und JSON

## Dashboard

- Gesamtbestellungen nach Shopify, TEMU und eBay
- Live-Besucher/Warenkorb/Checkout/Käufe aus dem Sync Hub möglich
- Live-Status soll schnell aktualisiert werden, während die übrige Oberfläche aus lokalen Daten arbeitet

## DPD

- eigener Button `DPD Zugang testen`
- Login versucht bei Authentifizierungsfehlern sinnvoll Produktions- und Testserver
- verständlichere Fehlermeldung, wenn Delis-/Webservice-ID und Webservice-Passwort auf beiden Umgebungen abgelehnt werden
- normales myDPD-Login-Passwort ist nicht automatisch der DPD-Webservice-Schlüssel

## GLS

- bevorzugter Flow: OAuth2 Client Credentials -> GLS ShipIT -> PDF-Label -> Tracking -> Shopify
- klassische GLS WebAPI bleibt als Fallback
- Versandlabel bleibt im GLS-Originalformat

## FiBu

FiBu enthält Rechnungen, Gutschriften/Storno, Auszahlungen, Finanzberichte sowie Betrag-Spalten und eBay-/Shopify-Auszahlungsbelege.

- unnötige weiße Lücke zwischen oberer Filter-/Reiterleiste und Tabellenkopf entfernt
- `Betrag`-Spaltenkopf und Auszahlungsbeträge an derselben rechten Linie ausgerichtet

## Backup

Unter Einstellungen vorhanden:

- automatische Backups 3h / 6h / 12h / täglich / wöchentlich
- Backup beim Beenden
- Backup vor App-Update
- Aufbewahrungsanzahl
- zusätzlicher sicherer Speicherort, z. B. OneDrive/NAS/USB
- Backup jetzt erstellen / wiederherstellen / Ordner öffnen

Gewünschter nächster Ausbau: feste Uhrzeit für tägliche Backups, Wochentag + Uhrzeit für wöchentliche Backups und Anzeige `Nächstes Backup`.

## Dokumentenarchiv

Automatische Jahr-/Monat-Struktur u. a. für Rechnungen, Gutschriften, Shopify-/eBay-Auszahlungen, Lieferscheine, Picklisten, Versandlabels, Finanzberichte, Eingangsrechnungen und Belegquellen.

## PDF-/E-Mail-Design

Einheitliches Alphadog-Nutrition-Layout mit goldenem Markenlogo, Firmendaten/USt-IdNr., A4-Raster und §19-UStG-Hinweis auf jeder relevanten PDF-Seite.

## Navigation / Anzeige

- Anzeigeprofile: **Automatisch**, Full HD, WQHD
- Automatisch ist Standard und passt sich an die verfügbare Arbeitsfläche des aktuellen Monitors an
- Sidebar gruppiert normale Bereiche, FINANZEN und SYSTEM
- Reiter `Sicherung` und `Integrationen` sind aus der Sidebar entfernt; Funktionen bleiben unter Einstellungen erreichbar
