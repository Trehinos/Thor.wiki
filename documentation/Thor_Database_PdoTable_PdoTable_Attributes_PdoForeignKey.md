# PdoForeignKey `class`

**Namesepace** : `Thor\Database\PdoTable\PdoTable\Attributes\PdoForeignKey`

Represents a foreign key between two classes describing SQL tables.

## Public methods

### function __construct : 


#### Parameters

* string $className
* array $targetColumns
* array $localColumns
* ?string $name = null

### function getName : string
Gets the foreign key name.

### function getClassName : string
Gets the bound PdoRowInterface implementor class name.

### function getTargetColumns : array
Gets a list of target column names.

### function getLocalColumns : array
Gets the local columns names of the foreign relation.


