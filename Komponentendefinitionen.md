## Komponentendefinitionen

Der Aufbau einer Komponente wird in der zugehörigen `Components.json` beschrieben.

### Aufbau

- `name` Der Name der Komponente (dieser muss eindeutig sein)

- `version` Die Versionsnummer wird für die Überprüfung der `requirements` von Paketen (eventuell auch Komponente) benötigt. Dabei sollten die einzelnen Versionssegmente durch einen `.` (Punkt) getrennt werden. :exclamation: keine Verwendung :exclamation:

- `classFile` Sofern die Komponente auch als Objekt aufrufbar sein soll, muss der Name der Klassendatei und der Name der aufzurufenden Klasse angegeben werden.

- `className` Der Name der Hauptklasse, die Erzeugung einer Instanz der Klasse soll die Komponente auslösen

- `files` Hier können einzelne Dateien und Ordner, vom Grundverzeichnis ausgehend,aufgezählt werden. Dateien können durch `Pfad/Dateiname.Endung` und Ordner mittels `Pfad/Ordner/` der Komponente hinzugefügt werden.

- `type` Sofern es sich nicht um eine normale Definition handelt, kann hier der Typ `clone` zum verwenden einer Komponentenkopie angegeben werden.

- `base` Wenn es sich bei dieser Komponente um eine Kopier einer anderen Komponente handelt, muss die kopierte Komponente angegeben werden (Name), sodass deren Definition bei der Installation geladen werden kann.

- `baseURI` Für Kopien von Komponente (wenn diese eine ist), muss einer eindeutiger Aufrufpräfix angegeben werden.

- `option` Hier können eventuelle Einstellungsmöglichkeiten der Komponenten durch `,` (Komma) getrennt aufgelistet werden.

- `initialization` Dieser Wert kann auf 'virtual' gesetzt werden, sodass keine Komponenteninstallation angewendet wird (diese Komponente wird also irgendwie anderweitig eingerichtet).

- `links` Hier werden Verbindungen von dieser Komponente, zu anderen Komponenten, beschrieben (:exclamation: obwohl es ein Array ist, sollte hier nur ein Eintrag angegeben werden :exclamation:).

    - `name` Der Name des Ausgangs. Dieser Name wird von anderen Komponenten verwendet, wenn sich diese mit diesem Ausgang verbinden wollen.
    
    - `target` Hier kann eine einzelne Komponente oder eine Liste von Bezeichner genannt werden, zu denen sich diese Komponente an diesem Ausgang verbinden möchte. Die Aufzählung kann aber auch leer bleiben, sofern der Ausgang nur für das Anknüpfen anderer bereitgestellt werden soll.
    
    - `links` In diesem Bereich werden mögliche Aufrufe festgelegt, welche über diesen Ausgang abgewickelt werden können sollen. Sodass der Installationsassistent prüfen kann, ob eventuelle Zielkomponenten diese anbieten.


- `connector` Hier werden Verbindungen beschrieben, welche diese Komponente von anderen Komponenten zu sich selbst fordert.

   - `name` Der Name des Ausgangs der Komponente
    
    - `target` Der Name der Komponente, welche über den in `name` genannten Ausgang diese Komponente aufrufen soll


#### Beispiel

``` JSON
{
    "name": "SampleA",
    "version": "1.0",
    "classFile": "SampleA.php",
    "className": "SampleA",
    "files": [
        {"path": ".htaccess"},
        {"path": "SampleA.php"},
        {"path": "index.php"},
        {"path": "Commands.json"}
    ],
    "links": [
        {
            "name": "outA",
            "target": "SampleB",
            "links": [
                {
                    "method": "GET",
                    "path": "/callMe/:abc"
                }
            ]
        }
    ],
    "connector": [
        {
            "name": "outB",
            "target": "SampleC"
        }
    ]
}
```

[[Komponentendefinitionen/KomponentenDefinitionBeispiel.png]]

*B: `SampleC` ist über den Ausgang `outB` mit `SampleA` verbunden und `SampleA` über `outA` mit `SampleB`*


### Kopien

Es gibt Komponenten, welche die Definition weiterer Komponenten durch das hinzufügen eines eindeutigen Präfixes erlauben. Dabei kann die Kopie mitunter eigene Tabellen (auf Datenbanken bezogen) oder Pfade verwenden. Beispiele für solche kopierbare Komponenten sind `CAbstract` und `DBAttachment2`.

- `CAbstract` Diese Komponente erstellt lediglich eine `cconfig.json` Datei an dem unter `option` -> `confPath=Datei` angegebenen Ort, mit den zugehörigen Verbindungen.

- `DBAttachment2` Hierbei erhält die neue Komponente eigene Tabellen, entsprechend dem Muster `attachment_Komponentenname`.


#### Beispiel

``` JSON
{
  "name":"SampleA",
  "version":"1.0",
  "type":"clone",
  "base":"SampleB",
  "baseURI":"/sampleA",
  "option":"confPath=Assistants/sampleA_cconfig.json",
  "links":[
    {"name":"request","target":"","links":[]}
  ]
}
```

[[Komponentendefinitionen/VererbungBeispiel.png]]

*A: `SampleA` ist eine Kopie von `SampleB`, wobei Sample A einen zusätzlichen Ausgang `request` definiert*

