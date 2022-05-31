# PdoRowConverter `final class`

**Namesepace** : `Thor\Database\PdoTable\PdoTable\PdoRowConverter`

This class is made to convert various forms of data around PdoRowInterface.

Converts :
- `PdoRowInterface` `<->` array
- `PdoRowInterface` `<->` json string

## Static methods

### function fromJson : self


#### Parameters

* string $className
* string $json
* mixed $constructorArguments = ""

### function fromArray : self


#### Parameters

* string $className
* array $data
* mixed $constructorArguments = ""


## Public methods

### function __construct : 


#### Parameters

* Thor\Database\PdoTable\PdoTable\PdoRowInterface $pdoRow

### function fromJson : self


#### Parameters

* string $className
* string $json
* mixed $constructorArguments = ""

### function fromArray : self


#### Parameters

* string $className
* array $data
* mixed $constructorArguments = ""

### function get : Thor\Database\PdoTable\PdoTable\PdoRowInterface
Gets the instantiated PdoRow.

### function toJson : string
Gets the json string of the current PdoRow.

### function toArray : array



