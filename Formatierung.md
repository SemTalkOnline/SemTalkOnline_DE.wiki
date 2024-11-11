**Die Formatierungsfunktionalität** enthält Möglichkeiten, die einzelnen Symbole graphisch anzupassen und zu individualisieren.

Um den Formatierungsdialog zu öffnen, muss zuerst ein Symbol selektiert werden. Anschließend kann entweder das Icon in der Werkzeugleiste oder der Eintrag im Menüpunkt "Symbol" --> "Formatierung" genutzt werden.

![FormatierungLeiste](./images/formatierung_leiste.png)
![FormatierungMenü](./images/formatierung_menue.png)


Für die Formatierung stehen zahlreiche Optionen innerhalb von drei Kategorien zur Auswahl. Diese Kategorien werden im Fomratierungsfenster auf drei Tabs aufgeteilt:
- Symbol
- Text
- Bild

Die Menüleiste im Fenster wird ergänzt durch Icons:
- zum Speichern des Formats
- zum Zurücksetzen auf den Ausgangszustand
- Kopieren des Formats
- Einfügen eines kopierten Formats

![Formatierung Tabs](./images/formatierung/FormatTabs.png)

# Formatierung des Symbols

![Formatierung Tab: Symbol](./images/formatierung/FormatSymbol.png)

- Vordefinierte Farbschemata: Ein Fabrschema ist ein vorgefertigter Satz an Farbwerten für Füllfarbe, Randfarbe und Textfarbe des Symbols. Dementsprechend ändert die Wahl eines Farbschemas auch die Felder für Füll-, Rand- und Textfarbe.
- Symbol: Die Art des Symbols kann hier geändert werden. Zur Auswahl stehen verschiedenste Formen. Es gilt jedoch zu beachten dass spezielle Symbole der BPMN oder EPK nur eingeschränkt geändert werden können, da diese bereits über die Definition dieser Notationen vorgegeben und im jeweiligen Template festgesetzt sind.
- Die Checkboxen Abgerundet, Kurvig und Gestrichelt erlauben dem Benutzer die Art des Randes zu bestimmen.
- Checkbox Größe ändern: Ist diese aktiviert, bekommt das Symbol grüne Anfaßpunkte über die die Größe des Symbols von Hand geändert werden kann.
![Formatierung Tab:Symbol - Größe ändern](./images/formatierung/SizePoints.png)
- Checkbox Autosize: Ist diese Checkbox aktiv, wird die Höhe des Symbols automatisch so angepasst, dass das Symbol genauso hoch ist damit der Textinhalt genau reinpasst.
![Formatierung Tab:Symbol - Autosize](./images/formatierung/AutoSize.png)
- Checkbox Schatten: Gibt dem Symbol einen Schatten
- Füllfarbe: Färbt ein Symbol mit dem gewählten Farbwert ein.
- Gradient: Färbt ein Symbol mit einem Farbverlauf ein.
- Deckkraft: Erlaubt die Deckkraft der Füllfarbe zu verändern.
- Rand: Definiert die Dicke des Symbolrandes.
- Randfarbe: Die Farbe des Randes kann gewählt werden.
- Breite/Höhe: Die Größe des Symbols kann genau definiert werden.

# Formatierung des Textes

![Formatierung Tab: Text](./images/formatierung/FormatText.png)

- Schriftgröße: Einstellungsmöglichkeit für die Größe der Schrift.
- Schriftfarbe: Die Farbe der Schrift kann gewählt werden.
- Hintergrund: Eine Hintergrundfarbe für die Schrift ist einstellbar.
- Icons für Fett, Kursiv, Unterstrichen: Können aktiviert werden um die Schrift hervorzuheben.
- Checkbox Zeilenumbruch: Erzwingt einen Zeilenumbruch in einem langen Wort, wenn dieses über die Breite des Symbols hinaus geht und nicht ohnehin durch ein Leerzeichen getrennt werden kann. Ist die Checkbox nicht aktiviert läuft der Text über die Symbolbreite hinaus.
Checkbox Verschiebbar: Ist die Checkbox aktiviert, wird am Textfeld ein gelber Verschiebepunkt angezeigt und das Textfeld kann frei verschoben werden.
- Ausrichten: Hier wird die Ausrichtung des Textes innerhalb des Textfeldes horizontal wie vertikal eingestellt.
- Position: Hier kann die Position des Textfeldes auf horizontaler und vertikaler Ebene bestimmt werden.
- Beschriftung Breite: Die Breite des Textfeldes kann separat angegeben werden. Normalerweise richtet sich die Breite nach der Breite des Symbols.

# Bilder

![Formatierung Tab: Bilder](./images/formatierung/FormatBild.png)

Symbole können ebenfalls so formatiert werden dass sie als Bild dargestellt werden.
Dieses Bild kann als externe Quelle, also über einen Hyperlink, eingebunden werden oder direkt als konvertiertes Base64 Format direkt im Modell eingebettet werden.
Genaueres zur Arbeit mit Bildern ist auf der [Wiki Seite: Bilder-Manager](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Bilder-Manager#bilder-%C3%BCber-den-formatierungsdialog-hinzuf%C3%BCgen) beschrieben. U.a. gibt es dort auch ein Kapitel für das Einfügen von Bilder im Formatieren-Dialog.


