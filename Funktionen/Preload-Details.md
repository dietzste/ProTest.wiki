[Funktionen](https://github.com/dietzste/ProTest/wiki/Funktionen) > [Preload-Werte abrufen](https://github.com/dietzste/ProTest/wiki/Preload-Werte-abrufen) oder [Nach einer passenden LFD suchen](https://github.com/dietzste/ProTest/wiki/Nach-einer-passenden-LFD-suchen)  > Preload Details

**Überblick:**
1. [Preload-Ausprägungen hinterlegen](#DetailsHinterlegen)
1. [Eigene Bezeichnungen für Preload-Variablen festlegen](#Converter)

***

<a name="DetailsHinterlegen" />

## 1. Preload-Ausprägungen hinterlegen

Im ProTest-Ordner im Ordner *Config* befindet sich die Datei [PreloadDetails.ini](https://github.com/dietzste/ProTest/blob/master/Protest_v2.0/Config/PreloadDetails.ini). In dieser Datei können Ausprägungen für Preloads hinterlegt werden. Dies ist für das F3- und das F8-Menü relevant, aber nicht notwendig. Die Eintragungen orientieren sich an den Programmiervorlagen. Beispielhaft sind hier die Eintragungen für den Preload **sexPRE** und **migPRE** dargestellt.

* **YouTube-Link:** [Link](https://youtu.be/oMxLoMBYNvU)

[[gifs/F8_Preload_Details.gif]]

#### sexPRE 
* in der Datei PreloadDetails.ini sind die Werte in dieser Form hinterlegt:

[[Images/BeispielPreloadDetailsINI_sexPRE.png]]

* als Vorlage diente diese [Programmiervorlage](Images/BeispielPreloadDetails_sexPRE.png)

#### migPRE 
* in der Datei PreloadDetails.ini sind die Werte in dieser Form hinterlegt:

[[Images/BeispielPreloadDetailsINI_migPRE.png]]

* als Vorlage diente diese [Programmiervorlage](Images/BeispielPreloadDetails_migPRE.png)

## 2. Eigene Bezeichnungen für Preload-Variablen festlegen

**Anwendungsbeispiel**: Um korrekte Filterführungen der Programmiervorlagen in der Erhebung zu testen, müssen mitunter einige Preload-Ausprägungen abgerufen werden. In vielen **Programmiervorlagen** werden anstatt der `Preload-Variablen`, z.B. `P41598PRE`, jedoch **Fragenamen**, z.B. **2101P1**, verwendet. Das bedeutet, dass für den Fragenamen **2101P1** zunächst die passende Preload-Variable `P41598PRE` herausgesucht werden muss. Um diesen Mehraufwand für zukünftige Programmiertestungen zu reduzieren, können in ProTest Paare von Preload-Variablen und Fragenamen hinterlegt werden. Somit wird das Abrufen von Fragenamen indirekt möglich. 

#### Eintragungen hinterlegen
1. im Ordner *Config* die Datei [PreloadDetails.ini](https://github.com/dietzste/ProTest/blob/master/Protest_v2.0/Config/PreloadDetails.ini) öffnen
1. unter dem Abschnitt [Converter] ein gwünschtes Paar von Preload-Variablen und Fragenamen hinterlegen. Bisher sind folgende Eintragungen vorhanden: <br> <br> [[Images/F8_Converter.png]] <br>

**Beispiel:** Eintragung `2101P1 = P41598PRE`. Bei der Eingabe von **2101P1** im F3-Menü/F8-Menü wird der Fragename automatisch in die Preload-Variable `P41598PRE` konvertiert und der Preload-Wert für `P41598PRE` wird abgerufen.

Im Prinzip kann auf diese Weise auch eine eigene Bezeichnung (ein sogenannter *Alias*) für einen Preload-Namen vergeben werden. **Beispiel**: Wird in der Datei die Eintragung `Geschlecht = sexPRE` hinterlegt, wird die Eingabe **Geschlecht** in die Preload-Variable `sexPRE` übersetzt der Preload für `sexPre` abgerufen.