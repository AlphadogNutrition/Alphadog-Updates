# Alphadog Manager – Projektstand

Stand: 2026-08-27

## Aktuelle Version

Letzte gebaute und veröffentlichte Version: **v3.11.53**

Release-Datei: `Alphadog_Manager_v3.11.53.zip`

## Arbeitsregel

Neue Funktionen und Änderungen werden vor einer Veröffentlichung getestet. Eine Veröffentlichung erfolgt erst nach ausdrücklicher Update-Freigabe. Keine Secrets, Tokens, Kundendaten oder personenbezogenen Inhalte in diesen Projektstatus schreiben.

## Update-System

- öffentliches Update-Repository: `AlphadogNutrition/Alphadog-Updates`
- privates Build-Repository: `AlphadogNutrition/Alphadog-Manager`
- stabile GitHub Releases sind die Standardquelle der App
- direkte Versionssprünge auf die numerisch neueste stabile Version sind möglich
- ZIP + passende `.zip.sha256` werden automatisch gebaut und veröffentlicht
- Release-Workflow prüft Versionsstand, erforderliche v3.11.53-Funktionen, kompiliert alle Python-/PYW-Dateien und testet die ZIP-Integrität
- öffentliche `release-verify.yml` prüft die fertigen Release-Artefakte nochmals
- v3.11.53 wurde über diesen Ablauf erfolgreich gebaut, veröffentlicht und verifiziert

## Branding / Icons

Ab v3.11.53 sind Markenlogo und Windows-Appicon bewusst getrennt:

- Sidebar, Blog und PDF-/Dokumentenbranding: originales vollständiges **ALPHADOG NUTRITION** Logo
- Fenster, Taskleiste, Tray und Windows-Verknüpfungsicon: wieder das frühere goldene Pfoten-/Kronenlogo
- `Alphadog Manager starten.lnk` bleibt im Programmordner vorgesehen

## Alphadog AI / Blog Writer

Der Blog Writer erzeugt responsives ALPHADOG-Premium-HTML und pflegt SEO-Titel/Meta getrennt als Shopify-SEO-Daten.

Ab v3.11.53 zusätzlich:

- Blogformate: Ratgeber, Kaufberatung, Vergleich, FAQ, How-to
- Längen: Kompakt, Standard, Ausführlich, Deep
- automatische Veröffentlichung nach ausgewählten Wochentagen und Uhrzeit
- SEO-Titel weiterhin maximal 60 Zeichen, Meta Description maximal 155 Zeichen mit sauberer Wortgrenze
- kein zusätzliches H1 im Artikelkörper; Shopify-Artikeltitel bleibt das Seiten-H1
- Produktbilder mit ALT-Texten und internen Produktlinks/CTA
- HTML kann separat kopiert werden

## Alphadog SEO Master

Ab v3.11.53 deutlich erweitert:

- SEO-Titel und Meta Descriptions prüfen
- fehlende/zu kurze/zu lange Metadaten erkennen
- ALT-Texte prüfen
- dünne Produkttexte erkennen
- doppelte Produkttitel, SEO-Titel und Meta Descriptions erkennen
- URL-/Handle-Probleme und weitere technische Hinweise
- Filter für Kritisch, Meta, ALT, Content, Duplikate und Technik
- Produktsuche und Vorschläge
- SEO-Audit-Export als CSV und JSON

## Shopify / Produktcache

- Produktdaten werden lokal in SQLite gespiegelt
- Produktbilder werden begrenzt parallel geladen und auf Datenträger gecacht
- ab v3.11.53 werden vorhandene lokale Produkt-Thumbnails beim Start vorgewärmt, damit Bilder bei folgenden Starts schneller sichtbar sind
- Blogartikel können inklusive HTML und separaten SEO-Metafeldern veröffentlicht werden

## Dashboard

Bestellstatus zeigt zusätzlich die **Gesamtbestellungen nach Kanal** für:

- Shopify
- TEMU
- eBay

## DPD

Ab v3.11.53:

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

Ab v3.11.53:

- unnötige weiße Lücke zwischen oberer Filter-/Reiterleiste und Tabellenkopf entfernt
- `Betrag`-Spaltenkopf und Auszahlungsbeträge exakt an derselben rechten Linie ausgerichtet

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
