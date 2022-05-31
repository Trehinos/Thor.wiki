# SchemaHelper `final class`

**Namesepace** : `Thor\Database\PdoTable\SchemaHelper`

This class provides methods to execute DQL statements from a PdoAttributesReader.

## Public methods

* [__construct](#__construct)() : 

* [createTable](#createTable)() : Create the table in the database.

* [dropTable](#dropTable)() : Drop the table in the database.


## Public methods

### `__construct()`


#### Parameters

* `Thor\Database\PdoExtension\PdoRequester $requester`
* `Thor\Database\PdoTable\Driver\DriverInterface $driver`
* `string $className`
* `bool $isDebug = false`

#### Return type : ``

### `createTable()`
Create the table in the database.

#### Return type : `string|bool`

### `dropTable()`
Drop the table in the database.

#### Return type : `string|bool`


