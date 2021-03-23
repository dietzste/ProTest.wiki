[Programmiertestung einrichten](https://github.com/dietzste/ProTest/wiki/Programmiertestung-einrichten) > Schritt 2: ProTest vorbereiten

[[Images/2_ProTest_vorbereiten.png]]

**Überblick:**
1. [ProTest öffnen](#OpenProTest)
1. [Auf Updates prüfen](#CheckForUpdates)
   * [2.1 ProTest ist auf dem neusten Stand](#NoUpdateNeeded)
   * [2.2 Update durchführen](#Update)
1. [RemoteClient übertragen und öffnen](#RemoteClientEinrichten)
   * [3.1 ProTest RemoteClient per TeamViewer auf Remote PC übertragen](#RemoteClientEinrichten)
   * [3.2 ProTest RemoteClient öffnen](#OpenRemoteClient)

***

<a name="OpenProTest" />

## 1. ProTest öffnen 

[[Images/ProTest_open.png]]

* auf dem lokalen PC die Datei **ProTest.exe** (im ProTest-Ordner) öffnen
* eventuelle Sicherheitswarnungen für die Datei bestätigen
* folgende Dialogbox öffnet sich:

[[Images/AuswahlProjektDatei.png]]

<a name="CheckForUpdates" />

## 2. Auf Updates prüfen
* in der Dialogbox auf den Button `Auf Updates prüfen` drücken (bei älteren Versionen bitte `strg + u` drücken)
* ProTest überprüft automatisch, ob eine neue Version verfügbar ist

<a name="NoUpdateNeeded" />

### 2.1 ProTest ist auf dem neusten Stand
* falls ProTest auf dem neusten Stand ist, erscheint eine einfache MessageBox
* falls nicht, bitte mit Schritt [2.2](#Update) fortfahren

[[Images/Update_NeusterStand.png]]

* MessageBox bestätigen
* die Dialogbox kann vorerst im Vordergrund bleiben
* Weiter zu [Schritt 3](#RemoteClientEinrichten)

<a name="Update" />

### 2.2 Update durchführen
* falls eine neue Version vorhanden ist, erscheint folgende Dialogbox

[[Images/Update_Dialog.png]]

* Auswahloptionen:
  * **alle Dateien überschreiben**: Bei Auswahl dieser Option, werden alle Dateien im Ordner Config überschrieben und mit den neusten Versionen ersetzt. Dateien im Projektordnern bleiben davon unbetroffen. 
  * **nur Neuerungen übernehmen (empfohlen)**: Bei Auswahl dieser Option, werden nur neue Einstellungen oder Eintragungen übernommen. Getätigte Einstellungen und Eintragungen bleiben unberührt.
* nach der Auswahl auf `Update` drücken

[[Images/Update_Confirm.png]]

* Messagebox bestätigen
* Update wird durchgeführt
* am Ende folgende Messagebox bestätigen

[[Images/Update_Abgeschlossen.png]]
* die Dialogbox kann vorerst im Vordergrund bleiben

<a name="RemoteClientEinrichten" />

## 3. RemoteClient übertragen und öffnen
### 3.1 ProTest RemoteClient per TeamViewer auf Remote PC übertragen

[[Images/RemoteClient_Transfer.png]]

* im nächsten Schritt muss die Datei **Protest_RemoteClient.exe** vom lokalen PC per TeamViewer auf den Remote PC übertragen werden
* auf dem lokalen PC die Datei **Protest_RemoteClient.exe** auswählen und (mit strg + c) kopieren
* anschließend auf dem Desktop des Remote-Rechners (mit strg + v) einfügen
   * Probleme bei diesem Schritt? Siehe im FAQ - [Beim Versuch den RemoteClient zu übertragen, erscheint eine Fehlermeldung](https://github.com/dietzste/ProTest/wiki/FAQ#RemoteClientFehler)
* falls die Datei **Protest_RemoteClient.exe** bereits auf dem Remote PC vorhanden ist, diese überschreiben 

<a name="OpenRemoteClient" />

### 3.2 ProTest RemoteClient öffnen
* im TeamViewer-Fenster den RemoteClient (**Protest_RemoteClient.exe**) per Doppelklick öffnen
* beim Öffnen des RemoteClients wird im rechten unteren Bereich für einen kurzen Moment ein grünes H erscheinen

[[Images/RemoteClientaktiv.png]]

## Nächster Schritt: Testsitzung Vorbereiten

[![Nächster Schritt: Testsitzung Vorbereiten](https://raw.githubusercontent.com/wiki/dietzste/ProTest/Einrichtung/Images/3_Testsitzung_vorbereiten.png "Nächster Schritt: Testsitzung Vorbereiten")](https://github.com/dietzste/ProTest/wiki/Programmiertestung-einrichten#Testsitzung-vorbereiten)

Hier geht's zur Anleitung [Testsitzung vorbereiten](https://github.com/dietzste/ProTest/wiki/Programmiertestung-einrichten#Testsitzung-vorbereiten).