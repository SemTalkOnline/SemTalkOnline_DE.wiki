**SemTalk Online** lässt sich nahtlos in die Microsoft 365-Landschaft integrieren. Dadurch können Organisationen SemTalk Online direkt innerhalb vertrauter Microsoft-Umgebungen wie Microsoft Teams, Outlook und anderen Office 365-Diensten nutzen. Durch die Einbettung in die bestehende Microsoft-Landschaft profitieren Anwender von einem einheitlichen Arbeitsplatz, in dem Prozessmodellierung, Zusammenarbeit und Wissensmanagement vollständig mit den täglich genutzten Tools verknüpft sind.

# SemTalk Online App als persönlichen Tab in der Microsoft 365 Umgebung
Benutzer können SemTalk Online als persönlichen Tab in Microsoft Produkten wie Teams oder Outlook Online einrichten. Dafür muss die SemTalk Online App aus dem "weitere Apps" Menü der jeweiligen Microsoft Applikation ausgewählt werden.

Dieses Szenario eignet sich vor allem für Modellierung durch Einzelpersonen, die keine großen Modellmengen verwalten müssen.

Für persönliche Apps gibt es in der Teams oder Outlook Umgebung keinen separaten Einstellungsbildschirm, keine SharePoint Seite im Hintergrund und auch kein Caching der persönlichen Einstellungen. Es sollte daher ohne fest Modellbibliothek gearbeitet werden.
Dazu kann unter [Möglichkeiten der Dateihaltung](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/SemTalk-Online-M%C3%B6glichkeiten-der-Dateihaltung#ohne-fest-bibliothek-arbeiten) genaueres gelesen werden.



# SemTalk Online App als Microsoft Teams Tab
SemTalk Online kann als Tab in einen Kanal in Microsoft Teams eingefügt werden.

Mit diesem Szenario lässt sich SemTalk Online am optimalsten als gemeinsame Modellierungslösung für eine Gruppe von Personen nutzen, die an zusammen an Projekten arbeiten. Alle berechtigten Benutzer des jeweiligen Teams haben Zugriff auf die selbe App mit den selben Einstellungen und Konfigurationen. 
Zusätzlich können alle Funktionalitäten eines Microsoft Teams genutzt werden, um das Erlebnis rund um die Modellierung effizienter und kollaborativer zu gestalten, z.B. Chat-Funktion, Einbinden zugehöriger Bibliotheken und anderer Informationen. Ebenfalls kann die Datenhaltung von SemTalk Online gezielt auf eine Bibliothek im entsprechenden Team eingerichtet werden. Auch andere Einstellungsmöglichkeiten können durch einen SemTalk Online Administrator für alle Nutzer der SemTalk Online Instanz vorgegeben werden.

Dies ist die empfohlene Variante um größere und detaillierte Modelllandschaften mit mehreren Modellierern zu erstellen und auch langfristig zu verwalten.

## Einrichten der App als Teams Tab
Die SemTalk Online App kann über die bekannten Mechanismen einem Microsoft Team in einem Kanal als Tab hinzugefügt werden und so allen Mitgliedern des Kanals zur Verfügung gestellt werden.

Beim ersten Einrichten wird der Benutzer aufgefordert die Tab Konfiguration auszufüllen.

## Konfigurieren des Tabs
Der Konfigurationsbildschirm der SemTalk Online App gibt dem Benutzer zahlreiche Grundeinstellungsmöglichkeiten um die Applikation für unterschiedliche Verwendungszwecke voreinzustellen.
Die dort gemachten Einstellungen gelten für alle Benutzer des Tabs, außer die jeweiligen Benutzer ändern ihre indivduellen Einstellungen und überschreiben damit die Grundeinstellungen des Tabs.

![Tab Konfiguration](./images/Tabconfig1.png)

- Tab Name: Der Name, der im Titel des Tabs angeziegt werden soll.
- Rolle: Die Rolle in der die App ausgeführt werden soll.
- fest eingestellte Dokumentenbibliothek: Setzt SemTalk Online in einen Modus, in dem alle Benutzer auf dieselbe Dokumentenbilbiothek zugreifen. Diese Dokumentenbibliothek muss explizit eingestellt werden. Dafür werden die 4 nachfolgenden Felder genutzt. Im Modus ohne feste Bibliothek sind die Felder ausgebelendet.
- SharePointseiten URL: Wenn eine feste Bibliothek für das Speichern der Dateien genutzt werden soll, muss an dieser Stelle die URL der SharePoint Seite angegeben werden. (nur für fest eingestellte Dokumentenbibliothek)

![Tab Konfiguration](./images/Tabconfig2.png)

- Bibliothek: Der Name der festen Bibliothek. Diese muss sich auf der vorher angegeben SharePoint Seite befinden. (nur für fest eingestellte Dokumentenbibliothek)
- Ordner: Falls gewünscht, kann hier noch ein spezifischer Ordner aus der Bibliothek angegeben werden. (nur für fest eingestellte Dokumentenbibliothek)
- Freigabebibliothek: Wenn eine Freigabebibliothek als extra Ablageort für freigegebene Prozesse benötigt wird, kann hier eine zusätzliche Bibliothek angegeben werden. Diese muss einen anderen Namen als die normale Modellbibliothek haben. (nur für fest eingestellte Dokumentenbibliothek)
- Repository: Wird mit SemTalk Repository modelliert, muss angegeben werden auf welcher SharePoint Seite sich das Repository befindet. Für mehr Informationen über des Repository siehe: [Wiki Seite: Repository](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Repository)

![Tab Konfiguration](./images/Tabconfig3.png)

- Oberflächensprache: Die Sprache, in der die SemTalk Online Oberfläche angezeigt wird.
- Aktuelle Sprache: Die Sprache in der die Modellinhalte angelegt werden.
- Microsoft Graph verwenden: Muss aktivert sein, wenn SharePoint Bibliotheken als Dateispeicherort genutzt werden sollen.
- MongoDB verwenden: Soll eine MongoDb als Modelldatenbank verwendet werden, muss MongDB aktiviert und Microsoft Graph deaktiviert sein.
- Single Sign On für MongoDB aktivieren: In der MongoDB können Microsoft 365 Accounts registriert werden und dann zur Anmeldung genutzt werden. 
- MongoDB Token: Wenn MongoDB genutzt wird, wird der Token für die Datenbank benötigt.
- Einstellungen als Zeichenkette: SemTalk Online erlaubt es alle Einstellungen der SemTalk Online Optionen als JSON Zeichenkette zu exportieren. Diese Zeichenkette kann in diesem Feld eingetragen werden und kann so für alle Benutzer dieselben Voreinstellungen bereitstellen.

![Tab Konfiguration](./images/Tabconfig4.png)

- Aktiviere Portalmodus: SemTalk Online kann zukünftig als Portal genutzt werden. Dies muss hier aktiviert werden.
- Startdatei: Welche Modelldatei soll der Startpunkt des Portals sein?
- Startdiagramm: Welches Diagramm soll das Startdiagramm des Portals sein?
- Subsite Prefix: Jede SemTalk Online App bekommt ein individuelles Prefix. Dieses wird genutzt um die für jede Portalinstanz individuell die Einstellungen für den Benutzer auf dem Rechner zu cachen.


# Möglichkeiten zur Dateihaltung in der Microsoft Umgebung

Über das Dateihaltungskonzept von SemTalk Online im Detail kann auf der Seite [Möglichkeiten der Dateihaltung](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/SemTalk-Online-M%C3%B6glichkeiten-der-Dateihaltung) nachgelesen werden. Dort lassen sich auch Informationen über die zur Verfügung stehenden Möglichkeiten in der Microsoft 365 Umgebung finden.












