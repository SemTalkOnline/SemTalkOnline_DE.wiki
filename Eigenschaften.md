Alle Modellelemente in SemTalk Online haben Eigenschaften, mit denen sie näher beschrieben werden können.

# Den Eigenschaften Dialog öffnen

Es gibt 2 Möglichkeiten den Eigenschaften Dialog zu öffnen:
* Rechtklick auf ein Element --> "Eigenschaften"
![EigenschaftenKontext](https://user-images.githubusercontent.com/105418212/201144908-992ea01b-d0d4-43f8-aeb3-6f323b2e7ce9.PNG)
* Ein Elemente selektieren --> Menüeintrag "Objekt" --> "Eigenschaften"
![EigenschaftenMenü](https://user-images.githubusercontent.com/105418212/201144992-f8d57dd5-e152-4749-960d-95c742d67db2.PNG)

# Inhalt vom Eigenschaften Dialog

Grundsätzlich besteht der Dialog aus mehreren Tabs. Diese können sich jedoch je nach selektiertem Element unterscheiden.
**Der Tab "Allgemein"** ist allerdings immer vorhanden.
Er beinhaltet immer wenigstens ein Feld zur Benennung und ein Kommentarfeld. Elemente die zu einem Prozessfluss gehören, habe außerdem noch eine Gliederungsnummer und, wenn es sich um Prozessaufgaben handelt, gibt es auch die Möglichkeit Hyperlinks anzuhängen oder Verfeinerung zu erstellen. (Siehe Screenshot einer BPMN Aufgabe)

![EigenschaftenDialog](https://user-images.githubusercontent.com/105418212/201147020-480429b5-8360-4b69-8d7a-11a00dfb925a.PNG)




**General - Name**: **Object** names must consist of letters and numbers. Other characters (e.g. periods, slashes, underscores, colons, etc.) are not allowed. 
When you name an **Object**, after dragging and dropping it onto a **Diagram**, the name you gave the Object will automatically be added to the **Properties** Name.

**General - Index**: This is the Task Index number for the Object as it related to other Task Objects. SemTalk automatically assigns an Index number but this number can be edited to correspond existing organizational indexing numbers.

**General - Comment**: Comments can be added to Objects. Connect the Comment Object to the Task that contains a Comment to see the Comment on your Diagram.

![](https://github.com/SemTalkOnline/SemTalkOnline/blob/main/images/Properties_Comment5.png)

**General - Refinement**: 

![](https://github.com/SemTalkOnline/SemTalkOnline/blob/main/images/Refinement.png)

In Business Process Diagrams, Tasks can be broken down into Subtasks using the Refine or Refinement command. When you select Refinement in a Task right-click menu, a new Business Process Diagram will be opened that is linked to the higher level Task. The newly created Diagram will automatically be given the name of the Task that is being refined. The Properties - Refinement command allows you to Create, Delete or Edit Refinements.

General - Hyperlinks: Internal and external Hyperlinks can be attached to Objects.


**Simulation**:

* BPMN,
* HumanResource, and
* Audit

**Vocabulary** naming option
SemTalk structured naming convention for naming Tasks is found by useing the right mouse click Vocabulary . Almost all processes (work-steps) have names that consist of a verb and a noun. For example, the process step 'Send Invoice' is the verb 'Send' and the noun 'Invoice'. SemTalk allows users to create libraries of these verbs and nouns so that all modeling projects remain consistent; interfaces that define information flows remain consistent; and so that central repositories of terms can be created that allow modelers to import/ export key data terms to and from these libraries.

Right-mouse click on a new Task and select Vocabulary.

![](https://github.com/SemTalkOnline/SemTalkOnline/blob/WebSite/images/Vocabulary_2.png)
