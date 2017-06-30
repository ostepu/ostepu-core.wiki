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

:exclamation: Wichtig: Wenn diese Profile über den Installationsassistenten synchronisiert werden, dann werden existierende Profile vor dem Überschreiben zunächst gelöscht.

:exclamation: Wichtig: Wenn Sie ein Profil hinzufügen oder löschen bzw. neue Komponenten über die Regeln ansprechen, dann muss die Komponenteninstallation im Installationsassistenten erneut ausgeführt werden, weil hierbei zusätzliche Komponenten erzeugt werden.
Dabei wird immer eine Komponente als Kombination aus Profil+Komponente erstellt. Wenn ein Profil dann bereits ein solches Interface für eine Komponente besitzt, dann können beliebig weitere Regeln zwischen diesem Profil und dieser Komponente definiert werden.

### Profile

Das oberste Element ist das Profil, welches einen eindeutigen Namen besitzen muss, dieser wird später auch in dem Aufruf verwendet. Wenn also beispielsweise `http://meineURL/uebungsplattform/DB/CGate/interface/public/CHelp/status` aufgerufen wird, dann ist `public` hierbei der Name des Profils.

[[CGate/gateprofile.png]]

Die Profile werden in der Datenbanktabelle `gateProfile` für die gesamte Plattform verwaltet.

[[CGate/gateprofileA.png]]

Zum Anlegen eines neuen Profils ist prinzipiell nur ein neuer Name `GP_name` notwendig, die `GP_id` wird automatisch vergeben. Wenn man anderen mitteilen möchte, dass die Regeln dieses Profils nicht nachbearbeitet werden sollten, dann kann `GP_readonly` gesetzt werden (ist nur eine Konvention und wird vor allem durch den Installationsassistenten verwendet, welcher Profileinträge von Komponenten einsammelt und damit sicherstellen will, dass kein Mensch in seinen Daten herum werkelt).

#### Standardprofile

Es gibt bereits Profilbezeichnungen, welche durch Komponenten befüllt und mit einer gewissen Absicht angelegt werden.

##### public

Das Profil `public` ist für Aufrufe vorgesehen, welche unbedenklich ohne Authentifizierung aufgerufen werden können.
Zu diesem Profil wird durch den Installationsassistenten bereits eine Authentifizierung mit `noAuth` eingetragen, sodass die hier enthaltenen Befehle auch direkt genutzt werden können.

Beispiel für solche Befehle sind:

GET http://meineURL/uebungsplattform/DB/CGate/interface/public/CHelp/status
Dieser Befehl erlaubt die Abfrage, ob die Übungsplattform erreichbar ist und die Datenbank auch angefragt werden kann.

GET http://meineURL/uebungsplattform/DB/CGate/interface/public/CSystem/timestamp
Wenn man den aktuellen Zeitstempel erhalten möchte oder einfach nur einen Aufruf als Platzhalter benötigt.

GET http://meineURL/uebungsplattform/DB/CGate/interface/public/CHelp/help/:path+
Diese Aufrufe erlauben den Zugriff auf die Dateien des Hilfesystems.

GET http://meineURL/uebungsplattform/DB/CGate/interface/public/FSBinder/:signature/:folder/:a/:b/:c/:file/:filename
Damit man die Dateien des Dateisystems abfragen kann (wobei man hierbei einen von OSTEPU generierten Link mit Signatur benötigt).

##### readonly

Die Befehle in diesem Profil sollen Anfragen sein, welche den Zustand des Systems nicht ändern.

##### general

Dieses Profil enthält die Befehle von `readonly` und zusätzlich auch schreibende Aufrufe.

##### develop

Das Profil `develop` umfasst die Befehle von `general` und auch die Systemaufrufe der Komponenten, über welche die Installation dieser vorgenommen werden.

##### Komponentenaufrufe in die Standardprofile eintragen

Die Komponenten können ihre Befehle auch direkt in die Standardprofile oder andere Profile eintragen (auch selbst erstellte). Dazu gibt es im
Installationsassistenten ein entsprechendes Segment, welches mit der Komponente `TApiConfiguration` arbeitet und darüber externe
Profildefinitionen einsammelt und merged.

Sie müssen dazu zunächst die Definition Ihrer Komponente (siehe [Komponentendefinitionen](Komponentendefinitionen)) erweitern und dafür sorgen, dass `TApiConfiguration` sie über dessen Ausgang `getComponentProfiles` aufruft.

``` JSON
"connector": [
    {
        "name": "getComponentProfiles",
        "target": "TApiConfiguration"
    }
]
```
*Auszug aus der DB/CSystem/Component.json*

Nun müssen wir den benötigten Befehl `GET /api/profiles` auch in unserer Komponente anbieten, sodass dazu die `Commands.json` angepasst werden muss (siehe [Aufrufdefinitionen](Aufrufdefinitionen)).

``` JSON
{
    "name": "getApiProfiles",
    "outputType": "GateProfile",
    "inputType": "",
    "method": "GET",
    "path": "/api/profiles"
}
```
*Auszug aus der DB/CSystem/Commands.json*

Wir können jetzt in die Hauptdatei unserer Komponente die Methode `getApiProfiles` mit dem Rückgabetyp `GateProfile` (als Array) einbauen.
    
