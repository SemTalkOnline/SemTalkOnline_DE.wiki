SemTalk Online erlaubt das individuelle Gestalten von Kopf- und Fußzeilen für Modelldateien und Modellseiten. In SemTalk Online wird dies zusammenfassend auch als Hintergrundseite bezeichnet.

## Hintergrundseiten einrichten

Da sich die Elemente einer Hintergrundseite an der Zeichenblattgröße orientieren, ist es notwendig, die Zeichenblattgröße sowie die Ausrichtung einzustellen. 
Dafür siehe [Wiki Seite: Zeichenblattformat](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Zeichenblattformat)

Ist ein Zeichenblattformat definiert, kann die Anzeige der Hintergrundseite mit Kopf- und Fußzeile aktiviert werden. Dafür muss die Checkbox "Kopfzeile & Fußzeile" in den SemTalk-Optionen (Zahnrad rechts oben --> Ansicht) gesetzt werden.

![Hintergrundseiten Optionseinstellung](./images/hintergrund/Hintergrundoptionen.png)

SemTalk Online liefert dann eine Beispielhintergrundseite mit Diagrammname und SemTalk-Logo in der Kopfzeile.

**Hinweis:** Möglicherweise muß man das pan/zoom - Werkzeug verwenden, um das Logo in der rechten oberen Ecke sichtbar zu machen.

## Hintergrundseiten anpassen

Um eine Hintergrundseite auf individuelle Bedürfnisse anzupassen, gibt es einen Editor für Kopf- und Fußzeile. Dieser wird über den Menüpunkt "Extras --> Anpassen --> Kopfzeile/Fußzeile" aufgerufen.

![Hintergrundseiten Menü](./images/hintergrund/HintergrundMenue.png)

Im geöffneten Dialog können die Elemente einer Hintergrundseite angelegt, bearbeitet und gelöscht werden. Ebenso können Hintergrundseiten exportiert, importiert und auf den Ausgangszustand zurückgesetzt werden.

![Hintergrundseiten Dialog](./images/hintergrund/Hintergrunddialog.png)

### Bestandteile und Ändern einer Hintergrundseite

Eine Hintergrundseite besteht aus mehreren Anzeigefeldern, die dynamisch oder durch feste Vorgaben befüllt werden können. 
Vorhandene Felder werden im geöffneten Dialog tabellenartig aufgelistet.

Die wichtigsten Felder sind die Kopf- und Fußzeile (IDs pageHeader und pageFooter). Diese sind bereits vordefiniert und dürfen nicht gelöscht werden, da sie alle weiteren Elemente beinhalten. Sie dürfen jedoch bearbeitet werden, um beispielsweise Größe oder Orientierung anzupassen.

![Hintergrundseiten Editier Dialog](./images/hintergrund/HintergrundseiteEdit.png)

Jedes Feld einer Hintergrundseite (vgl. Screenshot) hat eine Reihe von Eigenschaften, die im folgenden erläutert werden.
- ID (Pflichtfeld): Ein eindeutiger Bezeichner des Feldes

**Feldinhalte:** <BR>
**Achtung:hier darf nur genau eines der folgenden Einträge befüllt sein !!**
- Textfeld: Ermöglicht das Anzeigen von Informationen, die aus dem Modell bzw. einem Diagramm kommen, z.B. Dateiname, Diagrammname, Kommentar, Seitennummer oder Datumswerten. Ebenso lassen sich existierende Metadaten, die in den Dokumenteneigenschaften der Datei angelegt wurden, verwenden.
- text und textL: Spracheinträge, die es in SemTalk Online gibt, können genutzt werden, um Felder mit Inhalt zu füllen, z.B. als Beschriftung von anderen Felder. Dies hat den Vorteil, dass bei Nutzung dieser Einträge auch gleich eine Übersetzung in andere Sprachen integriert ist.
- Bild: Hier kann ein in das Base64-Format konvertiertes Bild eingetragen werden, welches dann im Feld angezeigt wird. <BR>
Über einen Konverter wie https://base64.guru/converter/encode/image kann ein Bild in eine Base64-Zeichenfolge umgewandelt und dann in das Feld der Hintergrundseite eingefügt werden.

