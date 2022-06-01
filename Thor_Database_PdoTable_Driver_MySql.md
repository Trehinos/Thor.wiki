# MySql `class`

> **Implements** : [DriverInterface](Thor_Database_PdoTable_Driver_DriverInterface)  
> **Namespace** : `Thor\Database\PdoTable\Driver\MySql`

## Public methods

* [createTable](#createTable)()
* [addColumn](#addColumn)()
* [addIndex](#addIndex)()
* [primaryKeys](#primaryKeys)()
* [createIndexes](#createIndexes)()

## Public methods

### `createTable()`
#### Parameters

* string `$className`

#### Return type : `string`

<hr>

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

### `createIndexes()`
#### Parameters

* string `$className`

#### Return type : `array`

<hr>


