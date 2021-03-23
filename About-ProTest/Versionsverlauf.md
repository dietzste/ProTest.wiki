* ProTest v2.2.03 (08.12.2020)
  * Verbesserung: Konvertierung von Preloads auch im F3-Menü möglich
  * Abrufe im F8-Menü werden im Logbuch gespeichert
  * Bugfix: Entferne Unsichtbare Zeichen während der Texterkennung (Control Characters)
  * Bugfix: Fehler beim Auslesen von LFDs behoben (@Florian)
  * Verbesserung: Robusterer Zugriff auf Projektdateien
* ProTest v2.2.02 (03.12.2020)
  * Bugfix: Kein Nachrichtenfenster bei der Definition von Fragenummern
* ProTestVersion v2.2.01 (03.12.2020)
  * **MINOR UPDATE** - Neue überarbeitete Version
  * Anpassung aller Menüs
  * Anpassung der Struktur in der Fragenbibliothek 
  * neue Fragenummern der B154, B161
  * neue Preload-Details für h_S3TG1 (@Hanna)
  * Anpassung vieler Nachrichtenfenster
  * Automatisierte Anpassung des Admin-Status (@Hanna, Florian)
  * verschiedene Bugfixes + Input Control im F2 und F7-Menü
    * Bugfix: Kein Aufruf zum Anpassen des LFD-Speichers, wenn keine LFD definiert wurde (@Florian)
  * Änderung: Tastenkombination für Remote-Feedback-Test
  * Verbesserung: Zeige Infofenster beim Laden von Preload-Informationen
  * Verbesserung: Neue unterstützte Eintragung: Bsp. Get(1/1/*Preload*)
  * aktualisierter UpdateClient
  * Anpassung verschiedener Begriffe (@Tatjana, Florian, Hanna):

| alter Begriff               | neuer Begriff  |
|:-----------------------|:-----------------------------|
| fn-Suche | Nach einer   Fragenummer suchen    | 
|LFD Suche | Nach einer   passenden LFD suchen |
| Intro überspringen | Eingangsfragen überspringen|
| Intro, Abschnitt Anfang | Eingangsfragen ohne Fragenummer |
| Intro, Abschnitt Hauptintro | Eingangsfragen mit Fragenummer |
| Preload Reader | Preload-Werte abrufen |
| AutoEdit | (Menü zum Laden der) Preload-Liste |
| Testsitzung | Programmiertestung |
| Troubleshooting | FAQ |
|  LernModus | Eingaben für Fragenummern definieren |
| Library | Fragenbibliothek |
| TempFile | LFD-Speicher |
| OCR | Texterkennung |
| History | LogBuch |

* ProTestVersion v2.2.0 (02.12.2020)
  * beta Version
* ProTest v2.1.18 (11.11.2020)
  * Anpassung verschiedener Begriffe
  * aktualisiert: PreloadDetails.ini
  * Update Library (fnNag -> fnSkip)
* ProTest v2.1.17 (03.11.2020)
  * Änderung: Geänderter Text falls "TeamViewer-Fenster" nicht vorhanden ist
  * Verbesserung: Button "Löschen" im F7 Menu
  * aktualisiert: PreloadDetails.ini
  * Bugfix: ToolTipDiplayTime 
  * Bugfix: Scale Factor Scan (prüft ob Capture2Text vor Ausführung läuft)
* ProTest v2.1.16 (19.08.2020)
  * Dialog zur Bereinigung von durchmischten TempFiles
  * Bugfix: Schließe Capture2Text nach Scale Factor Scan
  * Bugfix: LFD-Finder
  * Änderung: Hilfetext F10-Menü 
* ProTest 2.1.15 (17.08.2020)
  * Verbesserung: Neue Infofenster im F3- und F8-Menü
  * Verbesserung: Autovervollständigung mit Tab im F3 und F8-Menü
  * Verbesserung: Prüfe LFD-Konflikte in der aktuellen Temp-Datei
  * Neue Einstellungsoption: IgnoreLFDConflict, ToolTipDisplayTime
  * Neue hinterlegte Info: RemoteClient Version
  * Bugfix: Capture2Text Settings
  * Bugfix: Fehler beim Download des UpdateClients umgehen
* ProTest v2.1.14  (02.07.2020)
  * Verbesserung: Angabe der Protest-Version unter Eigenschaften der Datei
  * Bugfix: RemoteClient (Angabe der Version)
  * Geänderte Kompilierung der exe-Dateien
* ProTest v2.1.13 (02.07.2020)
  * Bugfix: Loop-Fehler beim Auslesen einer LFD korrigiert (@Tatjana)
  * aktualisiert: Library.ini, BasicSettings.ini
* ProTest v2.1.12 (30.06.2020)
  * Anpassung: Text im F1 Menü
  * Anpassung: Capture2Text öffnen und schließen
  * Anpassung: F12-Menü
* ProTest v2.1.11 (26.06.2020)
  * aktualisiert: Library.ini
  * Bugfix: Kein Semikolon im Kommentarfeld des F7-Menüs mehr möglich
  * aktualisierter UpdateClient
* ProTest v2.1.10 (26.06.2020)
  * aktualisiert: Capture2Text.ini
  * Capture2Text Einstellungen angepasst
* ProTest v2.1.0.9 (16.06.2020)
  * aktualisiert: Library.ini (B134/B137/B146)
  * Bugfix: F3-Menü (Fehlermeldung wenn über F2-Menü geöffnet)
  * Bugfix: Intro überspringen (Loop-Fehler, wenn kein Text erkannt wird)
  * aktualisierter UpdateClient
* ProTest v2.1.0.8 (15.06.2020)
  * Anpassung LFD-Finder Workflow für B134/B137/B146
  * Textanpassung im F1-Menü
  * aktualisiert: Library.ini (B134/B137/B146)
  * Bugfix: AutoEdit (im F3-Menü)
* ProTest v2.1.0.7 (15.06.2020)
  * Neue Einstellungsoption: SkipIfPreloadZero
  * Neue Einstellungsoption: MaxLengthfnValue (Emergency Shutdown)
  * aktualisiert: Library.ini (B134/B137/B146)
* ProTest v2.1.0.6 (15.06.2020)
  * Bugfix: F7 Menu (Fehlermeldung e_comment)
  * Textanpassung im F1-Menü
* ProTest v2.1.0.5 (27.05.2020)
  * Neue Option: "Weiter mit" im F2-Menu
  * Stop-fn heißt jetzt Ziel-fn
  * Verbesserungen: Anpassungen von Fenstereinstellungen
  * Änderungen der Menü-Namen
  * aktualisierter UpdateClient
  * Bugfix: F8-Menü (Option wird nicht angezeigt, wenn LFD unbekannt ist)
  * Bugfix: fn-Suche (@Florian)
  * Bugfix: LernModus (F7)
  * Korrektur von Rechtschreibfehlern
  * Textanpassung in Hilfemenüs und Messageboxen
* Version 2.1.0.4 (18.05.2020)
  * Neue Option: Scale Factor Scan
  * OCR-Konfiguration: Einstellung des Show-Fensters mit strg + linke Maustaste
* Version 2.1.0.3 (14.05.2020)
  * Umbenennung des F10-Menüs
* Version 2.1.0.2H (11.05.2020)
  * Hotfix: Loop Input Control
* Version 2.1.0.2 (11.05.2020)
  * neue Einstellungsoption: OCR-Korrekturen steuerbar über RemoveLastAlpha, ReplaceLast6witha
  * neue Einstellungsoption: MaxSkips
  * aktualisiert: PreloadDetails.ini (migPre, sexPre)
* Version 2.1.0.1H (05.05.2020)
  * Fehlerkontrolle bei falschen Eingaben (Loop Input Control)
  * neue Menü-Option: Beim Speichern ausführen (F7-Menü)
  * aktualisierter UpdateClient
  * Capture2Text-Einstellungsanpassung (@Tatjana)
  * Bugfixes
* Version 2.1.0 (05.05.2020)
  * **Implementierung der AddOns** (AutoEdit, History, LernModus)
  * Verbesserung: selbstständige Adjustierung der Wartezeit falls keine fn erkannt wird
  * Verbesserung: Vereinfachte OCR-Konfiguration
  * neue Einstellungsoption: OCR-Korrekturen steuerbar über AllowAlphas, RawOCRTestOutput
  * teilweise starke Überarbeitung und Umstrukturierung des Codes
  * OCR Test Tipps Messageboxen (@Tatjana)
  * aktualisiert: Library.ini  
* Version 2.0.8.1 (27.04.2020)
  * Hotkeys (F9, strg+r) beschränkt auf aktives TeamViewer-Fenster
* Version 2.0.8 (27.04.2020)
  * Verbesserung: LFD-Finder
  * Code-Anpassung Intro überspringen
* Version 2.0.7 (23.04.2020)
  * neue Einstellungsoption: ProTest mit erweiterten Rechten starten (@Florian)
  * geänderter Messagebox-Text (Remote Feedback Test)
  * Bugfix: Keine Nachricht bei doppelter Öffnung (SingleInstance)
* Version 2.0.6.7 (15.04.2020)
  * Bugfix: Dialogbox Auswahl einer Projektdatei
* Version 2.0.6.6 (15.04.2020)
  * Bugfix: Hilfe-Fenster bleiben nicht mehr im Hintergrund (@Tatjana)
* Version 2.0.6.5 (08.04.2020)
  * Bugfix: OCR-Autokorrektur
* Version 2.0.6.4 (08.04.2020)
  * Bugfix: LFD-Finder, History
* Version 2.0.6.3 (23.03.2020)
  * Bugfix: Alle Fenster schließen, wenn Projekt-Datei gewechselt wird
* Version 2.0.6.2 (17.03.2020)
  * Bugfix: Speicherung der letzten Projekt-Datei
* Version 2.0.6.1 (17.03.2020)
  * Bugfix: LFDMessagebox
* Version 2.0.6 (13.03.2020)
  * **NEUES FEATURE:** Integrierte Update-Funktion (@Tatjana)
  * Bugfix: Anpassung der Koordinaten im F10-Menü
  * Bugfix: Eingabekontrolle im F2-Menü
  * geändertes Suchverhalten bei Eintragungen im F4-Menü
  * neuer Hotkey: Neustart der Befragung mit strg + r
  * Verbesserung: Speicherung der letzten Projekt-Datei
  * Verbesserung: Integrierte OCR-Autokorrektur (@Lea)
* Version 2.0.5.2 (28.02.2020)
  * Bugfix: Showbox F10-Menü
  * höhere Geschwindigkeit des Curors beim OCR-Test 
* Version 2.0.5.1 (28.02.2020)
  * geänderter Messagebox-Text (Remote Feedback Test) (@Lea)
  * Änderung der Button-Bezeichnungen (F8) (@Andreas)
  * aktualisierter Hilfetext im F2-Menü
  * Verbesserung: Hinterlegte Versionsinformation
* Version 2.0.5 (21.02.2020)
  * neue Menü-Option: OCR-Konfiguration permanent speichern (F10)
* Version 2.0.4.1 (19.02.2020)
  * aktualisiert: BasicSettings.ini
  * Eingabekontrolle im F2-Menü
* Version 2.0.4 (10.02.2020)
  * Bugfix: StudyWithLFDs
  * Änderung der Button-Bezeichnungen (F2, F10) (@Andreas)
* Version 2.0.3 (31.01.2020)
  * neue Menü-Option: Studie mit LFDs (F2-Menü)
  * Bugfix: F4-Menü (UpcomingFnValue)
  * Bugfix: F10-Menü (Show Box, Fenstereinstellungen)
  * Verbesserung: Aktuelle LFD beim Neustart speichern
  * Verbesserung: Gemischte Eingaben möglich, z.B. `05{Enter}2012`
  * PreloadDetails aus Library entfernt, Neue Datei PreloadDetails.ini
  * aktualisiert: Library.ini (B151_ES)
  * aktualisiert: Capture2Text.ini
* Version 2.0.2 (28.01.2020)
  * neue Menü-Option: Flexible Eingabe des Datums möglich (F2-Menü)
* Version 2.0.1 (12.01.2020)
  * Bugfix: LFD-Finder
* Version 2.0.0 (07.01.2020)
  * erste Veröffentlichung