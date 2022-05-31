# SchemaHelper `final class`

**Namesepace** : `Thor\Database\PdoTable\SchemaHelper`

This class provides methods to execute DQL statements from a PdoAttributesReader.

## Public methods

### function __construct : 


#### Parameters

* Thor\Database\PdoExtension\PdoRequester $requester
* Thor\Database\PdoTable\Driver\DriverInterface $driver
* string $className
* bool $isDebug = false

### function createTable : string|bool
Create the table in the database.

### function dropTable : string|bool
Drop the table in the database.


