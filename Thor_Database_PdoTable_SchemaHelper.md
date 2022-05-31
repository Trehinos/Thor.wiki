# SchemaHelper `final class`

**Namesepace** : `Thor\Database\PdoTable\SchemaHelper`

This class provides methods to execute DQL statements from a PdoAttributesReader.

## Public methods

### function __construct()


#### Parameters

* Thor\Database\PdoExtension\PdoRequester $requester
* Thor\Database\PdoTable\Driver\DriverInterface $driver
* string $className
* bool $isDebug = false

#### Return type

### function createTable()
Create the table in the database.

#### Return type

string|bool### function dropTable()
Drop the table in the database.

#### Return type

string|bool
