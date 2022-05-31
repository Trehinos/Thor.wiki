# PdoIndex `class`

**Namesepace** : `Thor\Database\PdoTable\PdoTable\Attributes\PdoIndex`

Represents an table index.

## Public methods

### function __construct : 


#### Parameters

* array $columnNames
* bool $isUnique = false
* ?string $name = null

### function getName : string
Gets the index's name.

### function getColumnNames : array
Gets the column names of this index.

### function isUnique : bool
Returns true if the index is an unique index.

### function getSql : string
Gets the constraint's SQL.


