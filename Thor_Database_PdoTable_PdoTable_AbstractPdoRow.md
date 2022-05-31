# AbstractPdoRow `abstract class`

**Namesepace** : `Thor\Database\PdoTable\PdoTable\AbstractPdoRow`

Merges BasePdoRow and HasPublicId.

## Static methods

* [getIndexes](#getIndexes)() : 

* [getTableAttributes](#getTableAttributes)() : Gets all Thor\Database\PdoTable\Attributes\Pdo* attributes.

* [getPdoColumnsDefinitions](#getPdoColumnsDefinitions)() : 

* [getPrimaryKeys](#getPrimaryKeys)() : 

* [getPdoTable](#getPdoTable)() : Gets the PdoTable representing the table information of this PdoRowInterface.


## Public methods

* [__construct](#__construct)() : 

* [getIndexes](#getIndexes)() : 

* [getTableAttributes](#getTableAttributes)() : Gets all Thor\Database\PdoTable\Attributes\Pdo* attributes.

* [toPdoArray](#toPdoArray)() : PDOStatement::fetch().

* [getPdoColumnsDefinitions](#getPdoColumnsDefinitions)() : 

* [getPrimaryKeys](#getPrimaryKeys)() : 

* [getPdoTable](#getPdoTable)() : Gets the PdoTable representing the table information of this PdoRowInterface.

* [fromPdoArray](#fromPdoArray)() : This method hydrates the object from the $pdoArray array.  
  If $fromDb is true, this equality MUST be true :  getFormerPrimary() === getPrimary(), after this method.

* [getPrimary](#getPrimary)() : 

* [getFormerPrimary](#getFormerPrimary)() : 

* [reset](#reset)() : Sets the PdoRowTrait SQL table row primary key  as synced with the DB

* [getPrimaryString](#getPrimaryString)() : 

* [setPrimary](#setPrimary)() : Sets primary key(s).

* [getPublicId](#getPublicId)() : Gets the public_id of this class.

* [generatePublicId](#generatePublicId)() : Generates a new GUID formatted public_id..


## Static methods

### `getIndexes()`


#### Return type : `array`

### `getTableAttributes()`
Gets all Thor\Database\PdoTable\Attributes\Pdo* attributes.

#### Return type : `array`

### `getPdoColumnsDefinitions()`


#### Return type : `array`

### `getPrimaryKeys()`


#### Return type : `array`

### `getPdoTable()`
Gets the PdoTable representing the table information of this PdoRowInterface.

#### Return type : `Thor\Database\PdoTable\PdoTable\Attributes\PdoTable`


## Public methods

### `__construct()`


#### Parameters

* `?string $public_id = null`
* `array $primaries = []`

#### Return type : ``

### `getIndexes()`


#### Return type : `array`

### `getTableAttributes()`
Gets all Thor\Database\PdoTable\Attributes\Pdo* attributes.

#### Return type : `array`

### `toPdoArray()`
PDOStatement::fetch().

#### Return type : `array`

### `getPdoColumnsDefinitions()`


#### Return type : `array`

### `getPrimaryKeys()`


#### Return type : `array`

### `getPdoTable()`
Gets the PdoTable representing the table information of this PdoRowInterface.

#### Return type : `Thor\Database\PdoTable\PdoTable\Attributes\PdoTable`

### `fromPdoArray()`
This method hydrates the object from the $pdoArray array.  
  If $fromDb is true, this equality MUST be true :  getFormerPrimary() === getPrimary(), after this method.

#### Parameters

* `array $pdoArray`
* `bool $fromDb = false`

#### Return type : `void`

### `getPrimary()`


#### Return type : `array`

### `getFormerPrimary()`


#### Return type : `array`

### `reset()`
Sets the PdoRowTrait SQL table row primary key  as synced with the DB

#### Return type : `void`

### `getPrimaryString()`


#### Return type : `string`

### `setPrimary()`
Sets primary key(s).

#### Parameters

* `array $primary`

#### Return type : `void`

### `getPublicId()`
Gets the public_id of this class.

#### Return type : `?string`

### `generatePublicId()`
Generates a new GUID formatted public_id..

#### Return type : `void`


