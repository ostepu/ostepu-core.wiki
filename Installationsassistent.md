
Der Installationsassistent ist modular aufgebaut und kann daher gut erweitert werden. Dabei wird jeder Bestandteil als sogenanntes
`Segment` betrachtet. Man findet diese unter `install/segments`. Dabei stellt jeder Ordner ein eigenes `Segment` dar.
Wenn ein solches Segment durch den Installationsassistenten von einer externen Quelle installiert werden soll, dann sollte
der Entwickler den Zielordner mit einem `ext_` versehen, sodass dieser durch die `.gitignore` ausgeblendet werden kann.

## Ein neues Segment anlegen

Wir wollen nun ein neues Segment entwicklen, welches durch den Installationsassistenten hinzugefügt werden soll (also unter Systembestandteile
ausgewählt werden kann) und den Namen `myNewSegment` tragen soll. Dabei soll `myNewSegment` ein eigenständiges Git-Projekt sein,
welches idealerweise auf Github verwaltet wird.

Sie legen also zunächst ein neues Repository auf GitHub an. Wir geben ihm hier die Beispieladresse `http://github.com/myname/mynewsegment`.


### das neue Segment bei OSTEPU registrieren

Jedes Segment des Installationsassistenten, jede externe Bibliothek oder von exter hinzugefügte Komponenten müssen bei dem
Hauptprojekt `OSTEPU-core` angemeldet werden. Dazu gibt es die Paketdateien unter `install/packages/`, welche die Definitionen
der Pakete enthalten. Dabei können mehrere Bestandteile stets in einer Paketdatei zusammengefasst werden. Dazu könnte man also 
Komponenten oder Erweiterungen des Installationsassistenten in einem Paket installieren.

Für unsere Erweiterung müssen wir nun also eine neue Datei `mynewsegment.json` anlegen und diese im Hauptprojekt `https://github.com/ostepu/ostepu-core`
unter `install/packages/mynewsegment.json` unterbringen.

Der Inhalt könnte wie nachfolgend aussehen.

``` JSON
{
    "name": "MyNewSegment",
    "version": "0.1.0",
    "versionDate": "17.05.2017",
    "requirements": [],
    "description":{"de":"meine Beschreibung"},
    "descUrl":"http://github.com/myname/mynewsegment",
    "files": [
        {
            "path": "install/segments/ext_mynewsegment/",
            "type": "git",
            "params": {
                "name": "mynewsegment-install",
                "branch": "master",
                "URL": "http://github.com/myname/mynewsegment",
                "path": "install/segments/ext_mynewsegment/"
            }
        }
    ]
}
```

Wenn Sie weitere Informationen dazu suchen, finden Sie diese auf der Wiki-Seite zum Thema [Paketdefinitionen](Paketdefinitionen).

[[Installationsassistent/mynewsegmentPackage.png]]

*A: das neue Paket kann bereits installiert werden*

Wenn das Paket entsprechend beim Hauptprojekt `OSTEPU-core` hinterlegt wurde, dann können wir es bereits im Installationsassistenten
sehen (Abbildung A) und auch herunterladen lassen. Wenn Sie die Plattform lokal betreiben, dann können Sie die Entwicklung des Segments
natürlich auch aus dem Ordner `install/segments/ext_mynewsegment/` heraus weiter betreiben (dieser enthält ja dann auch ein Git-Repository).

### Aufbau des Segments

Der Ordner `install/segments/ext_mynewsegment/` kann nun mit den nötigen Dateien befüllt werden.

#### segment.json

Die `segment.json` beschreibt das Segment, sodass der Installationsassistent weiß, was er damit anfangen soll. Sie erstellen
dazu in Ihrem Repository die Datei `segment.json` und befüllen sie mit dem nachfolgenden Beispiel.

``` JSON
[{
    "name": "myNewSegment",
    "author": "dein Name",
    "version": "1.0",
    "instructions": {
        "type": "php",
        "params": {
            "run": "include",
            "file": "myNewSegment.php",
            "className": "myNewSegment"
        }
    }
}]
```

