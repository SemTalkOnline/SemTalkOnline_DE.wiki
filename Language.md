# Sprachoptionen

SemTalkOnline unterstützt zwei Arten der Spracheinstellungen.
* GUI Sprache: Die Sprache der Benutzeroberfläche

Diese steht momentan in Deutsch, Englisch, Französisch, Russisch, Japanisch und Chinesisch zur Verfügung. Wird diese Einstellung umgestellt wechseln alle Oberflächenelemente in die gewählte Sprache.
Um die GUI Sprache zu wechseln Einstellungen (Zahnrad rechts oben) --> Sprach Tab --> GUI Sprache Auswahlbox

_Wichtig: Vor Änderungen im Einstellungsmenü ist es wichtig das geöffnete Modell zu speichern, um Datenverlust zu vermeiden._

![SpracheOptionen](https://user-images.githubusercontent.com/105418212/196147742-1293c23d-9a30-4777-9520-e894a42e5ffd.PNG)

* Modellsprache: Die Sprache der Modellinhalte

SemTalk Modelle unterstützen Mehrsprachigkeit bei der Modellierung. Die Sprache, welche in der oberen rechte Ecke sichtbar ist, ist die Sprache, in der momentan modelliert wird, d.h. SemTalkOnline weist alle eingegeben Benennungen der Modellelemente automatisch der eingestellten Sprache zu. Es ist daher empfehlenswert ein Auge darauf zu haben wie die Modellsprache gesetzt ist damit passend zur Spracheinstellung modelliert wird. 

Wird die Modellsprache geändert, stellt SemTalkOnline automatisch alle modellierten Elemente auf die neue Sprache um, sofern für diese Sprache Übersetzungen existieren.

![SpracheUmstellen](https://user-images.githubusercontent.com/105418212/196147903-f5229e51-ce4c-4b62-b531-ffffbc6699d4.PNG)

# Mehrsprachig modellieren

**Der erste und, für einfachste Modelle, schnellste Weg** um mehrsprachige Modelle zu entwickeln, ist es das Modell zuerst in einer Sprache zu entwickeln und dann in eine andere Sprache zu übersetzen.
kleines Beispiel: Ein BPMN Modell wird in Deutsch erstellt
![SpracheDeutsch](https://user-images.githubusercontent.com/105418212/196165022-8aae57da-da2d-453d-bfae-b0a8b7f9b25e.PNG)

Anschließend wird die Modellsprache auf Englisch umgestellt. Die BPMN Aufgaben können danach so benannt werden wie sie in Englisch heißen sollen.

![SpracheEnglisch](https://user-images.githubusercontent.com/105418212/196165805-f14501c9-188d-46bf-bed4-19b31d340d1e.PNG)

SemTalkOnline hat nun für die Modellierungsobjekte beide Übersetzungen angelegt und kann je nach ausgewählter Sprache immer automatisch die passende Übersetzung anzeigen.

Die **zweite Möglichkeit** Mehrsprachigkeit zu verwalten ist das Übersetzen Tool. Es ermöglicht alle angelegten Übersetzungen für jedes Modellelement einzusehen, neue anzulegen und auch Vokabular-basiert zu übersetzen. Eine detaillierte Beschreibung des Tools ist auf der entsprechenden [Wiki Seite: Übersetzen](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Übersetzen) zu finden.

# Objektbasiert mehrsprachig modellieren

Sollen große Modelle oder auch mehrere Modelle mehrsprachig angelegt werden, bietet es sich an die Vokabular und Repository Funktionalitäten zu nutzen. Schauen Sie dazu in die entsprechenden Seiten dieses Tutorial Wikis.
