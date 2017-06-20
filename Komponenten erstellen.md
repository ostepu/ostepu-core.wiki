
## Grundlagen

*********************************************************************************

## Komponenten/Befehle aufrufen

Weil die Plattform intern auch auf eine REST-API setzt, können Sie Anfragen als HTTP-Aufrufe formulieren. Dabei gibt es mehrere
Möglichkeiten und mitgelieferte Bibliotheken zur Unterstützung.

### cURL

Eine einfache Möglichkeit ist die Nutzung von cURL. Zudem kann auch auf jede andere Art (mit der man eine HTTP-Anfrage stellen kann) eine 
Komponente genutzt werden.

``` PHP
$s = curl_init(); 
curl_setopt($s,CURLOPT_URL,'http://localhost/uebungsplattform/DB/DBUser/user'); 
curl_setopt($s,CURLOPT_HTTPHEADER,array());
curl_setopt($s,CURLOPT_RETURNTRANSFER,true);
$result = curl_exec($s);
$status = curl_getinfo($s,CURLINFO_HTTP_CODE);
curl_close($s);
         
if ($status == 200) {
    $json_res = json_decode($result, true);
    ...
}
```

Dieser Beispielaufruf fragt alle Nutzerdaten der Plattform ab und wandelt diese im Erfolgsfall in ein JSON-Objekt um.

### Assistants/Request.php

Die `Request` Klasse setzt intern ebenfalls auf cURL und bietet dabei bereits vorkonfigurierte Anfragen an. Wenn Sie eine bestimmte Methode benötigen, dann
können Sie `custom` nutzen und `$method` selbst setzen (Sie sollten trotzdem nur die Typischen verwenden).

- `Request::custom($method, $target, $header,  $content);`
- `Request::get($target, $header,  $content);`
- `Request::post($target, $header,  $content);`
- `Request::delete($target, $header,  $content);`
- `Request::put($target, $header,  $content);`

Beispiel:

``` PHP
$myHeaders = array();
$body = '';
$result = Request::get('http://localhost/uebungsplattform/DB/DBUser/user', $myHeaders, $body);
if ($result['status'] == 200) {
    $json_res = json_decode($result['content'], true);
    ...
}
```
Dieser Beispielaufruf fragt alle Nutzerdaten der Plattform ab und wandelt diese im Erfolgsfall in ein JSON-Objekt um.

### Assistants/Model.php

Wenn die eigene Komponente mittels der `Model.php` entwickelt wurde und die Aufrufziele in der zugehörigen `Component.json` definiert wurden, dann
können diese Aufrufmethoden genutzt werden.

Dazu wird der Zielaufruf zunächst in der `Component.json` definiert, sodass man die Zielkomponente direkt angiebt oder einer anderen Komponente
die Möglichkeit gibt, sich dort einzutragen.

``` JSON
...
"links": [
    {
        "name": "getUsers",
        "target": "DBUser",
        "links": [{
            "method": "GET",
            "path": "/user"
        }]
    }]
...
```
*Component.json*

Dieser Untereintrag unter `links` definiert einen Ausgang mit dem Name `getUsers` (siehe Beispielaufruf), welcher auf die Zielkomponente (`target`) `DBUser` zeigt
und den Aufruf `GET /user` nutzen soll. Damit wird der Beispielaufruf nun `GET http://localhost/uebungsplattform/DB/DBUser/user` aufrufen.

Beispielaufruf:

``` PHP
$placeholder = array();
$body = '';
$result = Model::call('getUsers', $placeholder, $body, 200, 'Model::isOk', array(), 'Model::isProblem', array(), null);
if ($result['status'] == 200){
    $json_res = json_decode($result['content'], true);
    ...
}
```
*PHP-Datei der Komponente*

Dieser Beispielaufruf fragt alle Nutzerdaten der Plattform ab und wandelt diese im Erfolgsfall in ein JSON-Objekt um.

Beispielaufruf (2):

``` PHP
$positive = function($input, $a, $b){
    return json_decode($input, true);
};

$negative = function($c, $d){
    return null; 
};

$positiveStatus = 200;
$res = Model::call('getUsers', array(), '', $positiveStatus, $positive, array('a'=>'meinA','b'=>'meinB'), $negative, array('c'=>'meinC','d'=>'meinD'), null);
```

