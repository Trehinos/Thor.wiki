# PdoColumn `class`

**Namesepace** : `Thor\Database\PdoTable\PdoTable\Attributes\PdoColumn`

Describe a PdoColumn attribute. Use this attribute on a PdoRowInterface implementor
to specify a column from which read and which to write data in the database.

## Public methods

### function __construct : 


#### Parameters

* string $name
* Thor\Database\PdoTable\TableType\TableTypeInterface $type
* bool $nullable = true
* mixed $defaultValue = null

### function toPhp : mixed
Transforms the $sqlValue to a PHP value with this object callable.

#### Parameters

* mixed $sqlValue

### function toSql : mixed
Transforms the $phpValue to an SQL value with this object callable.

#### Parameters

* mixed $phpValue

### function getPhpType : string
Gets the defined PHP type.

### function isNullable : bool
Returns true if this column is nullable.

### function getDefault : mixed
The default value of this column.

### function getName : string
Gets the name of the SQL column.

### function getSqlType : string
Gets the defined SQL type.


