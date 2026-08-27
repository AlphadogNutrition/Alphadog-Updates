# Changelog

## v3.11.53
- Alphadog SEO Master deutlich erweitert: Prüfungen für SEO-Titel, Meta Descriptions, ALT-Texte, dünne Inhalte, Duplikate und technische URL-/Handle-Probleme; zusätzliche Filter sowie CSV-/JSON-Audit-Export
- Blog Writer um Formate Ratgeber, Kaufberatung, Vergleich, FAQ und How-to sowie Längenstufen Kompakt, Standard, Ausführlich und Deep erweitert
- automatische Blog-Veröffentlichung kann nach ausgewählten Wochentagen und Uhrzeit geplant werden
- Produktbilder werden lokal auf Datenträger gecacht und beim nächsten App-Start vorgewärmt, damit Produktansichten schneller sichtbar sind
- Dashboard zeigt zusätzlich Gesamtbestellungen nach Shopify, TEMU und eBay
- DPD-Zugangstest und Anmeldung verbessert: Produktions-/Testserver-Fallback und verständlichere Meldung bei falschen Webservice-Zugangsdaten
- FiBu-Leerraum zwischen Filtern und Tabelle entfernt; Betrag-Spalte/Auszahlungsbetrag exakt unter dem Spaltenkopf ausgerichtet
- Branding wieder getrennt: originales ALPHADOG-NUTRITION-Logo bleibt in Sidebar/Blog/PDF, das frühere goldene Pfotenlogo wird wieder für Fenster, Taskleiste, Tray und Windows-Icons verwendet
- Build enthält automatische Funktionsprüfung, Python-Kompilierung, ZIP-Integritätsprüfung und Release-Verifikation

## v3.11.52
- Alphadog AI Blog Writer erzeugt und veröffentlicht den Blog-Inhalt jetzt als vollständiges responsives HTML im neuen ALPHADOG-Premium-Blog-Design
- das vom Benutzer gelieferte Hero-/Karten-Design wurde als allgemeine Blog-Vorlage übernommen: dunkler Premium-Hero, Gold-/Orange-Akzente, Produktbild, CTA, Fakten-/Benefit-Karten und mobile Breakpoints
- produktspezifische Angaben wie „Kaninchenohren“ oder „10 % günstiger“ werden nicht hart codiert, sondern dynamisch passend zum Blogthema/Produkt befüllt
- zusätzlicher Button „HTML kopieren“ im Blog Writer
- SEO-Titel und Meta Description werden getrennt vom Artikel-HTML als Shopify-SEO-Metafelder gepflegt
- SEO-Titel wird auf maximal 60 Zeichen und Meta Description auf maximal 155 Zeichen sauber an Wortgrenzen gekürzt; Hauptkeyword wird wenn sinnvoll integriert
- kein zusätzliches H1 im generierten Artikelkörper, damit der Shopify-Artikeltitel das einzelne Seiten-H1 bleiben kann
- Bild-ALT-Texte und interne Produktlinks werden für Blog-HTML sauber gesetzt
- E-Mail-Fehler „name 's' is not defined“ im Postfachzugriff behoben

## v3.11.51
- echtes Alphadog-Nutrition-Logo ersetzt das bisherige Pfoten-Appsymbol in App-Fenstern, Tray/Taskleiste und relevanten App-Bereichen
- Windows-Shortcut-Icon wird aus dem Alphadog-Nutrition-Logo erzeugt; zusätzlich gibt es `Alphadog Manager starten.lnk` direkt im Programmordner
- Einstellungen-Navigation mit echten Dienstlogos für Shopify/eBay/GLS/DPD/DHL und klaren System-Line-Icons überarbeitet
- Update-Start beschleunigt: kein doppeltes Exit-Backup nach bereits erstelltem Pre-Update-Backup, Tray-Icon wird sauber beendet
- Update-Fenster bleibt während des kritischen Vorgangs sichtbar und die frisch aktualisierte App startet direkt ohne zweite Online-Prüfung

## v3.11.50
- Anzeigeprofil-Reihenfolge geändert: Automatisch, Full HD, WQHD
- Standardanzeigeprofil für neue/ungültige Einstellungen auf „Automatisch“ gesetzt
- Automatikmodus erkennt den aktuell verwendeten Monitor und passt das App-Fenster an dessen tatsächlich verfügbare Arbeitsfläche an
- feste Full-HD- und WQHD-Profile bleiben erhalten und werden auf kleineren Monitoren sicher begrenzt

