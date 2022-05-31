# PdoAttributesReader `final class`

**Namesepace** : `Thor\Database\PdoTable\PdoTable\PdoAttributesReader`

Class used to read PdoTable\Attributes of a class extending PdoRowInterface.

## Static methods

### function parseAttributes : array


#### Parameters

* ReflectionClass $rc

### function _merge : array


#### Parameters

* ?Thor\Database\PdoTable\PdoTable\Attributes\PdoTable $tableA
* ?Thor\Database\PdoTable\PdoTable\Attributes\PdoTable $tableB
* array $columnsA
* array $columnsB
* array $indexA
* array $indexB
* array $fkA
* array $fkB

### function pdoTableInformation : array
Returns attributes of the specified class.

#### Parameters

* string $className


## Public methods

### function __construct : 


#### Parameters

* string $classname

### function getAttributes : array
Returns attributes of the read class.

### function pdoTableInformation : array
Returns attributes of the specified class.

#### Parameters

* string $className


