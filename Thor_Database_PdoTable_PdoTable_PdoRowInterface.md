# PdoRowInterface `interface`

**Namesepace** : `Thor\Database\PdoTable\PdoTable\PdoRowInterface`

Represents a class describing an SQL table.  
  The class implementing this interface can then be used with CrudHelper or SchemaHelper.  
  Use PdoRowTrait, AbstractPdoRow or BasePdoRow to implement easily all methods and use with PdoTable\Attributes.

## Static methods

* [getPdoTable](#getPdoTable)() : Gets the PdoTable representing the table information of this PdoRowInterface.

* [getPdoColumnsDefinitions](#getPdoColumnsDefinitions)() : 

* [getPrimaryKeys](#getPrimaryKeys)() : 

* [getIndexes](#getIndexes)() : 


## Public methods

* [getPdoTable](#getPdoTable)() : Gets the PdoTable representing the table information of this PdoRowInterface.

* [getPdoColumnsDefinitions](#getPdoColumnsDefinitions)() : 

* [getPrimaryKeys](#getPrimaryKeys)() : 

* [getIndexes](#getIndexes)() : 

* [toPdoArray](#toPdoArray)() : PDOStatement::fetch().

* [fromPdoArray](#fromPdoArray)() : This method hydrates the object from the $pdoArray array.  
  If $fromDb is true, this equality MUST be true :  getFormerPrimary() === getPrimary(), after this method.

* [reset](#reset)() : Copy formerPrimary on primary array

* [getPrimary](#getPrimary)() : 

* [getFormerPrimary](#getFormerPrimary)() : 

* [getPrimaryString](#getPrimaryString)() : 


## Static methods

### `getPdoTable()`
Gets the PdoTable representing the table information of this PdoRowInterface.

#### Return type : `Thor\Database\PdoTable\PdoTable\Attributes\PdoTable`

### `getPdoColumnsDefinitions()`


#### Return type : `array`

### `getPrimaryKeys()`


#### Return type : `array`

### `getIndexes()`


#### Return type : `array`


## Public methods

### `getPdoTable()`
Gets the PdoTable representing the table information of this PdoRowInterface.

#### Return type : `Thor\Database\PdoTable\PdoTable\Attributes\PdoTable`

### `getPdoColumnsDefinitions()`


#### Return type : `array`

### `getPrimaryKeys()`


#### Return type : `array`

### `getIndexes()`


#### Return type : `array`

### `toPdoArray()`
PDOStatement::fetch().

#### Return type : `array`

### `fromPdoArray()`
This method hydrates the object from the $pdoArray array.  
  If $fromDb is true, this equality MUST be true :  getFormerPrimary() === getPrimary(), after this method.

#### Parameters

* `array $pdoArray`
* `bool $fromDb = false`

#### Return type : `void`

### `reset()`
Copy formerPrimary on primary array

#### Return type : `void`

### `getPrimary()`


#### Return type : `array`

### `getFormerPrimary()`


#### Return type : `array`

### `getPrimaryString()`


#### Return type : `string`


