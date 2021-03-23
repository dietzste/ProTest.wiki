#### Inhalt

* [1. Aufbau](#Aufbau)
* [2. Dateien in ProTest](#Dateien-in-Protest)
  * [2.1 Dateien im Projektordner](#Projektordner-Dateien)
  * [2.2 Dateien im Ordner Config](#Config-Dateien) 
  * [2.3 Aufbau einer ini-Datei](#Aufbau-einer-ini-Datei)

***

<a name="Aufbau" />

## 1. Aufbau 

**ProTest** besteht aus drei Anwendungen:
1. einem Tool auf dem lokalen PC (*ProTest.exe*)
1. einem Tool auf dem Remote PC (*ProTest_RemoteClient.exe*) 
1. einer externen Texterkennungssoftware (*Capture2Text.exe*)

*ProTest.exe* verarbeitet Informationen des ProTest-RemoteClients, welcher Informationen während einer Programmiertestung ausliest (Preload-Werte, Preload-Liste, LFDs etc.). Die Texterkennungssoftware ([Capture2Text](http://capture2text.sourceforge.net/)) wird zum Auslesen der Fragenummern während der Programmiertestung eingesetzt. Sie wird beim Öffnen von ProTest automatisch im Hintergrund mit und wird beim Schließen von ProTest automatisch beendet. 

[[Images/AufbauProTest.png]]

<a name="Dateien-in-Protest" />

## 2. Dateien in ProTest

<a name="Projekt-Ordner-Dateien" />

### 2.1 Dateien im Projektordner

Alle Dateien in einem Projektordner werden automatisch generiert.

| Datei                           | Funktion   |
|:--------------------------------|:----------- |
| *Projektname*.ini               | Projekt-Datei. Enthält alle Eingaben und Einstellungen, die in den Menüs getätigt werden |
| LFDSpeicher_*Projektname*.ini   | LFD-Speicher. Enthält alle abgerufenen LFDs und deren Preload-Werte |
| Logbuch_*Projektname*_Datum.txt | Logbuch-Datei. Logbuch aller getätigten Eingaben |
| *Projektname*_PreloadList.txt   | Preload-Liste. Enthält alle Preload-Variablen der aktuellen Studie |

<a name="Config-Dateien" />

### 2.2 Dateien im Ordner Config

Alle Dateien in Ordner Config sind editierbar, d.h. lassen sich bei Bedarf anpassen.

|   Datei                          | Funktion |
|:---------------------------------|:----------|
| [Fragenbibliothek.ini](https://github.com/dietzste/ProTest/blob/master/Protest_v2.0/Config/Fragenbibliothek.ini) | Fragenbibliothek. Enthält alle Eingabewerte für Fragenummern | 
| [BasicSettings.ini](https://github.com/dietzste/ProTest/blob/master/Protest_v2.0/Config/BasicSettings.ini) | BasicSettings. Enthält einige Einstellungen von ProTest sowie Standardeinstellungen der Menüs|
| [PreloadDetails.ini](https://github.com/dietzste/ProTest/blob/master/Protest_v2.0/Config/PreloadDetails.ini) | Enthalten [Preload-Details](https://github.com/dietzste/ProTest/wiki/Preload-Details) (z.B. Ausprägungen von Preloads) |

<a name="Aufbau-einer-ini-Datei" />

### 2.3 Aufbau einer ini-Datei

Um Informationen zu speichern und später erneut abzurufen, greift ProTest auf sogenannte ini-Dateien zurück. Eine ini-Datei ist eine Art Datenbank und nach folgendem Muster aufgebaut:

| [Abschnitt] |
|:----------|
| Schlüssel = Wert ; *Kommentar*|

#### 2.3.1 Aufbau der Fragenbibliothek

Gemäß dem allgemeinen Aufbau, ergeben sich in der Fragenbibliothek Eintragungen der folgenden Art:

| [Fragenbibliothek] |
|:----------|
| 0100171 = 1 ; *Beginn 1 = Weiter*|

In diesem Fall ist `Fragenbibliothek` der Name des Abschnitts (engl. *Section*), `0100171` ist der Schlüssel (engl. *key*) und die `1` ist der Wert (engl. *value*), der dem Schlüssel zugeordnet ist. `; Beginn 1 = Weiter` ist ein Kommentar. Kommentare werden mit einem Semikolon (und einem Leerzeichen) eingeleitet. Auf diese Weise ist die Fragenbibliothek auch aufgebaut: Alle Schlüssel sind Fragenummern (z.B. `0100171`) und die jeweiligen Werte stellen die Antworten bzw. die Eingabewerte da (z.B. `1`). In der Fragenbibliothek können beliebig viele Eintragungen vorgenommen werden. 

#### Doppelte Eintragungen

Wird versehentlich eine Fragenummer doppelt eingetragen, wird beim Auslesen der Eintrag verwendet, der an oberster Stelle steht. Beispiel:

`010004	= 1 ; Aufklärung Studie (B128)` <br>
`010004	= 2 ; Aufklärung Studie (B128)`

Da Eintrag `010004` mit dem Wert 1 an obersten Stelle steht, wird dieser Wert beim Auslesen ausgegeben.

#### Weiterer Abschnitt "Duplicates"
In der Fragenbibliothek-Datei gibt es neben dem Abschnitt **Fragenbibliothek** (in dem alle Eingabewerte für Fragenummern hinterlegt sind) noch den Abschnitt **Duplicates**. In diesem Abschnitt befinden sich Eintragungen für Fragenummern, die je nach Studie unterschiedliche Eingaben benötigen. Dies gilt jedoch nur für Eintragungen, die Preload-Werte abrufen.