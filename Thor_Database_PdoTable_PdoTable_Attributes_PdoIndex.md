# PdoIndex `class`

**Namesepace** : `Thor\Database\PdoTable\PdoTable\Attributes\PdoIndex`

Represents an table index.

## Public methods

### function __construct()


#### Parameters

* array $columnNames
* bool $isUnique = false
* ?string $name = null

#### Return type

### function getName()
Gets the index's name.

#### Return type

string### function getColumnNames()
Gets the column names of this index.

#### Return type

array### function isUnique()
Returns true if the index is an unique index.

#### Return type

bool### function getSql()
Gets the constraint's SQL.

#### Return type

string
