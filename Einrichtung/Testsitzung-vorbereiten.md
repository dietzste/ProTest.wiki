[Programmiertestung einrichten](https://github.com/dietzste/ProTest/wiki/Programmiertestung-einrichten) > Schritt 3: Testsitzung vorbereiten

[[Images/3_Testsitzung_vorbereiten.png]]

**Überblick:**
1. [Studien-Software starten und Studien auswählen](#ProgrammiertestungStarten)
1. [Projekt in ProTest auswählen](#ChooseProject)
   * [2.1 Vorhandenes Projekt auswählen](#ChooseExistingProject)
   * [2.2 Neues Projekt erstellen](#CreateProject)
   * [2.3 Projekt wechseln](#ChangeProject)
1. [Programmiertestung starten](#StarteProgrammierTestung)

***

<a name="ProgrammiertestungStarten" />

### 1. Studien-Software starten und Studien auswählen
* Studien-Datei durch Doppelklick öffnen

[[Images/InfasStartSymbol2.png]]

* zu testende Studie auswählen

[[Images/AuswahlStudien.png]]

<a name="ChooseProject" />

### 2. Projekt in ProTest auswählen
Für diejenige Studie die im infas-Menü ausgewählt wird, sollte ein eigenes Projekt in ProTest erstellt werden. **Beispiel:** Wird die Studie B137 für die Programmiertestung ausgewählt, sollte ein Projekt mit dem Namen "B137" erstellt werden. Bei der Auswahl der Studie B146, sollte ein Projekt mit dem Namen "B146" erstellt werden usw. Für verschiedene Versionen einer Studie (z.B. Erstbefragungsversion und Panel-Version) sollten ebenfalls eigene Projekte erstellt werden. **Beispiel:** Laut Abbildung sollte ein Projekt für die Erstbefragungs-Version (z.B. "B134_Erstbefragung") erstellt werden und ein weiteres Projekt für die Panel-Version von B134 (z.B. "B134_Panel"). 
* falls bereits ein passende Projekt erstellt wurde, weiter mit [Schritt 2.1](#ChooseProject2)
* falls noch kein Projekt mit ProTest erstellt wurde und/oder ein neues Projekt erstellt werden soll, weiter mit [Schritt 2.2](#CreateProject)
* falls das Projekt gewechselt werden soll, weiter mit [Schritt 2.3](#ChangeProject)


<a name="ChooseExistingProject" />

#### 2.1 Vorhandenes Projekt auswählen 

[[Images/AuswahlProjektDatei2.png]]

* Projekt in der Dialogbox auswählen mit dem Button `Auswahl bestätigen` auswählen
* Messagebox bestätigen

[[Images/Projekdatei_OK.png]]

* weiter mit [Schritt 3](#StarteProgrammierTestung)

<a name="CreateProject" />

#### 2.2 Neues Projekt erstellen
* falls noch kein Projekt vorhanden ist und/oder ein neues Projekt angelegt werden soll auf Button `Neues Projekt erstellen` drücken

[[Images/ProjektnamenVergeben.png]]

* Projektnamen vergeben
* auf `OK` drücken

[[Images/Projekdatei_erstellt.png]]

* Messagebox bestätigen
* beim Erstellen eines neuen Projekts wird im ProTest-Ordner ein neuer Ordner mit dem Namen des Projekts angelegt
* weiter mit [Schritt 3](#StarteProgrammierTestung)

<a name="ChangeProject" />

#### 2.3 Projekt wechseln
* zum Wechseln des Projekts, die Taste F10 drücken

[[Images/F10_Menu_Change.png]]

* auf den Button `ändern` drücken
* mit Schritt 2.1 fortfahren
* anschließend im F10-Menü auf `OK` drücken (oder *Escape*-Taste drücken)
* weiter mit [Schritt 3](#StarteProgrammierTestung)

<a name="StarteProgrammierTestung" />

### 3. Programmiertestung starten
* Button im infas-Menü den Button `Interview` drücken
* Prüfziffer und Interviewnummer eingeben

[[Images/InfasInterViewBeginnen.png]]

* warten bis Interviewfenster geöffnet ist

[[Images/InfasFirstPage.png]]

## Nächster Schritt: 4. ProTest konfigurieren

[![ProTest konfigurieren](https://raw.githubusercontent.com/wiki/dietzste/ProTest/Einrichtung/Images/4_ProTest_konfigurieren.png "ProTest konfigurieren")](https://github.com/dietzste/ProTest/wiki/ProTest-konfigurieren)

Hier geht's zur Anleitung [ProTest konfigurieren](https://github.com/dietzste/ProTest/wiki/ProTest-konfigurieren).