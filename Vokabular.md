Die Vokabularfunktionalität erlaubt es, Prozessaufgaben konsistent und objektbasiert zu benennen.

Per Rechtsklick auf eine Aufgabe kann das Vokabular aus dem Kontextmenü geöffnet werden.

![Vokabular](https://user-images.githubusercontent.com/105418212/203094456-6a63cd56-1ba6-487b-aaac-91e9ca5fb40d.PNG)

Wird mit Vokabular gearbeitet, schreibt der Modellierer nicht den Titel einer Aufgabe, eines Ereignisses oder eines Gateways einfach direkt in das entsprechende Shape, sondern geht strukturierter vor, indem Geschäftsobjekte, Methoden und Zustände genutzt werden, um den Titel aus mehreren Begriffen zusammenzusetzen.
Diese einzelnen Begriffe können mehrfach verwendet werden (über das [Repository](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Repository) auch dateiübergreifend), damit alle Prozessmodelle auf dieselbe Begriffswelt zurückgreifen. So kann vermieden werden, dass unterschiedliche Modellierer unterschiedliche Begriffe für dasselbe Objekt verwenden. Ebenso können Objekte auch zentral übersetzt werden und somit auch Mehrsprachigkeit leichter und schneller in mehrere Dateien gebracht werden (siehe [Sprache in SemTalk](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Sprache-in-SemTalk)). 

Der Vokabulardialog enthält 3 Felder:
* Objekt: Hier wird das Geschäftsobjekt angegeben, auf dem die Aufgabe durchgeführt wird, z.B. ein Antrag.
* Methode/Zustand: Je nach Prozesselement kann eine Methode (bei einer Aufgabe) oder ein Zustand (bei Ereignissen und Gateways) angegeben werden. Dies beschreibt dann entweder, was mit dem Geschäftsobjekt gemacht wird, oder in welchem Zustand es sich befindet.
* Attribut: Attribute können in die Objekt Methode/Zustand Beschreibung integriert werden. Beispielsweise kann ein Antrag das Attribut Sprache haben. Zusammen mit der Methode "festlegen" könnte das "Antrag Sprache festlegen" ergeben.

Unter den 3 Eingabefelder werden bereits verwendete Zusammensetzungen des ausgewählten Objekts angezeigt.

![VokabularDialog](https://user-images.githubusercontent.com/105418212/203107588-8fb7ec39-a8a2-4c6c-bf41-3ed3f7c5669a.PNG)

Die 3 Eingabefelder sind auch Auswahlfelder, d.h. es ist möglich, neue Begriffe einzugeben, aber es werden auch alle vorhandenen Begriffe in diesen Feldern angezeigt, welche zur erneuten Nutzung gewählt werden. Wird ein vorhandenes Objekt gewählt, wird die Auswahl in den Methoden/Zustands- oder Attributsfeldern bereits so gefiltert, dass nur die Begriffe angezeigt werden, die bereits an anderer Stelle mit dem Objekt verknüpft sind, oder wo eine Verknüpfung im Repository vorkonfiguriert ist. So wird im Screenshot für den Antrag nur noch eine Unterauswahl aller Methoden angezeigt.

![VokabularAuswahl](https://user-images.githubusercontent.com/105418212/203112280-95fcf9d3-7ca4-4c78-aedc-821733b03200.PNG)

