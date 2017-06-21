
Weil die Seiten der Benutzerschicht nicht Komponentenorientiert entwickelt wurden, gibt es sogenannte `Einstiegspunkte`.
Damit können Komponenten Inhalte direkt in die Templates einspeisen und erhalten dazu Umgebungsdaten von den Templates (also das Model).

## Einstiegspunkte definieren

Die Seiten der Benutzerschicht können Einsteigspunkte definieren, über welche dann verbundene Komponenten angefragt werden. Dazu wird
die `Assistants/pageLib.php` verwendet.

Dabei erhält nun jedes Template eine eigene zugehörige Komponente, zu welcher sich andere Komponenten verbinden können.

:exclamation: Achtung: Sie müssen diese Komponente auch in ein Paket eintragen/registrieren (siehe [Komponenten-erstellen](Komponenten-erstellen))

``` JSON
{
  "name":"UINavigation",
  "version":"1.0",
  "type":"clone",
  "base":"CAbstract",
  "baseURI":"/uinavigation",
  "option":"confPath=UI/include/Navigation/uinavigation_cconfig.json",
  "links":[
    {"name":"getContent","target":"","links":[]},
    {"name":"getStudentContent","target":"","links":[]},
    {"name":"getTutorContent","target":"","links":[]},
    {"name":"getLecturerContent","target":"","links":[]} ,
    {"name":"getAdminContent","target":"","links":[]}    
  ]
}
```
*UI/include/Pages/UINavigation.json*

Diese Komponentendefinition (siehe [Komponentendefinitionen](Komponentendefinitionen)) erzeugt nun eine Komponente `UINavigation`, mit dem
Aufrufpfad `/uinavigation` und dem Speicherort `UI/include/Navigation/uinavigation_cconfig.json`.

Zudem definiert Sie die Einstiegspunkte `getContent`, `getStudentContent`, `getTutorContent`, `getLecturerContent` und `getAdminContent`. An diese
können sich nun andere Komponenten (über ihre `Component.json`=&gt;`connector`) anhängen und aufrufen lassen.

:exclamation: Achtung: Sie müssen die Komponenten auch über die Installationsassistenten als Komponente installieren, sodass sie wirksam wird

Jetzt können wir den Ort des Einstiegspunktes in unserem Template (hier UI/include/Navigation/Navigation.template.html) festlegen und aufrufen.

Zunächst muss die Konfiguration der Komponente geladen werden (hier `uinavigation_cconfig.json`). Diese enthält die Definition der Einsteigspunkte und die
anzufragenden Komponenten.

``` PHP
<?php $pageComponent = pageLib::loadConf(dirname(__FILE__).'/uinavigation_cconfig.json'); ?>
```
*Auszug aus UI/include/Navigation/Navigation.template.html*

In `$pageComponent` ist nun die Definition enthalten.

``` PHP
<?php // gibt den Inhalt des getContent-Eingangs aus
    echo pageLib::getContent('getContent', $this->content, $pageComponent); ?>
```
*Auszug aus UI/include/Navigation/Navigation.template.html*

Für jeden Einstiegspunkt aus unserer Komponentendefinition (sogar doppelt) können wir nun ein `pageLib::getContent` aufrufen und dabei
den Namen des Einsteigspunktes übergeben, ein Array mit Daten für die Zielkomponente und die zugehörige Definition in `$pageComponent`.

## Einsteigspunkte nutzen
    
Wir können die definierten Einsteigspunkte einer Seite nun durch jede Komponente verwenden.    

Dazu tragen wir nun zunächst in unserer `Component.json` eine entsprechende Verbindung zum anvisierten Einstiegspunkt ein.

``` JSON
"connector":[
    {
        "name": "getContent",
        "target": "UINavigation",
        "links": [
            {"path": "/view/button/help", "priority": "150"}
        ]
    }]
```
*Auszug aus der vendor/LGitLab/Component.json von LGitLab*

In diesem Beispiel wurde das Template der Navigationsleiste (`UINavigation`) ausgewählt, mit dem Einstiegspunkt `getContent`. Zudem
wurden `UINavigation` mitgeteilt, dass sie uns dazu mit `GET /view/button/help` aufrufen soll. Die Priorität erlaubt uns dabei die Reihenfolge
der Aufrufe (falls andere Komponenten auch an diesem Eingang hängen) zu beinflussen (ein kleinerer Wert bedeutet eine frühere Ausführung, Standardwert: 100).

Nun müssen wir unser Komponente noch um den neuen Befehl `/view/button/help` erweitern.
Dazu wird die `Commands.json` angepasst und um die Methode `getHelpButton` erweitert (siehe [Aufrufdefinitionen](Aufrufdefinitionen)).

``` JSON
{
    "name": "getHelpButton",
    "outputType": "binary",
    "inputType": "",
    "method": "GET",
    "path": "/view/button/help"
}
```
*Auszug aus der vendor/LGitLab/Commands.json von LGitLab*

Die `Commands.json` definiert nun einen Aufruf `GET /view/button/help` (mit unbehandelter Rückgabe) für unsere Komponente.

Jetzt kann die Funktionalität des Aufrufs implementiert werden. Dazu wird die Hauptdatei der Komponente um die Methode `getHelpButton` erweitert.
Diese liefert ein assoziatives Array mit dem Feld `content` zurück, welches den HTML-Text enthält, welcher an der ausgewählten Stelle
im Template ausgegeben werden soll.

``` PHP
public function getHelpButton( $callName, $input, $params = array() )
{
    $data = json_decode($input, true);
    $res = array('content'=>'');
    if (isset($data['cid'])){
        $URL = $data['externalURI']."/vendor/LGitLab/submit/course/".$data['cid'];
        $content = "<li><a href='{$URL}' class='plain image-button exercise-sheet-images' target='popup' onclick=\"window.open('{$URL}', 'popup', 'width=700,height=600,scrollbars=yes,location=no,directories=no,menubar=no,toolbar=no,status=no,resizable=yes')\" title='info' target='_blank'>GitLab-Hilfe</a></li>";
    
        $res = array('content'=>$content);
    }
    return Model::isOk(json_encode($res)); 
}
```
*Auszug aus der vendor/LGitLab/LGitLab.php von LGitLab*

Die Methode `getHelpButton` parst nun die vom Template übergeben Daten (`$data = json_decode($input, true);`) und erzeugt anhand derer 
eine Schaltfläche für eine Hilfeseite. Der Text wird anschließend zurückgegeben (`return Model::isOk(json_encode($res)); `).