## v3.11.49
- Sidebar-Reiter „Integrationen“ entfernt; Integrations-/API-Einstellungen bleiben unter Einstellungen erreichbar
- GitHub-Updateprüfung wählt nun ausdrücklich die numerisch neueste passende stabile Version
- direkte Update-Sprünge unterstützt, z. B. v3.11.45 direkt auf v3.11.49, ohne Zwischenversionen installieren zu müssen

## v3.11.48
- Launcher prüft beim Start kurz GitHub auf neue stabile Releases und meldet verfügbare Updates vor dem App-Start
- neuer `UPDATE_CHECKER.pyw` überwacht GitHub auch bei geschlossener Haupt-App, solange Windows läuft und der Benutzer angemeldet ist
- Update-Watcher wird beim Installieren/Aktualisieren in den Windows-Autostart eingetragen; All-Users-Autostart wird zusätzlich best-effort versucht
- Desktop- und Startmenü-Verknüpfungen starten nun über `STARTEN.pyw`, damit Update-Hinweise nicht umgangen werden
- GitHub-Updatequelle standardmäßig auf `AlphadogNutrition/Alphadog-Updates` gesetzt
- Einstellungen um Hintergrund-Update-Meldungen und Erinnerungsintervall erweitert
- Launcher/Watcher können eine sofortige sichtbare Update-Prüfung beim nächsten App-Start anfordern

## v3.11.47
- Sidebar-Reiter „Sicherung“ entfernt; Backup bleibt unter Einstellungen
- Grundlage für GitHub-Update-Repository vorbereitet

## v3.11.46
- Backup-Einstellungen erweitert
- zusätzlicher sicherer Speicherort für Backups
- Backup vor Updates
- direkte Dokumentenordner-Buttons
- Einstellungen-Fehler bei GLS-Bindings korrigiert
- FiBu/Ausgaben-Warmstart und Cache-Fehler korrigiert

## v3.11.45
- Online-Update-System vorbereitet
- Manifest-/GitHub-Updatequelle
- SHA-256-Prüfung
- Updater mit Backup/Rollback-Ansatz

## v3.11.44
- Direktstart ohne zusätzlichen Zwischen-Launcher

## v3.11.43
- Reiter-Warmstart und sanftes Einblenden vorbereitet
- Launcher/Installer-Aktionsbuttons verbessert

## v3.11.42
- automatisches Dokumentenarchiv mit Jahr-/Monat-Struktur
- automatische Archivierung von Rechnungen, Gutschriften und Auszahlungen

## v3.11.41
- GLS Developer Portal / OAuth2 / ShipIT-Flow in der App angebunden
- klassische GLS WebAPI als Fallback beibehalten

## v3.11.40
- einheitliches PDF- und E-Mail-Branding

## v3.11.39
- PDF-Breitenraster vereinheitlicht

## v3.11.38
- einheitliches Layout für Shopify/eBay/TEMU/Finanzberichte/Buchhaltung-PDFs

## v3.11.37
- §19-UStG-Hinweis auf jeder relevanten PDF-Seite
- Kopfbereich symmetrischer ausgerichtet

## v3.11.36
- USt-IdNr. direkt unter Firmendaten
- untere Belegdaten bereinigt

## v3.11.35
- größeres Alphadog-Nutrition-Logo in Belegen

## v3.11.34
- eigenes goldenes Alphadog-Nutrition-Logo in Belegen

## v3.11.33
- Launcher/Installer verbessert
- Betrag-Spalte in FiBu-Dokumentansichten
- Kleinunternehmer-Hinweis auf Rechnungen bereinigt

## v3.11.32
- WQHD-Anzeigeprofil
- Sidebar-/FiBu-Navigation überarbeitet

## Frühere Arbeiten
- eBay Key-Management-Endpunkt/Token-Flow korrigiert
- FiBu-Scroll-/Leerflächenprobleme bearbeitet
- Finanzberichte und Auszahlungsabgleich ergänzt
- eBay-/Shopify-Auszahlungsbelege ergänzt
- Produktcache/SQLite/gezieltes Bildladen optimiert
