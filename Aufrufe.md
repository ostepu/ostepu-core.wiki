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
können diese Aufrufmethoden genutzt werden (siehe [Komponentendefinitionen](Komponentendefinitionen)).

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

Signatur:

`Model::call($linkName, $params, $body, $positiveStatus, callable $positiveMethod, $positiveParams, callable $negativeMethod, $negativeParams);`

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