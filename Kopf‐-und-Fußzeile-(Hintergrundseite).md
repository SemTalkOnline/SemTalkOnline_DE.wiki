SemTalk Online erlaubt das individuelle Gestalten von Kopf- und Fußzeilen für Modelldateien und Modellseiten. 

## Hintergrundseiten einrichten

Das sich die Elemente eine Hintergrundseite an der Zeichenblattgröße orientieren, ist es notwendig Zeichenblattgröße sowie Ausrichtung einzustellen. 
Dafür siehe [Wiki Seite: Zeichenblattformat](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Zeichenblattformat)

Ist ein Zeichenblattformat definiert, kann die Anzeige der Hintergrundseite mit Kopf- und Fußzeile aktiviert werden. Dafür muss die Checkbox "Kopfzeile & Fußzeile" in dem SemTalk Optionen (Zahnrad rechts oben --> Ansicht) gesetzt werden.

![Hintergrundseiten Optionseinstellung](./images/Hintergrundoptionen.png)

SemTalk Online liefert eine Beispielhintergrundseite mit Diagrammname und SemTalk Logo in der Kopfzeile.

## Hintergrundseiten anpassen

Um eine Hintergrundseite auf individuelle Bedürfnisse anzupassen, gibt es einen Editor für Kopf- und Fußzeile. Dieser wird über den Menüpunkt Extras --> Anpassen --> Kopfzeile/Fußzeile aufgerufen.

![Hintergrundseiten Menü](./images/HintergrundMenue.png)

Im geöffneten Dialog können die Elemente einer Hintergrundseite angelegt, bearbeitet und gelöscht werden. Ebenso können Hintergrundseiten exportiert, importiert und auf den Ausgangszustand zurückgesetzt werden.

![Hintergrundseiten Dialog](./images/Hintergrunddialog.png)

### Bestandteile und Ändern einer Hintergrundseite

Eine Hintergrundseite besteht aus mehreren Anzeigefeldern, die dynamisch oder durch feste Vorgaben befüllt werden können. 
Vorhandene Felder werden im geöffneten Dialog tabellenartig aufgelistet.

Die wichtigsten Felder sind die Kopf- und Fußzeile (IDs pageHeader und pageFooter). Diese sind bereits vordefiniert und dürfen nicht gelöscht werden, da sie alle weiteren Elemente beinhalten. Sie dürfen jedoch bearbeitet werden um beispielsweise Größe oder Orientierung anzupassen.

Jedes Feld einer Hintergrundseite hat eine Reihe von Eigenschaften.
- ID: Ein eindeutige Bezeichner des Feldes

Feldinhalt: (hier darf nur eins der Feld befüllt sein)
- Textfeld: Ermöglicht das Anzeigen von Informationen, die aus dem Modell bzw. einem Diagramm kommen, z.B. Dateiname, Diagrammname, Kommentar, Seitennummer oder Datumswerten. Ebenso lassen sich existierende Metadaten, die in den Dokumenteneigenschaften der Datei angelegt wurden verwenden.
- text und textL: Spracheinträge, die es in SemTalk Online gibt können genutzt werden um Felder mit Inhalt zu füllen, z.B. als Beschriftung von anderen Felder. Dies hat den Vorteil dass bei Nutzung dieser Einträge auch gleich eine Übersetzung in andere Sprachen integriert ist.
- Bild: Hier kann ein ein Base64 konvertiertes Bild eingetragen werden, welches dann im Feld angezeigt wird. 
Über einen Koverter wie https://base64.guru/converter/encode/image kann ein Bild in eine Base64 Zeichenfolge umgewandelt werden und dann in das Feld der Hintergrundseite eingefügt werden.

Formatierung:
- Bereich: Bestimmt ob das Feld in Kopf- oder Fußzeile angezeigt wird.
- Orientierung: Bestimmt wie das Feld innerhalb des Bereichs ausgerichtet wird.
- X und Y: Die detailierten Koordinaten auf denen die Felder angezeigt werden.
- Breite und Höhe: Höhe und Breite des Feldes
- Formatierung: Hier können weiteren Formatierungseigenschaften eingetragen werden, z.B. zur Schriftgröße, Schriftart, Farbe etc.

![Hintergrundseiten Editier Dialog](./images/HintergrundseiteEdit.png)

Der Editierdialog kann entweder über das Markieren eines bestehenden Eintrages und dann durch klick auf das Schift-Icon im Menü aufgerufen werden oder durch den + Button um einen neuen Eintrag zu erzeugen.

### Übernehmen einer Hintergrundseite für eine Datei

Die Änderungen an einer Hintergrundseite werden direkt auf dem Zeichenblatt angezeigt. Dies ist jedoch nur eine Einstellung in der eigenen Modellierumgebung. Soll die Hintergrundseite für alle Nutzer gelten, die die Datei öffnen, muss im Menüeintrag "Hintergrundseite" einmal "Für Datei übernehmen" durchgeführt werden. Die konfigurierte Hintergrundseite wird dann in die Datei geschrieben und ist für diese fest eingestellt.

![Hintergrundseiten übernehmen](./images/Hintergrundseiteuebernehmen.png)

Im gleichen Menüeintrag lässt sich die Hintergrundseite auch im JSON Format importieren oder exportieren sowie auf den Auslieferungszustand zurücksetzen.