*segment.json*

Diese sagt dem Installationsassistenten nun, dass es hier ein Segment mit dem Namen `myNewSegment` gibt, welches er per include (run) einbinden soll
(aus der Datei `myNewSegment.php`), mit dem Klassennamen `myNewSegment`.

Der Aufbau der Datei sieht wie nachfolgend aus:

- `name` der Name des Segments

- `author` der Name des Autors

- `version` eine Versionsnummer

- `instructions` hier folgen die Aufrufhinweise für den Installationsassistenten

    - `type` das Format/Typ des Segments (hier geht nur `php`)
    
##### die Einsellungen für `type` = `php`

    - `params` für den `type` können hier die Parameter (Aufrufparameter) eingestellt werden
    
        - `run` der Aufrufstil (hier geht nur `include`)
        
        - `file` der Name der PHP-Datei (in diesem Verzeichnis)
        
        - `className` der Klassenname (sollte dem Namen der PHP-Datei entsprechen)

Man kann theoretisch auch mehrere Segmente in einer Datei beschreiben (daher ist es in dem Beispiel oben ein Array).
        
#### Segmentdatei (.php)

Wenn in der `segment.json` der `type` auf `php` gesetzt wurde, dann müssen wir in unserem Repository noch eine entsprechene
PHP-Datei erstellen. Dazu legen Sie in ihrem Repository/Verzeichnis die `myNewSegment.php` an.

``` PHP
<?php
class myNewSegment {
    public static $name = 'myNewSegment';
    public static $installed = false;
    public static $page = 1;
    public static $rank = -10;
    public static $enabledShow = true;
    public static $onEvents = array();

    public static function init($console, &$data, &$fail, &$errno, &$error) {
        echo Design::erstelleVersteckteEingabezeile($console, $data['mynewsegment']['name'], 'data[mynewsegment][name]', 'kein Name', true);
    }

    public static function show($console, $result, $data) {
        // das Segment soll nur gezeichnet werden, wenn der Nutzer eingeloggt ist
        if (!Einstellungen::$accessAllowed) {
            return;
        }

        $text = Design::erstelleBeschreibung($console, 'das ist mein neues Segment');

        if (!$console) {
            $text .= Design::erstelleZeile($console, 'Name:', 'e', Design::erstelleEingabezeile($console, $data['mynewsegment']['name'], 'data[mynewsegment][name]', $data['mynewsegment']['name'], true), 'v');
        }

        echo Design::erstelleBlock($console, 'Der Titel von myNewSegment', $text);
        return null;
    }
}
```

*myNewSegment.php*

Wir können das neue Segment nun bereits im Installationsassistenten in Aktion sehen. Sie finden es dort unter
`Einstellungen` ganz oben auf der Seite (im `Hauptbereich` des Installationsassistenten).

[[Installationsassistent/mynewsegmentWorkingA.png]]

*B: das Segment arbeitet*

Sie können hier bereits den Wert des Feldes `Name:` ändern (die Werte werden gespeichert, wenn man den Bereich `Einstellungen` erneut aufruft oder
eine andere Seite des Installationsassistenten aufruft).

Die Einstellungsmöglichkeiten und Klassenmethoden dieses Beispielsegments werden nachfolgend genauer erklärt, sodass Sie Ihr Segment noch mit weiterer
Funktionalität ausstatten können.

************************************************************************************************************************

## Aufbau der Segmentdatei (.php)

Die Klasse der Segmentdatei (wir haben sie in unserem Beispiel unter `install/segments/ext_mynewsegment/myNewSegment.php` angelegt), 
muss einige verpflichtende Bestandteile enthalten.

#### der Name des Segments (muss einmalig sein)

``` PHP
public static $name = 'myNewSegment';
```

#### das Eventflag

``` PHP
public static $installed = false;
```

