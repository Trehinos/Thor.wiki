# DriverInterface `interface`

> **Namespace** : `Thor\Database\PdoTable\Driver\DriverInterface`

## Public methods

* [addColumn](#addColumn)()
* [addIndex](#addIndex)()
* [primaryKeys](#primaryKeys)()
* [createTable](#createTable)()
* [createIndexes](#createIndexes)()

## Public methods

### `addColumn()`
#### Parameters

* Thor\Database\PdoTable\PdoTable\Attributes\PdoColumn `$column`
* ?string `$autoKey = null`

#### Return type : `string`

<hr>

### `addIndex()`
#### Parameters

* Thor\Database\PdoTable\PdoTable\Attributes\PdoIndex `$index`

#### Return type : `string`

<hr>

### `primaryKeys()`
#### Parameters

* Thor\Database\PdoTable\PdoTable\Attributes\PdoTable `$table`
* ?string `$autoKey = null`

#### Return type : `string`

<hr>

### `createTable()`
#### Parameters

* string `$className`

#### Return type : `string`

<hr>

### `createIndexes()`
#### Parameters

* string `$className`

#### Return type : `array`

<hr>


