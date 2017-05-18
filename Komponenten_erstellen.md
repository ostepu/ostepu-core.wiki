
## Grundlagen

*********************************************************************************

## Komponenten aufrufen

### cURL

### Assistants/Request.php

### Assistants/Model.php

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