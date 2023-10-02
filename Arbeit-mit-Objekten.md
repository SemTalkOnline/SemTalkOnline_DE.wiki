SemTalk Online setzt auf ein objektorientiertes Modellierungskonzept, d.h. viele der Modellelemente werden als Objekt angelegt und können an verschiedensten Stellen mehrfach verwendet, aber auch zentral bearbeitet werden.
Das hat viele Vorteile. Denn alle Eigenschaften, die ein Objekt erhält, sind bei allen verwendeten Instanzen des Objektes zu finden. Dies können Kommentare sein, Attribute oder Übersetzungen. Auch lässt es sich durch das objektorientierte Konzept verhindern, dass gleiche Dinge mit unterschiedlichen Namen modelliert werden, da alle Modellierer auf bereits existierende Objekte zurückgreifen können. 

Zu diesen objekt-basierten Elementen gehören u.a.:

* Rollen/Prozessteilnehmer (BPMN)
* Systeme/Datenspeicher (BPMN)
* Datenobjekte (BPMN)
* Organisationseinheiten
* Service (EPK)
* Sachmittel (EPK)
* Klasse (EPK)
* Fachbegriffe (EPK)

Beim Umgang mit Objekten gilt es einiges zu beachten:

# Objekte benennen/umbenennen

Beispielhaft wird das Thema Objektbenennung mit einem BPMN System nachfolgend genauer erklärt.

Ein System wird auf das Zeichenblatt gezogen. Es ist daraufhin möglich, einen Doppelklick auf das System zu machen und diesem einen Namen zu geben, z.B. Datenbank1.

![objekt1](https://user-images.githubusercontent.com/85345351/198288458-0eaff2e7-e10c-4895-8588-667d84b9479a.PNG)
SemTalk Online benennt nicht nur das Systemshape in "Datenbank1", sondern legt auch im Hintergrund ein System-Objekt namens "Datenbank1" an, welches an anderer Stelle in der Modelldatei wiederverwendet werden kann.

Um das Objekt erneut verwenden zu können, wird ein weiteres Systemshape auf das Zeichenblatt geschoben. Nun gibt es zwei Möglichkeiten, "Datenbank1" erneut zu verwenden. 
1. Das neue Shape wird ebenfalls über die Doppelklick-Methode benannt. Semtalk erkennt automatisch, dass "Datenbank1" bereits existiert, und nutzt das bestehende Objekt auch für das neue Shape.
2. _(Empfohlen)_ Der Auswahldialog wird verwendet. Dafür wird rechts auf das Systemshape geklickt, um im Kontextmenü "Auswählen" zu verwenden. Es öffnet sich ein Dialog, welcher alle bereits existierenden System-Objekte enthält. Der Benutzer kann durch diese Objekte scrollen und durch Anklicken das benötigte Objekt aussuchen, oder in der Eingabebox einen Namen eingeben. Existiert dieser noch nicht, wird er als Objekt neu angelegt. Falls er schon vorhanden ist, wie beim Beispiel "Datenbank1", macht SemTalk Online automatisch Vorschläge, die zur Eingabe passen. Der Benutzer kann also "Datenbank" eingeben und bekommt "Datenbank1" vorgeschlagen. Mit der Enter-Taste lässt sich der Vorschlag übernehmen, so dass das Systemshape nun ebenfalls den Namen "Datenbank1" besitzt.

Der Auswahldialog existiert für alle Modellelemente in SemTalk, die objektbasiert verwendet werden können, so also auch für alle weiter oben genannten Elemente. 

![objekt2](https://user-images.githubusercontent.com/85345351/198292906-d2755190-a354-4677-a186-dca9badf957c.PNG)

Es gibt nun zweimal die Datenbank1 auf dem Zeichenblatt. Wenn sich herausstellt, dass die Benennung nicht korrekt ist, weil es sich bei der verwendeten Datenbank eigentlich um Datenbank3 handelt, vlt. weil die IT Abteilung die Datenbank umbenannt hat, lassen sich beide Shapes in einem Schritt umbenennen. Dafür muss ein Shape rechts angeklickt und aus dem Kontextmenü "Eigenschaften" geöffnet werden. Dort kann der Name abgeändert werden. Dieser wird dann für beide Instanzen des Objektes "Datenbank1" übernommen, so dass das Objekt "Datenbank1" nun "Datenbank3" heißt.

![Objekt3](https://user-images.githubusercontent.com/85345351/198295130-ca3caa98-cc67-43ad-98be-93bda1b46455.PNG)

# Objekte löschen

Beim Löschen von Objekten muss zwischen zwei Varianten unterschieden werden.

1. **Löschen des Shapes**
Soll nur das Datenbank Shape vom Zeichenblatt entfernt werden, lässt sich das durch Selektieren das Shapes und Klicken der "Entf"-Taste oder durch Rechtsklick --> "Löschen" erledigen. Dies hat keine Auswirkungen auf andere Shapes, die mit dem selben Objekt angelegt wurden. Das Objekt existiert weiterhin in der Modelldatei und kann an anderer Stelle erneut verwendet werden.
2. **Löschen des Objektes**
Wenn das Objekt aus der Modelldatei entfernt werden soll, kann ein Shape, welches das Objekt verwendet, selektiert und dann im Menüpunkt "Objekt" --> Löschen gewählt werden. Das Objekt wird nun aus der Modelldatei entfernt. Hierbei ist Vorsicht geboten, da damit natürlich auch alle Shapes vom Zeichenblatt verschwinden, die das Objekt verwenden.

![Objekt6](https://user-images.githubusercontent.com/85345351/198297607-039765d6-d3ac-4742-a55a-70a507012d91.PNG)

Gibt es Objekte, die nicht auf einem Zeichenblatt zu finden sind, kann der Menüpunkt "Explorer" --> "Objekte" genutzt werden. Dieser ist jedoch nur für Benutzer mit Administrationsrolle zugänglich. Dort lassen sich alle Objekte des Modells mittels einer Baumstruktur einsehen. Systeme sind beispielsweise unter Teilnehmer zu finden. Wird "Teilnehmer"-->"Systeme" aufgeklappt, werden alle System-Objekte angezeigt und können über das 3-Punkte Menü gelöscht werden.

![Objekt7](https://user-images.githubusercontent.com/85345351/198297855-6de1273a-6f83-4b85-ab34-3a9b7bb9a77f.PNG)

