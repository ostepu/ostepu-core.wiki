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

## externer Zugriff auf Komponenten
### CGate (die Zugangskomponente)
Das Modul CGate stellt für einzelne interne Komponenten ein Interface bereit, welches nur festgelegte Aufrufe durchlässt und diese entweder ohne zusätzliche Zugangsbeschränkung weiterleitet oder eine HTTP-Authentifizierung verlangen kann.

Eine eingehende Anfrage besteht prinzipiell aus einem gewählten Profil, welches das Zugangsverfahren und die erlaubten Anfragen definiert. Zudem enthält die Anfrage die Zielkomponente und die Anfrage selbst. Ein abschließender optionaler Teil sind die möglichen Authentifizierungsdaten, entsprechend dem gewählten Zugangsverfahren.

Um eine Anfrage zu authentifizieren ruft CGate die Zugangsdefinitionen von DBGate ab, um einen externen Aufruf zunächst dahingehend zu prüfen, ob das korrekte Zugangsverfahren genutzt wurde und ob beispielsweise Nutzername und Passwort bei einer HTTP-Authentifizierung korrekt übermittelt wurden.

[[Home/Anbindung2.png]]

*A: Ablauf einer Anfrage*

Sofern der Zugang bewilligt wird, erfolgt eine Prüfung der aufgerufenen Komponente und des Befehls, wenn auch dieses Kriterium erfüllt wurde, wird die dahinter liegende interne Komponente mit dem eingehenden Befehl aufgerufen und das Resultat zurückgegeben. Der Entscheidungsablauf wird in Abbildung A gezeigt.

[[Home/Anbindung.png]]

*B: die Kommunikation eines externen Service mit OSTEPU*

In Abbildung B ist die Kommunikation eines externen Service SQaLibur mit OSTEPU zu sehen. Der Zugriff auf interne Komponenten erfolgt dabei stets über CGate.

## Komponentenbeschreibungen
| Übersicht | | | |
| :-: | :-: | :-: | :-: |
|[DBUser](../blob/master/DB/DBUser/info/de.md)|[DBCourse](../blob/master/DB/DBCourse/info/de.md)|[DBSelectedSubmission](../blob/master/DB/DBSelectedSubmission/info/de.md)|[DBSubmission](../blob/master/DB/DBSubmission/info/de.md)|
|[DBApprovalCondition](../blob/master/DB/DBApprovalCondition/info/de.md)|[DBBeispiel](../blob/master/DB/DBBeispiel/info/de.md)|[DBCourseStatus](../blob/master/DB/DBCourseStatus/info/de.md)|[DBExercise](../blob/master/DB/DBExercise/info/de.md)|
|[DBExerciseType](../blob/master/DB/DBExerciseType/info/de.md)|[DBExternalId](../blob/master/DB/DBExternalId/info/de.md)|[DBFile](../blob/master/DB/DBFile/info/de.md)|[DBGroup](../blob/master/DB/DBGroup/info/de.md)|
|[DBQuery2](../blob/master/DB/DBQuery2/info/de.md)|[LOOP](../blob/master/logic/LOOP/info/de.md)|[LProcessor](../blob/master/logic/LProcessor/info/de.md)|[DBSetting](../blob/master/DB/DBSetting/info/de.md)|[DBSession](../blob/master/DB/DBSession/info/de.md)|[DBExerciseFileType](../blob/master/DB/DBExerciseFileType/info/de.md)|[DBExerciseSheet](../blob/master/DB/DBExerciseSheet/info/de.md)|
|[DBInvitation](../blob/master/DB/DBInvitation/info/de.md)|[DBMarking](../blob/master/DB/DBMarking/info/de.md)|
