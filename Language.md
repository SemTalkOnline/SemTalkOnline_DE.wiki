# Sprachoptionen

SemTalkOnline unterstützt zwei Arten der Spracheinstellungen.
* GUI Sprache: Der Sprache der Benutzeroberfläche
Diese steht momentan in Deutsch, Englisch, Französisch, Russisch, Japanisch und Chinesisch zur Verfügung. Wird diese Einstellung umgestellt wechseln alle Oberflächenelemente in die gewählte Sprache.
Um die GUI Sprache zu wechseln Einstellungen (Zahnrad rechts oben) --> Sprach Tab --> GUI Sprache Auswahlbox
_Wichtig: Vor Änderungen im Einstellungsmenü ist es wichtig das geöffnete Modell zu speichern, um Datenverlust zu vermeiden._

![SpracheOptionen](https://user-images.githubusercontent.com/105418212/196147742-1293c23d-9a30-4777-9520-e894a42e5ffd.PNG)

* Modellsprache: Die Sprache der Modellinhalte
SemTalk Modelle unterstützen Mehrsprachigkeit bei der Modellierung. Die Sprache, welche in der oberen rechte Ecke sichtbar ist, ist die Sprache, in der momentan modelliert wird, d.h. SemTalkOnline weist alle eingegeben Benennungen der Modellelemente automatisch der eingestellten Sprache zu. Es ist daher empfehlenswert ein Auge darauf zu haben wie die Modellsprache gesetzt ist damit passend zur Spracheinstellung modelliert wird. 

Wird die Modellsprache geändert, stellt SemTalkOnline automatisch alle modellierten Elemente auf die neue Sprache um, sofern für diese Sprache Übersetzungen existieren.

![SpracheUmstellen](https://user-images.githubusercontent.com/105418212/196147903-f5229e51-ce4c-4b62-b531-ffffbc6699d4.PNG)

# Mehrsprachig modellieren

Object Names are always automatically mapped to the currently selected Language setting. If you change Languages, new Objects are mapped to the currently selected Language and existing Object Names will retain the last Name given in the previously selected Language. When you change the Task Name to the Name used in the currently selected Language, the Name will be mapped to the currently selected Language. When you reselect the first language from the Language pull-down menu, the Name will change back to the name that was assigned when the object was named in the that Language setting.

If you use the Vocabulary naming functionality, it is necessary to create multiple models, each with its own unique language-specific Repository. A higher level model can be created that contains links to each of the language-specific models.


**NOTE**: This mapping does also occur if naming was done using Vocabulary naming, but noun and verb are translated separately.