Wenn der Installationsassistent die Installationsmethode dieses Segments aufruft bzw. eine Ereignis für dieses Segment auslöst, dann
wird `$installed=true` gesetzt, sodass wir prüfen können, ob ein Event ausgelöst wurde (wir wissen aber nicht welches).

#### die Zielseite

``` PHP
public static $page = 1;
```

Wir können auswählen, auf welcher Seite wir gezeichnet werden wollen (wenn also die richtige Seite im Installationsassistenten offen ist, dann
wird unser `show` aufgerufen).

Es gibt eine Reihe von vordefinierten Seitennummern:

`Informationen` => 0

`Einstellungen` => 1

`Datenbank` => 2

`Komponenten` => 3

`Plattform` => 4

`Zugangsdaten` => 5

`Systembestandteile` => 6

`Komponenten` => 7

`Entwicklung` => 8

Zudem wird die `show`-Methode auch aufgerufen, wenn ein Ereignis (siehe Events) von unserem Segment ausgelöst wird.

#### die Seitenanordnung

``` PHP
public static $rank = 100;
```

Sie können die Position ihres gezeichneten Inhalts (im Vergleich zu anderen Inhalten) anorden. Dabei bedeutet ein niedriger `rank` ein
frühe Ausführung und eine hoher `rank` einen späteren Aufruf (der Standardwert ist `100`).

#### das Aktivierungsflag

``` PHP
public static $enabledShow = true;
```

Sie können dem Installationsassistenten auch mitteilen, dass er die `show` Methode des Segment's ignorieren soll, indem sie `$enabledShow = false` setzen.

##### die Ereignisse/Events

``` PHP
public static $onEvents = array(
    '0' => array(
        'name' => 'Beispielname',
        'event' => array(
            'actionInstallBeispielname', // vom Segment selbst gewaehlter Ausloeser
            'install', // bei der Installation
            'update', // bei einer Aktualisierung
            'page'), // beim Seitenaufruf
        'procedure' => 'install' // die im Installationsfall aufzurufende Funktion
    )
);
```
Sie können Ereignisse festlegen, durch welche bestimmte Methoden Ihres Segment's aufgerufen werden sollen (beim Auslösen wird anschließend auch
die `show` aufgerufen).

Der Aufbau eines solchen Ereigniseintrages sieht folgendermaßen aus:

- `name` der Name des Events (wird auch benötigt, um die Resultate des Aufrufs auszuwerten)

- `event` Sie können hier die Bezeichner der Ereignisse eintragen, welche das Ereignis auslösen sollen. Es gibt eine Reihe
von Standardbezeichner.

    - `install` (für einen allgemeinen Installationsorgang)
    
    - `update` (wenn die Schaltfläche `Aktualisierung` gedrückt wird)
    
    - `page` (sobald die Seite des Segments aufgerufen wird)

- `procedure` Dieser Eintrag ist optional (der Standardwert ist `ìnstall`). Sie geben hier den Namen der Methode (static und innerhalb der Klasse) an,
welche aufgerufen werden soll, wenn eines der Ereignisse getroffen wird

:exclamation: Achtung: jedes Segment benötigt mindestens den Eintrag `public static $onEvents = array();`, selbst wenn Sie keine Ereignisse nutzen möchten.

********************************************************************************************************************

## Fensterbereiche

[[Installationsassistent/Bereiche.png]]

*C: die Bereiche des Installationsassistenten*

#### Initialisierung

`Klasse:init(boolean $console, array $data, boolean $fail, String $errno, String $error);`

``` PHP
public static function init($console, &$data, &$fail, &$errno, &$error) {
    // lädt die Sprachdatei des Segments (de als default)
    Language::loadLanguageFile('de', self::$langTemplate, 'json', dirname(__FILE__) . '/');
    $def = self::getDefaults();

    $text = '';
    $text .= Design::erstelleVersteckteEingabezeile($console, $data['GITLAB']['gitLabUrl'], 'data[GITLAB][gitLabUrl]', $def['gitLabUrl'][1], true);
    $text .= Design::erstelleVersteckteEingabezeile($console, $data['GITLAB']['private_token'], 'data[GITLAB][private_token]', $def['private_token'][1], true);
    echo $text;
}
```

