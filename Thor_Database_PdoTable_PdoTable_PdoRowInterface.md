# PdoRowInterface `interface`

**Namespace** : `Thor\Database\PdoTable\PdoTable\PdoRowInterface`

Represents a class describing an SQL table...
## Static methods

* [getPdoTable](#getPdoTable)() : Gets the PdoTable representing the table information of this PdoRowInterfac...
* [getPdoColumnsDefinitions](#getPdoColumnsDefinitions)()
* [getPrimaryKeys](#getPrimaryKeys)()
* [getIndexes](#getIndexes)()

## Public methods

* [getPdoTable](#getPdoTable)() : Gets the PdoTable representing the table information of this PdoRowInterfac...
* [getPdoColumnsDefinitions](#getPdoColumnsDefinitions)()
* [getPrimaryKeys](#getPrimaryKeys)()
* [getIndexes](#getIndexes)()
* [toPdoArray](#toPdoArray)() : PDOStatement::fetch()...
* [fromPdoArray](#fromPdoArray)() : This method hydrates the object from the $pdoArray array...
* [reset](#reset)() : ...
* [getPrimary](#getPrimary)()
* [getFormerPrimary](#getFormerPrimary)()
* [getPrimaryString](#getPrimaryString)()

## Static methods

### `getPdoTable()`
Gets the PdoTable representing the table information of this PdoRowInterface.

#### Return type : `Thor\Database\PdoTable\PdoTable\Attributes\PdoTable`

<hr>

### `getPdoColumnsDefinitions()`
#### Return type : `array`

<hr>

### `getPrimaryKeys()`
#### Return type : `array`

<hr>

### `getIndexes()`
#### Return type : `array`

<hr>


## Public methods

### `getPdoTable()`
Gets the PdoTable representing the table information of this PdoRowInterface.

#### Return type : `Thor\Database\PdoTable\PdoTable\Attributes\PdoTable`

<hr>

### `getPdoColumnsDefinitions()`
#### Return type : `array`

<hr>

### `getPrimaryKeys()`
#### Return type : `array`

<hr>

### `getIndexes()`
#### Return type : `array`

<hr>

### `toPdoArray()`
PDOStatement::fetch().

#### Return type : `array`

<hr>

### `fromPdoArray()`
This method hydrates the object from the $pdoArray array.

If $fromDb is true, this equality MUST be true :  getFormerPrimary() === getPrimary(), after this method.

#### Parameters

* `array $pdoArray`
* `bool $fromDb = false`

<hr>

### `reset()`
Copy formerPrimary on primary array

<hr>

### `getPrimary()`
#### Return type : `array`

<hr>

### `getFormerPrimary()`
#### Return type : `array`

<hr>

### `getPrimaryString()`
#### Return type : `string`

<hr>


