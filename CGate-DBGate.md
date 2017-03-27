## Der externe Zugriff auf Komponenten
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

## die Konfiguration von CGate

Die Zugangsdaten setzen sich aus dem `Profil`, der `Zugangsmethode` und den `Regeln` zusammen.

[[CGate/dbgate.png]]

Dabei besitzt ein `Profil` stets mehrere `Zugangsmethoden` und `Regeln`, sodass die Regeln beispielsweise jedoch nicht für mehrere Profile verwendet werden können. Wenn man eine Regel oder Zugangsmethode für mehrere Profile verwenden möchte, dann müssen die Einträge entsprechend kopiert und an das Profil gehangen werden. Damit soll verhindert werden, dass Regeln beispielsweise ohne das Wissen anderer Profile geändert werden und sich damit auf mehrere Profile auswirken, wodurch es zu Sicherheitsproblemen kommen könnte.

### Profile

[[CGate/gateprofile.png]]

[[CGate/gateprofileA.png]]


### Authentifizierungsmethoden
[[CGate/gateauth.png]]
[[CGate/gateauthNoAuth.png]]
[[CGate/gateauthHttpAuth.png]]
[[CGate/gateauthTokenAuth.png]]

### Regeln
[[CGate/gaterule.png]]
[[CGate/gateruleA.png]]
[[CGate/gateruleB.png]]
