SemTalk Online erlaubt verschiedene Arten Dateien abzulegen.
* Lokal auf dem Rechner
* in SharePoint Bibliotheken
* in einer MongoDB

# Dateien lokal auf dem Rechner speichern
Benutzer haben die Möglichkeit Modelldateien auf dem eigenen Rechner abzulegen und auch von dort wieder zu öffnen. 

Sobald in den SemTalk Online Optionen die Checkboxen für MongoDB und Microsoft Graph deaktiviert sind und auch nicht in einem SharePoint Kontext gearbeitet wird, schaltet SemTalk Online auf den lokalen Modus und legt bei Klick auf "Speichern" oder "Speichern Unter" die aktuelle Modelldatei automatisch im Downloads Ordner des jeweiligen Benutzers ab.
Und der Öffnen-Dialog erlaubt es dem Benutzer auf aus diesem Ordner Datei zum bearbeiten auszuwählen, indem automatisch der Datei-Explorer geöffnet wird.

![Graph und MongoDB sind deaktiviert](./images/GraphMongoDisable.png)

![lokale Datei öffnen](./images/dateioeffnenlokal.png)


Aber auch wenn MongoDB oder Microsoft Graph aktiviert sein sollten, können Dateien lokal abgelegt werden. Dafür stehen im Speichern-Dialog der Button "Herunterladen" und ich Öffnen-Dialog der Button "Durchsuchen" zu Verfügung.

![Dateien Herunterladen oder Durchsuchen](./images/dateidownloaddurchsuchen.png)


# Dateien in SharePoint Bibliotheken ablegen

## Anmeldevorgang
Ist die Verwendung von Microsoft Graph aktiviert oder wird SemTalk Online im Microsoft SharePoint Kontext genutzt, können die Dateien in SharePoint Bibliotheken abgelegt werden. Die Benutzer müssen dann jedoch mit ihrem Office 365 Account eingeloggt sein. Wird SemTalk Online als Teams Tab oder auf sonstige Art in der eigenen Microsoft 365 Umgebung betrieben sind die Benutzer bereits angemeldet und SemTalk Online nutzt den Account des Benutzers um mittels des Genehmigung auf die Dateien über Microsoft Graph zuzugreifen. In Ausnahmefälle kann es notwendig sein sich erneut über den M365 Login Button aus dem Benutzermenü anzumelden.

![Mit dem Microsoft 365 Account anmelden](./images/M365anmelden.png)

Wird mit der SemTalk Online Web Applikation gearbeitet, ist nach Aktivierung von Microsoft Graph ein ANmeldevorgang mit dem Microsoft 365 Account des Benutzers zwingend erforderlich und wird auch bei jeder Nutzung des Tools erneut abgefragt, da sich die Web Applikation außerhalb der Microsoft 365 Umgebung des Benutzers befindet.

## Eine vordefinierte feste Bibliothek nutzen

SemTalk Online kann mit einer fest definierten SharePoint-Bibliothek für alle Benutzer betrieben werden. Dies macht vor allem Sinn wenn mehrere Modellierer längere Zeit gemeinsam und strukturiert an den Modelldateien arbeiten sollen. Dieses Szenario ist möglich wenn SemTalk Online als Tab in einem Team in Microsoft Teams, als SharePoint WebPart oder als Web Applikation mit Zugriff auf einen SharePoint Server genutzt wird. 

In den SemTalk Optionen im Tab Microsoft 365 kann diese Konfiguration eingesehen werden. Im Beispielbild hat diese Bibliothek den Namen "SDX" und befindet sich auf einer Site namens "Modellierung". Ein Order könnte ebenfalls noch angegeben werden. Der Benutzer muss natürlich eine Lese/Schreibberechtigung für die SharePoint Seite besitzen, um Dateien aus der angegeben Bibliothek öffnen und speichern zu können.

![SemTalk Optionen für eine feste Bibliothek](./images/festeBibliothek.png)

Ein Benutzer mit Administrationsrechten kann diese Einstellungen für alle anderen Benutzer ändern und als Standardwert einsetzen.
Wird SemTalk Online als Tab in Microsoft Teams sind Bibliotheksname und SharePoint Seite direkt beim Anlegen in der Tab Konfiguration einzutragen.

## Ohne fest Bibliothek arbeiten

Aber auch ein Modus in dem der Dateispeicherort für jeden Dateispeicher- oder Dateiöffnungsvorgang neu ausgewählt werden kann, ist einstellbar. Dieser kann aktiviert werden, indem "fest eingestellte Bibliothek" in den SemTalk Online Optionen deaktiviert wird. Alle Nutzer können dann frei entscheiden wo sie Dateien ablegen oder von wo diese geöffnet werden. Wird SemTalk Online als persönliche App genutzt, muss dieser zwangsläufig Modus genutzt werden, da es dann keine Möglichkeit gibt vordefiniert Einstellungsinformationen abzulegen da eine persönliche App nicht wie ein Team als SharePoint Struktur existiert und daher keine Bibliotheken oder andere Speicherorte vorhanden sind.

In den SemTalk Optionen kann deaktiviert werden dass eine feste SharePoint Bibliothek genutzt werden soll.

![SemTalk Optionen: feste Bibliothek deaktivieren](./images/ohnefestebibliothek.png)

Im Öffnen- sowie im Speichern-Dialog muss dann immer eine SharePoint Seite ausgewählt werden. Diese geschieht indem im Suchfenster des Dialogs der Name oder ein Teils des Namens einer SharePoint Seite, auf der der Benutzer Mitglied ist, angegeben wird und dann eine Suche gestartet wird. SemTalk Online zeigt alle passenden SharePoint Seiten des Benutzers an und erlaubt es in den gefunden Seiten zu navigieren und eine spezifische Bibliothek zum abspeichern zu wählen.

![SemTalk Optionen: feste Bibliothek deaktivieren](./images/ohnefestebibliothekoeffnen.png.png)


# Dateien in einer MongoDB ablegen