[Einleitung](https://github.com/dietzste/ProTest/wiki/Einleitung) > Was ist eine Programmiertestung

**Überblick:**
1. [Welche Vorteile bietet ProTest?](#Vorteile-ProTest)
   * [1.1 Überspringen von Eingangsfragen](#Skipping-Eingangsfragen) 
   * [1.2 Testen eines gewünschten Moduls](#Modul-testen-mit-ProTest)
   * [1.3 Erweiterte Funktionalitäten](#Erweiterte-Funktionen)
1. [Fazit](#Fazit-mit-ProTest)

***

<a name="Vorteile-ProTest" />

## 1. Welche Vorteile bietet ProTest?

Nachdem unter [Was ist eine Programmiertestung?](https://github.com/dietzste/ProTest/wiki/Was-ist-eine-Programmiertestung) der Ablauf einer typischen Programmiertestung skizziert wurden, sollen nun die Vorteile die ProTest bietet, aufgezeigt werden.

<a name="Skipping-Eingangsfragen" />

### 1.1 Überspringen von Eingangsfragen 

Mithilfe von ProTest lassen sich für alle Eingangsfragen **automatisierte Eingaben** tätigen. ProTest bietet dafür ein Funktionsmenü an, das einmalig je Studie konfiguriert werden muss. Neben der anfängliche Eingabe des Datums und die Auswahl einer LFD liest Protest mithilfe einer Texterkennungs-Software die aktuellen Fragenummer in einem Testfenster aus und gleicht diese mit Eintragungen einer integrierten **Fragenbibliothek** ab. Ist eine Fragenummer mit einem Eingabewert hinterlegt, wird der Wert für die ausgelesene Fragenummer automatisch eingegeben. Eintragungen können auch so vorgenommen werden, dass ProTest automatisiert Preload-Informationen (z.B. das Geburtsdatum) abruft und eingibt. In der aktuellen **Fragenbibliothek** sind bereits für viele Studien Eingaben für Fragenummern vordefiniert. Die Fragebibliothek wird ständig aktualisiert, wobei auch selbst Eingaben für Fragenummern definiert werden können. 

<a name="Modul-testen-mit-ProTest" />

### 1.2 Testen eines gewünschten Moduls

ProTest ermöglicht es Programmiertester*innen, zu einer gewünschte Fragenummer im Instrument zu gelangen. Dazu liest ProTest schrittweise Fragenummern per Texterkennung aus. Entspricht die ausgelesene Fragenummer nicht der vorher definierten Angabe, wird die Fragenummer automatisch mit dem *verweigert*-Button übersprungen. Fragenummern ohne *verweigert*-Button können übersprungen werden, indem Eingabewerte in der Fragenbibliothek hinterlegt werden, welche beim Erscheinen der Fragenummer automatisch als Antwort eingegeben werden. Des Weiteren besteht die Zusatz-Option das **X-Modul zu überspringen**.
 
<a name="Erweiterte-Funktionen" />

### 1.3 Erweiterte Funktionalitäten

ProTest speichert abgerufene Preload-Informationen für jede LFD automatisch ab. Dies beschleunigt die Eingaben bei wiederholten Programmiertestungen. Alle Eingaben die über ProTest erfolgen werden außerdem in einer Art **Logbuch** gespeichert. Dadurch können Tester*innen genau nachvollziehen, welche Eingaben bei welcher Fragenummer in der aktuellen oder in einer früheren Programmiertestung getätigt wurden.

Programmiertester*innen, die auf bestimmte LFDs angewiesen sind, weil sie zum Beispiel Befragte mit einer speziellen Kombination von Preload-Ausprägungen testen wollen, können außerdem **nach einer passenden LFD suchen**.

ProTest erleichtert zusätzlich das **Abrufen und Updaten von Preload-Werten** während der Programmiertestung.

Durch einfach durchzuführende Updates kann die integrierte Fragenbibliothek ohne Aufwand aktualisiert werden.
 
<a name="Fazit-mit-ProTest" />

## 2. Fazit

Mit der Verwendung von ProTest bei Programmiertestungen können monotone Tätigkeiten mithilfe von automatisierten Eingaben umgangen werden. Einmal festgelegte Eingaben von Fragenummern bleiben in der **Fragenbibliothek** gespeichert und sind somit auch für alle weiteren Programmiertestungen verfügbar. Durch **einfach durchzuführende Updates** wird die Fragenbibliothek außerdem stetig erweitert. ProTest bietet weiterhin verschiedene Zusatzfunktionen, die zum Beispiel das **Abrufen von Preload-Werten** erleichtert oder zur **Suche nach passenden LFDs** befähigt. Protest kann damit zu einer hohen Zeitersparnis bei Programmiertestungen beitragen und ihre Durchführung erleichtern.