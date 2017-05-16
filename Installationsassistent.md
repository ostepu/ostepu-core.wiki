

## Erweitern



### Aufbau

`install/segments/myNewSegment`

#### segment.json

#### Segmentdatei (.php)



### Bereiche

[[Installationsassistent/Bereiche.png]]

*A: die Bereiche des Installationsassistenten*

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


## Sammelaufrufe

// collect



## Konstanten

// aus Einstellungen.php und Installation.php

`Einstellungen::$accessAllowed`

## Sprache

// Assistants/Language.php