## Paketdefinitionen

Sie können Komponenten und andere Dateien zu Paketen zusammenstellen, indem Sie eine entsprechende Definition im `/install/packages` Ordner erstellen (im `json` Format). Der Installationsassistent wird diese selbstständig erkennen und verwenden.

### Aufbau

Die Definition erfolgt im `json` Format.

- `name` Der Name des Pakets wird im Installationsassistenten angezeigt

- `version` Die Versionsnummer wird für die Überprüfung der `requirements` benötigt. Dabei sollten die einzelnen Versionssegmente durch einen `.` (Punkt) getrennt werden.

- `versionDate` Ein zur Versionsnummer zugehöriges Datum \nicht

- `author` Der Verfasser des Pakets/ der Komponenten (eventuell eine Aufzählung) \nicht

- `sourceURL` Die Quelladresse des Pakets \nicht

- `updateURL` Diese Adresse sollte Aktualisierungsinformationen bereitstellen \nicht

- `requirements` Die Voraussetzungen sollen Mindestanforderungen an das übrige System beschreiben. Dabei können derzeit lediglich andere Pakete als Voraussetzung bestimmt werden.

    - `type` Als Typ ist lediglich `plugin` möglich
    
    - `name` Der Name des entsprechenden Komponente/Paket, welches die Voraussetzung bilden soll
    
    - `version` eine eventuelle Versionsnummer der Komponente oder des Pakets, welche mindestens erfüllt sein muss.

- `files` Hier können einzelne Dateien und Ordner, vom Grundverzeichnis ausgehend,aufgezählt werden. Dabei sollte auch die Definitionsdatei des Paketes enthalten sein. Dateien können durch `Pfad/Dateiname.Endung` und Ordner mittels `Pfad/Ordner/` dem Paket hinzugefügt werden.

- `components` Hier können Komponentendefinitionen aufgelistet werden, deren Inhalt verwendet werden soll.

    - `conf` Dieses Feld gibt die Adresse der Definition, vom Grundverzeichnis aus, an.

#### Beispiel

ostepu-db.json
``` JSON
{
  "name":"OSTEPU-DB",
  "version":"0.3",
  "versionDate":"19.04.2015",
  "author":"",
  "sourceURL":"",
  "updateURL":"",
  "requirements":[{"type":"plugin","name":"CORE","version":"0.2"}],
  "files":
    [
      {"path":"Plugins/ostepu-db.json"},
      {"path":"Assistants/"},
      {"path":"DB/.htaccess"}
    ],
  "components":
    [
      {"conf":"DB/DBCourse/Component.json"},
      {"conf":"DB/DBCourseStatus/Component.json"},
      {"conf":"DB/DBExercise/Component.json"}
    ]
}
```