## Aufrufdefinitionen

Sie können anderen Komponenten und Entwicklern Aufrufe anbieten, welche in der `Commands.json` der entsprechenden Komponente definiert werden.

### Aufbau

- `name` Der Name des aufrufbaren Befehls (sollte ausreichend beschreibend sein).

- `callback` Die aufzurufende Funktion der Komponentenklasse (eventuell kümmert sich die Komponente auch selbst um den Ablauf, jedoch könnte eine entsprechende Hilfsklasse diese Information nutzen). Wenn nichts angegeben wird, dann wird versucht `Klasse::name` aufzurufen. 

- `outputType` Das Ausgabeformat des Aufrufs (eine leere Zeichenkette bestimmt eine leere Ausgabe der ein unbekanntes Ausgabeformat). Sie können hier eine der im `Assistants/Structures/` Ordner definierten Strukturen namentlich angeben. Es kann auch `binary` für eine unbehandelte Ausgabe gewählt werden.

- `inputType` Das Eingabeformat des Aufrufs (eine leere Zeichenkette bestimmt eine leere Ausgabe der ein unbekanntes Ausgabeformat)

- `method` Die HTTP Aufrufmethode. Diese sollten im wesentlichen GET, POST, PUT und DELETE sein, aber auch andere sind denkbar. Es können mehrere durch `,` getrennt angegeben werden.

- `path` Der Befehl zum Aufruf dieser Funktion (URI).

- `singleOutput` Der default ist `false`. Wenn man es auf "TRUE" setzt, dann wird sichergestellt, dass das Ausgabeobjekt vor dem `json_encode` auf ein Objekt reduziert wird.

### Beispiel

``` JSON
[
    {
        "name": "getUserCourses",
        "callback": "getMatch",
        "outputType": "Course",
        "inputType": "",
        "method": "GET",
        "path": "/course/user/:userid"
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
        "callback": "getMatchSingle",
        "outputType": "Platform",
        "inputType": "",
        "method": "GET",
        "path": "/link/exists/platform"
    }
]
```

Die Befehle unter `path` enthalten die festen Bestandteile und `:placeholderName` für einen Platzhalter mit dem Name
`placeholderName`. Zudem können beliebig lange Bestandteile angegeben werden mittels `:placeholderName+`, welche dann im Aufruf über
eine beliebige Anzahl von durch `/` getrennten Elementen bestehen können (diese werden an die `callback`-Funktion als Array übergeben).
Es können auch optionale Teile angegeben werden, mittels `(/:optional)`, was einen Platzhalter mit dem Name `optional` definiert, welcher
aber nicht im Aufruf angegeben werden muss.

## Platzhalter definieren

Sie können die verwendeten Platzhalter auch mit regulären Ausdrücken einschränken.

- placeholder Dieses Array enthält die Definitionen der Platzhalter
    
    - name Der Name des betroffenen Platzhalter (dieser muss in dem Befehl unter `path` existieren).
    
    - regex Dieser reguläre Ausdruck muss für den Platzhalter erfüllt werden, ansonsten gibt es einen Fehler (HTTP-Status: 500)

#### Beispiel

``` JSON
[
    {
        "name": "getUser",
        "callback": "getMatch",
        "singleOutput": "TRUE",
        "outputType": "User",
        "inputType": "",
        "method": "GET",
        "placeholder":[{"name":"userid","regex":"%^([a-zA-Z0-9äöüÄÖÜß]+)$%"}],
        "path": "/user/user/:userid"
    }
]
```