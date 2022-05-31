# PdoCollection `final class`

**Namesepace** : `Thor\Database\PdoExtension\PdoCollection`

Holds a collection of PdoHandlers.

## Static methods

* [createFromConfiguration](#createFromConfiguration)() : Creates the PdoCollection from a configuration array.

* [combine](#combine)() : 

* [fillKeys](#fillKeys)() : 

* [fill](#fill)() : 

* [range](#range)() : 


## Public methods

* [__construct](#__construct)() : 

* [add](#add)() : Adds a new PdoHandler in the collection.  
  Fluent method.

* [get](#get)() : Gets a PdoHandler from its name.  
  If the PdoHandler is not found in the collection, this method returns null.

* [all](#all)() : Gets all PdoHandlers in this collection.

* [createFromConfiguration](#createFromConfiguration)() : Creates the PdoCollection from a configuration array.

* [combine](#combine)() : 

* [fillKeys](#fillKeys)() : 

* [fill](#fill)() : 

* [range](#range)() : 

* [__serialize](#__serialize)() : 

* [__unserialize](#__unserialize)() : 

* [toArray](#toArray)() : 

* [offsetExists](#offsetExists)() : 

* [offsetGet](#offsetGet)() : 

* [offsetSet](#offsetSet)() : 

* [offsetUnset](#offsetUnset)() : 

* [count](#count)() : 

* [current](#current)() : 

* [next](#next)() : 

* [key](#key)() : 

* [valid](#valid)() : 

* [rewind](#rewind)() : 

* [changeKeyCase](#changeKeyCase)() : 

* [chunk](#chunk)() : 

* [column](#column)() : 

* [countValues](#countValues)() : 

* [filter](#filter)() : 

* [flip](#flip)() : 

* [keys](#keys)() : 

* [map](#map)() : 

* [merge](#merge)() : 

* [mergeRecursive](#mergeRecursive)() : 

* [pad](#pad)() : 

* [replace](#replace)() : 

* [replaceRecursive](#replaceRecursive)() : 

* [reverse](#reverse)() : 

* [slice](#slice)() : 

* [splice](#splice)() : 

* [unique](#unique)() : 

* [values](#values)() : 

* [diff](#diff)() : 

* [uDiff](#uDiff)() : 

* [diffAssoc](#diffAssoc)() : 

* [diffUAssoc](#diffUAssoc)() : 

* [uDiffAssoc](#uDiffAssoc)() : 

* [uDiffUAssoc](#uDiffUAssoc)() : 

* [diffKey](#diffKey)() : 

* [diffUKey](#diffUKey)() : 

* [intersect](#intersect)() : 

* [uIntersect](#uIntersect)() : 

* [intersectAssoc](#intersectAssoc)() : 

* [uIntersectAssoc](#uIntersectAssoc)() : 

* [intersectKey](#intersectKey)() : 

* [intersectUAssoc](#intersectUAssoc)() : 

* [uIntersectUAssoc](#uIntersectUAssoc)() : 

* [intersectUKey](#intersectUKey)() : 

* [rand](#rand)() : 

* [search](#search)() : 

* [isList](#isList)() : 

* [keyExists](#keyExists)() : 

* [keyFirst](#keyFirst)() : 

* [keyLast](#keyLast)() : 

* [product](#product)() : 

* [sum](#sum)() : 

* [reduce](#reduce)() : 

* [in](#in)() : 

* [multiSort](#multiSort)() : 

* [pop](#pop)() : 

* [push](#push)() : 

* [shift](#shift)() : 

* [unshift](#unshift)() : 

* [walk](#walk)() : 

* [shuffle](#shuffle)() : 

* [sort](#sort)() : 

* [kSort](#kSort)() : 

* [natSort](#natSort)() : 

* [uSort](#uSort)() : 


## Static methods

### `createFromConfiguration()`
Creates the PdoCollection from a configuration array.

#### Parameters

* `Thor\Framework\Configurations\DatabasesConfiguration $db_config`

#### Return type : `self`

### `combine()`


#### Parameters

* `self $keys`
* `self $values`

#### Return type : `static`

### `fillKeys()`


#### Parameters

* `self $keys`
* `mixed $value`

#### Return type : `static`

### `fill()`


#### Parameters

* `int $start = 0`
* `int $count = 1`
* `mixed $value = ""`

#### Return type : `static`

### `range()`


#### Parameters

* `string|int|float $start`
* `string|int|float $end`
* `int|float $step = 1`

#### Return type : `static`


## Public methods

### `__construct()`


#### Return type : ``

### `add()`
Adds a new PdoHandler in the collection.  
  Fluent method.

#### Parameters

* `string $connectionName`
* `Thor\Database\PdoExtension\PdoHandler $handler`

#### Return type : `self`

### `get()`
Gets a PdoHandler from its name.  
  If the PdoHandler is not found in the collection, this method returns null.

#### Parameters

* `string $connectionName = "default"`

#### Return type : `?Thor\Database\PdoExtension\PdoHandler`

### `all()`
Gets all PdoHandlers in this collection.

#### Return type : `array`

### `createFromConfiguration()`
Creates the PdoCollection from a configuration array.

#### Parameters

* `Thor\Framework\Configurations\DatabasesConfiguration $db_config`

#### Return type : `self`

### `combine()`


#### Parameters

* `self $keys`
* `self $values`

#### Return type : `static`

### `fillKeys()`


#### Parameters

* `self $keys`
* `mixed $value`

#### Return type : `static`

### `fill()`


#### Parameters

* `int $start = 0`
* `int $count = 1`
* `mixed $value = ""`

#### Return type : `static`

### `range()`


#### Parameters

* `string|int|float $start`
* `string|int|float $end`
* `int|float $step = 1`

#### Return type : `static`

### `__serialize()`


#### Return type : `array`

### `__unserialize()`


#### Parameters

* `array $data`

#### Return type : `void`

### `toArray()`


#### Return type : `array`

### `offsetExists()`


#### Parameters

* `mixed $offset`

#### Return type : `bool`

### `offsetGet()`


#### Parameters

* `mixed $offset`

#### Return type : `mixed`

### `offsetSet()`


#### Parameters

* `mixed $offset`
* `mixed $value`

#### Return type : `void`

### `offsetUnset()`


#### Parameters

* `mixed $offset`

#### Return type : `void`

### `count()`


#### Parameters

* `bool $recursive = false`

#### Return type : `int`

### `current()`


#### Return type : `mixed`

### `next()`


#### Return type : `void`

### `key()`


#### Return type : `string|int`

### `valid()`


#### Return type : `bool`

### `rewind()`


#### Return type : `void`

### `changeKeyCase()`


#### Parameters

* `Thor\Structures\Collection\KeyCase $case`

#### Return type : `static`

### `chunk()`


#### Parameters

* `int $length`
* `bool $preserveKeys = false`

#### Return type : `static`

### `column()`


#### Parameters

* `string|int|null $columnKey`
* `string|int|null $indexKey = null`

#### Return type : `static`

### `countValues()`


#### Return type : `static`

### `filter()`


#### Parameters

* `?callable $filterFunction = null`
* `Thor\Structures\Collection\FilterMode $mode = (...)`

#### Return type : `static`

### `flip()`


#### Return type : `static`

### `keys()`


#### Parameters

* `mixed $searchValue = null`
* `bool $strict = false`

#### Return type : `static`

### `map()`


#### Parameters

* `?callable $function`
* `self $arrays = ""`

#### Return type : `static`

### `merge()`


#### Parameters

* `self $arrays = ""`

#### Return type : `static`

### `mergeRecursive()`


#### Parameters

* `self $arrays = ""`

#### Return type : `static`

### `pad()`


#### Parameters

* `int $length`
* `mixed $value`

#### Return type : `static`

### `replace()`


#### Parameters

* `self $replacements = ""`

#### Return type : `static`

### `replaceRecursive()`


#### Parameters

* `self $replacements = ""`

#### Return type : `static`

### `reverse()`


#### Parameters

* `bool $preserveKeys = false`

#### Return type : `static`

### `slice()`


#### Parameters

* `int $offset`
* `?int $length = null`
* `bool $preserveKeys = false`

#### Return type : `static`

### `splice()`


#### Parameters

* `int $offset`
* `?int $length = null`
* `self $replacement = (...)`

#### Return type : `static`

### `unique()`


#### Parameters

* `Thor\Structures\Collection\UniqueSortFlag $sortFlag = (...)`

#### Return type : `static`

### `values()`


#### Return type : `static`

### `diff()`


#### Parameters

* `self $arrays = ""`

#### Return type : `static`

### `uDiff()`


#### Parameters

* `callable $compare`
* `self $arrays = ""`

#### Return type : `static`

### `diffAssoc()`


#### Parameters

* `self $arrays = ""`

#### Return type : `static`

### `diffUAssoc()`


#### Parameters

* `callable $compare`
* `self $arrays = ""`

#### Return type : `static`

### `uDiffAssoc()`


#### Parameters

* `callable $compare`
* `self $arrays = ""`

#### Return type : `static`

### `uDiffUAssoc()`


#### Parameters

* `callable $compareKey`
* `callable $compareValue`
* `self $arrays = ""`

#### Return type : `static`

### `diffKey()`


#### Parameters

* `self $arrays = ""`

#### Return type : `static`

### `diffUKey()`


#### Parameters

* `callable $compare`
* `self $arrays = ""`

#### Return type : `static`

### `intersect()`


#### Parameters

* `self $arrays = ""`

#### Return type : `static`

### `uIntersect()`


#### Parameters

* `callable $compare`
* `self $arrays = ""`

#### Return type : `static`

### `intersectAssoc()`


#### Parameters

* `self $arrays = ""`

#### Return type : `static`

### `uIntersectAssoc()`


#### Parameters

* `callable $compare`
* `self $arrays = ""`

#### Return type : `static`

### `intersectKey()`


#### Parameters

* `self $arrays = ""`

#### Return type : `static`

### `intersectUAssoc()`


#### Parameters

* `callable $compare`
* `self $arrays = ""`

#### Return type : `static`

### `uIntersectUAssoc()`


#### Parameters

* `callable $compareKey`
* `callable $compareValue`
* `self $arrays = ""`

#### Return type : `static`

### `intersectUKey()`


#### Parameters

* `callable $compare`
* `self $arrays = ""`

#### Return type : `static`

### `rand()`


#### Parameters

* `int $num = 1`

#### Return type : `static|string|int`

### `search()`


#### Parameters

* `mixed $needle`
* `bool $strict = false`

#### Return type : `string|int|false`

### `isList()`


#### Return type : `bool`

### `keyExists()`


#### Parameters

* `string|int $key`

#### Return type : `bool`

### `keyFirst()`


#### Return type : `string|int|null`

### `keyLast()`


#### Return type : `string|int|null`

### `product()`


#### Return type : `int|float`

### `sum()`


#### Return type : `int|float`

### `reduce()`


#### Parameters

* `callable $callback`
* `mixed $initial = null`

#### Return type : `mixed`

### `in()`


#### Parameters

* `mixed $needle`
* `bool $strict = false`

#### Return type : `bool`

### `multiSort()`


#### Parameters

* `Thor\Structures\Collection\SortOrder $sortOrder = (...)`
* `Thor\Structures\Collection\SortFlag $sortFlag = (...)`

#### Return type : `void`

### `pop()`


#### Return type : `mixed`

### `push()`


#### Parameters

* `mixed $values = ""`

#### Return type : `int`

### `shift()`


#### Return type : `mixed`

### `unshift()`


#### Parameters

* `mixed $values = ""`

#### Return type : `int`

### `walk()`


#### Parameters

* `callable $callback`
* `mixed $arg = null`

#### Return type : `bool`

### `shuffle()`


#### Return type : `bool`

### `sort()`


#### Parameters

* `Thor\Structures\Collection\SortOrder $order = (...)`
* `Thor\Structures\Collection\SortFlag $flag = (...)`
* `bool $preserveKeys = false`

#### Return type : `bool`

### `kSort()`


#### Parameters

* `Thor\Structures\Collection\SortOrder $order = (...)`
* `Thor\Structures\Collection\SortFlag $flag = (...)`

#### Return type : `bool`

### `natSort()`


#### Parameters

* `bool $caseInsensitive = false`

#### Return type : `bool`

### `uSort()`


#### Parameters

* `callable $compare`
* `bool $sortKeys = false`
* `bool $preserveKeys = false`

#### Return type : `bool`


