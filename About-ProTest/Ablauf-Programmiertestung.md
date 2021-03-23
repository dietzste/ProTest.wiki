**Inhalt**

* [1. Ablauf einer Programmiertestung (ohne ProTest)](#Ablauf-Programmiertestung)
  * [1.1 Durchlaufen der Eingangsfragen](#Durchlaufen-der-Eingangsfragen) 
  * [1.2 Testen des gewünschten Moduls](#Modul-testen-ohne-ProTest)
  * [1.3 Zwischenfazit](#Zwischenfazit-ohneProTest)
* [2. Welche Vorteile bietet ProTest?](#Vorteile-ProTest)
  * [2.1 Überspringen von Eingangsfragen](#Skipping-Eingangsfragen) 
  * [2.2 Testen eines gewünschten Moduls](#Modul-testen-mit-ProTest)
  * [2.3 Erweiterte Funktionalitäten](#Erweiterte-Funktionen)
  * [2.4 Fazit](#Fazit-mit-ProTest)

***

<a name="Ablauf-Programmiertestung" />

### 1. Ablauf einer Programmiertestung (ohne ProTest)

CATI- und CAPI-Erhebungen werden vor dem Feldeinsatz von NEPS-Mitarbeitenden im Rahmen von Programmiertestungen auf fehlerfreies Funktionieren geprüft. Um ein gewünschtes Modul in einer Erhebung zu testen, muss jede testende Person zunächst ...
   1. ... Eingangsfragen beantworten, d.h. soziodemografische Informationen eingeben und weitere Angaben tätigen sowie
   1. ... Eine unterschiedliche Anzahl an Fragen durchlaufen, um an den Anfang des zu testenden Moduls zu gelangen.

<a name="Durchlaufen-der-Intros" />

#### 1.1 Durchlaufen der Eingangsfragen

In der Regel beginnen die Eingangsfragen mit einer Bestätigung zum Starten der Testung sowie mit der Eingabe des aktuellen Datums. Bei vielen Programmiertestungen handelt es sich um eine erneute Befragung einer Person, welche über eine Personen ID – einer sogenannten **LFD** – identifiziert wird. Nach Auswahl einer LFD werden Informationen aus vorherigen Interviews (sogenannte **Preloads**) geladen. Es folgen verschiedene Zustimmungen zum Fortfahren des Interviews. Im Zuge von Datenschutzerklärungen muss die testende Person weiterhin das Geschlecht und das Geburtsdatum des Zielkindes bzw. der befragten Person eingeben, wobei die getätigten Eingaben mit den Preloads abgeglichen werden. Je nach Instrument folgen Bestätigungen über Zuständigkeiten für das Zielkind (z.B. Erziehungsberechtigung) sowie Angaben zum Verhältnis des Zielkindes. Teilweise müssen auch Angaben zur Einschulung, Klassenstufe und zum Geburtsland getätigt werden. Dazu kommen interne Angaben, die die im Feld testende Person tätigt, wie zum Beispiel Anweisungen zum Mitschneiden des Interviews. 

Bei Eingaben, die mit hinterlegten Preload-Informationen abgeglichen werden (z.B. Geschlecht, Geburtsdatum), ergeben sich für die testende Person zwei Handlungsoptionen, die beide mit einem zeitlichen Mehraufwand verbunden sind:
* **Option A**: Über die bereitgestellte Menüoberfläche die gewünschten Preload-Variablen finden, die Informationen in einer geeigneten Weise zwischenspeichern und diese anschließend während des Interviews bei den entsprechenden Fragen eingeben.
* **Option B**: Zufällige Informationen als Antworten eingeben (z.B. 01.01.2000 als Geburtsdatum) und die sich anschließenden Nachfragen über die Richtigkeit der (falschen) Angaben bestätigen. Bei dieser Option kann es später zu weiteren Nachfragen, der falschen Darstellung von Informationen (z.B. leerer Name) und zu einer Verlängerung des Interviews kommen.

Bei allen anderen Eingangsfragen, die nicht mit hinterlegten Preload-Informationen verglichen werden (z.B. Angaben zur Erziehungsberechtigung), ist ein Überspringen der Fragen durch den *verweigert*-Button nicht möglich, da ein Abbruch des Interviews wahrscheinlich ist. 

Die testende Person muss alle Eingangsfragen deshalb bei jeder Testung genau verfolgen, um die passenden Eingaben zu tätigen. Im Durchschnitt sind dies 16 Eingangsfragen. 

<a name="Modul-testen-ohne-ProTest" />

#### 1.2 Testen des gewünschten Moduls

Nach dem Durchlaufen der Eingangsfragen muss die testende Person an die „richtige“ Stelle im Instrument gelangen, um das gewünschte Modul zu testen. Dazu muss eine unterschiedliche Anzahl an Fragen beantwortet werden. Für Module, die sich am Ende des Interviews befinden, können das bis zu 100 Fragen sein. 

Die testende Person hat die Möglichkeit, einen Großteil dieser Fragen mit dem *verweigert*-Button zu überspringen. Einige Module oder Fragen werden jedoch nur angesteuert, wenn bei anderen, zuvor gestellten Fragen die „richtige“ Eingabe getätigt wurde. Das bedeutet, dass ein unachtsames Durchklicken mithilfe des *verweigert*-Buttons nicht immer zielführend ist. Des Weiteren befindet sich der *verweigert*-Button nicht immer an der gleichen Stelle, sodass durch ein unachtsames Durchklicken andere Buttons ausgewählt werden, die das Interview verlängern oder sogar vorzeitig abbrechen. 

Einige Fragen beinhalten wiederum gar keinen *verweigert*-Button. In diesem Fall muss die testende Person die entsprechende Frage und die Antwortmöglichkeiten zumindest überfliegen, da eine randomisierte Eingabe dazu führen kann, dass ein zusätzliches Modul mit vielen weiteren Fragen angesteuert wird, die wiederum übersprungen werden müssen. Teilweise existieren auch speziell programmierte Menüs (z.B. **X-Prüfmodul**), welche nur durch das Bestätigen von unterschiedlichen Dialogfenstern übersprungen werden. Ein unachtsames Durchklicken kann hier zum Neustart des Menüs und somit zu einer weiteren Verlängerung der Testzeit führen.

<a name="Zwischenfazit-ohneProTest" />

#### 1.3 Zwischenfazit

Bis die testende Person ihre eigentliche Aufgabe, d.h. das Testen des gewünschten Moduls, wahrnehmen kann, muss sie viele monotone Schritte durchlaufen (z.B. 80-mal den *verweigert*-Button drücken). Gleichzeitig erfordert diese Tätigkeit Aufmerksamkeit, um die Testung nicht unnötig durch das Klicken auf einen "falschen" Button oder durch eine "falsche" Eingabe zu verlängern. 

<a name="Vorteile-ProTest" />

### 2. Welche Vorteile bietet ProTest?

Nachdem der Ablauf einer typischen Programmiertestung skizziert wurden, sollen nun die Vorteile die ProTest bietet aufgezeigt werden.

<a name="Skipping-Intro" />

#### 2.1 Überspringen von Eingangsfragen 

Mithilfe von ProTest lassen sich für alle Eingangsfragen **automatisierte Eingaben** tätigen. ProTest bietet dafür ein Funktionsmenü an, das flexibel für den jeweiligen Anwendungsfall eingesetzt werden kann. Dies umfasst zunächst die anfängliche Eingabe des Datums und die Auswahl einer LFD. Anschließend liest Protest die aktuelle Fragenummer in einem Testfenster aus und gleicht diese mit Eintragungen einer sehr simpel aufgebauten Datei, d.h. einer **Library** ab. Ist eine Fragenummer mit einem Eingabewert in der Library hinterlegt, wird der Wert für die spezifische Fragenummer automatisch eingegeben. Eintragungen können so vorgenommen werden, dass ProTest auch automatisiert Preload-Informationen abruft und eingibt. Die Library ist bereits für einige Studien angelegt und kann für zukünftige Studien übernommen und bzw. ergänzt werden. 

<a name="Modul-testen-mit-ProTest" />

#### 2.2 Testen eines gewünschten Moduls

ProTest ermöglicht es der testenden Person, an eine gewünschte Stelle im Instrument zu gelangen. Dazu wird in einem Eingabefeld des Funktionsmenüs die gewünschte Fragenummer eingegeben. Anschließend liest ProTest alle Fragenummern schrittweise aus. Entspricht die ausgelesene Fragenummer nicht der getätigten Eingabe, werden sie automatisch mit dem *verweigert*-Button übersprungen. Fragenummern ohne *verweigert*-Button können übersprungen werden, indem Werte in der Library hinterlegt werden, die beim Erscheinen der Fragenummer automatisch als Antwort eingegeben werden. Des Weiteren besteht die Zusatz-Option das [**X-Prüfmodul zu überspringen**](https://github.com/dietzste/ProTest/wiki/fn-Suche#3-erweiterte-optionen-f4-men%C3%BC).
 
<a name="Erweiterte-Funktionen" />

#### 2.3 Erweiterte Funktionalitäten

ProTest speichert abgerufene Preload-Informationen für jede LFD automatisch ab. Somit kann die testende Person zu jeder Zeit nachvollziehen, welche LFD bereits getestet wurde und welche Informationen zu dieser LFD vorliegen.  Darüber hinaus bietet ProTest die Zusatz-Option, einen Testablaufs automatisch in einer [**History**](https://github.com/dietzste/ProTest/wiki/Allgemeine-Hinweise-Benutzung#History) (txt-Datei) zu dokumentieren. Dadurch kann eine testende Person genau nachvollziehen, welche Eingaben bei welcher Fragenummer in der aktuellen oder in früheren Testungen getätigt wurden.

Testende Personen, die auf bestimmte LFDs angewiesen sind, weil sie zum Beispiel Befragte mit einer speziellen Kombination von Preload-Informationen testen wollen, können außerdem auf den [**LFD-Finder**](https://github.com/dietzste/ProTest/wiki/LFD-Suche) zurückgreifen. Nach der Definition von gewünschten Preload-Werten, sucht der LFD-Finder automatisch nach passenden LFDs. 

Mithilfe des [**Preload-Readers**](https://github.com/dietzste/ProTest/wiki/Preload-Reader) wird das Abrufen von Preload-Informationen zusätzlich vereinfacht, indem Suchanfragen von Preload-Variablen automatisch gespeichert werden. 

<a name="Fazit-mit-ProTest" />

#### 2.4 Fazit

Mit der Verwendung von ProTest bei Programmiertestungen können monotone Tätigkeiten mithilfe von automatisierten Eingaben umgangen werden. Einmal festgelegte Eingaben zu Fragen bleiben für alle weiteren Testungen erhalten. ProTest bietet weiterhin verschiedene Zusatzoptionen (LFD-Finder, Erstellen einer History, Preload-Reader) die flexibel einsetzbar sind. All diese Eigenschaften von Protest führen zu einer hohen Zeitersparnis der testenden Personen.