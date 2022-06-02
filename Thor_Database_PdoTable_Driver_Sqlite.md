# Sqlite `class`

> **FQN** : `Thor\Database\PdoTable\Driver\Sqlite`  
> **Implements** : [DriverInterface](Thor_Database_PdoTable_Driver_DriverInterface)  

## Summary

### Public methods

* [createTable](#createTable)()
* [addColumn](#addColumn)()
* [primaryKeys](#primaryKeys)()
* [createIndexes](#createIndexes)()
* [addIndex](#addIndex)()

## Details

### Public methods

#### `createTable()`
##### Parameters

* `string` `$className`

##### Return type : `string`

<hr>

#### `addColumn()`
##### Parameters

* [PdoColumn](Thor_Database_PdoTable_PdoTable_Attributes_PdoColumn) `$column`
* `?string` `$autoKey = null`

##### Return type : `string`

<hr>

#### `primaryKeys()`
##### Parameters

* [PdoTable](Thor_Database_PdoTable_PdoTable_Attributes_PdoTable) `$table`
* `?string` `$autoKey = null`

##### Return type : `string`

<hr>

#### `createIndexes()`
##### Parameters

* `string` `$className`

##### Return type : `array`

<hr>

#### `addIndex()`
##### Parameters

* [PdoIndex](Thor_Database_PdoTable_PdoTable_Attributes_PdoIndex) `$index`

##### Return type : `string`

<hr>


