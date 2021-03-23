[Funktionen](https://github.com/dietzste/ProTest/wiki/Funktionen) > Eingangsfragen überspringen

**Überblick:**

1. [Erklärung der Funktion ](#Function_Explained)
1. [Eingangsfragen überspringen](#Vorgehen)
1. [Beispiel](#Beispiel)

***

<a name="Function_Explained" />

## 1. Erklärung der Funktion 
* sind Eingaben für das aktuelle Projekt hinterlegt, kann Protest Eingangsfragen automatisch überspringen, dies gilt für
  * Eingangsfragen ohne Fragenummern
  * der Eingabe einer LFD
  * Eingangsfragen mit Fragenummern (definierte Eingaben werden eingegeben) 

<a name="Vorgehen" />

## 2. Eingangsfragen überspringen
1. `F2`-Taste drücken: öffnet F2-Menü
1. Aktionsmodus *Eingangsfragen überspringen* auswählen <br> <br> [[Images/F2_Menu_Eingangsfragen2.png]] <br>
1. Sollen für Eingangsfragen mit Fragenummern die definierten Eingaben getätigt werden?
   * **ja:** im Bereich *Eingangsfragen mit Fragenummern* ein Haken bei `überspringe definierte Fragenummern` setzen
   * **nein:** im Bereich *Eingangsfragen mit Fragenummern* Haken bei `überspringe definierte Fragenummern` entfernen
1. auf den Button `Start` drücken
   * ProTest führt hinterlegte Eingaben im Bereich *Eingangsfragen ohne Fragenummern* durch
   * ProTest führt die definierte Aktion im Bereich *LFD-Eingabe* durch
   * ProTest führt die definierte Aktion im Bereich *Eingangsfragen mit Fragenummern* durch. Liest ProTest eine Fragenummer aus, die nicht definiert ist, gelten die Eingangsfragen als übersprungen

<a name="Beispiel" />

## 3. Beispiel
* **YouTube-Link:** [Link](https://youtu.be/iDnEh10Vrec)
* Erklärung: Eingangsfragen für die **B161** werden übersprungen

[[gifs/Eingangsfragen_B161.gif]]
