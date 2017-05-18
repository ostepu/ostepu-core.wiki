
Die meisten Datenstrukturen werden unter
`Assistants/Structures.php` beschrieben, dabei gibt es einige grundlegende Operationen die eine solche Datenstruktur zur Verfügung stellt.

Diese sollen hier am Beispiel der `Course` Datenstruktur in der Datei `Assistants/Structures/Course.php` erklärt werden.

## Attribute
``` PHP
private $id = null;

    public function getId()
    {
        return $this->id;
    }
    
    public function setId($value)
    {
        $this->id = $value;
    }
```

Jedes Attribut wird als eigene Variable mit default Wert definiert, dieser wird bei der Übertragung ignoriert, sodass default Werte nicht nutzlos übertragen werden. Zudem sollten `get` und `set` Funktionen für die Attribute entworfen und genutzt werden.

### Beispiel:
``` PHP
$obj = new Course();
$obj->setId(2);
echo $obj->getId();
// Ausgabe: 2
```

## Objekte für PUT und POST erstellen
``` PHP
    public static function createCourse($courseId,$name,$semester,$defaultGroupSize)
    {
    	...
    }
```

Um das erstellen neuer Objekte für eine Course Datenstruktur zu erleichtern, wurden $create$ Funktionen entworfen, diese nehmen die möglichen in die Datenbank eintragbaren Attribute entgegen und bringen sie in eine Form, mit der die Datenbank bei PUT und POST arbeiten kann.

Es wird ein Course Objekt zurückgegeben. Dieses kann mit `Course::encodeCourse()` oder `json_encode()` zum Versand in einem HTTP Request mittels JSON vorbereitet werden.

Will man den default-Wert der Datenbank bei einem POST Befehl für seinen Eintrag nutzen oder ein Attribut bei einem PUT im Originaleintrag nicht ändern, so wird beim Aufruf der `createCourse()` Funktion an der entsprechenden Stelle `null` notiert. 

### Beispiel:
``` PHP
$obj = Course::createCourse(1,'AAA','09/10',null);
echo $obj->getId();
// Ausgabe: 1

$result = Request::post('DBCourse/course',
                        array(),
                        Course::encodeCourse($obj));
```

## Datenbankattributnamen in Datenstrukturnamen konvertieren
``` PHP
  public static function getDbConvert()
    {
    	...
    }
```

Um zwischen den Bezeichnungen der Datenbank und denen der allgemein genutzten Datenstrukturen umwandeln zu können, gibt diese Funktion ein assoziatives Array zurück. 

Dabei ist es möglich das einige Konvertierungen nicht real in der Datenbank existieren, dieser Fall tritt ein, wenn die Datenstruktur beispielsweise vorsieht, dass `Course` Objekte eine Liste von ExerciseSheets enthalten soll, dazu gibt es dann in der `Course` Datenstruktur den Eintrag:
 
``` PHP
'C_exerciseSheets' => 'exerciseSheets'
```

Dieser wird von den Komponenten genutzt und ist vorallem vorgesehen um das ganze exakt zu beschreiben.

### Beispiel:
``` PHP
echo Course::getDbConvert()['C_id'];
// Ausgabe: id
```

## Primärschlüssel der Datenbanktabellen
``` PHP
    public static function getDbPrimaryKey()
    {
    	...
    }
```

Die `getDbPrimaryKey()` Funktionen liefern die Primärschlüssel der Tabellen entweder als einzelnen String, wenn der Primärschlüssel nicht aus mehreren Attributen besteht und als Array, wenn er sich aus mehreren Attributen zusammensetzt.

### Beispiel:
``` PHP
echo Course::getDbPrimaryKey();
// Ausgabe: C_id
```

## PUT und POST Daten aus Objekten erstellen
``` PHP
    public function getInsertData()
    {
    	...
    }
```

Die `getInsertData()` Funktionen wandeln ein Objekt in für SQL Anfragen nutzbare Zuweisungen um.