``` PHP
public function getApiProfiles( $callName, $input, $params = array() )
{   
    // wir wollen den Namen unserer Komponente nicht immer schreiben müssen, daher speichern wir ihn hier in $myName
    $myName = $this->_component->_conf->getName();
    // Sie können damit auch Profile/Regeln für andere Komponenten definieren und übermitteln
    
    $profiles = array();
    $profiles['readonly'] = GateProfile::createGateProfile(null,'readonly'); // für das readonly-Profil
    
    // hier wird der einzige Befehl dieser Komponente als erlaubte Regel aufgenommen (GET /timestamp)
    $profiles['readonly']->addRule(GateRule::createGateRule(null,'httpCall',$myName,'GET /timestamp',null));
    
    $profiles['general'] = GateProfile::createGateProfile(null,'general');
    $profiles['general']->setRules($profiles['readonly']->getRules()); // übernimmt alle aus readonly
    
    $profiles['develop'] = GateProfile::createGateProfile(null,'develop');
    $profiles['develop']->setRules(array_merge($profiles['general']->getRules(), $this->_component->_com->apiRulesDevelop($myName))); // übernimmt alle aus general

    $profiles['public'] = GateProfile::createGateProfile(null,'public');
    $profiles['public']->addRule(GateRule::createGateRule(null,'httpCall',$myName,'GET /timestamp',null));
    return Model::isOk(array_values($profiles));
}
```
*Auszug aus der DB/CSystem/CSystem.php*

### Authentifizierungsmethoden

Damit ein Befehl ausgelöst werden kann, muss eine entsprechende Anmeldung bei CGate erfolgen. Man kann also Profile und Regeln anlegen, welche aber ohne eine konkrete Authentifizierung nicht funktionsfähig sind.

[[CGate/gateauth.png]]

Die Zugänge werden in der Datenbanktabelle `gateauth` gespeichert.

Es gibt mehrere Zugangsverfahren, dabei gilt ein Zugang stets nur für ein einzelnes Profil. Wenn man also einen Zugang für mehrere Profile verwenden möchte, so muss der Eintrag entsprechend kopiert werden. 

Sie müssen grundsätzlich die `GP_id` angeben, welche eine ID eines `gateprofile` sein muss. Die `GA_id` wird dagegen automatisch vergeben.

#### keine Authentifizierung

Wenn man für seine Befehle keine zusätzliche Authentifizierung (`GA_type = noAuth`) möchte, so kann man `noAuth` wählen.

[[CGate/gateauthNoAuth.png]]

Dabei sind natürlich trotzdem nur die festgelegten Regeln der `gateRule` über diese Profil erlaubt.

#### die HTTP-Authentifizierung

Die Verwendung der HTTP-Authentifizierung (`GA_type = httpAuth`) stellt eine Kombination aus Nutzername und Passwort dar, dabei ist zu beachten, dass das Passwort hierbei im Klartext in der Tabelle gespeichert ist.

[[CGate/gateauthHttpAuth.png]]

Dabei ist `GA_login` der Benutzername und `GA_password` das Passwort des Nutzers.

Sie finden weitere Informationen zu diesem Zugangsverfahren unter https://de.wikipedia.org/wiki/HTTP-Authentifizierung

#### ein Token

Die Authentifizierung (`GA_type = tokenAuth`) über ein Token erfolgt, indem Sie den Token unter `GA_login` im Header Ihrer Anfrage unter `PRIVATE-TOKEN` übermitteln.

[[CGate/gateauthTokenAuth.png]]

Damit ist also in `GA_login` der gewollte Token einzutragen, dieser kann bis zu 120 Zeichen lang sein 

### Regeln

Eine Regel grenzt die aufrufbaren Befehle ein. Dabei würde beispielsweise in einem Aufruf `http://meineURL/uebungsplattform/DB/CGate/interface/public/CHelp/status` der eigentliche Aufruf aus `/CHelp/status` bestehen.
Es wäre dann `CHelp` die aufzurufende Komponente und `/status` der eigentliche Befehl wäre.

Die Regeln werden in der Datenbanktabelle `gaterule` verwaltet. Sie müssen beim Anlegen einer neuen Regel immer die `GP_id` angeben, welche sich auf ein `gateprofile` bezieht. Die `GR_id` wird automatisch vergeben.

[[CGate/gaterule.png]]

Es werden derzeit nur sogenannte `httpCall` unterstützt, welche überwiegend aus festen Bestandteilen bestehen und `:Platzhaltern`, sowie `(/optionalem)` und `:beliebigem+`.
Dabei besteht der `GR_content` immer aus `METHODE BEFEHL`. Es wird also eine HTTP-Methode mit einem aufrufbaren Befehlsmuster angegeben.

Dazu wollen wir uns zwei Beispiele ansehen.

[[CGate/gateruleA.png]]

Die erste Regel erlaubt den Aufruf der `CHelp` Komponente mit dem festen Befehl `/status` und der HTTP-Methode `GET`.

[[CGate/gateruleB.png]]

Die zweite Regel enthält den einfachen Platzhalter `:procedure`, hierbei kann beliebiges eingesetzt werden (der Name procedure soll das Lesen nur einfacher machen).
Zudem enthält er einen optionale Anteil `(/:params+)` mit dem beliebig langen Bestandteil `:params+` (dabei ist params der Name des Platzhalters).