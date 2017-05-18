## das globale LogLevel einstellen

siehe #308

## Den Logger nutzen

Um Informationen nachvollziehbar speichern zu können, wurde eine Logger Klasse angelegt, diese finden Sie unter `Assistants/Logger.php`.

### Beispiele

#### eine Fehlermeldung

``` PHP
Logger::Log("ERROR Eintrag",LogLevel::ERROR);
```

#### eine Warnung

``` PHP
Logger::Log("WARNING Eintrag",LogLevel::WARNING);
```

#### eine Information

``` PHP
Logger::Log("INFO Eintrag",LogLevel::INFO);
```

#### eine Debugmeldung

``` PHP
Logger::Log("DEBUG Eintrag",LogLevel::DEBUG);
```

#### ohne Trace

``` PHP
Logger::Log("abgeschaltenes Trace",
            LogLevel::DEBUG, 
            false);
```

#### eigene Logdatei

``` PHP
Logger::Log("Eigene Zieldatei",
            LogLevel::DEBUG, 
            null,
            "/var/www/ziel.log");
```

#### ein eigener Zeilenbezeichner

``` PHP
Logger::Log("ein eigener Zeilenbezeichner",
            LogLevel::DEBUG, 
            null,
            null,
            'eigenerBezeichner');
```

#### den Zeitstempel deaktivieren

``` PHP
Logger::Log("ohne Zeitstempel",
            LogLevel::DEBUG, 
            null,
            null,
            null,
            false);
```

#### ein eigener Vergleichs-LogLevel

Wenn man möchte, dass dieser Aufruf mit einem bestimmten LogLevel verglichen wird, wenn es darum geht, ob dieser Eintrag
in der Log-Datei erscheinen soll.

``` PHP
Logger::Log("eigenes System-LogLevel",
            LogLevel::DEBUG, 
            null,
            null,
            null,
            null,
            LogLevel::DEBUG);
```