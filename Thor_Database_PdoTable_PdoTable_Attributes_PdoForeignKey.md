# PdoForeignKey `class`

**Namesepace** : `Thor\Database\PdoTable\PdoTable\Attributes\PdoForeignKey`

Represents a foreign key between two classes describing SQL tables.

## Public methods

### function __construct()


#### Parameters

* string $className
* array $targetColumns
* array $localColumns
* ?string $name = null

#### Return type

### function getName()
Gets the foreign key name.

#### Return type

string### function getClassName()
Gets the bound PdoRowInterface implementor class name.

#### Return type

string### function getTargetColumns()
Gets a list of target column names.

#### Return type

array### function getLocalColumns()
Gets the local columns names of the foreign relation.

#### Return type

array