In diesem Aufruf wird die Methode `$positive` aufgerufen, wenn der Status der Anfrag den Wert von `$positiveStatus` erfüllt, sonst `$negative`.
Dabei können Sie an die `$positive` und `$negative` Funktionen auch eigene Werte übergeben (wie es hier mit `$a,$b,$c,$d` gemacht wurde).
 
### Befehle

Sie finden die erlaubten Aufrufe in den `Commands.json` der jeweiligen Komponenten oder über deren Aufruf `GET /info/commands`.

Beispiel:

``` PHP
$commands = Request::get('http://localhost/uebungsplattform/DB/DBUser/info/commands', array(), '');
```

*********************************************************************************

## Komponenten erstellen (php)

Wir wollen nun eine neue Komponente enwickeln und nennen diese `myNewComponent`. Dabei werden wir diese mit `PHP` entwerfen und 
auf die `Assistants/Model.php` zurückgreifen. Zudem gibt es bereits ein fertiges Beispiel unter `DB\DBBeispiel`.

### die Komponente registrieren

``` JSON
{
    "name": "MyNewComponent",
    "version": "0.1.0",
    "versionDate": "17.05.2017",
    "requirements": [],
    "description":{"de":"meine Beschreibung"},
    "descUrl":"http://github.com/myname/mynewcomponent",
    "files": [
        {
            "path": "vendor/myNewComponent/",
            "type": "git",
            "params": {
                "name": "myNewComponent",
                "branch": "master",
                "URL": "http://github.com/myname/myNewComponent.git",
                "path": "vendor/myNewComponent/"
            }
        }
    ],
    "components": [
        {"conf": "vendor/myNewComponent/Component.json"}
    ]
}
```

### Aufbau der Komponente

#### Component.json

``` JSON
{
    "name": "myNewComponent",
    "version": "1.0",
    "classFile": "myNewComponent.php",
    "className": "myNewComponent",
    "files": [
        {"path": ".htaccess"},
        {"path": "myNewComponent.php"},
        {"path": "index.php"},
        {"path": "Commands.json"},
        {"path": "info/"}
    ],
    "links": [
        {
            "name": "getUser",
            "target": "DBUser",
            "links": [{
                "method": "GET",
                "path": "/user/user/:userid"
            }]
        }
    ],
    "connector":[
        {"name": "request","target": "CLocalObjectRequest"},
        {"name": "postPlatform","target": "CInstall"},
        {
            "name": "getContent",
            "target": "UINavigation",
            "links": [
                {"path": "/view/button/help", "priority": "150"}
            ]
        },
        {
            "name": "request",
            "target": "CHelp",
            "links": [
                {"path": "/help/:language/extension/mynewcomponent/A.png"}
            ]
        }
    ]
}
```

#### Commands.json

``` JSON
[
    {
        "name": "getHello",
        "outputType": "binary",
        "inputType": "",
        "method": "GET",
        "placeholder":[{"name":"uid","regex":"%^([0-9_]+)$%"}],
        "path": "/hello/user/:uid"
    },
    {
        "name": "addPlatform",
        "outputType": "Platform",
        "inputType": "Platform",
        "method": "POST",
        "path": "/platform"
    },
    {
        "name": "deletePlatform",
        "outputType": "Platform",
        "inputType": "",
        "method": "DELETE",
        "path": "/platform"
    },
    {
        "name": "getExistsPlatform",
        "singleOutput": "TRUE",
        "outputType": "Platform",
        "inputType": "",
        "method": "GET",
        "path": "/link/exists/platform"
    },
    {
        "name": "getHelpButton",
        "outputType": "binary",
        "inputType": "",
        "method": "GET",
        "path": "/view/button/help"
    }
]
```

#### .htaccess


``` HTACCESS
RewriteEngine On
RewriteCond %{HTTP_HOST} !^localhost(:\d+)?$
RewriteRule ^ - [F]
RewriteRule ^ index.php [QSA,L]
```

#### index.php

``` PHP
<?php
require_once ( dirname( __FILE__ ) . '/myNewComponent.php' );

new myNewComponent();
```

#### die Komponentendatei (.php)