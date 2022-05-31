# DriverInterface `interface`

**Namespace** : `Thor\Database\PdoTable\Driver\DriverInterface`

## Public methods

* [addColumn](#addColumn)()1
* [addIndex](#addIndex)()1
* [primaryKeys](#primaryKeys)()1
* [createTable](#createTable)()1
* [createIndexes](#createIndexes)()1

## Public methods

### `addColumn()`
#### Parameters

* `Thor\Database\PdoTable\PdoTable\Attributes\PdoColumn $column`
* `?string $autoKey = null`

#### Return type : `string`

### `addIndex()`
#### Parameters

* `Thor\Database\PdoTable\PdoTable\Attributes\PdoIndex $index`

#### Return type : `string`

### `primaryKeys()`
#### Parameters

* `Thor\Database\PdoTable\PdoTable\Attributes\PdoTable $table`
* `?string $autoKey = null`

#### Return type : `string`

### `createTable()`
#### Parameters

* `string $className`

#### Return type : `string`

### `createIndexes()`
#### Parameters

* `string $className`

#### Return type : `array`


