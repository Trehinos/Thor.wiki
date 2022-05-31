# DriverInterface `interface`

**Namesepace** : `Thor\Database\PdoTable\Driver\DriverInterface`



## Public methods

### function addColumn : string


#### Parameters

* Thor\Database\PdoTable\PdoTable\Attributes\PdoColumn $column
* ?string $autoKey = null

### function addIndex : string


#### Parameters

* Thor\Database\PdoTable\PdoTable\Attributes\PdoIndex $index

### function primaryKeys : string


#### Parameters

* Thor\Database\PdoTable\PdoTable\Attributes\PdoTable $table
* ?string $autoKey = null

### function createTable : string


#### Parameters

* string $className

### function createIndexes : array


#### Parameters

* string $className


