[Funktionen](https://github.com/dietzste/ProTest/wiki/Funktionen) > Preload-Werte abrufen

**Überblick:**
1. [Erklärung der Funktion](#Function_Explained)
1. [Preload-Werte abrufen oder updaten](#Vorgehen)
1. [Beispiel](#Beispiel)

***

<a name="Function_Explained" />

## 1. Erklärung der Funktion 
* ProTest erleichtert das Abrufen und das Ändern von Preload-Werten
* Eingegebene Preload-Variablen und Preload-Werte werden für die jeweiligen LFD gespeichert

<a name="Vorgehen" />

## 2. Preload-Werte abrufen oder updaten

[[Images/F8_Menu.png]] 

#### Preload-Wert(e) abrufen
1. `F8`-Taste drücken
1. ist die Eingabe einer LFD über das F2-Menü erfolgt? 
   * **ja:** abgerufene Preload-Werte der aktuellen LFD werden auf der rechte Seite des Menüs angezeigt
   * **nein:** weiter mit 3
1. wurde die Preload-Liste bereits geladen?
   * **ja:** weiter mit 4
   * **nein:** (Optional) Preload-Liste wie folgt laden: `Shift`+ `F8`-Taste gleichzeitig drücken. Auf den Button `Preload-Liste laden` drücken. Menü zum Laden der Preload-Liste schließen 
1. im Feld `Preload(s) auslesen` eine Preload-Variable eingeben
   * falls die Preload-Liste geladen wurde, erscheinen auf der rechten Seite Preload-Variablen, die mit der Eingabe übereinstimmen, siehe [Beispiel](#Beispiel). Die Liste verändert sich je nach Eingabe. Bleibt im Infofenster nur noch eine Variable übrig, kann die Variable über die Tab-Taste vervollständigt werden
   * dazugehörige Checkbox aktivieren
   * Hinweis: Es können auch mehrere Werte gleichzeitig abgerufen werden
1. auf den Button `OK` drücken: Preload-Wert wird abgerufen und in einer Messagebox angezeigt

#### Preload-Wert(e) updaten
1. Gleiches vorgehen wie bei Preload-Wert(e) abrufen, im Feld `Neuer Wert` den neuen Wert eintragen
   * für einige Preload-Variablen sind zusätzliche Infos zu den Ausprägungen der Preload-Variable hinterlegt. Sind Informationen vorhanden, werden diese auf der rechten Seite eingeblendet (für weitere Infos siehe [Preload-Details](https://github.com/dietzste/ProTest/wiki/Preload-Details))
1. auf den Button `OK` drücken: Preload-Wert wird abgerufen, geändert und das Ergebnis in einer Messagebox angezeigt
   * Hinweis: Ein "-" (Minus) im Feld `Neuer Wert` bedeutet, dass der Preload-Wert nicht geändert werden soll. Wird das Minus entfernt, d.h. das Kästchen leer gelassen, wird der Preload-Wert beim Abruf gelöscht. Falls dies versehentlich passiert ist, kann im Logbuch der Orignal-Wert nachgeschlagen werden und somit wieder hergestellt werden 

<a name="Beispiel" />

## 3. Beispiel
* **YouTube-Link:** [F8-Menu](https://youtu.be/EKzWTfbfjqk)

[[gifs/F8_Menu_Neu.gif]]
