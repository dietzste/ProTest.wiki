[Funktionen](https://github.com/dietzste/ProTest/wiki/Funktionen) > Zu einer Fragenummer springen

**Überblick:**
1. [Erklärung der Funktion ](#Function_Explained)
1. [Zu einer Fragenummer springen](#Vorgehen)
1. [Beispiel](#Beispiel)
1. [Erweiterte Eingaben (F4-Menü)](#F4Menu)
1. [Technische Hinweise](#Procedure)

***

<a name="Function_Explained" />

## 1. Erklärung der Funktion 
* ProTest liest Fragenummern aus, um schrittweise zu einer Fragenummer zu springen
* sind für die ausgelesenen Fragenummern Eingaben definiert, werden diese automatisch eingegeben
* nicht definierte Fragenummern werden standardmäßig mit dem *verweigert*-Button übersprungen
* dabei kann auch das X-Modul automatisch übersprungen werden

<a name="Vorgehen" />

## 2. Zu einer Fragenummer springen
1. Vorbedingungen:
   * [Konfiguration der Texterkennung](https://github.com/dietzste/ProTest/wiki/Texterkennung-konfigurieren) muss abgeschlossen sein
   * Eingangsfragen ohne Fragenummern müssen bereits übersprungen, LFD muss eingegeben und Preload-Informationen geladen sein
1. `F2`-Taste drücken: F2-Menü öffnet sich 
1. Aktionsmodus *Zu einer Fragenummer springen* auswählen <br> <br> [[Images/F2_Menu_Zu_einer_Fragenummer_springen2.png]] <br>
1. *Fragenummer(n)* eingeben
   * Eingaben können einstellig oder mehrstellig sein (z.B. 3, 30, 3020 usw.)
   * bis zu 3 Eingaben gleichzeitig möglich
1. *Zum Überspringen drücke* auswählen
   * für Fragenummern, bei denen keine Eingaben definiert sind, werden mit diesem Button übersprungen
   * *verweigert*: drückt verweigert-Button (Standardeinstellung)
   * *Clear&Back*: drückt Clear und Back hintereinander (= Rückwärtssuche)
1. *Erweiterte Eingaben* auswählen
   * **Ein** (empfohlen): Bietet weitere Optionen (Öffnet [F4-Menü](#F4Menu))
   * **Aus**: keine weiteren Optionen gewählt
1. Auf `Start` drücken

<a name="Beispiel" />

## 3. Beispiel
* **YouTube-Link:** [Link](https://youtu.be/yj9ebLuQj5k)
* Erklärung: Der Ablauf wird am Beispiel der Fragenummer **58126** gezeigt, das X-Modul wird ebenfalls übersprungen

[[gifs/F2_Zu_einer_Fragenummer_springen.gif]]

<a name="F4Menu" />

## 4. Erweiterte Eingaben (F4-Menü) 

[[Images/F4_Menu.png]]

Das F4-Menü hat zwei Funktionen:
1. über die Checkbox *X-Prüfmodul überspringen* wird das Überspringen des X-Prüfmoduls aktiviert (Standardeinstellung) oder deaktiviert
1. in den Feldern können Eingaben für Fragenummern definiert werden, ohne sie in der Fragenbibliothek zu speichern. Dies ist zum Beispiel für Fragenummern sinnvoll, deren Eingaben während der Programmiertestung häufig geändert werden sollen (z.B. Eingaben, die bestimmen, ob in ein bestimmtes Modul gesteuert wird oder nicht). Das F4-Menü akzeptiert die gleichen [Eingabewerte](https://github.com/dietzste/ProTest/wiki/Eingaben-f%C3%BCr-Fragenummern-definieren#Eingabewerte) wie im F7-Menü.

<a name="Procedure" />

## 5. Technische Hinweise

Nach dem Auslesen einer Fragenummer fährt ProTest den in der Abbildung skizzierten Entscheidungspfad.
 
[[Images/Ablauf_fnSuche2.png]]

### Legende
* **Eintragung im F2-Menü?**: Wurde die ausgelesene Fragenummer im F2-Menü als eine der gesuchten Fragenummern angegeben?
* **Eintragung im F4-Menü?**: Wurde für die ausgelesene Fragenummer im [F4-Menü](#F4Menu) eine Eintragung vorgenommen?
* **Fragenummer definiert?**: Wurde für die ausgelesene Fragenummer eine Eingabe (in der Fragenbibliothek) definiert?
* **Skip-Button vorhanden?**: Ist der *verweigert*-Button (oder die Angabe die im F2-Menü unter `Zum Überspringen drücke` angegeben wurde) vorhanden?
* **Manuelle Eingabe**: Protest bittet um weitere Informationen (siehe [Manuelle Eingabe](#ManuelleEingabe))
* der Kreis bedeutet, dass ProTest selbstständig eine Aktion durchführt, d.h. eine Eingabe tätigt oder den *verweigert*-Button drückt

<a name="ManuelleEingabe" />

### Manuelle Eingaben
#### Was passiert, wenn für eine Fragenummer kein *verweigert*-Button existiert?
* in diesem Fall fragt ProTest, ob für diese Fragenummer eine Eingabe definiert werden soll

[[Images/MessageBox_Eingabe_definieren2.png]]

* Antwort **Ja**: Das F7-Menü öffnet sich, um eine Eingabe für die Fragenummer zu definieren
* Antwort **Nein**: Das Überspringen der Fragenummern wird beendet

#### Was passiert, wenn ProTest keine Fragenummer auslesen kann?
* Zur Sicherheit fragt ProTest, ob die Fragenummer erneut ausgelesen werden soll
* Antwort **Ja**: ProTest versucht erneut die Fragenummer auslesen, das Überspringen der Fragenummern wird fortgesetzt
* Antwort **Nein**: Das Überspringen der Fragenummern wird beendet
