[Funktionen](https://github.com/dietzste/ProTest/wiki/Funktionen) > Nach einer passenden LFD suchen

**Überblick:**
1. [Erklärung der Funktion](#Function_Explained)
1. [Nach einer passenden LFD suchen](#Vorgehen)
1. [Beispiel](#Beispiele)

***

<a name="Function_Explained" />

## 1. Erklärung der Funktion
* ProTest bietet die Möglichkeit nach einer passenden LFD zu suchen, dies funktioniert wie folgt:
  * in einem Menü können Preload-Variablen und deren gewünschte Ausprägungen definiert werden
  * Protest liest schrittweise die Preload-Ausprägungen der LFDs aus und vergleicht diese mit den gewünschten Angaben
  * stimmen die Ausprägungen nicht mit den gewünschten Ausprägungen überein, wird die nächste LFD angesteuert 
* **Zeitaspekt:** 
  * das Laden von Preload-Informtionen dauert je nach Studie unterschiedlich lang (zwischen 5 und 25 Sekunden je LFD)
  * die Suche kann deshalb je nach Studie und gesuchten Preload-Ausprägungen **etwas Zeit** in Anspruch nehmen
  * da abgerufene Preload-Werte für jede LFD gespeichert werden, kann eine erneute Suche mit leicht unterschiedlichen Kriterien wesentlich schneller ablaufen

<a name="Vorgehen" />

## 2. Nach einer passenden LFD suchen
1. Vorbedingung:
   * die Eingabe einer LFD und das dazugehörige Laden der Preload-Informationen darf noch nicht erfolgt sein
1. `F2`-Taste drücken, F2-Menü öffnet sich 
1. den Aktionsmodus *Eingangsfragen überspringen* auswählen <br> <br> [[Images/F2_Menu_AuswahlEingangsfragen.png]] <br>
1. Befindet sich die Erhebung auf der Startseite und sollen Eingangsfragen ohne Fragenummern übersprungen werden?
   * **ja:** Die erforderlichen Einstellungen im Bereich *Eingangsfragen ohne Fragenummern* anpassen
   * **nein:** Bitte bis zum LFD-Eingabe-Dialog der Erhebung durchklicken
1. im Bereich *LFD-Eingabe* die Option *Suche nach passender LFD* auswählen, F3-Menü öffnet sich:
<br> <br> [[Images/F3_Menu.png]] <br>
1. wurde die Preload-Liste bereits geladen?
   * **ja:** weiter mit 7
   * **nein:** (Optional) Preload-Liste wie folgt laden: Den Button `Preload-Liste` drücken: Menü zum Laden der Preload-Liste öffnet sich. Im Menü auf den Button `Preload-Liste laden` drücken. Menü zum Laden der Preload-Liste schließen 
1. Eintragungen vornehmen
   * im Feld *Name Preload* die gewünschte Preload-Variable eingeben
   * im Feld *Wunschwert* die gesuchte Ausprägung des Preload-Werts eingeben ODER im Feld *Ausschluss* die Ausprägung eingeben, die der Preload-Wert nicht haben darf  
   * es werden nur Preload-Variablen berücksichtigt, bei denen eine Eintragung im Feld *Wunschwert* ODER im Feld *Ausschluss* vorhanden ist
   * ein Minuszeichen ("-") ist gleichbedeutend mit keiner Angabe in diesem Feld
   * eine leere Eingabe im Feld *Wunschwert* ODER im Feld *Ausschluss* bedeutet, dass der gesuchte Preload (k)einen Wert haben soll
   * für einige Preload-Variablen sind zusätzliche Infos zu den Ausprägungen der Preload-Variable hinterlegt. Sind Informationen vorhanden, werden diese auf der rechten Seite eingeblendet (für weitere Infos siehe [Preload-Details](https://github.com/dietzste/ProTest/wiki/Preload-Details))
   * für weitere Hinweise den `Hilfe`-Button drücken
1. den Bereich *Optionen* nach Bedarf anpassen
   * Haken bei `Zuerst LFDs im LFD-Speicher durchsuchen`
      * bei der späteren Suche werden zuerst alle bereits abgerufenen LFDs anhand der gesetzten Eintragungen durchsucht. Außerdem werden LFDs, die nicht den Eintragungen entsprechen, an den RemoteClient geschickt und bei der anschließenden Suche übersprungen.
   * `Start LFD`: Die Suche nach einer passenden LFD beginnt bei dieser LFD
1. Button `Speichern` drücken, Eintragungen werden gespeichert und das F3-Menü wird geschlossen
1. im F2-Menü auf den Button `Start` drücken

<a name="Beispiele" />

### 3. Beispiel
* **YouTube-Link:** [Link](https://youtu.be/bMRlxKIq-KM)
* im Beispiel wird nach einer LFD mit folgenden Kriterien gesucht: **sexPRE = 1** 

[[gifs/F3_LFD-Suche_sexPRE.gif]]