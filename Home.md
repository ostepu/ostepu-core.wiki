Das System wurde 2013 vordergründig durch die Martin-Luther-Universität Halle-Wittenberg als Folgesystem einer bis dahin bestehenden Plattform entwickelt, zur Verwaltung von Übungsaufgaben, Übungsgruppen und Einsendungsbewertungen. Dabei begreift sich das System nicht als umfangreiche Lernplattform, sondern eher als Übungsverwaltung.

Zudem profitiert das System von der langjährigen Erfahrung, auf diesem Gebiet, sodass von Anfang an eine modulare Entwicklung im Vordergrund stand. Die Betreuung und Weiterentwicklung erfolgt dabei durch wechselnde Mithelfende und langfristig eher sporadisch, sodass die verwendeten Technologien auf einen längeren wartungsfreien Betrieb abzielen.

[[Home/Schichtenarchitektur_strikt.png]]

*C: das Schichtenmodell von OSTEPU*

Das System unterteilt seine Bestandteile dabei zunächst logisch, wie in Abbildung C dargestellt, innerhalb einer Schichtenarchitektur, welche eigene Entwicklungsgruppen darstellen und damit durchaus unterschiedlich in ihrer konkreten Umsetzung sind.

Ein großer Teil der inneren Logik besteht dabei aus voneinander getrennten Mikroservices, welche eine feste, klar abgegrenzte Aufgabe erledigen, sodass größere Aufgaben, wie in Abbildung D dargestellt, durch die Verschaltung kleinerer Module erledigt werden.

[[Home/Aufgabe2.png]]

*D: die Bearbeitung einer Aufgabe in OSTEPU*

## interner Zugriff auf Komponenten
Die Kommunikation zwischen den Komponenten basiert auf einer REST-Schnittstelle. Dadurch ist die interne Schnittstelle identisch zur äußeren. Dabei kommunizieren die Komponenten auf dem Server von OSTEPU also gleichermaßen mit externen Komponenten, sodass wir diese prinzipiell auch für die Kommunikation zwischen OSTEPU und eines anderen Service verwenden können.

Wir wollen nun ein kleines Beispiel für eine lesende ``GET`` Anfrage betrachten.
Dazu wollen wir die Daten des Nutzers mit der ``userId=1`` ermittelt. Die zuständige Komponente wäre dabei die Datenbankkomponente ``DBUser``, welche die Adresse ``http://localhost/ostepu/DB/DBUser`` besitzt. Wir können dort nun unsere eigentliche Anfrage ``user/user/1`` stellen. Dabei hat dieser Abfrageteil den Aufbau ``Rückgabetyp/Bedingung/Wert``.

Die konkrete Anfrage sieht dann wie nachfolgend aus.
``GET http://localhost/ostepu/DB/DBUser/user/user/1``

Die Antwort der Komponente erfolgt dann mithilfe von HTTP-Statuscodes und durch JSON kodierte Inhalte.

``` JSON
{
    "id": "1",
    "userName": "till",
    "email": "till@email.de",
    "firstName": "Till",
    "lastName": "Uhlig",
    "flag": "2",
    "password": "9f86d081884c7d6...",
    "failedLogins": "17",
    "courses": [{
        "status": "3",
        "course": {
            "id": "1",
            "name": "Bengalisch II",
            "semester": "SS 11",
            "defaultGroupSize": "1"
        }
    }]
}
```
*C: ein JSON kodiertes Nutzerobjekt*

Die Abbildung C zeigt nun jene Antwort unserer zuvor gestellten Anfrage für die Daten des Nutzers mit der ``userId=1``. Dabei wurde hier zur Vereinfachung nur der Antwortkörper angegeben.

