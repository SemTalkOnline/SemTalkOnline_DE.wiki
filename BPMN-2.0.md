# Überblick
Geschäftsprozesse werden in SemTalkOnline standardisiert mit Hilfe der Business "Process Model And Notation" beschrieben. Die BPMN ist derzeit aktuell als [BPMN 2.0](https://www.omg.org/spec/BPMN/2.0/) auf den Webseiten der ObjectManagementGroup (OMG) publiziert. 

# Kernelemente
Zur Beschreibung eines Geschäftsprozesses genügen einige wenige "Kernelemente", die im Folgenden aufgelistet und kurz erklärt sind
* **Ereignis** <BR>
Ereignisse beschreiben singuläre Vorkommnisse, die einen Geschäftsprozess steuern. Dazu zählen im wesentlichen ein Start- und ein Endeereignis, um
die Reichweite eines Geschäftsprozesses zu umreißen. Mit anderen Worten: Wann startet und wann endet ein Prozess.
Darüberhinaus kann es aber noch Zwischenereignisse geben, die ggf. einen Prozess auch unterbrechen können.
* **Aufgabe** <BR>
Eine Aufgabe ist ein Prozessschritt, der eine bestimmte Tätigkeit in einem Geschäftsprozess beschreibt. Die Aneinanderreihung von Aufgaben ergibt dann
den gesamten Prozess. Man kann daher (mit Ausnahme der ersten und der letzten Aufgabe) für jede Aufgabe einen Vorgänger und einen Nachfolger angeben.
In der Regel wird eine Aufgabe (mindestens) durch die Kombination eines Substantivs (Objekt) mit einem Verb (Methode) definiert, z.B. "Vorkommnis eintragen".
Aber auch die Erweiterung durch Hinzufügen einer so genannten Adverbialphrase ist möglich, etwa "Vorkommnis ins Logbuch eintragen", was dann zu mehr Klarheit im Verständnis einer Aufgabe führt. <BR>
**Hinweis / Best Practice:** In SemTalkOnline  sollte man die Adverbialphrase immer der Methode, also dem Verb zuschlagen.
* **Gateway / Verzweigung**
* **Fluss**
* **Swimlane (mit Rolle)**
