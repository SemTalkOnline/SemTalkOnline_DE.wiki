Das Repository ist eine Datenbank, in der alle SemTalk Objekte, Methoden, Zustände, Attribute, Bearbeiter zentral abgelegt werden und somit Modelldatei übergreifend genutzt werden können.

Objekte aus dem Repository können über den "Auswählen" Eintrag im Kontextmenü verschiedenster Modellierungselemente benutzt werden. Dies gilt z.B. für Bearbeiter oder Datenobjekte.
Für das Vokabular gilt dasselbe. Hier werden alle Objekte vorgeschlagen und dazu die jeweils existierenden Methoden oder Zustände angeboten.
Ist im Repository eine Übersetzung eingepflegt, wird diese ebenfalls mit angezogen. Auf diese Weise können mehrsprachige Modelle schnell erstellt und die Arbeit auch auf andere Modelldateien übertragen werden.

# Das Repository Fenster
Geöffnet wird das Repository über den Menüeintrag "Ansicht" --> "Repository"
![RepositoryMenü](https://user-images.githubusercontent.com/105418212/200635201-6aa248e1-8c35-4230-b172-d80aa22b0b46.PNG)

Der so geöffnete Dialog zeigt alle existierenden Objekte.
![RepositoryDialog](https://user-images.githubusercontent.com/105418212/200637233-8c480d9d-bfbd-4635-b208-0a7603da1c17.PNG)

Über das Auswahlfeld in der linken oberen Ecke kann die Art des angezeigten Repository Elements ausgewählt werden. Objekte ist voreingestellt, aber auch Bearbeiter, Systeme, Methoden, Zustände können dargestellt und geändert werden.

![RepositoryAuswahl](https://user-images.githubusercontent.com/105418212/200812995-ea86cfdb-129a-4840-952d-db9872b4841b.PNG)

Weitere Funktionalitäten:
* Neues Objekt: So können neue Objekte eingefügt werden.
* Löschen: Objekte können aus dem Repository entfernt werden. Es ist zu beachten dass das Löschen eines Objektes aus dem Repository nicht aus den Modelldateien löscht. Diese speichern eine lokale Kopie, damit die Modelle nicht durch Änderungen am Repository beschädigt werden können.
* Neue Liste:
* Neue Spalte: Es kann den Objekten eine weitere Spalte hinzugefügt werden, die ergänzende Inhalte enthält.
* Export Excel/ Import Excel: Das Repository kann nach Excel ausgeleitet werden und so u.a. auch zwischen Datenbank ausgetauscht werden. Ein weitere Anwendungsfall wäre das pflegen aller Objekte außerhalb von SemTalk Online in Excel und dann der Import eines solchen Repositories in die Modelldatenbank.

# Mit Repository modellieren

Für alle Modellelemente, die die Repositorybegriffe verwenden können, gibt es den Auswählen Dialog. Dieser findet sich im Kontextmenü (Rechtsklick auf ein Element). So führt der Auswählendialog einer Swimlane zur Liste der Bearbeiter oder der eines Systems zur Liste der Systeme. Aus der geöffneten Liste kann dann ein Element ausgewählt werden. Es wird visualisiert ob das Element lokal aus dem Modell stammt oder ob es aus dem MongoDB Repository kommt.

![RepositoryAuswählen](https://user-images.githubusercontent.com/105418212/200839703-d7f73b0a-c09b-477f-9c0b-372af03d3435.PNG)

Für Aufgaben in der EPK oder BPMN Notation gibt es die Vokabularfunktionalität. Diese setzt ebenfalls auf die Begriffe des Repositories.
Näheres dazu kann unter [Wiki Seite: Vokabular](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Vokabular) nachgelesen werden.


# Repository konfigurieren
Eingebunden wird ein Repository in den SemTalk Optionen im MongoDB Tab. Die default Datenbank besitzt ein Repository, das in der Datenbank "repository" abgelegt ist.
![RepositoryOptionen](https://user-images.githubusercontent.com/105418212/200634996-db858e86-80c0-4018-829b-ff314029c617.PNG)