Dabei liefert die Funktion einen String zurück.

### Beispiel:
``` PHP
echo Course::getInsertData();
// Ausgabe: C_id = '1', C_name= 'AAA', C_semester = '09/10'
```

## Konstruktor
``` PHP
    public function __construct($data=array())
    {
    	...
    }
```

Der Konstruktor soll entweder ein leeres Objekt mit den default Werten oder direkt aus einem assoziativen Array heraus erzeugen.

### Beispiel:
``` PHP
$obj = new Course();
echo $obj->getId();
// Ausgabe: null

$obj = new Course(array(
                 'id' => '1',
                 'name' => 'AAA'));
 echo $obj->getId();
// Ausgabe: 1
```

## ein Objekt in JSON umwandeln
``` PHP
    public static function encodeCourse($data)
    {
    	...
    }
```

Um ein Objekt der Datenstrukturen zu serialisieren wird die `encodeCourse()` Funktion genutzt. Sie wandelt ein Objekt in einen validen JSON-String um.

### Beispiel:
``` PHP
$obj = Course::createCourse(1,'AAA','09/10',null);
echo Course::encodeCourse($obj);

// Ausgabe: 
//	{
//           "id": "1",
//           "name": "AAA",
//           "semester": "09/10"
//	}
```

## ein Objekt aus JSON erstellen
``` PHP
    public static function decodeCourse($data, $decode=true)
    {
    	...
    }
```

Diese Funktion wandelt JSON-Daten die ein oder mehrere Objekte darstellen können und dabei auch Unterobjekte enthalten können, in ein Objekt der Datenstruktur um. So könnte beispielsweise ein $Submission$ Objekt zusätzlich ein angehängtes $File$ Objekt besitzen, dieses wird an dieser Stelle ebenfalls dekodiert, mit der `File::decodeFile()` Funktion und an die `Submission` angehängt.

### Beispiel:
``` PHP
$data = '{"id": "1","name": "AAA","semester": "09/10"}';
$obj = Course::decodeCourse($data);
echo $obj->getId();
// Ausgabe: 1

$data = '[{"id": "1","name": "AAA","semester": "09/10"},
          {"id": "2"}]';
$obj = Course::decodeCourse($data);
echo $obj[1]->getId();
// Ausgabe: 2
```

## JSON Serialisierung
``` PHP
    public function jsonSerialize() 
    {
    	...
    }
```

Um Objekte dieser Datenstruktur mit `Course::encodeCourse()` zu serialisieren, wird eine `jsonSerialize()` Funktion benötigt, die festlegt, welche Attribute umgewandelt werden und welche nicht. 

Diese Funktion wird nicht direkt Aufgerufen.

## Objekte aus einer Datenbankantwort extrahieren
``` PHP
    public static function ExtractCourse($data, $singleResult = false)
    {
    	...
    }
```

Datenbankantworten, die als assoziatives Array vorliegen, werden mit dieser Funktion in assoziative Arrays umgewandelt, die der Datenstruktur entsprechen, diese können als Objekte der Datenstruktur genutzt werden, um sie dann beispielsweise zu serialisieren.

### Beispiel:
``` PHP
$res = Course::ExtractCourse(
                             array(
                                   array(
                                         'id' => '1',
                                         'name' => 'AAA'
                                   )
                             ),
                             true);
echo Course::encodeCourse($obj);

// Ausgabe: 
//	{
//           "id": "1",
//           "name": "AAA",
//           "semester": "09/10"
//	}
```

### Beispiel 2:

``` PHP
$res = Course::ExtractCourse(
                             array(
                                   array(
                                         'id' => '1',
                                         'name' => 'AAA'
                                   )
                             ),
                             false);
echo Course::encodeCourse($obj);

// Ausgabe: 
//  [
//	    {
//               "id": "1",
//               "name": "AAA",
//               "semester": "09/10"
//	    }
//  ]
```