# ThorConfiguration `final class`

**Namesepace** : `Thor\Configuration\ThorConfiguration`



## Static methods

### function get()


#### Parameters

* mixed $args = ""

#### Return type

static### function fromFile()
Gets the configuration from a file in the resources' folder.

If true, search in the res/static/ folder.

#### Parameters

* string $name
* bool $staticResource = false

#### Return type

static### function loadYml()


#### Parameters

* string $name
* bool $staticResource = false

#### Return type

array### function writeTo()


#### Parameters

* Thor\Configuration\Configuration $configuration
* string $name
* bool $staticResource = false

#### Return type

bool
## Public methods

### function __construct()


#### Parameters

* ?string $thorKernel = null

#### Return type

### function thorKernel()


#### Return type

?string### function appVendor()


#### Return type

string### function appName()


#### Return type

string### function appVersion()


#### Return type

string### function appVersionName()


#### Return type

string### function env()


#### Return type

?Thor\Env### function lang()


#### Return type

string### function timezone()


#### Return type

string### function logPath()


#### Return type

string### function get()


#### Parameters

* mixed $args = ""

#### Return type

static### function fromFile()
Gets the configuration from a file in the resources' folder.

If true, search in the res/static/ folder.

#### Parameters

* string $name
* bool $staticResource = false

#### Return type

static### function loadYml()


#### Parameters

* string $name
* bool $staticResource = false

#### Return type

array### function writeTo()


#### Parameters

* Thor\Configuration\Configuration $configuration
* string $name
* bool $staticResource = false

#### Return type

bool### function merge()


#### Parameters

* Thor\Configuration\Configuration $configuration

#### Return type

static### function offsetExists()


#### Parameters

* mixed $key

#### Return type

### function offsetGet()


#### Parameters

* mixed $key

#### Return type

### function offsetSet()


#### Parameters

* mixed $key
* mixed $value

#### Return type

### function offsetUnset()


#### Parameters

* mixed $key

#### Return type

### function append()


#### Parameters

* mixed $value

#### Return type

### function getArrayCopy()


#### Return type

### function count()


#### Return type

### function getFlags()


#### Return type

### function setFlags()


#### Parameters

* int $flags

#### Return type

### function asort()


#### Parameters

* int $flags = 0

#### Return type

### function ksort()


#### Parameters

* int $flags = 0

#### Return type

### function uasort()


#### Parameters

* callable $callback

#### Return type

### function uksort()


#### Parameters

* callable $callback

#### Return type

### function natsort()


#### Return type

### function natcasesort()


#### Return type

### function unserialize()


#### Parameters

* string $data

#### Return type

### function serialize()


#### Return type

### function __serialize()


#### Return type

### function __unserialize()


#### Parameters

* array $data

#### Return type

### function getIterator()


#### Return type

### function exchangeArray()


#### Parameters

* object|array $array

#### Return type

### function setIteratorClass()


#### Parameters

* string $iteratorClass

#### Return type

### function getIteratorClass()


#### Return type

### function __debugInfo()


#### Return type


