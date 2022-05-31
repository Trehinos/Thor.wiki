# PdoTable `class`

**Namesepace** : `Thor\Database\PdoTable\PdoTable\Attributes\PdoTable`

Describe a PdoTable attribute. Use this attribute on a PdoRowInterface implementor
to specify the corresponding table name, primary keys and auto-increment.

## Public methods

### function __construct : 


#### Parameters

* ?string $tableName = null
* array $primary = []
* ?string $auto = null

### function getTableName : ?string
Returns the SQL table name.

### function getPrimaryKeys : array
Returns the primary keys of the class.

### function getAutoColumnName : ?string
Returns the auto-increment column name. Can be null if none is defined.