## Komponentenbeschreibungen
| Übersicht | | | |
| :-: | :-: | :-: | :-: |
|[CAbstract](../blob/master/DB/CAbstract/info/de.md)|[CContent](../blob/master/UI/CContent/info/de.md)|[CControl](../blob/master/DB/CControl/info/de.md)|[CGate](../blob/master/DB/CGate/info/de.md)|
|[CHelp](../blob/master/DB/CHelp/info/de.md)|[CSystem](../blob/master/DB/CSystem/info/de.md)|[CUIHelp](../blob/master/DB/CUIHelp/info/de.md)|[DBApprovalCondition](../blob/master/DB/DBApprovalCondition/info/de.md)|
|[DBAttachment](../blob/master/DB/DBAttachment/info/de.md)|[DBAttachment2](../blob/master/DB/DBAttachment2/info/de.md)|[DBBeispiel](../blob/master/DB/DBBeispiel/info/de.md)|[DBChoice](https://github.com/ostepu/ostepu-forms/blob/master/vendor/forms/DBChoice/info/de.md)|
|[DBControl](../blob/master/DB/DBControl/info/de.md)|[DBCourse](../blob/master/DB/DBCourse/info/de.md)|[DBCourseStatus](../blob/master/DB/DBCourseStatus/info/de.md)|[DBExercise](../blob/master/DB/DBExercise/info/de.md)|
|[DBExerciseFileType](../blob/master/DB/DBExerciseFileType/info/de.md)|[DBExerciseSheet](../blob/master/DB/DBExerciseSheet/info/de.md)|[DBExerciseType](../blob/master/DB/DBExerciseType/info/de.md)|[DBExternalId](../blob/master/DB/DBExternalId/info/de.md)|
|[DBFile](../blob/master/DB/DBFile/info/de.md)|[DBForm](https://github.com/ostepu/ostepu-forms/blob/master/vendor/forms/DBForm/info/de.md)|[DBGate](../blob/master/DB/DBGate/info/de.md)|[DBGroup](../blob/master/DB/DBGroup/info/de.md)|
|[DBInvitation](../blob/master/DB/DBInvitation/info/de.md)|[DBMarking](../blob/master/DB/DBMarking/info/de.md)|[DBNotification](../blob/master/DB/DBNotification/info/de.md)|[DBOOP](../blob/master/DB/DBOOP/info/de.md)|
|[DBProcess](../blob/master/DB/DBProcess/info/de.md)|[DBQuery2](../blob/master/DB/DBQuery2/info/de.md)|[DBRedirect](../blob/master/DB/DBRedirect/info/de.md)|[DBSelectedSubmission](../blob/master/DB/DBSelectedSubmission/info/de.md)|
|[DBSession](../blob/master/DB/DBSession/info/de.md)|[DBSetting](../blob/master/DB/DBSetting/info/de.md)|[DBSubmission](../blob/master/DB/DBSubmission/info/de.md)|[DBTransaction](../blob/master/DB/DBTransaction/info/de.md)|
|[DBUser](../blob/master/DB/DBUser/info/de.md)|[FSBinder](../blob/master/FS/FSBinder/info/de.md)|[FSControl](../blob/master/FS/FSControl/info/de.md)|[FSCsv](../blob/master/FS/FSCsv/info/de.md)|
|[FSFile](../blob/master/FS/FSFile/info/de.md)|[FSPdf](../blob/master/FS/FSPdf/info/de.md)|[FSZip](../blob/master/FS/FSZip/info/de.md)|[LAttachment](../blob/master/logic/LAttachment/info/de.md)|
|[LController](../blob/master/logic/LController/info/de.md)|[LCourse](../blob/master/logic/LCourse/info/de.md)|[LExercise](../blob/master/logic/LExercise/info/de.md)|[LExerciseSheet](../blob/master/logic/LExerciseSheet/info/de.md)|
|[LExtension](../blob/master/logic/LExtension/info/de.md)|[LFile](../blob/master/logic/LFile/info/de.md)|[LForm](https://github.com/ostepu/ostepu-forms/blob/master/vendor/forms/LForm/info/de.md)|[LFormPredecessor](../blob/master/logic/LFormPredecessor/info/de.md)|
|[LFormProcessor](../blob/master/logic/LFormProcessor/info/de.md)|[LGetSite](../blob/master/logic/LGetSite/info/de.md)|[LGitLab](https://github.com/tilluhlig/ostepu-LGitLab-core/blob/master/info/de.md)|[LMarking](../blob/master/logic/LMarking/info/de.md)|
|[LOOP](../blob/master/logic/LOOP/info/de.md)|[LProcessor](../blob/master/logic/LProcessor/info/de.md)|[LSubmission](../blob/master/logic/LSubmission/info/de.md)|[LTutor](../blob/master/logic/LTutor/info/de.md)|
|[MarkingTool2](../blob/master/UI/MarkingTool2/info/de.md)|