# PdoCollection `final class`

**Namesepace** : `Thor\Database\PdoExtension\PdoCollection`

Holds a collection of PdoHandlers.

## Static methods

### function createFromConfiguration()
Creates the PdoCollection from a configuration array.

#### Parameters

* Thor\Framework\Configurations\DatabasesConfiguration $db_config

#### Return type

self### function combine()


#### Parameters

* self $keys
* self $values

#### Return type

static### function fillKeys()


#### Parameters

* self $keys
* mixed $value

#### Return type

static### function fill()


#### Parameters

* int $start = 0
* int $count = 1
* mixed $value = ""

#### Return type

static### function range()


#### Parameters

* string|int|float $start
* string|int|float $end
* int|float $step = 1

#### Return type

static
## Public methods

### function __construct()


#### Return type

### function add()
Adds a new PdoHandler in the collection.

Fluent method.

#### Parameters

* string $connectionName
* Thor\Database\PdoExtension\PdoHandler $handler

#### Return type

self### function get()
Gets a PdoHandler from its name.

If the PdoHandler is not found in the collection, this method returns null.

#### Parameters

* string $connectionName = "default"

#### Return type

?Thor\Database\PdoExtension\PdoHandler### function all()
Gets all PdoHandlers in this collection.

#### Return type

array### function createFromConfiguration()
Creates the PdoCollection from a configuration array.

#### Parameters

* Thor\Framework\Configurations\DatabasesConfiguration $db_config

#### Return type

self### function combine()


#### Parameters

* self $keys
* self $values

#### Return type

static### function fillKeys()


#### Parameters

* self $keys
* mixed $value

#### Return type

static### function fill()


#### Parameters

* int $start = 0
* int $count = 1
* mixed $value = ""

#### Return type

static### function range()


#### Parameters

* string|int|float $start
* string|int|float $end
* int|float $step = 1

#### Return type

static### function __serialize()


#### Return type

array### function __unserialize()


#### Parameters

* array $data

#### Return type

void### function toArray()


#### Return type

array### function offsetExists()


#### Parameters

* mixed $offset

#### Return type

bool### function offsetGet()


#### Parameters

* mixed $offset

#### Return type

mixed### function offsetSet()


#### Parameters

* mixed $offset
* mixed $value

#### Return type

void### function offsetUnset()


#### Parameters

* mixed $offset

#### Return type

void### function count()


#### Parameters

* bool $recursive = false

#### Return type

int### function current()


#### Return type

mixed### function next()


#### Return type

void### function key()


#### Return type

string|int### function valid()


#### Return type

bool### function rewind()


#### Return type

void### function changeKeyCase()


#### Parameters

* Thor\Structures\Collection\KeyCase $case

#### Return type

static### function chunk()


#### Parameters

* int $length
* bool $preserveKeys = false

#### Return type

static### function column()


#### Parameters

* string|int|null $columnKey
* string|int|null $indexKey = null

#### Return type

static### function countValues()


#### Return type

static### function filter()


#### Parameters

* ?callable $filterFunction = null
* Thor\Structures\Collection\FilterMode $mode = (not string)

#### Return type

static### function flip()


#### Return type

static### function keys()


#### Parameters

* mixed $searchValue = null
* bool $strict = false

#### Return type

static### function map()


#### Parameters

* ?callable $function
* self $arrays = ""

#### Return type

static### function merge()


#### Parameters

* self $arrays = ""

#### Return type

static### function mergeRecursive()


#### Parameters

* self $arrays = ""

#### Return type

static### function pad()


#### Parameters

* int $length
* mixed $value

#### Return type

static### function replace()


#### Parameters

* self $replacements = ""

#### Return type

static### function replaceRecursive()


#### Parameters

* self $replacements = ""

#### Return type

static### function reverse()


#### Parameters

* bool $preserveKeys = false

#### Return type

static### function slice()


#### Parameters

* int $offset
* ?int $length = null
* bool $preserveKeys = false

#### Return type

static### function splice()


#### Parameters

* int $offset
* ?int $length = null
* self $replacement = (not string)

#### Return type

static### function unique()


#### Parameters

* Thor\Structures\Collection\UniqueSortFlag $sortFlag = (not string)

#### Return type

static### function values()


#### Return type

static### function diff()


#### Parameters

* self $arrays = ""

#### Return type

static### function uDiff()


#### Parameters

* callable $compare
* self $arrays = ""

#### Return type

static### function diffAssoc()


#### Parameters

* self $arrays = ""

#### Return type

static### function diffUAssoc()


#### Parameters

* callable $compare
* self $arrays = ""

#### Return type

static### function uDiffAssoc()


#### Parameters

* callable $compare
* self $arrays = ""

#### Return type

static### function uDiffUAssoc()


#### Parameters

* callable $compareKey
* callable $compareValue
* self $arrays = ""

#### Return type

static### function diffKey()


#### Parameters

* self $arrays = ""

#### Return type

static### function diffUKey()


#### Parameters

* callable $compare
* self $arrays = ""

#### Return type

static### function intersect()


#### Parameters

* self $arrays = ""

#### Return type

static### function uIntersect()


#### Parameters

* callable $compare
* self $arrays = ""

#### Return type

static### function intersectAssoc()


#### Parameters

* self $arrays = ""

#### Return type

static### function uIntersectAssoc()


#### Parameters

* callable $compare
* self $arrays = ""

#### Return type

static### function intersectKey()


#### Parameters

* self $arrays = ""

#### Return type

static### function intersectUAssoc()


#### Parameters

* callable $compare
* self $arrays = ""

#### Return type

static### function uIntersectUAssoc()


#### Parameters

* callable $compareKey
* callable $compareValue
* self $arrays = ""

#### Return type

static### function intersectUKey()


#### Parameters

* callable $compare
* self $arrays = ""

#### Return type

static### function rand()


#### Parameters

* int $num = 1

#### Return type

static|string|int### function search()


#### Parameters

* mixed $needle
* bool $strict = false

#### Return type

string|int|false### function isList()


#### Return type

bool### function keyExists()


#### Parameters

* string|int $key

#### Return type

bool### function keyFirst()


#### Return type

string|int|null### function keyLast()


#### Return type

string|int|null### function product()


#### Return type

int|float### function sum()


#### Return type

int|float### function reduce()


#### Parameters

* callable $callback
* mixed $initial = null

#### Return type

mixed### function in()


#### Parameters

* mixed $needle
* bool $strict = false

#### Return type

bool### function multiSort()


#### Parameters

* Thor\Structures\Collection\SortOrder $sortOrder = (not string)
* Thor\Structures\Collection\SortFlag $sortFlag = (not string)

#### Return type

void### function pop()


#### Return type

mixed### function push()


#### Parameters

* mixed $values = ""

#### Return type

int### function shift()


#### Return type

mixed### function unshift()


#### Parameters

* mixed $values = ""

#### Return type

int### function walk()


#### Parameters

* callable $callback
* mixed $arg = null

#### Return type

bool### function shuffle()


#### Return type

bool### function sort()


#### Parameters

* Thor\Structures\Collection\SortOrder $order = (not string)
* Thor\Structures\Collection\SortFlag $flag = (not string)
* bool $preserveKeys = false

#### Return type

bool### function kSort()


#### Parameters

* Thor\Structures\Collection\SortOrder $order = (not string)
* Thor\Structures\Collection\SortFlag $flag = (not string)

#### Return type

bool### function natSort()


#### Parameters

* bool $caseInsensitive = false

#### Return type

bool### function uSort()


#### Parameters

* callable $compare
* bool $sortKeys = false
* bool $preserveKeys = false

#### Return type

bool