#### Informationsleiste

`Klasse:showInfoBar(array $data);`

``` PHP
public static function showInfoBar(&$data) {
    // die Leiste soll nur gezeichnet werden, wenn der Nutzer eingeloggt ist
    if (Einstellungen::$accessAllowed) {
        // Aktionen
        echo "<tr><td class='e'>" . Installation::Get('main', 'actions', self::$langTemplate) . "</td></tr>";

        // update-Button
        echo "<tr><td class='v'>" . Design::erstelleSubmitButtonFlach('update', 'OK', Installation::Get('main', 'simpleUpdate', self::$langTemplate) . ">") . "</td></tr>";
    }
}
```



#### Hauptbereich

`Klasse:show(boolean $console, array $result, array $data);`

``` PHP
public static function show($console, $result, $data) {
    // das Segment soll nur gezeichnet werden, wenn der Nutzer eingeloggt ist
    if (!Einstellungen::$accessAllowed) {
        return;
    }

    $text = Design::erstelleBeschreibung($console, Installation::Get('gitLabIntegration', 'description', self::$langTemplate));

    if (!$console) {
        $text .= Design::erstelleZeile($console, Installation::Get('gitLabIntegration', 'gitLabUrl', self::$langTemplate), 'e', Design::erstelleEingabezeile($console, $data['GITLAB']['gitLabUrl'], 'data[GITLAB][gitLabUrl]', $data['GITLAB']['gitLabUrl'], true), 'v');
        $text .= Design::erstelleZeile($console, Installation::Get('gitLabIntegration', 'private_token', self::$langTemplate), 'e', Design::erstelleEingabezeile($console, $data['GITLAB']['private_token'], 'data[GITLAB][private_token]', $data['GITLAB']['private_token'], true), 'v');
    }

    echo Design::erstelleBlock($console, Installation::Get('gitLabIntegration', 'title', self::$langTemplate), $text);
    return null;
}
```


#### Einstellungsübersicht

`Klasse:getSettingsBar(array $data);`

``` PHP
public static function getSettingsBar(&$data) {
    // enthält die Standardwerte
    $defaultValues = array('db_name' => 'database','db_path' => 'localhost ','db_user' => 'root');
    $res = array(
        'db_name' => array('Datenbankpfad', $data['DB']['db_name'], $defaultValues['db_name']),
        'db_path' => array('Datenbankpfad', $data['DB']['db_path'], $defaultValues['db_path']),
        'db_user' => array('Datenbankadministrator', $data['DB']['db_user'], $defaultValues['db_user'])
    );
    return $res;
}
```

***************************************************************************************************************

## Sammelaufrufe

### der Sammler

``` PHP
$externalSettings = Installation::collect('getUserInterfaceSettings',$data, array(__CLASS__));
```

### die eingesammelte Methode

``` PHP
public static function getUserInterfaceSettings($data) {
    $result = array('developmentMode' => $data['PL']['developmentMode']);
    return $result;
}
```

***************************************************************************************************************

## Konstanten

### install/include/Einstellungen.php

#### Eingeloggt

`Einstellungen::$accessAllowed`

true = Zugang gewährt, false = Zugang verboten

#### Der Name des ausgewählten Servers/ der Konfigurationsdatei

`Einstellungen::$selected_server`

#### Der Pfad der Konfigurationsdatei

`Einstellungen::$path`

#### Die Bezeichner der Segmente (Seiteninhalte)

`array Einstellungen::$segments`

***************************************************************************************************************

## Sprache

// Assistants/Language.php
$langTemplate = 'GitLab';
Language::loadLanguageFile('de', self::$langTemplate, 'json', dirname(__FILE__) . '/');
String $text = Installation::Get('gitLabIntegration', 'gitLabUrl', self::$langTemplate);