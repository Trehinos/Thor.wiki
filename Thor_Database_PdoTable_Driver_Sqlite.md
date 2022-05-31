# Sqlite `class`

**Namesepace** : `Thor\Database\PdoTable\Driver\Sqlite`



## Public methods

* [createTable](#createTable)() : 

* [addColumn](#addColumn)() : 

* [primaryKeys](#primaryKeys)() : 

* [createIndexes](#createIndexes)() : 

* [addIndex](#addIndex)() : 


## Public methods

### `createTable()`


#### Parameters

* `string $className`

#### Return type : `string`

### `addColumn()`


#### Parameters

* `Thor\Database\PdoTable\PdoTable\Attributes\PdoColumn $column`
* `?string $autoKey = null`

#### Return type : `string`

### `primaryKeys()`


#### Parameters

* `Thor\Database\PdoTable\PdoTable\Attributes\PdoTable $table`
* `?string $autoKey = null`

#### Return type : `string`

### `createIndexes()`


#### Parameters

* `string $className`

#### Return type : `array`

### `addIndex()`


#### Parameters

* `Thor\Database\PdoTable\PdoTable\Attributes\PdoIndex $index`

#### Return type : `string`


