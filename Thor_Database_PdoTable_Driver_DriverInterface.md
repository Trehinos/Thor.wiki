# DriverInterface `interface`

**Namesepace** : `Thor\Database\PdoTable\Driver\DriverInterface`



## Public methods

* [addColumn](#addColumn)() : 

* [addIndex](#addIndex)() : 

* [primaryKeys](#primaryKeys)() : 

* [createTable](#createTable)() : 

* [createIndexes](#createIndexes)() : 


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


