[ProTest konfigurieren](https://github.com/dietzste/ProTest/wiki/ProTest-einrichten) > Texterkennung konfigurieren

[[Images/4_Texterkennung.png]]

**Überblick:**
1. [Warum sollte ich diesen Schritt durchführen?](#Vorgehen)
1. [Texterkennung konfigurieren](#Vorgehen)
1. [Beispiel](#Beispiel)
1. [Weitere Informationen zur Texterkennung](#Texterkennung-detailliert)
   * [4.1 Genauigkeit der Texterkennung](#Genauigkeit)
   * [4.2 Eingebaute Korrekturen](#Korrekturen)
   * [4.3 Empfehlungen bei Problemen mit der Texterkennung](#Weiteres)
   * [4.4 Beispiel: Bekannte Probleme](#BeispielProblem)

***

<a name="Warum" />

## 1. Warum sollte ich diesen Schritt durchführen?
* eine zentrale Funktion von ProTest ist die Texterkennung
* erst durch die Konfiguration der Texterkennung können einige Funktionen verwendet werden
* eine Übersicht, welche Funktion die Texterkennung benötigt und welche nicht, gibt es in dieser Tabelle:

| Funktion                      | benötigt Texterkennung?  |
|:------------------------------|:-------------------------|
| Eingangsfragen überspringen <br> -- Eingangsfragen ohne Fragenummer <br> -- LFD-Eingabe  <br> -- Eingangsfragen mit Fragenummer |  <br> nein <br> nein <br>   ja            |
| Zu einer Fragenummer springen        | ja    |
| Eine passende LFD finden             | nein  |
| Preload-Werten abrufen               | nein  |

<a name="Vorgehen" />

## 2. Texterkennung konfigurieren

Das Ergebnis der Texterkennung wird in der Zwischenablage gespeichert und von ProTest ausgelesen und verarbeitet. Die Zwischenablage sollte deshalb keine ungespeicherten Dateien, Texte, Bilder etc. enthalten, da die Zwischenablage im Zuge der Texterkennung überschrieben wird.

[[Images/F10_Menu_Texterkennung.png]]

1. zu einer Stelle im Fragebogen gehen, die eine Fragenummer zeigt
   * Fragen mit Fragenummern beginnen meistens direkt nach der Eingabe einer LFD
1. `F10`-Taste drücken
1. Button `anpassen` drücken
1. Button `Show` drücken, Texterkennungsfeld wird angezeigt
1. Texterkennungsfeld adjustieren:  <br> <br> [[gifs/Textfeld_festlegen.gif]] <br> 
   * mit dem Cursor der Maus an den Beginn der Fragenummer (linke Seite) gehen
   * strg + linke Maustaste drücken: Das Texterkennungsfeld wird auf diesen Bereich gesetzt 
     * zum Korrigieren: Erneut strg + linke Maustaste drücken
     * zum Abbrechen: ESC-Taste drücken
   * mit den Pfeiltasten das Feld vergrößern oder verkleinern
   * falls vorhanden, sollte das Raute-Symbol (#) mit eingeschlossen werden
   * bitte berücksichtigen, dass verschiedene Fragenummern unterschiedlich lang sein können, d.h. die Länge des Textfeldes sollte möglichst größer festgelegt werden, als die Länge der aktuellen Fragenummer ist
   * Beispiel: <br> [[Images/BeispielOCRSuchfeld2.png]] <br>
1. Einstellungen überprüfen: 
   * Button `Test` drücken
   * Hinweis: Leer- und Sonderzeichen (wie das Raute-Symbol) werden standardmäßig ignoriert 
   * alle **Zahlen** müssen richtig erkannt werden, falls nicht: Änderungen am Scale Factor vornehmen (siehe nächster Punkt)
   * einige Buchstaben werden als Zahlen erkannt? siehe [Genauigkeit](https://github.com/dietzste/ProTest/wiki/Texterkennung-konfigurieren#Genauigkeit)
   * im Nachrichtenfenster erscheint der Hinweis *Autokorrektur*? Da die Texterkennung nicht ganz fehlerfrei funktioniert, sind in ProTest einige automatische Korrekturen (=Autokorrekturen) eingebaut. Dies gibt nur ein Hinweis darauf, dass die Autokorrektur aktiv ist (für mehr Informationen siehe [Eingebaute Korrekturen](https://github.com/dietzste/ProTest/wiki/Texterkennung-konfigurieren#Korrekturen)).
1. Änderung am Scale Factor vornehmen
   * den Button `Test` und die `Shift`-Taste gleichzeitig drücken
   * im Anschluss wird ein Test mit verschiedenen Scale Factoren durchgeführt und in einem Nachrichtenfenster angezeigt <br> <br> [[Images/Scale_Factor_Scan_Ergebnis.png]] <br>
   * einen derjenigen Werte übernehmen, der die beste Texterkennung zeigt
1. Einstellungen speichern
   * Option A) Einstellungen für das aktuelle Projekt speichern: Button `Speichern` drücken
   * Option B) **Einstellungen für alle weiteren Programmiertestungen speichern** (aktuelle Einstellung wird die Standardeinstellung): Den Button Speichern und die Shift-Taste gleichzeitig drücken. Messagebox bestätigen.

#### Texterkennung erfolgreich durchgeführt? 

Dann weiter zum nächsten Schritt: 

[![](https://raw.githubusercontent.com/wiki/dietzste/ProTest/ProTest-konfigurieren/Images/4_Fragenummern_definieren.png "Fragenummern definieren")](https://github.com/dietzste/ProTest/wiki/ProTest-konfigurieren#Fragenummern-definieren)

<a name="Beispiel" />

## 3. Beispiel
* **YouTube-Link:** [Texterkennung konfigurieren](https://youtu.be/2ux421Q5-6M)
* gezeigt wird die Einstellung des Texterkennungsfeldes, der Scale Factor Scan (`Shift`-Taste + `Test`-Button) und die Speicherung der Einstellung als Standardeinstellung (`Shift`-Taste + `Speichern`-Button)

[[gifs/Texterkennung_konfigurieren.gif]]

<a name="Texterkennung-detailliert" />

## 4. Weitere Informationen zur Texterkennung

<a name="Genauigkeit" />

### 4.1 Genauigkeit der Texterkennung
In der Regel funktioniert die Texterkennung ziemlich gut. Ihre Erkennungsrate liegt jedoch nicht bei 100%. Probleme gibt es insbesondere, wenn Buchstaben in der Fragenummer vorkommen, zum Beispiel wenn: 
* a) hinter der Fragenummer noch weiterer Text steht (z.B. `#20402 einw` wird als `20402e` erkannt)
* b) der erste Buchstabe in einer Zahlenreihe ein großes i ist (z.B. wird `I02` als `102` erkannt)
* c) das letzte Zeichen einer Fragenummer ein Buchstabe ist (je nach Einstellung des Scale Factors)
  * dies betrifft jedoch nur einige Buchstaben, z.B. wird `20402a` manchmal als `204026` erkannt


<a name="Korrekturen" />

### 4.2 Eingebaute Korrekturen (AutoKorrektur)
Folgende Korrekturen der Texterkennung sind einprogrammiert:
* es werden alle Leer- und Sonderzeichen ignoriert, z.B.  # / _
* am Ende einer Fragenummer wird maximal 1 Buchstabe zugelassen (siehe [AllowAlphas](https://github.com/dietzste/ProTest/wiki/Einstellungen-anpassen#abschnitt-ocr))
* `20402e` -> `20402`. Befindet sich am Ende der Fragenummer ein Buchstabe (siehe Fall a) und sind für diese Fragenummer keine Angaben in der Fragenbibliothek vorhanden, wird auch nach einer Fragenummer ohne diesen Buchstaben gesucht, z.B. beim Erkennen von `20402e` wird automatisch auch nach Eingaben für `20402` gesucht (siehe [RemoveLastAlpha](https://github.com/dietzste/ProTest/wiki/Einstellungen-anpassen#abschnitt-ocr))
* `204026` -> `20402a`. Ist die letzte Ziffer einer Fragenummer eine 6 und sind für diese Fragenummer keine Eintragungen in der Fragenbibliothek vorhanden, wird die 6 mit einem a ersetzt (siehe Fall c) und auch nach Eintragungen für diese Fragenummer gesucht, z.B. beim Erkennen von `204026`  wird automatisch nach Eingaben für `20402a` gesucht (siehe [ReplaceLast6witha](https://github.com/dietzste/ProTest/wiki/Einstellungen-anpassen#abschnitt-ocr))

<a name="Weiteres" />

### 4.3 Empfehlungen bei Problemen mit der Texterkennung

#### 4.3.1. Falsch erkannte Fragenummern identifizieren
Falsch erkannte Fragenummern lassen sich über das [LogBuch](https://github.com/dietzste/ProTest/wiki/LogBuch) ausfindig machen.

#### 4.3.2. Es werden Zahlen nicht richtig erkannt
Bei Fragenummern, die nur aus Zahlen bestehen, liefert die Texterkennung eine nahezu 100%-ige Erkennungsrate. Falls Zahlen nicht richtig erkannt werden, sollte die Konfiguration der Texterkennung erneut durchgeführt werden. Eine schlechte Erkennungsrate liegt fast immer am Scale Factor.

<a name="Solution1" />

#### 4.3.3. Es werden Buchstaben nicht richtig erkannt
Wird eine bestimmte Fragenummer mit einem Buchstaben nicht richtig erkannt und soll für diese Fragenummer eine Eingabe erfolgen, wird folgendes empfohlen:
1. die betreffende Stelle im Fragebogen aufsuchen
1. `F7`-Taste drücken, F7-Menü öffnet sich <br> <br> [[Images/F7_LernModus.png]] <br> 
1. eine Eingabe für die falsch erkannte Fragenummer definieren. 

**Beispiel:** Erkennt die Texterkennung nicht `20500g` sondern `205009`, dann sollte im F7-Menü eine Eintragung für `205009` gespeichert werden. Der Kommentar der Fragenummer sollte mit einer Raute (#) beginnen, um die falsche Texterkennung in der Fragenbibliothek sichtbar zu machen. Zum Beispiel existieren für die Fragenummer `I21 bei Wiederaufsatz` folgende Eintragungen in der Fragenbibliothek: 

`I21 = 1 ; Guten Tag (B142)`    
`121 = 1 ; #Guten Tag (B142)`    
`121b = 1 ; ##Guten Tag (B142)`      

**Zur Erinnerung:** Eintragungen dieser Art sind nur für einige wenige Fragenummern nötig, da der Großteil der Fragenummern nur aus Zahlen (ohne Buchstaben) besteht und nicht für alle Fragenummern Eingaben hinterlegt werden müssen.

<a name="BeispielProblem" />

### 4.4 Bekannte Probleme
* **Problembeschreibung:** Direkt nach dem Start von Protest, gibt es ein Problem bei der Texterkennung bei Fragenummern mit Sonderzeichen und Buchstaben. Nach 2-3 Versuchen wird die Fragenummer jedoch von der Texterkennung korrekt identifiziert, d.h., das Problem löst sich von selbst und es muss nichts weiter getan werden. 
* **Erklärung:** Bei der Texterkennungssoftware liegt ein Fehler vor. 
* **Hinweis** Diese Art von Fragenummern stellen jedoch eher einen Einzelfall dar: In der "Fragenummer" kommen sowohl ein Sonderzeichen (/), ein großes I, ein weiterer Buchstabe (a) sowie Leerzeichen vor - alle jene Dinge also, mit der die Texterkennung Probleme hat.
* **YouTube-Link:** [Link](https://youtu.be/7_b3SZPnMJA)

[[gifs/Probleme_Texterkennung.gif]]

## Nächster Schritt: Eingaben für Fragenummern definieren

[![](https://raw.githubusercontent.com/wiki/dietzste/ProTest/ProTest-konfigurieren/Images/4_Fragenummern_definieren.png "Fragenummern definieren")](https://github.com/dietzste/ProTest/wiki/ProTest-konfigurieren#Fragenummern-definieren)

Hier geht's zur Anleitung: [Eingaben für Fragenummern definieren](https://github.com/dietzste/ProTest/wiki/ProTest-konfigurieren#Fragenummern-definieren).