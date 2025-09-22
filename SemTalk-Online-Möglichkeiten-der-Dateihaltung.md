SemTalk Online erlaubt verschiedene Arten Dateien abzulegen.
* Lokal auf dem Rechner
* in SharePoint Bibliotheken
* in einer MongoDB

# Dateien lokal auf dem Rechner speichern
Benutzer haben die Möglichkeit Modelldateien auf dem eigenen Rechner abzulegen und auch von dort wieder zu öffnen. 

Sobald in den SemTalk Online Einstellungen die Checkboxen für MongoDB und Microsoft Graph deaktiviert sind und auch nicht in einem SharePoint Kontext gearbeitet wird, schaltet SemTalk Online auf den lokalen Modus und legt bei Klick auf "Speichern" oder "Speichern Unter" die aktuelle Modelldatei automatisch im Downloads Ordner des jeweiligen Benutzers ab.
Und der Öffnen-Dialog erlaubt es dem Benutzer auf aus diesem Ordner Datei zum bearbeiten auszuwählen, indem automatisch der Datei-Explorer geöffnet wird.

Aber auch wenn MongoDB oder Microsoft Graph aktiviert sein sollten, können Dateien lokal abgelegt werden. Dafür stehen im Speichern-Dialog der Button "Herunterladen" und ich Öffnen-Dialog der Button "Durchsuchen" zu Verfügung.

# Dateien in SharePoint Bibliotheken ablegen
Ist die Verwendung von Microsoft Graph aktiviert oder wird SemTalk Online im Microsoft SharePoint Kontext genutzt, können die Dateien in SharePoint Bibliotheken abgelegt werden.

SemTalk Online kann mit einer fest definierten SharePoint-Bibliothek für alle Benutzer betrieben werden. Dies macht vor allem Sinn wenn mehrere Modellierer längere Zeit gemeinsam und strukturiert an den Modelldateien arbeiten sollen. Dieses Szenario ist möglich wenn SemTalk Online als Tab in einem Team in Microsoft Teams, als SharePoint WebPart oder als Web Applikation mit Zugriff auf einen SharePoint Server genutzt wird. 

Aber auch ein Modus in dem der Dateispeicherort für jeden Dateispeicher- oder Dateiöffnungsvorgang neu ausgewählt werden kann, ist einstellbar. Dieser kann aktiviert werden, indem "fest eingestellte Bibliothek" in den SemTalk Online Optionen deaktiviert wird. Alle Nutzer können dann frei entscheiden wo sie Dateien ablegen oder von wo diese geöffnet werden. Wird SemTalk Online als persönliche App genutzt, muss dieser zwangsläufig Modus genutzt werden, da es dann keine Möglichkeit gibt vordefiniert Einstellungsinformationen abzulegen da eine persönliche App nicht wie ein Team als SharePoint Struktur existiert und daher keine Bibliotheken oder andere Speicherorte vorhanden sind.


# Dateien in einer MongoDB ablegen