**Achtung:** für eine erfolgreiche Konvertierung in das base64-Format muß bei Verwendung des o.g. Werkzeugs zwingend darauf geachtet werden, dass die Option "Output Format" auf den Wert "Data URI -- data:content/type;base64" eingestellt wird.

![base64 output format](./images/hintergrund/Base64-Format.png)

**Formatierung:**
- Bereich: Bestimmt, ob das Feld in Kopf- oder Fußzeile angezeigt wird.
- Orientierung: Bestimmt, wie das Feld innerhalb des Bereichs ausgerichtet wird.
- X und Y: Die detaillierten Pixel-Koordinaten, ab denen die Felder angezeigt werden.
- Breite und Höhe: Höhe und Breite des Feldes in Pixel
- Formatierung: Hier können weitere Formatierungseigenschaften eingetragen werden, z.B. zur Schriftgröße, Schriftart, Farbe etc.



Der Editierdialog kann entweder über das Markieren eines bestehenden Eintrages und dann durch Klick auf das Stift-Icon im Menü aufgerufen werden, oder durch den + Button, um einen neuen Eintrag zu erzeugen.

### Übernehmen einer Hintergrundseite für eine Datei

Die Änderungen an einer Hintergrundseite werden direkt auf dem Zeichenblatt angezeigt. Dies ist jedoch nur eine Einstellung in der eigenen Modellierumgebung. Soll die Hintergrundseite für alle Nutzer gelten, die die Datei öffnen möchten, muss im Menüeintrag "Hintergrundseite" einmal die Aktion "Für Datei übernehmen" durchgeführt werden. Die konfigurierte Hintergrundseite wird dann in die Datei geschrieben und ist für diese fest eingestellt.

![Hintergrundseiten übernehmen](./images/hintergrund/Hintergrundseiteuebernehmen.png)

Im gleichen Menüeintrag lässt sich die Hintergrundseite auch im JSON-Format importieren oder exportieren sowie auf den Auslieferungszustand zurücksetzen.

### Beispiel für eine Hintergrundseite

Da das Erstellen und Konfigurieren einer Hintergrundseite eine relativ komplexe Aufgabe sein kann, ist es ggf. notwendig, ein wenig herumzuprobieren, bis das gewünschte Ergebnis erreicht wird.

An dieser Stelle wird zur Unterstützung ein kleines Beispiel gegeben, wie verschiedene Felder zusammenwirken und platziert werden können.

Das Ziel soll folgende Hintergrundseite sein:
![Hintergrundseite Beispiel](./images/hintergrund/HintergrundseitebeispielDiagramm.png)
Im Ansicht-Tab der Optionen ist "A4" und "Querformat" als Zeichenformat eingestellt.
Die Kopfzeile bleibt in der Auslieferkonfiguration mit Diagrammname und Logo in der rechten oberen Ecke.
Für die Fußzeile wird die aktuelle Seitennummer sowie die Gesamtzahl aller Seiten, das letzte Änderungsdatum und ein Kommentar zum Diagramm eingefügt.

![Hintergrundseite Beispiel](./images/hintergrund/Hintergrundseitebeispiel.png)

1. Grundlage sind immer die Einträge mit der ID "pageHeader" und "pageFooter". Diese sind die Container für alle anderen Felder.
2. Die Fußzeile soll kleiner sein als die Kopfzeile. Dafür wird die Zeile mit der ID "pageFooter" markiert und der Stift-Button zum Editieren gedrückt. Im Feld "Höhe" wird der Wert auf 40 Pixel geändert und mit OK bestätigt.
3. Es wird ein Feld mit der Beschriftung "Seite" eingefügt. Dafür wird ein neuer Eintrag über "+" angelegt, eine beliebige aber eindeutige ID vergeben und die Position eingestellt. Da sich das Feld in der Fußzeile links oben befinden soll, wird auf Fußzeile mit der Orientierung "Links" eingestellt. 
Die Felder X und Y können benutzt werden, um eine exakte Positionierung auf Pixelebene innerhalb der Fußzeile vorzunehmen. Im Falle dieses Feldes sind die Werte X=0 und Y=0 voreingestellt. Die Breite sollte je nach Textlänge passend gewählt werden. Im Beispiel ist die Breite 100 Pixel. Die Höhe wird passend zur Fußzeile auf 40 Pixel festgesetzt.
Als Text für das Feld soll das Wort "Seite" fest eingestellt werden. Dafür kann entweder direkt in das Feld "text" geschrieben werden oder, wie im Beispiel aus der Auswahlliste, der Textwert "Seite" ausgewählt werden. Dieser existiert bereits in SemTalk Online und ist daher mehrsprachig vorhanden, so dass er sich auch für die Hintergrundseite wiederverwenden läßt. (Im Feld steht danach die interne Bezeichnung dafür)
Das Anlegen wird mit OK abgeschlossen.

