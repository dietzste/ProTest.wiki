[Funktionen](https://github.com/dietzste/ProTest/wiki/Benutzung) > Antworten für Fragenummern definieren

[[Images/4_Fragenummern_definieren.png]]

**Überblick:**
1. [Warum sollte ich diesen Schritt durchführen?](#Warum)
1. [Eingaben für Fragenummern definieren](#Vorgehen)
1. [Beispiel](#Beispiel)
1. [Gültige und ungültige Eingabewerte](#Eingabewerte)
   *  [4.1 Gültige Eintragungen](#ValidEntries)
   *  [4.2 Ungültige Eintragungen](#InvalidEntries)

***

<a name="Warum" />

## 1. Warum sollte ich diesen Schritt durchführen?
* in ProTest kann für jede Fragenummer eine Eingabe definiert werden
* Eingaben für Fragenummern werden bei folgenden Funktionen berücksichtigt:
  * [Eingangsfragen überspringen](https://github.com/dietzste/ProTest/wiki/Eingangsfragen-%C3%BCberspringen): Eingangsfragen mit Fragenummern können nur übersprungen werden, wenn Eingaben für diese Fragenummern definiert wurden
  * [Zu einer Fragenummer springen](https://github.com/dietzste/ProTest/wiki/Zu-einer-Fragenummer-springen): Fragenummern, die kein *verweigert*-Button besitzen, können nicht übersprungen werden. Für diese Fragen sollten Eingaben definiert werden.
* Eintragungen bleiben auch für alle weiteren Programmiertestungen verfügbar 
* für folgende Studien sind bereits Eingaben hinterlegt: **B128, B134, B137, B142, B147, B151, B154, B161** *(Stand: Dezember 2020)*

<a name="Vorgehen" />

## 2. Eingaben für Fragenummern definieren

**Für Erstnutzer*innen:** Um später die Funktion [Eingangsfragen überspringen](https://github.com/dietzste/ProTest/wiki/Eingangsfragen-%C3%BCberspringen) zu nutzen, sollten diejenigen Eingangsfragen definiert werden, die nicht mit dem *verweigert*-Button übersprungen werden können.

[[Images/F7_LernModus.png]]

1. [Konfiguration der Texterkennung](https://github.com/dietzste/ProTest/wiki/Texterkennung-konfigurieren) muss abgeschlossen sein
1. F7-Taste drücken: Aktuelle Fragenummer wird ausgelesen und mit den vorhandenen Eintragungen abgeglichen
   * *Fragenummer*: ausgelesene Fragenummer der Texterkennung
   * *Eingabewert*: [Eingabewert](#Eingabewerte), der für diese Fragenummer eingegeben werden soll oder Aktion, die ausgeführt werden soll
   * *Kommentar*: Kommentar, der für diese Fragenummer hinterlegt werden soll
     * Empfehlung: Ein guter Kommentar besteht aus einer kurzen inhaltlichen Beschreibung der Frage und einer Erklärung des Eingabewertes. Beispiel: Soll bei der Fragenummer 10050 der Wert 2 eingeben werden, würde sich ein Kommentar wie "Interview mitschneiden, 2 = nein" anbieten.
1. sind die Felder *Eingabewert* und *Kommentar* leer?
   * **ja**: Eintragung für aktuelle Fragenummer noch nicht vorhanden > Weiter mit 4
   * **nein**: Eintragung für aktuelle Fragenummer bereits vorhanden 
     * Eintragung soll bearbeitet werden > Weiter mit [Punkt 4](#Schritt4)
     * Eintragung soll überprüft werden > Weiter mit [Punkt 5](#Schritt5)
     * Eintragung soll gelöscht werden > Weiter mit [Punkt 6](#Schritt6)
1. neue Eingaben für Fragenummern speichern oder vorhandene ändern <a name="Schritt4" />
   * gewünschte Eintragungen vornehmen/ändern
   * Button `Speichern` speichert die Eintragungen
      * falls die Checkbox *beim Speichern ausführen* aktiviert ist, werden die Eingaben gespeichert und gleichzeitig ausgeführt
      * falls die Eintragungen bearbeitet wurden und anschließend auf den Button `Speichern` gedrückt wird, erscheint eine Messagebox, um das Überschreiben zu bestätigen
1. Eingaben für Fragenummern überprüfen  <a name="Schritt5" />
   * Button `Ausführen` führt Eingaben aus bzw. prüft die Eingaben (Default-Button)
   * nächste Fragenummer wird ausgelesen 
1. Eingaben für Fragenummern löschen  <a name="Schritt6" />
   * Button `Löschen` entfernt die Eintragung der aktuellen Fragenummer aus der Fragenbibliothek

<a name="Beispiel" />

## 3. Beispiel

* **YouTube-Link:** [Eingaben für Fragenummern definieren](https://youtu.be/qvq3IeKFlDY)
* gezeigt wird das Ausführen, Speichern, Ändern und Löschen von Eingaben

[[gifs/Fragenummern-definieren.gif]]

<a name="Eingabewerte" />

## 4. Eingabewerte

<a name="ValidEntries" />

Für Fragenummern sind neben Zahlen auch andere Eintragungen möglich. Beim Auslesen einer Fragenummer können auch Preload-Werte abgerufen und eingegeben werden. Auch das Drücken von bestimmten Buttons ist möglich. In der Tabelle unter 4.1 werden alle gültigen Eintragungen mit Beispielen aufgeführt. Die Tabelle unter 4.2 zeigt dagegen ungültige Eingaben. 

### 4.1 Gültige Eintragungen

|Eingabewert  | Aktion | Beispiel |
|:------------|:-------|:----------|
| *Zahlen*    | gibt Zahlenwert ein | `1` |
| {Enter} + *weitere Angaben* | es können gemischte Eingaben vorgenommen werden | `05{Enter}2012`  <br> `1Name{Enter}` (-> gibt `1` ein, schreibt `Name`, drückt Enter) |
| Get(*Preload*)   | liest Preload-Wert aus und gibt diesen ein | `Get(sexPRE)` |
| Get(*Preload1*/*Preload2*...)  | liest Werte mehrerer Preload-Variablen aus und gibt diese ein  | `Get(gebtPRE/gebmPRE/gebjPRE)` | 
| Get(*Zahlen*/*Zahlen*/*Preload*)   | gibt Zahlenwerte ein und liest Preload-Wert(e) aus und gibt diese(n) ein | `Get(1/1/p73170yPRE)` |
| Reverse(*Preload*)| gibt Wert 2 ein, wenn *Preloadwert* = 1 und gibt Wert 1 ein, wenn *Preloadwert* = 2 | `Reverse(sexPRE)` |
| EnterDate(Tag/Monat/Jahr) <br> <br> oder <br> <br> EnterDate(Tag/Monat/Jahr/Confirm) | gibt ein definiertes oder das aktuelle Datum ein, mit der Option das Datum anschließend zu bestätigen | `EnterDate(14/12/2021)` (-> gibt das definierte Datum ohne anschließende Bestätigung ein) <br> <br> `EnterDate(Tag/Monat/2021/Confirm)` (-> gibt den aktuellen Tag und Monat ein, sowie das Jahr 2021, anschließend wird das Datum bestätigt) <br> <br> `EnterDate(Tag/Monat/Jahr/Confirm)` (-> gibt aktuelles Datum ein, anschließend wird das Datum bestätigt)  |
| [*Button*] | drückt *Button* | `[weiß nicht]` drückt den Button `weiß nicht`. <br> Dabei reicht ein markantes Wort des Buttons, z.B. `[Aufgaben]` drückt den Button `Aufgaben nicht durchführen`|
| Stop | stoppt das Überspringen bei dieser Fragenummer | `Stop` | 
| Ende | beendet das Überspringen bei dieser Fragenummer | `Ende`|

<a name="InvalidEntries" />

### 4.2 Ungültige Eingaben
| Beispiel    | Erklärung|
|:------------|:---------|
| Get(sexPRE){Enter} | bei der Funktion Get(Preload) erfolgt der Abruf und die Eingabe automatisch das "{Enter}" ist nicht nötig |
| Get(gebtPRE)Get(gebmPRE)Get(gebjPRE)| Zum Abrufen mehrerer Preloads die Eingabe *Get(Preload1/Preload2/...)* verwenden, in diesem Fall: Get(gebtPRE/gebmPRE/gebjPRE)|

#### Technische Hinweise:
* Die Eintragungen werden in eine Fragenbibliothek ([Fragenbibliothek.ini](https://github.com/dietzste/ProTest/blob/master/Protest_v2.0/Config/Fragenbibliothek.ini)) gespeichert.

## Konfiguration abgeschlossen!

* Nach erfolgreicher Konfiguration können die Funktionen von ProTest nun vollständig verwendet werden
* Hier geht's weiter zu den [Funktionen](https://github.com/dietzste/ProTest/wiki/Funktionen)