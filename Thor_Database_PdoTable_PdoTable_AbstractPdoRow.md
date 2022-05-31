# AbstractPdoRow `abstract class`

**Namespace** : `Thor\Database\PdoTable\PdoTable\AbstractPdoRow`

Merges BasePdoRow and HasPublicId...
## Static methods

* [getIndexes](#getIndexes)()
* [getTableAttributes](#getTableAttributes)() : Gets all Thor\Database\PdoTable\Attributes\Pdo* attributes...
* [getPdoColumnsDefinitions](#getPdoColumnsDefinitions)()
* [getPrimaryKeys](#getPrimaryKeys)()
* [getPdoTable](#getPdoTable)() : Gets the PdoTable representing the table information of this PdoRowInterfac...

## Public methods

* [__construct](#__construct)()
* [getIndexes](#getIndexes)()
* [getTableAttributes](#getTableAttributes)() : Gets all Thor\Database\PdoTable\Attributes\Pdo* attributes...
* [toPdoArray](#toPdoArray)() : PDOStatement::fetch()...
* [getPdoColumnsDefinitions](#getPdoColumnsDefinitions)()
* [getPrimaryKeys](#getPrimaryKeys)()
* [getPdoTable](#getPdoTable)() : Gets the PdoTable representing the table information of this PdoRowInterfac...
* [fromPdoArray](#fromPdoArray)() : This method hydrates the object from the $pdoArray array...
* [getPrimary](#getPrimary)()
* [getFormerPrimary](#getFormerPrimary)()
* [reset](#reset)() : ...
* [getPrimaryString](#getPrimaryString)()
* [setPrimary](#setPrimary)() : Sets primary key(s)...
* [getPublicId](#getPublicId)() : Gets the public_id of this class...
* [generatePublicId](#generatePublicId)() : Generates a new GUID formatted public_id...

## Static methods

### `getIndexes()`
#### Return type : `array`

<hr>

### `getTableAttributes()`
Gets all Thor\Database\PdoTable\Attributes\Pdo* attributes.

#### Return type : `array`

<hr>

### `getPdoColumnsDefinitions()`
#### Return type : `array`

<hr>

### `getPrimaryKeys()`
#### Return type : `array`

<hr>

### `getPdoTable()`
Gets the PdoTable representing the table information of this PdoRowInterface.

#### Return type : `Thor\Database\PdoTable\PdoTable\Attributes\PdoTable`

<hr>


## Public methods

### `__construct()`
#### Parameters

* `?string $public_id = null`
* `array $primaries = []`

<hr>

### `getIndexes()`
#### Return type : `array`

<hr>

### `getTableAttributes()`
Gets all Thor\Database\PdoTable\Attributes\Pdo* attributes.

#### Return type : `array`

<hr>

### `toPdoArray()`
PDOStatement::fetch().

#### Return type : `array`

<hr>

### `getPdoColumnsDefinitions()`
#### Return type : `array`

<hr>

### `getPrimaryKeys()`
#### Return type : `array`

<hr>

### `getPdoTable()`
Gets the PdoTable representing the table information of this PdoRowInterface.

#### Return type : `Thor\Database\PdoTable\PdoTable\Attributes\PdoTable`

<hr>

### `fromPdoArray()`
This method hydrates the object from the $pdoArray array.

If $fromDb is true, this equality MUST be true :  getFormerPrimary() === getPrimary(), after this method.

#### Parameters

* `array $pdoArray`
* `bool $fromDb = false`

<hr>

### `getPrimary()`
#### Return type : `array`

<hr>

### `getFormerPrimary()`
#### Return type : `array`

<hr>

### `reset()`
Sets the PdoRowTrait SQL table row primary key  as synced with the DB

<hr>

### `getPrimaryString()`
#### Return type : `string`

<hr>

### `setPrimary()`
Sets primary key(s).

#### Parameters

* `array $primary`

<hr>

### `getPublicId()`
Gets the public_id of this class.

#### Return type : `?string`

<hr>

### `generatePublicId()`
Generates a new GUID formatted public_id..

<hr>


