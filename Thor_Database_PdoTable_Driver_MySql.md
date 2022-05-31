# MySql `class`

**Namesepace** : `Thor\Database\PdoTable\Driver\MySql`



## Public methods

* [createTable](#createTable)() : 

* [addColumn](#addColumn)() : 

* [addIndex](#addIndex)() : 

* [primaryKeys](#primaryKeys)() : 

* [createIndexes](#createIndexes)() : 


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

### `addIndex()`


#### Parameters

* `Thor\Database\PdoTable\PdoTable\Attributes\PdoIndex $index`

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


