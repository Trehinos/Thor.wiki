# PdoRowConverter `final class`

**Namesepace** : `Thor\Database\PdoTable\PdoTable\PdoRowConverter`

This class is made to convert various forms of data around PdoRowInterface.

Converts :
- `PdoRowInterface` `<->` array
- `PdoRowInterface` `<->` json string

## Static methods

### function fromJson()


#### Parameters

* string $className
* string $json
* mixed $constructorArguments = ""

#### Return type

self### function fromArray()


#### Parameters

* string $className
* array $data
* mixed $constructorArguments = ""

#### Return type

self
## Public methods

### function __construct()


#### Parameters

* Thor\Database\PdoTable\PdoTable\PdoRowInterface $pdoRow

#### Return type

### function fromJson()


#### Parameters

* string $className
* string $json
* mixed $constructorArguments = ""

#### Return type

self### function fromArray()


#### Parameters

* string $className
* array $data
* mixed $constructorArguments = ""

#### Return type

self### function get()
Gets the instantiated PdoRow.

#### Return type

Thor\Database\PdoTable\PdoTable\PdoRowInterface### function toJson()
Gets the json string of the current PdoRow.

#### Return type

string### function toArray()


#### Return type

array
