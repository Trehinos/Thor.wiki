# Sqlite `class`

**Namesepace** : `Thor\Database\PdoTable\Driver\Sqlite`



## Public methods

### function createTable()


#### Parameters

* string $className

#### Return type

string### function addColumn()


#### Parameters

* Thor\Database\PdoTable\PdoTable\Attributes\PdoColumn $column
* ?string $autoKey = null

#### Return type

string### function primaryKeys()


#### Parameters

* Thor\Database\PdoTable\PdoTable\Attributes\PdoTable $table
* ?string $autoKey = null

#### Return type

string### function createIndexes()


#### Parameters

* string $className

#### Return type

array### function addIndex()


#### Parameters

* Thor\Database\PdoTable\PdoTable\Attributes\PdoIndex $index

#### Return type

string
