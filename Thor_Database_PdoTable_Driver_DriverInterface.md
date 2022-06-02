# DriverInterface `interface`

> **FQN** : `Thor\Database\PdoTable\Driver\DriverInterface`  

## Summary

### Public methods

* [addColumn](#addColumn)()
* [addIndex](#addIndex)()
* [primaryKeys](#primaryKeys)()
* [createTable](#createTable)()
* [createIndexes](#createIndexes)()

## Details

### Public methods

#### `addColumn()`
##### Parameters

* [PdoColumn](Thor_Database_PdoTable_PdoTable_Attributes_PdoColumn) `$column`
* `?string` `$autoKey = null`

##### Return type : `string`

<hr>

#### `addIndex()`
##### Parameters

* [PdoIndex](Thor_Database_PdoTable_PdoTable_Attributes_PdoIndex) `$index`

##### Return type : `string`

<hr>

#### `primaryKeys()`
##### Parameters

* [PdoTable](Thor_Database_PdoTable_PdoTable_Attributes_PdoTable) `$table`
* `?string` `$autoKey = null`

##### Return type : `string`

<hr>

#### `createTable()`
##### Parameters

* `string` `$className`

##### Return type : `string`

<hr>

#### `createIndexes()`
##### Parameters

* `string` `$className`

##### Return type : `array`

<hr>


