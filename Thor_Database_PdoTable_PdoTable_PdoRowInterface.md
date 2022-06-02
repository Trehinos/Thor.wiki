# PdoRowInterface `interface`

> **FQN** : `Thor\Database\PdoTable\PdoTable\PdoRowInterface`  

  Represents a class describing an SQL table.  
 The class implementing this interface can then be used with CrudHelper or SchemaHelper.  
 Use PdoRowTrait, AbstractPdoRow or BasePdoRow to implement easily all methods and use with PdoTable\Attributes.

## Summary

### Static methods

* [getPdoTable](#getPdoTable)() :  Gets the PdoTable representing the table information of this PdoRowInterfa...
* [getPdoColumnsDefinitions](#getPdoColumnsDefinitions)() :  Returns an array of 'column_name' => 'SQL_COLUMN_TYPE(SIZE)'...
* [getPrimaryKeys](#getPrimaryKeys)() :  Returns an array of field name(s)...
* [getIndexes](#getIndexes)() :  Returns an array of PdoIndex containing indexes information...

### Public methods

* [toPdoArray](#toPdoArray)() :  Returns an array representation of this object which is the same as it wou...
* [fromPdoArray](#fromPdoArray)() :  This method hydrates the object from the $pdoArray array...
* [reset](#reset)() :  Copy formerPrimary on primary array ...
* [getPrimary](#getPrimary)() :  Get primary keys in an array of 'column_name' => PHP_value...
* [getFormerPrimary](#getFormerPrimary)() :  Get primary keys as loaded from DB...
* [getPrimaryString](#getPrimaryString)() :  Get primary keys in a concatenated string...

## Details

### Static methods

#### `getPdoTable()`
  Gets the PdoTable representing the table information of this PdoRowInterface.

##### Return type : [PdoTable](Thor_Database_PdoTable_PdoTable_Attributes_PdoTable)

<hr>

#### `getPdoColumnsDefinitions()`
  Returns an array of 'column_name' => 'SQL_COLUMN_TYPE(SIZE)'.

##### Return type : `array`

<hr>

#### `getPrimaryKeys()`
  Returns an array of field name(s).

##### Return type : `array`

<hr>

#### `getIndexes()`
  Returns an array of PdoIndex containing indexes information.

##### Return type : `array`

<hr>


### Public methods

#### `toPdoArray()`
  Returns an array representation of this object which is the same as it would be returned by

                PDOStatement::fetch().

##### Return type : `array`

<hr>

#### `fromPdoArray()`
  This method hydrates the object from the $pdoArray array.  
 If $fromDb is true, this equality MUST be true :  getFormerPrimary() === getPrimary(), after this method.

##### Parameters

* `array` `$pdoArray`
* `bool` `$fromDb = false`

<hr>

#### `reset()`
  Copy formerPrimary on primary array

<hr>

#### `getPrimary()`
  Get primary keys in an array of 'column_name' => PHP_value.

##### Return type : `array`

<hr>

#### `getFormerPrimary()`
  Get primary keys as loaded from DB. Empty if not loaded from DB.

##### Return type : `array`

<hr>

#### `getPrimaryString()`
  Get primary keys in a concatenated string.

##### Return type : `string`

<hr>


