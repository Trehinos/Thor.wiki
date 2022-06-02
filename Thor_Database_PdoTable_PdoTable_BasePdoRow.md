# BasePdoRow `abstract class`

> **FQN** : `Thor\Database\PdoTable\PdoTable\BasePdoRow`  
> **Implements** : [PdoRowInterface](Thor_Database_PdoTable_PdoTable_PdoRowInterface)  

  Default implementor of PdoRowInterface.

## Summary

### Static methods

* [getIndexes](#getIndexes)()
* [getTableAttributes](#getTableAttributes)() :  Gets all Thor\Database\PdoTable\Attributes\Pdo* attributes...
* [getPdoColumnsDefinitions](#getPdoColumnsDefinitions)()
* [getPrimaryKeys](#getPrimaryKeys)()
* [getPdoTable](#getPdoTable)() :  Gets the PdoTable representing the table information of this PdoRowInterfa...

### Public methods

* [__construct](#__construct)()
* [toPdoArray](#toPdoArray)()
* [fromPdoArray](#fromPdoArray)() :  This method hydrates the object from the $pdoArray array...
* [getPrimary](#getPrimary)()
* [getFormerPrimary](#getFormerPrimary)()
* [reset](#reset)() :  Sets the PdoRowTrait SQL table row primary key  as synced with the DB ...
* [getPrimaryString](#getPrimaryString)()
* [setPrimary](#setPrimary)() :  Sets primary key(s)...

## Details

### Static methods

#### `getIndexes()`
##### Return type : `array`

<hr>

#### `getTableAttributes()`
  Gets all Thor\Database\PdoTable\Attributes\Pdo* attributes.

##### Attributes

* `#[ArrayShape({"table":"Thor\\Database\\PdoTable\\PdoTable\\Attributes\\PdoTable","columns":"array","indexes":"array","foreign_keys":"array"})]`
##### Return type : `array`

<hr>

#### `getPdoColumnsDefinitions()`
##### Return type : `array`

<hr>

#### `getPrimaryKeys()`
##### Return type : `array`

<hr>

#### `getPdoTable()`
  Gets the PdoTable representing the table information of this PdoRowInterface.

##### Return type : [PdoTable](Thor_Database_PdoTable_PdoTable_Attributes_PdoTable)

<hr>


### Public methods

#### `__construct()`
##### Parameters

* `array` `$primaries = []`

<hr>

#### `toPdoArray()`
##### Return type : `array`

<hr>

#### `fromPdoArray()`
  This method hydrates the object from the $pdoArray array.  
 If $fromDb is true, this equality MUST be true :  getFormerPrimary() === getPrimary(), after this method.

##### Parameters

* `array` `$pdoArray`
* `bool` `$fromDb = false`

<hr>

#### `getPrimary()`
##### Return type : `array`

<hr>

#### `getFormerPrimary()`
##### Return type : `array`

<hr>

#### `reset()`
  Sets the PdoRowTrait SQL table row primary key  as synced with the DB

<hr>

#### `getPrimaryString()`
##### Attributes

* `#[Pure()]`
##### Return type : `string`

<hr>

#### `setPrimary()`
  Sets primary key(s).

##### Parameters

* `array` `$primary`

<hr>


