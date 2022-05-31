# PdoCollection `final class`

**Namesepace** : `Thor\Database\PdoExtension\PdoCollection`

Holds a collection of PdoHandlers.

## Static methods

### function createFromConfiguration : self
Creates the PdoCollection from a configuration array.

#### Parameters

* Thor\Framework\Configurations\DatabasesConfiguration $db_config

### function combine : static


#### Parameters

* self $keys
* self $values

### function fillKeys : static


#### Parameters

* self $keys
* mixed $value

### function fill : static


#### Parameters

* int $start = 0
* int $count = 1
* mixed $value = ""

### function range : static


#### Parameters

* string|int|float $start
* string|int|float $end
* int|float $step = 1


## Public methods

### function __construct : 


### function add : self
Adds a new PdoHandler in the collection.

Fluent method.

#### Parameters

* string $connectionName
* Thor\Database\PdoExtension\PdoHandler $handler

### function get : ?Thor\Database\PdoExtension\PdoHandler
Gets a PdoHandler from its name.

If the PdoHandler is not found in the collection, this method returns null.

#### Parameters

* string $connectionName = "default"

### function all : array
Gets all PdoHandlers in this collection.

### function createFromConfiguration : self
Creates the PdoCollection from a configuration array.

#### Parameters

* Thor\Framework\Configurations\DatabasesConfiguration $db_config

### function combine : static


#### Parameters

* self $keys
* self $values

### function fillKeys : static


#### Parameters

* self $keys
* mixed $value

### function fill : static


#### Parameters

* int $start = 0
* int $count = 1
* mixed $value = ""

### function range : static


#### Parameters

* string|int|float $start
* string|int|float $end
* int|float $step = 1

### function __serialize : array


### function __unserialize : void


#### Parameters

* array $data

### function toArray : array


### function offsetExists : bool


#### Parameters

* mixed $offset

### function offsetGet : mixed


#### Parameters

* mixed $offset

### function offsetSet : void


#### Parameters

* mixed $offset
* mixed $value

### function offsetUnset : void


#### Parameters

* mixed $offset

### function count : int


#### Parameters

* bool $recursive = false

### function current : mixed


### function next : void


### function key : string|int


### function valid : bool


### function rewind : void


### function changeKeyCase : static


#### Parameters

* Thor\Structures\Collection\KeyCase $case

### function chunk : static


#### Parameters

* int $length
* bool $preserveKeys = false

### function column : static


#### Parameters

* string|int|null $columnKey
* string|int|null $indexKey = null

### function countValues : static


### function filter : static


#### Parameters

* ?callable $filterFunction = null
* Thor\Structures\Collection\FilterMode $mode = (not string)

### function flip : static


### function keys : static


#### Parameters

* mixed $searchValue = null
* bool $strict = false

### function map : static


#### Parameters

* ?callable $function
* self $arrays = ""

### function merge : static


#### Parameters

* self $arrays = ""

### function mergeRecursive : static


#### Parameters

* self $arrays = ""

### function pad : static


#### Parameters

* int $length
* mixed $value

### function replace : static


#### Parameters

* self $replacements = ""

### function replaceRecursive : static


#### Parameters

* self $replacements = ""

### function reverse : static


#### Parameters

* bool $preserveKeys = false

### function slice : static


#### Parameters

* int $offset
* ?int $length = null
* bool $preserveKeys = false

### function splice : static


#### Parameters

* int $offset
* ?int $length = null
* self $replacement = (not string)

### function unique : static


#### Parameters

* Thor\Structures\Collection\UniqueSortFlag $sortFlag = (not string)

### function values : static


### function diff : static


#### Parameters

* self $arrays = ""

### function uDiff : static


#### Parameters

* callable $compare
* self $arrays = ""

### function diffAssoc : static


#### Parameters

* self $arrays = ""

### function diffUAssoc : static


#### Parameters

* callable $compare
* self $arrays = ""

### function uDiffAssoc : static


#### Parameters

* callable $compare
* self $arrays = ""

### function uDiffUAssoc : static


#### Parameters

* callable $compareKey
* callable $compareValue
* self $arrays = ""

### function diffKey : static


#### Parameters

* self $arrays = ""

### function diffUKey : static


#### Parameters

* callable $compare
* self $arrays = ""

### function intersect : static


#### Parameters

* self $arrays = ""

### function uIntersect : static


#### Parameters

* callable $compare
* self $arrays = ""

### function intersectAssoc : static


#### Parameters

* self $arrays = ""

### function uIntersectAssoc : static


#### Parameters

* callable $compare
* self $arrays = ""

### function intersectKey : static


#### Parameters

* self $arrays = ""

### function intersectUAssoc : static


#### Parameters

* callable $compare
* self $arrays = ""

### function uIntersectUAssoc : static


#### Parameters

* callable $compareKey
* callable $compareValue
* self $arrays = ""

### function intersectUKey : static


#### Parameters

* callable $compare
* self $arrays = ""

### function rand : static|string|int


#### Parameters

* int $num = 1

### function search : string|int|false


#### Parameters

* mixed $needle
* bool $strict = false

### function isList : bool


### function keyExists : bool


#### Parameters

* string|int $key

### function keyFirst : string|int|null


### function keyLast : string|int|null


### function product : int|float


### function sum : int|float


### function reduce : mixed


#### Parameters

* callable $callback
* mixed $initial = null

### function in : bool


#### Parameters

* mixed $needle
* bool $strict = false

### function multiSort : void


#### Parameters

* Thor\Structures\Collection\SortOrder $sortOrder = (not string)
* Thor\Structures\Collection\SortFlag $sortFlag = (not string)

### function pop : mixed


### function push : int


#### Parameters

* mixed $values = ""

### function shift : mixed


### function unshift : int


#### Parameters

* mixed $values = ""

### function walk : bool


#### Parameters

* callable $callback
* mixed $arg = null

### function shuffle : bool


### function sort : bool


#### Parameters

* Thor\Structures\Collection\SortOrder $order = (not string)
* Thor\Structures\Collection\SortFlag $flag = (not string)
* bool $preserveKeys = false

### function kSort : bool


#### Parameters

* Thor\Structures\Collection\SortOrder $order = (not string)
* Thor\Structures\Collection\SortFlag $flag = (not string)

### function natSort : bool


#### Parameters

* bool $caseInsensitive = false

### function uSort : bool


#### Parameters

* callable $compare
* bool $sortKeys = false
* bool $preserveKeys = false


