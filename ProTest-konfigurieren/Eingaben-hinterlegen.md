[ProTest konfigurieren](https://github.com/dietzste/ProTest/wiki/ProTest-einrichten) > Eingaben hinterlegen

[[Images/4_Eingaben_hinterlegen.png]]

**Überblick:**
1. [Warum sollte ich diesen Schritt durchführen?](#Warum)
1. [Eingaben hinterlegen](#Hinterlegen)
   * [2.1 Hauptmenü öffnen](#Aktionsmodus-Eingangsfragen)
   * [2.2 Eingaben für Fragen ohne Fragenummern](#Fragen-ohne-Fragenummern)
   * [2.3 LFD-Eingabe](#LFD-Eingabe)
1. [Konfiguration testen](#Konfiguration-testen)


***

<a name="Warum" />

## 1. Warum sollte ich diesen Schritt durchführen?
* Durch **wenige Klicks** kann ProTest Eingangsfragen ohne Fragenummer überspringen. Dafür müssen die Eingaben für diese Eingangsfragen hinterlegt werden.
* Zur automatischen Eingabe einer LFD, muss eine LFD im Menü hinterlegt werden. Die Eingabe einer LFD über ProTest hat mehrere Vorteile:
  * LFDs, die über ProTest eingegeben werden, werden gespeichert
  * Preloads, welche für diese LFD abgerufen werden, werden gespeichert und können jederzeit eingesehen werden
  * LFDs, die über ProTest eingeben werden, werden im [LogBuch](https://github.com/dietzste/ProTest/wiki/LogBuch) dokumentiert
* **Hinweis:** Falls Programmiertester*innen die Eingangsfragen nur einmalig durchlaufen und die Programmiertestung nicht von Neuem beginnen, um z.B. eine andere LFD auszuwählen, ist der folgende Schritt ([Eingaben hinterlegen](#Hinterlegen)) nicht notwendig und kann somit übersprungen werden.

<a name="Hinterlegen" />

## 2. Eingaben hinterlegen

**Für Erstnutzer*innen:** Das Hinterlegen der Eingaben ist meist mit **wenigen Klicks** erledigt.

<a name="Aktionsmodus-Eingangsfragen" />

### 2.1 Hauptmenü öffnen
1. `F2`-Taste drücken: F2-Menü (Hauptmenü) öffnet sich
1. Aktionsmodus: *Eingangsfragen überspringen* auswählen

[[Images/F2_Aktionsmodus_Eingangfragen.png]]

<a name="Fragen-ohne-Fragenummern" />

### 2.2 Eingaben für Fragen ohne Fragenummern

#### 2.2.1 Eingaben auf der Startseite 
* die meisten Erhebungen beginnen mit einer Startseite wie dieser:

[[Images/InfasFirstPage5.png]]

* Steht auf der Startseite **Hit [Enter] to continue**?
  * **ja**: Im F2-Menü beim Kästchen `Starten mit:` ein Häkchen setzen und im Feld `{Enter}` eingeben (Standardeinstellung) 
  * **nein**: Im F2-Menü beim Kästchen `Starten mit:` ein Häkchen setzen. Falls auf der Startseite bereits die Auswahl einer Teilpopulation oder einer Teilstudie erfolgen soll, dann im Feld die entsprechende Zahl einfügen z.B. `1{Enter}`, falls die Teilpopulation/Studie mit der `1` ausgewählt wird.
* **manuelle Eingabe tätigen** und weiter mit der [2.2.2](#Datum)

<a name="Datum" />

#### 2.2.2 Eingabe des Datums

[[Images/Infas_Eingabe_Datum2.png]]

* Erfolgt nach der Startseite eine Datumseingabe?
  * **ja**: Im F2-Menü beim Kästchen `Datum eingeben` ein Häkchen setzen.
  * **nein**: Falls hier bereits die Eingabe der LFD erfolgt weiter zur [LFD-Eingabe](#LFD-Eingabe). Falls eine weitere Bestätigung erfolgt, dann im Feld `Starten mit:` ein weiteres `{Enter}` hinzufügen, weiter mit [2.2.3](#Confirm).
* **Datum manuell eingeben**: Falls das Datum in der Zukunft liegen muss, das Datum in den Feldern anpassen, weiter mit [2.2.3](#Confirm).

<a name="Confirm" />

#### 2.2.3 Weitere Bestätigung

[[Images/Infas_Confirm_Date.png]]

* Muss das Datum (oder etwas anderes) bestätigt werden?
  * **ja**: Im F2-Menü beim Kästchen `Weiter mit:` ein Häkchen setzen und im Feld `{Enter}` eingeben
  * **nein**: weiter zur [LFD-Eingabe](#LFD-Eingabe)
* **manuelle Eingabe tätigen** und weiter mit [LFD-Eingabe](#LFD-Eingabe)

#### Legende der Eingaben
* die Eingabe `{Enter}` drückt die Enter-Taste
* die Eingabe `1{Enter}` drückt 1, dann die Enter-Taste
* bei der Datumseingabe wird die Enter-Taste nach jeder Zahl automatisch gedrückt

<a name="LFD-Eingabe" />

### 2.3 LFD-Eingabe
* in den meisten Erhebungen erscheint ein LFD-Eingabefenster wie dieses:

[[Images/Infas_LFD-Eingabe2.png]]

* Arbeitet die aktuelle Erhebung mit LFDs?
  * **ja**: Im F2-Menü das Feld `LFD` auswählen und im Kästchen eine gewünschte LFD eintragen
    * Hinweis: Das Verwenden der Funktion [nach einer passenden LFD suchen](https://github.com/dietzste/ProTest/wiki/Nach-einer-passenden-LFD-suchen) wird unter Funktionen beschrieben
    * **manuelle Eingabe tätigen:** LFD auswählen, (eventuell Auswahl bestätigen), mit [3. Konfiguration testen](#Konfiguration-testen) fortfahren
  * **nein**: Im F2-Menü das Feld `keine Eingabe` auswählen und den Haken bei `LFDs vorhanden` deaktivieren, weiter mit [3. Konfiguration testen](#Konfiguration-testen)

<a name="Konfiguration-testen" />

## 3. Konfiguration testen
* im aktuellen Testfenster sollte nun eine Frage mit einer Fragenummer erscheinen
* es empfiehlt sich, die Einstellungen zu testen:
   * **ja, ich möchte die Konfiguration jetzt testen:** Bitte mit der [Anleitung](#Anleitung) fortfahren
   * **nein, ich möchte die Konfiguration nicht testen:** Bitte mit dem Schritt [Texterkennung konfigurieren](https://github.com/dietzste/ProTest/wiki/Texterkennung-konfigurieren) fortfahren

<a name="Anleitung" />

#### Anleitung
1. den Haken bei `überspringe definierte Fragenummern` entfernen <br> <br> [[Images/F2_Eingangsfragen_mit_Fragenummern.png]]
1. F2-Menü (mit der Escape-Taste) schließen
1. Befragung mit `strg + r` neu starten
1. `F2`-Taste drücken: F2-Menü (Hauptmenü) öffnet sich
1. auf den Button `Start` drücken <br> <br> [[Images/F2_Start.png]]
1. im Anschluss sollte die Befragung an der gleichen Stelle sein, d.h. es sollte eine Frage mit einer Fragenummer erscheinen
1. Ergebnis
   * **Die Einstellungen sind korrekt:** bitte mit dem Schritt [Texterkennung konfigurieren](https://github.com/dietzste/ProTest/wiki/Texterkennung-konfigurieren) fortfahren
   * **Die Einstellungen sind NICHT korrekt:** Das Erscheinen der Fehlermeldungen **An answer is required** oder **Nothing is selected** kann darauf hindeuten, dass die Eingaben im F2-Menü nicht richtig erfolgt sind. In diesem Fall die Konfiguration erneut überprüfen und darauf achten, dass keine Eingaben per Hand nötig sind, d.h. dass alle Eingaben im F2-Menü erfasst sind. ProTest erkennt von alleine nicht, an welcher Stelle sich die Befragung befindet. 

[[Images/ErrorMessages.png]]

### Nächster Schritt: Texterkennung konfigurieren

[![](https://raw.githubusercontent.com/wiki/dietzste/ProTest/ProTest-konfigurieren/Images/4_Texterkennung.png "Texterkennung konfigurieren")](https://github.com/dietzste/ProTest/wiki/ProTest-konfigurieren#Texterkennung-konfigurieren)

Hier geht's zur Anleitung [Texterkennung konfigurieren](https://github.com/dietzste/ProTest/wiki/ProTest-konfigurieren#Texterkennung-konfigurieren).