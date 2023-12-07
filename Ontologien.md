# Einführung
SemTalkOnline erlaubt es dem Anwender, Wissensmodelle in Form von Ontologien zu erstellen. Dazu muß der Anwender bei der Neuanlage eines Modells die Ontologie-Vorlage auswählen. Ontologien können einerseits für sich alleinstehend modelliert werden, oder aber mit bestehenden Geschäftsprozessmodellen verknüpft werden. Auf diese Möglichkeiten wird auch weiter unten im Abschnitt "Neuanlage von Ontologien" eingegangen.
## Darstellung
Zunächst unterscheidet SemTalkOnline zwei Darstellungsarten bezüglich Klassen in Ontologien (vgl. nachstehende Abbildung). Hier sind Klassen als
weiße Ellipsen dargestellt, während Instanzen durch graue Ellipsen dargestellt werden. 

![Ontologie_Beispiel](https://github.com/SemTalkOnline/SemTalkOnline_DE/assets/122447826/9b7368ef-4679-4cb0-a88e-e5e46fe739fa)

Klassen in Ontologien können aber auch in Anlehnung an den UML-Standard als Rechtecke dargestellt werden, wobei dann auch die Möglichkeit besteht, außer dem Klassennamen auch die zugehörigen Methodennamen zu sehen.

![Ontologie_Beispiel_UMLlike](https://github.com/SemTalkOnline/SemTalkOnline_DE/assets/122447826/3e8a4774-2f24-4ac6-b787-05a577f497c8)

Um diese Darstellungsform (UML-Notation) zu erhalten, muß in den allgemeinen Optionen das Häkchen bei "UML Klasen Shape in Ontologien" gesetzt sein.

![Toggle_ClassShape_ontologien](https://github.com/SemTalkOnline/SemTalkOnline_DE/assets/122447826/4ade17c7-331b-4184-b2aa-6ee7d50ec306)

**Hinweis:** Die Standardfarbgebung kann jederzeit durch den Anwender geändert werden.

# Neuanlage von Ontologien
## Ontologiemodell neu erstellen
Zum Erstellen eines neuen Ontologiemodells wählt man zunächst die Funktion "Datei -> Neu" aus dem Hauptmenü aus

![Ontologie_Neuanlage](https://github.com/SemTalkOnline/SemTalkOnline_DE/assets/122447826/bb3f7bb0-f146-479c-9321-5d37b3f4727c)

In dem dann erscheinenden Dialog muß die Vorlage "Ontology" ausgewählt und mit "OK" bestätigt werden.

![Ontologie_Neuanlage2](https://github.com/SemTalkOnline/SemTalkOnline_DE/assets/122447826/4ad78ffe-4941-4ec0-b26f-e54e4df9f800)

SemTalkOnline stellt dann dem Anwender die passende Schablone mit Shapes zur Verfügung, um Ontologien zu modellieren (vgl. Arbeiten mit Ontologien).
Zu beachten ist noch, daß in einem Ontologiemodell als weitere Diagramme/Zeichenblätter nur Ontologien erstellt werden können. Anders ist das bei Geschäftsprozessmodellen. In diesen können auch Ontologien als weitere Diagramme neben Geschäftsprozessen aufgenommen werden.
## Ontologiemodell in Zusammenhang mit Geschäftsprozessmodellen neu erstellen
Um weiteres Wissen zu einem Geschäftsprozess integriert bereitzustellen, bietet SemTalkOnline dem Anwender die Möglichkeit, zu einem bestehenden Geschäftsprozesmodell in einem weiteren Diagramm bzw. auf einem neuen Zeichenblatt eine Ontologie zu erstellen. Dazu wählt man im Hauptmenü die Funktion
"Diagramm -> Neu" aus.

![Ontologie_Neuanlage3](https://github.com/SemTalkOnline/SemTalkOnline_DE/assets/122447826/b3345041-1c55-455c-b95e-ed8f0d695aba)

Im anschließenden Dialog wählt man zunächst die Vorlage "Ontologie" aus. SemTalkOnline reagiert darauf sofort und schlägt im obersten Eingabefeld "Name" den Namen "Ontologie-1" vor. Der Anwender kann dann das Ontologie-Diagramm mit einem neuen Namen versehen, bevor der Dialog mit "OK" abgeschlossen wird.

![Ontologie_Neuanlage4](https://github.com/SemTalkOnline/SemTalkOnline_DE/assets/122447826/8f2aff51-9a76-458f-ba08-7e2e6556971d)

# Arbeiten mit Ontologien
## Schablone
Durch die Wahl einer Ontologie als Modell-Vorlage wird auch die Art der Schablone bestimmt, mit Hilfe derer SemTalkOnline dem Anwender Shapes zum Modellieren zur Verfügung stellt. 

![Schablone_Ontologien](https://github.com/SemTalkOnline/SemTalkOnline_DE/assets/122447826/97dee220-b4fa-4328-baf0-33fc7d88a42b)

Per Drag&Drop können die Shapes nun auf die Zeichenfläche bzw. in das Diagramm gezogen werden.<BR>
Als Editor sieht ein Anwender folgende Shapes
* Klasse
* Instanz
* Kommentar
* Text
* Bild

## Die QuickShapes
SemTalkOnline bietet dem Anwender darüberhinaus die Möglichkeit, direkt an bestehenden Shapes weitere Modellierungen vorzunehmen. Dazu kann der Anwender per "MouseOver" an einem existierenden Shape die so genannten "QuickShape" aufrufen


![QuickShapes_Ontologien2](https://github.com/SemTalkOnline/SemTalkOnline_DE/assets/122447826/b4cfbc7b-96e0-488e-aff8-9d6eb52f4f2d)

Aus den QuickShapes können diese Modellierelemente ausgewählt werden
* Instanz (grauer Kasten) <BR>
Damit wird eine Instanz der betreffenden Klasse erzeugt
* Oberklasse (Pfeil)<BR>
Damit wird die Beziehung der Klasse zu einer Oberklasse hergestellt
* Relation (gewinkelte Linie)<BR>
Damit wird eine Beziehung zwischen zwei Klassen hergestellt

## Ein- und Ausblenden von Attributen
SemTalkOnline ermöglicht die Anzeige der Klassenattribute in Ontologien, sofern Attribute definiert worden sind. Dazu ist es aber erforderlich,
zunächst die Darstellungsart "UML-Klassen Shape" in den Optionen einzustellen. 

![Beispielklasse_mit_Attribut](https://github.com/SemTalkOnline/SemTalkOnline_DE/assets/122447826/d9040846-3c1b-4829-8075-dc812d83b628)

Der Anwender kann dann per rechter Maustaste auf einer Klasse das Kontextmenü aufrufen, in welchem der Eintrag "Attribute" vorhanden ist. Durch Klick auf "Attribute" können dann die Attributnamen zu einer Klasse ein- bzw. wieder ausgeblendet werden.

![Beispielklasse_mit_Attribut_kontextmenu](https://github.com/SemTalkOnline/SemTalkOnline_DE/assets/122447826/c665527b-b93d-480b-8aed-4f8ef1ceee63)

## Wechsel zwischen Klassen und Instanzen
SemTalkOnline bietet die Möglichkeit, in einer Ontologie zwischen Klassen und Instanzen hin und her zu wechseln.
Startet man mit einer Klasse, so kann man im Kontextmenü die Funktion "Zur Instanz machen" aufrufen.

![Toggle_Class_Instance](https://github.com/SemTalkOnline/SemTalkOnline_DE/assets/122447826/a0ba98a4-ee55-49c9-934c-7d3191be6d00)

Als Ergebnis ist nun die Klasse in eine Instanz (graues Oval) verwandelt worden, die denselben Namen von der Klasse übernommen hat.


![toggle_Instance_Class](https://github.com/SemTalkOnline/SemTalkOnline_DE/assets/122447826/09011997-009f-4246-bf5a-c79b0f4ed10d)

Durch erneutes Aufrufen des Kontextmenüs kann man aus der Instanz wieder eine Klasse machen, in dem man die Funktion "Zur Klasse machen" aufruft.

Sollte die Klasse bereits ein oder mehrere Attribute besitzen, so werden diese Attribute beibehalten


![toggle_class_instance_attribute_kept](https://github.com/SemTalkOnline/SemTalkOnline_DE/assets/122447826/8571d54d-41d1-437f-afd6-c90a178d5db6)

## Relationen
Um eine Beziehung zwischen zwei Klassen in einer Ontologie herzustellen, nutzt man das QuickShape "gewinkelte Linie" (vgl. Abschnitt über QuickShapes,oben). Dazu aktiviert man das QuickShape "Relation" an der Klasse, von der die Relation ausgehen soll, und "zieht" den dann erscheinenden Pfeil zur Klasse, zu der die Relation gebildet werden soll. SemTalkOnline benennt dann die Relation zunächst so, wie der Default eingestellt ist
(Im Beispiel "besteht aus")

![beispiel_relationen1](https://github.com/SemTalkOnline/SemTalkOnline_DE/assets/122447826/66d6ebb6-2beb-4bd9-931b-d03ca543295a)

Ein Auto besteht also u.a. aus dem Fahrwerk, das wiederum u.a. aus Rädern besteht. Will man nun ausdrücken, daß die Räder den Kontakt zur Fahrbahnherstellen, muß die nun durch eine andere Relation (etwa "hat Kontakt mit") ausgedrückt werden. Dazu stellt man zuerst grundsätzlich eine Relation zwischen einem "Rad" und der "Fahrbahn" her, 

![beispiel_relationen2](https://github.com/SemTalkOnline/SemTalkOnline_DE/assets/122447826/f456dfa5-edea-4cf7-a312-ec32563a8fe6)

muß dann aber noch den Namen der Relation ändern. Dazu klickt man die Relation doppelt an und kann dann den Namen der Relation ändern.

![beispiel_relationen3](https://github.com/SemTalkOnline/SemTalkOnline_DE/assets/122447826/526130d4-2f4d-4104-8ab9-fa3e3d455759)

SemTalkOnline legt dabei die neue Relation im Modell ab, was der Anwender im Explorer (-> Objekte) leicht überprüfen kann (vgl. Screenshot).
Hier sieht man alle Relationen (Karteireiter "Assoziationen"), die mit der Klasse "Rad" verknüpft sind. Die weitere Relation "hat Kontakt mit" ist
gelb hervorgehoben.

![beispiel_relationen4](https://github.com/SemTalkOnline/SemTalkOnline_DE/assets/122447826/dd20d435-15dd-45f6-9e27-14da16017974)

**Hinweis:** Relationen sind gerichtet, was man an den Winkeln vor dem Relationsnamen im Karteireiter erkennen kann. In der graphischen Darstellung sind Relationen als Pfeil mit einer Richtung dargestellt.

# Verknüpfung von Ontologien mit Geschäftsprozessmodellen
## Allgemeine Bemerkungen
SemTalk Online ermöglicht es, zusätzliches Wissen über Objekte, mit denen im Rahmen von Geschäftsprozessen umgegangen wird, in Form von Ontologien abzuspeichern. Voraussetzung dafür ist allerdings, daß die Objekte in einem Geschäftsprozess vorher mit der Vokabular-Funktion in der Datenbank abgelegt wurden. Man kann das prüfen, in dem man eine Aufgabe in einem Geschäftsprozess auswählt und dann darauf die Vokabular-Funktion anwendet. Sind die Felder des dann erscheinenden Dialogs befüllt, sind Objekt (und Methode) korrekt separat in der Datenbank abgelegt worden. Sind die diesbezüglichen Felder leer, so gibt es keine entsprechenden Einträge für Objekt bzw. Methode. <BR>
Öffnet man den Objekt-Explorer, so findet man dann auch keine Einträge. <BR>
**Hinweis:** <BR>
Die Aufgabe gibt es natürlich schon, ist aber an anderer Stelle im Objekt-Explorer zu finden, nämlich wenn man den Explorer in dieser
Reihenfolge expandiert: "Flußobjekt" -> "Aktivität" -> "Aufgabe" -> <BR>
## Auswahl eines existierenden Objekts zur Referenzierung in einer Ontologie
Stellen Sie zunächst sicher, daß das aktuelle Zeichenblatt/Diagramm zu einer Ontologie gehört. Klicken Sie dann mit der rechten Maustaste irgendwo an einer freien Stelle auf das Zeichenblatt. In dem erscheinenden Kontextmenü wählen die die Funktion "Einfügen"

![einfügen_existierendes_objekt_in_ontologie1](https://github.com/SemTalkOnline/SemTalkOnline_DE/assets/122447826/a50d0aba-93f2-423d-9e2d-89e7e3d9fd5d)

Danach erscheint ein umfangreicher Auswahldialog, aus dem Sie die gewünschten Objekte durch Setzen von Häkchen auswählen

![einfügen_existierendes_objekt_in_ontologie2](https://github.com/SemTalkOnline/SemTalkOnline_DE/assets/122447826/e6349fd2-41b5-4d4c-a18b-c056ff486f6b)

**Hinweis:**<BR>
Es ist auch möglich, die Auswahlliste nur auf Objekte einzuschränken. Dazu muß man den Filter der Spalte "Metamodell" auf "Objekt" setzen.
<BR><BR>
Schließlich werden durch Klick auf "Einfügen" (oben links im Dialog) die ausgewählten Objekte in der Ontologie sichtbar.

![einfügen_existierendes_objekt_in_ontologie3](https://github.com/SemTalkOnline/SemTalkOnline_DE/assets/122447826/14b5e31b-ccd2-45ec-a3ae-961e6b953561)
