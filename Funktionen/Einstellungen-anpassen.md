In der ini-Datei [BasicSettings.ini](https://github.com/dietzste/ProTest/blob/master/Protest_v2.0/Config/BasicSettings.ini) lassen sich einige ProTest-Einstellungen anpassen. Einstellungsänderungen erfordern ein Neustart des Programms (Tastenkürzel: Shift + F5). 

#### Abschnitt ChangeableSettings

| Einstellung       | Default     | Funktion |
|:------------------|:-----------:|:----------|
| SleepAfterEnter   |  180        | Zeit in ms, die nach der Eingabe eines Wertes gewartet wird (= Geschwindigkeit der Eingaben), Auswirkung auf Prozesse [Eingangsfragen überspringen](https://github.com/dietzste/ProTest/wiki/Eingangsfragen-%C3%BCberspringen) + [zu einer Fragenummer springen](https://github.com/dietzste/ProTest/wiki/Zu-einer-Fragenummer-springen) |
| TimeOutMsgLFDMatch  | 10000 |  Dauer der LFD-Match-Messagebox in ms |
| TimeOutMsgSkippedIntro | 10000| Dauer der MessageBox "Eingangsfragen übersprungen!" in ms | 

***

#### Abschnitt OCR

| Einstellung       | Default     | Funktion |
|:------------------|:-----------:|:----------|
| AllowAlphas       |  1          | Anzahl an Buchstaben die bei der Texterkennung zugelassen werden, alle nachfolgenden Zeichen werden entfernt|
| RemoveLastAlpha   | true        | Autokorrektur. Ist das letzte erkannte Zeichen der Fragenummer ein Buchstabe und werden für diese Fragenummer keine Eintragungen in der Fragenbibliothek gefunden: Zulassen, dass nach Eintragungen ohne den letzten Buchstaben gesucht wird (`20402e` -> `20402` , d.h. wenn kein Ergebnis für `20402e` wird auch nach `20402` gesucht) |
| ReplaceLast6witha | true       | Autokorrektur. Ist die letzte erkannte Zahl der fn eine sechs und werden für diese fn keine Eintragungen in der Fragenbibliothek gefunden: Zulassen, dass die sechs mit einem a getauscht wird und nach Eintragungen für diese fn gesucht wird (`204026` -> `20402a` , d.h. wenn kein Ergebnis für `204026` wird auch nach `20402a` gesucht)| 
| RawOCRTestOutput  | false       | beim Testen der Texterkennung wird das Ergebnis ohne Korrekturen ausgegeben |

***

#### Abschnitt AdvancedSettings

| Einstellung        | Default | Funktion |
|:-------------------|:-------:|:----------|
| StartAsAdmin       |  false  | startet ProTest mit erweiterten Rechten |
| VerboseHistory     |  false  | erzeugt ein sehr detaillierte Logbuch zur Fehlerdiagnose  |
| SkipIfPreloadZero  | true    | drückt verweigert-Button, wenn ein Preload-Wert des Geburtstages Null ist |
| MaxLengthfnValue   | 50      | Maximallänge eines Eingabewertes in der Fragenbibliothek |
| DefaultSleep       |  350    | Zeit (in ms), die nach einigen Eingaben (z.B. LFD-Eingabe, Eingabe mehrerer Preload-Werte) gewartet wird  |
| LFDLimit           | 8       | (teilweise) erforderliche LFD-Stellenanzahl  | 
| fnLimit            | 8       | maximal zulässige Stellen einer fn (F2-Menü/F4-Menü) | 
| TimeOutRemoteTest  | 3500    | RemoteFeedback-Test gilt als fehlgeschlagen, falls nach dieser Zeit (in ms), keine Rückmeldung vom RemoteClient erfolgt |
| RemoteBuffer       | 1250    | eingebaute Wartezeit (in ms) zur Synchronisation der lokalen sowie Remote-Zwischenablage |
| WaitForXModulSec   | 10      | zugelassene Ladezeit (in sek) des ersten XPrüfmodul-Fensters nach dem Drücken von Enter (bei längerer Ladezeit ggf. erhöhen) |
| MaxSkips           | 5       | Maximal erlaubte Anzahl, die der verweigert-Button gedrückt wird (beim Springen zu einer Fragenummer) |
| IgnoreLFDConflict  | false   | Warnung anzeigen, falls unterschiedliche LFD-Typen (z.B. 911.. und 711..) im gleichen Tempfile gespeichert werden |
| ToolTipDisplayTime | 10000   | Anzeigedauer der Infofenster (in ms) im F3- und F8-Menü |