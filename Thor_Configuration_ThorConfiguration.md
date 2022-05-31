# ThorConfiguration `final class`

**Namesepace** : `Thor\Configuration\ThorConfiguration`



## Static methods

### function get : static


#### Parameters

* mixed $args = ""

### function fromFile : static
Gets the configuration from a file in the resources' folder.

If true, search in the res/static/ folder.

#### Parameters

* string $name
* bool $staticResource = false

### function loadYml : array


#### Parameters

* string $name
* bool $staticResource = false

### function writeTo : bool


#### Parameters

* Thor\Configuration\Configuration $configuration
* string $name
* bool $staticResource = false


## Public methods

### function __construct : 


#### Parameters

* ?string $thorKernel = null

### function thorKernel : ?string


### function appVendor : string


### function appName : string


### function appVersion : string


### function appVersionName : string


### function env : ?Thor\Env


### function lang : string


### function timezone : string


### function logPath : string


### function get : static


#### Parameters

* mixed $args = ""

### function fromFile : static
Gets the configuration from a file in the resources' folder.

If true, search in the res/static/ folder.

#### Parameters

* string $name
* bool $staticResource = false

### function loadYml : array


#### Parameters

* string $name
* bool $staticResource = false

### function writeTo : bool


#### Parameters

* Thor\Configuration\Configuration $configuration
* string $name
* bool $staticResource = false

### function merge : static


#### Parameters

* Thor\Configuration\Configuration $configuration

### function offsetExists : 


#### Parameters

* mixed $key

### function offsetGet : 


#### Parameters

* mixed $key

### function offsetSet : 


#### Parameters

* mixed $key
* mixed $value

### function offsetUnset : 


#### Parameters

* mixed $key

### function append : 


#### Parameters

* mixed $value

### function getArrayCopy : 


### function count : 


### function getFlags : 


### function setFlags : 


#### Parameters

* int $flags

### function asort : 


#### Parameters

* int $flags = 0

### function ksort : 


#### Parameters

* int $flags = 0

### function uasort : 


#### Parameters

* callable $callback

### function uksort : 


#### Parameters

* callable $callback

### function natsort : 


### function natcasesort : 


### function unserialize : 


#### Parameters

* string $data

### function serialize : 


### function __serialize : 


### function __unserialize : 


#### Parameters

* array $data

### function getIterator : 


### function exchangeArray : 


#### Parameters

* object|array $array

### function setIteratorClass : 


#### Parameters

* string $iteratorClass

### function getIteratorClass : 


### function __debugInfo : 



