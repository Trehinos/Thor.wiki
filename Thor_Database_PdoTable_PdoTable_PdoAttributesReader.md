# PdoAttributesReader `final class`

**Namesepace** : `Thor\Database\PdoTable\PdoTable\PdoAttributesReader`

Class used to read PdoTable\Attributes of a class extending PdoRowInterface.

## Static methods

### function parseAttributes()


#### Parameters

* ReflectionClass $rc

#### Return type

array### function _merge()


#### Parameters

* ?Thor\Database\PdoTable\PdoTable\Attributes\PdoTable $tableA
* ?Thor\Database\PdoTable\PdoTable\Attributes\PdoTable $tableB
* array $columnsA
* array $columnsB
* array $indexA
* array $indexB
* array $fkA
* array $fkB

#### Return type

array### function pdoTableInformation()
Returns attributes of the specified class.

#### Parameters

* string $className

#### Return type

array
## Public methods

### function __construct()


#### Parameters

* string $classname

#### Return type

### function getAttributes()
Returns attributes of the read class.

#### Return type

array### function pdoTableInformation()
Returns attributes of the specified class.

#### Parameters

* string $className

#### Return type

array