![Hintergrundseite Beispiel Text Seite](./images/hintergrund/HintergrundseitebeispielPagenumberText.png)

4. Nun soll die eigentliche Seitennummer eingefügt werden. Es wird wieder ein neuer Eintrag erzeugt und, wie bereits in Schritt 3, die Position eingestellt. Diesmal wird jedoch die X-Koordinate auf 100 gesetzt, da das erste Feld eine Breite von 100 Pixeln hatte und das neue Feld direkt dahinter platziert werden soll. Die Breite des neuen Feldes wird diesmal nur auf 50 Pixel eingestellt, da die Seitennummer weniger Platz benötigt. 
Um die Seitennummer des jeweiligen Diagramms zu bekommen, muss im Auswahlfeld "Textfeld" der Eintrag "Diagramm: Gliederung" ausgewählt werden. (falls das nicht vorhanden ist, sind die Seiten noch nicht nummeriert, was aber über den Hauptmenüpunkt "Diagramm --> Indizierung" nachgeholt werden kann)
Auch im Textfeld wird der interne Bezeichner stehen. In der Auswahlbox sieht es wie folgt aus:

![Hintergrundseite Beispiel Textfeldauswahl](./images/hintergrund/HintergrundseitebeispielTextfeldauswahl.png)

Die drei markierten Einträge sind diejenigen, die für Schritt 4, 5 und 6 gewählt werden müssen.

Mit OK wird der Vorgang abgeschlossen.
![Hintergrundseite Beispiel Feld: Seitennummer](./images/hintergrund/HintergrundseitebeispielPagenumber.png)

5. Das letzte Änderungsdatum wird analog angelegt. Die X-Koordinate muss diesmal auf 150 gesetzt werden, da die beiden vorherigen Felder zusammen auf eine Breite von 150 Pixel kommen. Als Breite kann diesmal wieder 100 Pixel gewählt werden. Im Textfeld wird "Document: Geändert" ausgewählt.
![Hintergrundseite Beispiel Feld: Geändert](./images/hintergrund/HintergrundseitebeispielModified.png)

Mit OK wird der Vorgang wieder abgeschlossen.

6. Das letzte Feld soll einen Kommentar aus den Eigenschaften des Diagramms beinhalten. Es wird daher "Diagramm: Kommentar" ausgewählt. Die X-Koordinate muss auf 250 gesetzt werden, während die Breite diesmal auf 800 Pixel festgelegt wird, damit ein ganzer Satz in das Feld passt.
![Hintergrundseite Beispiel Feld: Kommentar](./images/hintergrund/HintergrundseitebeispielComment.png)

Nun ist die Hintergrundseite fertig. 
Das Beispiel kann als [als JSON Datei](./Support/HintergrundseiteBeispiel.json) abgerufen werden und im Kopf- und Fußzeilen-Dialog importiert werden.

Als Trick für die Positionierung empfiehlt es sich, während der Erstellung mit Rändern zu arbeiten. So kann im Feld "Formatierung" das Attribut "strokeColor" auf "schwarz" gesetzt werden (strokeColor=black;), um einen schwarzen Rand um das Feld zu bekommen. Das kann hilfreich sein, während einzelne Felder angeordnet werden, um die genaue Größe und Position auch auf dem Zeichenblatt zu sehen. Am Ende der Arbeit kann der Rand dann wieder entfernt werden.
![Hintergrundseite Beispiel Schwarzer Rand](./images/hintergrund/HintergrundseitebeispielStroke.png)
![Hintergrundseite Beispiel Schwarzer Rand sichtbar](./images/hintergrund/HintergrundseiteBeispielStrokeDiagramm.png)





