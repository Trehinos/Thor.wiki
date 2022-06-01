# Sqlite `class`

> **Implements** : [DriverInterface](Thor_Database_PdoTable_Driver_DriverInterface)  
> **Namespace** : `Thor\Database\PdoTable\Driver\Sqlite`

## Public methods

* [createTable](#createTable)()
* [addColumn](#addColumn)()
* [primaryKeys](#primaryKeys)()
* [createIndexes](#createIndexes)()
* [addIndex](#addIndex)()

## Public methods

### `createTable()`
#### Parameters

* `string $className`

#### Return type : `string`

<hr>

### `addColumn()`
#### Parameters

* `Thor\Database\PdoTable\PdoTable\Attributes\PdoColumn $column`
* `?string $autoKey = null`

#### Return type : `string`

<hr>

### `primaryKeys()`
#### Parameters

* `Thor\Database\PdoTable\PdoTable\Attributes\PdoTable $table`
* `?string $autoKey = null`

#### Return type : `string`

<hr>

### `createIndexes()`
#### Parameters

* `string $className`

#### Return type : `array`

<hr>

### `addIndex()`
#### Parameters

* `Thor\Database\PdoTable\PdoTable\Attributes\PdoIndex $index`

#### Return type : `string`

<hr>


