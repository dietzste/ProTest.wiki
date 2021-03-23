[Einleitung](https://github.com/dietzste/ProTest/wiki/Einleitung) > Was ist eine Programmiertestung

**Überblick:**
* [1. Ablauf einer Programmiertestung](#Ablauf-Programmiertestung)
  * [1.1 Durchlaufen der Eingangsfragen](#Durchlaufen-der-Eingangsfragen) 
  * [1.2 Testen des gewünschten Moduls](#Modul-testen-ohne-ProTest)
* [2. Zwischenfazit](#Zwischenfazit-ohneProTest)

***

<a name="Ablauf-Programmiertestung" />

## 1. Ablauf einer Programmiertestung

Im Folgenden wird der Ablauf einer typischen Programmiertestung beschrieben und aufgezeigt, welche Probleme ohne technische Unterstützung auftreten können.

CATI- und CAPI-Erhebungen werden vor dem Feldeinsatz von NEPS-Mitarbeitenden im Rahmen von Programmiertestungen auf fehlerfreies Funktionieren geprüft. Um ein gewünschtes Modul in einer Erhebung zu testen, müssen Testerinnen zunächst:
1. Eingangsfragen beantworten, d.h. soziodemografische Informationen eingeben und weitere Angaben tätigen sowie
1. Eine unterschiedliche Anzahl an Fragen durchlaufen, um an den Anfang des zu testenden Moduls zu gelangen.

<a name="#Durchlaufen-der-Eingangsfragen" />

### 1.1 Durchlaufen der Eingangsfragen

In der Regel beginnen die Eingangsfragen mit einer Bestätigung zum Starten der Testung sowie mit der Eingabe des aktuellen Datums. Bei vielen Programmiertestungen handelt es sich um eine erneute Befragung einer Person, welche über eine Personen ID – einer sogenannten **LFD** – identifiziert wird. Nach Auswahl einer LFD werden Informationen aus vorherigen Interviews (sogenannte **Preloads**) geladen. Es folgen verschiedene Zustimmungen zum Fortfahren des Interviews. Im Zuge von Datenschutzerklärungen müssen Tester*innen weiterhin das Geschlecht und das Geburtsdatum des Zielkindes bzw. der befragten Person eingeben, wobei die getätigten Eingaben mit den Preloads abgeglichen werden. Je nach Instrument folgen Bestätigungen über Zuständigkeiten für das Zielkind (z.B. Erziehungsberechtigung) sowie Angaben zum Verhältnis des Zielkindes. Teilweise müssen auch Angaben zur Einschulung, Klassenstufe und zum Geburtsland getätigt werden. Dazu kommen interne Angaben, die die im Feld testende Person tätigt, wie zum Beispiel Anweisungen zum Mitschneiden des Interviews. 

Bei Eingaben, die mit hinterlegten Preload-Informationen abgeglichen werden (z.B. Geschlecht, Geburtsdatum), ergeben sich für Tester*innen zwei Handlungsoptionen, die beide mit einem zeitlichen Mehraufwand verbunden sind:
* **Option A**: Über die bereitgestellte Menüoberfläche die gewünschten Preload-Variablen finden, die Informationen in einer geeigneten Weise zwischenspeichern und diese anschließend während des Interviews bei den entsprechenden Fragen eingeben.
* **Option B**: Zufällige Informationen als Antworten eingeben (z.B. 01.01.2000 als Geburtsdatum) und die sich anschließenden Nachfragen über die Richtigkeit der (falschen) Angaben bestätigen. Bei dieser Option kann es später zu weiteren Nachfragen, der falschen Darstellung von Informationen (z.B. leerer Name) und zu einer Verlängerung des Interviews kommen.

Bei allen anderen Eingangsfragen, die nicht mit hinterlegten Preload-Informationen verglichen werden (z.B. Angaben zur Erziehungsberechtigung), ist ein Überspringen der Fragen durch den *verweigert*-Button nicht möglich, da ein Abbruch des Interviews wahrscheinlich ist. 

Tester*innen müssen alle Eingangsfragen deshalb bei jeder Testung genau verfolgen, um die passenden Eingaben zu tätigen. Im Durchschnitt sind dies ca. 16 Eingangsfragen. 

<a name="Modul-testen-ohne-ProTest" />

### 1.2 Testen des gewünschten Moduls

Nach dem Durchlaufen der Eingangsfragen müssen Tester*innen an die „richtige“ Stelle im Instrument gelangen, um das gewünschte Modul zu testen. Dazu muss eine unterschiedliche Anzahl an Fragen beantwortet werden. Für Module, die sich am Ende des Interviews befinden, können das bis zu 100 Fragen sein. 

Programmiertester*innen haben die Möglichkeit, einen Großteil dieser Fragen mit dem *verweigert*-Button zu überspringen. Einige Module oder Fragen werden jedoch nur angesteuert, wenn bei anderen, zuvor gestellten Fragen die „richtige“ Eingabe getätigt wurde. Das bedeutet, dass ein unachtsames Durchklicken mithilfe des *verweigert*-Buttons nicht immer zielführend ist. Des Weiteren befindet sich der *verweigert*-Button nicht immer an der gleichen Stelle, sodass beim unachtsamen Durchklicken andere Buttons ausgewählt werden, die das Interview verlängern oder sogar vorzeitig abbrechen. 

Einige Fragen beinhalten wiederum gar keinen *verweigert*-Button. In diesem Fall müssen Tester*innen die entsprechende Frage und die Antwortmöglichkeiten zumindest überfliegen, da eine randomisierte Eingabe dazu führen kann, dass ein zusätzliches Modul mit vielen weiteren Fragen angesteuert wird, die wiederum übersprungen werden müssen. Teilweise existieren auch speziell programmierte Menüs (z.B. das **X-Modul**), welche nur durch das Bestätigen von unterschiedlichen Dialogfenstern übersprungen werden. Ein unachtsames Durchklicken kann hier zum Neustart des Menüs und somit zu einer weiteren Verlängerung der Testzeit führen.

[[Images/InfasXModul.png]]

<a name="Zwischenfazit-ohneProTest" />

## 2. Zwischenfazit
Bis Programmiertester*innen ihre eigentliche Aufgabe, d.h. das Testen des gewünschten Moduls, wahrnehmen können, müssen viele monotone Schritte durchlaufen werden (z.B. 80-mal den *verweigert*-Button drücken). Gleichzeitig erfordert diese Tätigkeit Aufmerksamkeit, um die Testung nicht unnötig durch das Klicken auf einen "falschen" Button oder durch eine "falsche" Eingabe zu verlängern. 

## Wie hilft ProTest bei Programmiertestungen?
Siehe Kapitel [Wie hilft ProTest bei Programmiertestungen?](https://github.com/dietzste/ProTest/wiki/Wie-hilft-Protest-bei-einer-Programmiertestung)