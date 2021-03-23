#### Inhalt

* [FAQ](#Allgemeines)
* [AAQ - Anticipated Asked Questions](#AAQ)

Bei Fehlermeldungen gerne einen Screenshot per Mail schicken.

***

<a name="Allgemeines" />

## FAQ

<a name="StartAsAdminFehler" />

### Die Funktionsmenüs werden nicht aufgerufen
   * **Problembeschreibung:** Sobald das TeamViewer-Übertragungsfenster aktiv ist, werden die Funktionsmenüs nicht aufgerufen. Die Funktionsmenüs funktionieren jedoch, wenn das TeamViewer-Fenster geschlossen ist  (bis auf F9).
   * **Lösung:** 
      * In dem Ordner in dem die Datei ProTest.exe ausgeführt wird, den Ordner "Config" öffnen
      * Anschließend die Datei "BasicSettings.ini" öffnen (z.B. mit dem Windows-Editor oder Notepad++)
      * Im Abschnitt "AdvancedSettings" den Eintrag "StartAsAdmin" auf "true" setzen (dieser ist standardmäßig auf "false" gesetzt)
      * "BasicSettings.ini" speichern
      * ProTest mit F12 schließen und erneut öffnen. Sicherheitswarnungen bestätigen.
   * **Hintergrund:** Da TeamViewer UAC-kompatibel ist, wird TeamViewer mit erweiterten Rechten gestartet, falls der lokale Rechner ebenfalls über erweiterte Rechte verfügt. TeamViewer hat dann einen höheren Status und blockiert alle Funktionstasten und Eingaben von ProTest. Mit der oberen Einstellung wird ProTest ebenfalls mit erweiterten Rechten gestartet und die Blockierung wird aufgehoben.

<a name="RemoteClientFehler" />

### Beim Versuch den RemoteClient zu übertragen, erscheint eine Fehlermeldung <br> <br>
[[Images/RemoteClient_Fehler.png]]
   * **Problembeschreibung:** Beim Übertragen des RemoteClients kommt die Fehlermeldung "Fehler beim Kopieren der Datei oder des Ordners"
   * **Lösung:** Im rechten unteren Bereich auf der Taskleiste, auf `>` drücken. Anschließend Rechtsklick auf das Symbol mit dem Grünen H und auf "Exit" klicken. Übertragen des RemoteClients wiederholen.
   * **Hintergrund:** Der RemoteClient wurde nach der letzten Benutzung nicht geschlossen und läuft noch im Hintergrund. Damit die Übertragung funktioniert, muss der RemoteClient erst geschlossen werden.

<a name="ZuSchnell" />

### **Es erscheint häufig die Messagebox "Die fn xxx war im letzten Durchgang bereits vorhanden. Der Durchlauf wird vorsichtshalber gestoppt!"**
   * **Problembeschreibung:** Die Nachricht erscheint, obwohl die Fragenummer nicht doppelt ist und die nächste Fn bereits erschienen ist.
   * **Lösung:** Die Datei "BasicSettings.ini" im Ordner "Config" öffnen. Im Abschnitt "ChangableSettings" den Eintrag "SleepAfterEnter" etwas höher setzen (z.B. um 30 erhöhen; Defaultwert ist 180).
   * **Hintergrund:** Die Eingaben sind zu schnell, so dass die Texterkennung nicht hinterherkommt. Der Wert für SleepAfterEnter stellt die Wartezeit in ms (Millisekunden) nach einer Eingabe von Werten dar 

<a name="Texterkennung" />

### Texterkennung

* **Es wird eine falsche Fragenummer erkannt**
  * Lösung 1: Änderungen am Scale Factor vornehmen. Erfahrungsgemäß kann eine Änderung des Scale Factors um 0.1 die Texterkennung extrem verbessern/verschlechtern. 
  * Lösung 2: Texterkennungsfeld bearbeiten
  * Lösung 3: falls die aktuelle Konfiguration in einer früheren Testung funktioniert hat und verschiedene Einstellungen am Scale Factor vorgenommen wurden, aber keine Einstellung funktioniert, dann ProTest mit F12 schließen und erneut öffnen
* **Es kommt die Nachricht "Texterkennung fehlgeschlagen", obwohl das Texterkennungsfeld richtig eingestellt ist**
  * Lösung: TeamViewer-Einstellungen überprüfen (insbesondere *Tastenkombinationen übertragen*)
* **Auf dem Remote-Rechner erscheint auf der unteren linken Seite ein Windows-Menü**
  * Lösung: TeamViewer-Einstellungen überprüfen (insbesondere *Tastenkombinationen übertragen*)
* **Es wird im falschen Bereich gesucht.**
  * Wurden die Fenstereinstellungen (z.B. Vollbild, Größe des Fensters) nach der Konfiguration der Texterkennung beibehalten? 
    * falls ja: eventuell TeamViewer-Einstellung *Sitzungen in Tabs anzeigen* deaktivieren
    * falls nein: Konfiguration erneut prüfen

***

<a name="AAQ" />

## AAQ - Anticipated Asked Questions
#### Lassen sich die gifs anhalten?
   * leider nein. Falls gewünscht lassen sich YouTube-Links erstellen. Da die Konvertierung vom gif zum Video nicht 1:1 funktioniert, wären alle Anmerkungen nur sehr kurz eingeblendet. Dafür ließe sich dass Video jedoch stoppen, pausieren etc. 

#### Ich habe eine falsche Eingabe gemacht und versehentlich *OK* gedrückt, was kann ich jetzt tun?
   * Taste **F6** pausiert aktuellen Durchlauf
   * im Notfall *Shift* + **F5** drücken = Neustart des Tools
   * alle Eingaben in Menüs und gespeicherte Preloads bleiben davon unbetroffen
   * zum Schließen von ProTest (bzw. RemoteClient) jeweils **F12** drücken 

#### Gibt es bei ProTest Einstellungen, die ich anpassen kann?
   * Ja. In der Datei BasicSettings.ini befinden sich alle Einstellungen, die bei Bedarf angepasst werden können. Eine Erklärung der Einstellungen gibt es hier: [Einstellungen anpassen](https://github.com/dietzste/ProTest/wiki/Einstellungen-anpassen)