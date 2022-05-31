# PdoCollection `final class`

**Namespace** : `Thor\Database\PdoExtension\PdoCollection`

Holds a collection of PdoHandlers.

## Static methods

* [createFromConfiguration](#createFromConfiguration)() : Creates the PdoCollection from a configuration array.
* [combine](#combine)()1
* [fillKeys](#fillKeys)()1
* [fill](#fill)()1
* [range](#range)()1

## Public methods

* [__construct](#__construct)()1
* [add](#add)() : Adds a new PdoHandler in the collection.  
  Fluent method.
* [get](#get)() : Gets a PdoHandler from its name.  
  If the PdoHandler is not found in the collection, this method returns null.
* [all](#all)() : Gets all PdoHandlers in this collection.
* [createFromConfiguration](#createFromConfiguration)() : Creates the PdoCollection from a configuration array.
* [combine](#combine)()1
* [fillKeys](#fillKeys)()1
* [fill](#fill)()1
* [range](#range)()1
* [__serialize](#__serialize)()1
* [__unserialize](#__unserialize)()1
* [toArray](#toArray)()1
* [offsetExists](#offsetExists)()1
* [offsetGet](#offsetGet)()1
* [offsetSet](#offsetSet)()1
* [offsetUnset](#offsetUnset)()1
* [count](#count)()1
* [current](#current)()1
* [next](#next)()1
* [key](#key)()1
* [valid](#valid)()1
* [rewind](#rewind)()1
* [changeKeyCase](#changeKeyCase)()1
* [chunk](#chunk)()1
* [column](#column)()1
* [countValues](#countValues)()1
* [filter](#filter)()1
* [flip](#flip)()1
* [keys](#keys)()1
* [map](#map)()1
* [merge](#merge)()1
* [mergeRecursive](#mergeRecursive)()1
* [pad](#pad)()1
* [replace](#replace)()1
* [replaceRecursive](#replaceRecursive)()1
* [reverse](#reverse)()1
* [slice](#slice)()1
* [splice](#splice)()1
* [unique](#unique)()1
* [values](#values)()1
* [diff](#diff)()1
* [uDiff](#uDiff)()1
* [diffAssoc](#diffAssoc)()1
* [diffUAssoc](#diffUAssoc)()1
* [uDiffAssoc](#uDiffAssoc)()1
* [uDiffUAssoc](#uDiffUAssoc)()1
* [diffKey](#diffKey)()1
* [diffUKey](#diffUKey)()1
* [intersect](#intersect)()1
* [uIntersect](#uIntersect)()1
* [intersectAssoc](#intersectAssoc)()1
* [uIntersectAssoc](#uIntersectAssoc)()1
* [intersectKey](#intersectKey)()1
* [intersectUAssoc](#intersectUAssoc)()1
* [uIntersectUAssoc](#uIntersectUAssoc)()1
* [intersectUKey](#intersectUKey)()1
* [rand](#rand)()1
* [search](#search)()1
* [isList](#isList)()1
* [keyExists](#keyExists)()1
* [keyFirst](#keyFirst)()1
* [keyLast](#keyLast)()1
* [product](#product)()1
* [sum](#sum)()1
* [reduce](#reduce)()1
* [in](#in)()1
* [multiSort](#multiSort)()1
* [pop](#pop)()1
* [push](#push)()1
* [shift](#shift)()1
* [unshift](#unshift)()1
* [walk](#walk)()1
* [shuffle](#shuffle)()1
* [sort](#sort)()1
* [kSort](#kSort)()1
* [natSort](#natSort)()1
* [uSort](#uSort)()1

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


