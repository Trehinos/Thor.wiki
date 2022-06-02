# SchemaHelper `final class`

> **FQN** : `Thor\Database\PdoTable\SchemaHelper`  

  This class provides methods to execute DQL statements from a PdoAttributesReader.

## Summary

### Public methods

* [__construct](#__construct)()
* [createTable](#createTable)() :  Create the table in the database...
* [dropTable](#dropTable)() :  Drop the table in the database...

## Details

### Public methods

#### `__construct()`
##### Parameters

* [PdoRequester](Thor_Database_PdoExtension_PdoRequester) `$requester`
* [DriverInterface](Thor_Database_PdoTable_Driver_DriverInterface) `$driver`
* `string` `$className`
* `bool` `$isDebug = false`

<hr>

#### `createTable()`
  Create the table in the database.

##### Return type : `string`|`bool`

<hr>

#### `dropTable()`
  Drop the table in the database.

##### Return type : `string`|`bool`

<hr>


