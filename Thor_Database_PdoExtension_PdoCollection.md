# PdoCollection `final class`

**Namespace** : `Thor\Database\PdoExtension\PdoCollection`

Holds a collection of PdoHandlers...
## Static methods

* [createFromConfiguration](#createFromConfiguration)() : Creates the PdoCollection from a configuration array...
* [combine](#combine)()
* [fillKeys](#fillKeys)()
* [fill](#fill)()
* [range](#range)()

## Public methods

* [__construct](#__construct)()
* [add](#add)() : Adds a new PdoHandler in the collection...
* [get](#get)() : Gets a PdoHandler from its name...
* [all](#all)() : Gets all PdoHandlers in this collection...
* [createFromConfiguration](#createFromConfiguration)() : Creates the PdoCollection from a configuration array...
* [combine](#combine)()
* [fillKeys](#fillKeys)()
* [fill](#fill)()
* [range](#range)()
* [__serialize](#__serialize)()
* [__unserialize](#__unserialize)()
* [toArray](#toArray)()
* [offsetExists](#offsetExists)()
* [offsetGet](#offsetGet)()
* [offsetSet](#offsetSet)()
* [offsetUnset](#offsetUnset)()
* [count](#count)()
* [current](#current)()
* [next](#next)()
* [key](#key)()
* [valid](#valid)()
* [rewind](#rewind)()
* [changeKeyCase](#changeKeyCase)()
* [chunk](#chunk)()
* [column](#column)()
* [countValues](#countValues)()
* [filter](#filter)()
* [flip](#flip)()
* [keys](#keys)()
* [map](#map)()
* [merge](#merge)()
* [mergeRecursive](#mergeRecursive)()
* [pad](#pad)()
* [replace](#replace)()
* [replaceRecursive](#replaceRecursive)()
* [reverse](#reverse)()
* [slice](#slice)()
* [splice](#splice)()
* [unique](#unique)()
* [values](#values)()
* [diff](#diff)()
* [uDiff](#uDiff)()
* [diffAssoc](#diffAssoc)()
* [diffUAssoc](#diffUAssoc)()
* [uDiffAssoc](#uDiffAssoc)()
* [uDiffUAssoc](#uDiffUAssoc)()
* [diffKey](#diffKey)()
* [diffUKey](#diffUKey)()
* [intersect](#intersect)()
* [uIntersect](#uIntersect)()
* [intersectAssoc](#intersectAssoc)()
* [uIntersectAssoc](#uIntersectAssoc)()
* [intersectKey](#intersectKey)()
* [intersectUAssoc](#intersectUAssoc)()
* [uIntersectUAssoc](#uIntersectUAssoc)()
* [intersectUKey](#intersectUKey)()
* [rand](#rand)()
* [search](#search)()
* [isList](#isList)()
* [keyExists](#keyExists)()
* [keyFirst](#keyFirst)()
* [keyLast](#keyLast)()
* [product](#product)()
* [sum](#sum)()
* [reduce](#reduce)()
* [in](#in)()
* [multiSort](#multiSort)()
* [pop](#pop)()
* [push](#push)()
* [shift](#shift)()
* [unshift](#unshift)()
* [walk](#walk)()
* [shuffle](#shuffle)()
* [sort](#sort)()
* [kSort](#kSort)()
* [natSort](#natSort)()
* [uSort](#uSort)()

## Static methods

### `createFromConfiguration()`
Creates the PdoCollection from a configuration array.

#### Parameters

* `Thor\Framework\Configurations\DatabasesConfiguration $db_config`

#### Return type : `self`

<hr>

### `combine()`
#### Parameters

* `self $keys`
* `self $values`

#### Return type : `static`

<hr>

### `fillKeys()`
#### Parameters

* `self $keys`
* `mixed $value`

#### Return type : `static`

<hr>

### `fill()`
#### Parameters

* `int $start = 0`
* `int $count = 1`
* `mixed $value = ""`

#### Return type : `static`

<hr>

### `range()`
#### Parameters

* `string|int|float $start`
* `string|int|float $end`
* `int|float $step = 1`

#### Return type : `static`

<hr>


## Public methods

### `__construct()`
<hr>

### `add()`
Adds a new PdoHandler in the collection.

Fluent method.

#### Parameters

* `string $connectionName`
* `Thor\Database\PdoExtension\PdoHandler $handler`

#### Return type : `self`

<hr>

### `get()`
Gets a PdoHandler from its name.

If the PdoHandler is not found in the collection, this method returns null.

#### Parameters

* `string $connectionName = "default"`

#### Return type : `?Thor\Database\PdoExtension\PdoHandler`

<hr>

### `all()`
Gets all PdoHandlers in this collection.

#### Return type : `array`

<hr>

### `createFromConfiguration()`
Creates the PdoCollection from a configuration array.

#### Parameters

* `Thor\Framework\Configurations\DatabasesConfiguration $db_config`

#### Return type : `self`

<hr>

### `combine()`
#### Parameters

* `self $keys`
* `self $values`

#### Return type : `static`

<hr>

### `fillKeys()`
#### Parameters

* `self $keys`
* `mixed $value`

#### Return type : `static`

<hr>

### `fill()`
#### Parameters

* `int $start = 0`
* `int $count = 1`
* `mixed $value = ""`

#### Return type : `static`

<hr>

### `range()`
#### Parameters

* `string|int|float $start`
* `string|int|float $end`
* `int|float $step = 1`

#### Return type : `static`

<hr>

### `__serialize()`
#### Return type : `array`

<hr>

### `__unserialize()`
#### Parameters

* `array $data`

<hr>

### `toArray()`
#### Return type : `array`

<hr>

### `offsetExists()`
#### Parameters

* `mixed $offset`

#### Return type : `bool`

<hr>

### `offsetGet()`
#### Parameters

* `mixed $offset`

#### Return type : `mixed`

<hr>

### `offsetSet()`
#### Parameters

* `mixed $offset`
* `mixed $value`

<hr>

### `offsetUnset()`
#### Parameters

* `mixed $offset`

<hr>

### `count()`
#### Parameters

* `bool $recursive = false`

#### Return type : `int`

<hr>

### `current()`
#### Return type : `mixed`

<hr>

### `next()`
<hr>

### `key()`
#### Return type : `string|int`

<hr>

### `valid()`
#### Return type : `bool`

<hr>

### `rewind()`
<hr>

### `changeKeyCase()`
#### Parameters

* `Thor\Structures\Collection\KeyCase $case`

#### Return type : `static`

<hr>

### `chunk()`
#### Parameters

* `int $length`
* `bool $preserveKeys = false`

#### Return type : `static`

<hr>

### `column()`
#### Parameters

* `string|int|null $columnKey`
* `string|int|null $indexKey = null`

#### Return type : `static`

<hr>

### `countValues()`
#### Return type : `static`

<hr>

### `filter()`
#### Parameters

* `?callable $filterFunction = null`
* `Thor\Structures\Collection\FilterMode $mode = (...)`

#### Return type : `static`

<hr>

### `flip()`
#### Return type : `static`

<hr>

### `keys()`
#### Parameters

* `mixed $searchValue = null`
* `bool $strict = false`

#### Return type : `static`

<hr>

### `map()`
#### Parameters

* `?callable $function`
* `self $arrays = ""`

#### Return type : `static`

<hr>

### `merge()`
#### Parameters

* `self $arrays = ""`

#### Return type : `static`

<hr>

### `mergeRecursive()`
#### Parameters

* `self $arrays = ""`

#### Return type : `static`

<hr>

### `pad()`
#### Parameters

* `int $length`
* `mixed $value`

#### Return type : `static`

<hr>

### `replace()`
#### Parameters

* `self $replacements = ""`

#### Return type : `static`

<hr>

### `replaceRecursive()`
#### Parameters

* `self $replacements = ""`

#### Return type : `static`

<hr>

### `reverse()`
#### Parameters

* `bool $preserveKeys = false`

#### Return type : `static`

<hr>

### `slice()`
#### Parameters

* `int $offset`
* `?int $length = null`
* `bool $preserveKeys = false`

#### Return type : `static`

<hr>

### `splice()`
#### Parameters

* `int $offset`
* `?int $length = null`
* `self $replacement = (...)`

#### Return type : `static`

<hr>

### `unique()`
#### Parameters

* `Thor\Structures\Collection\UniqueSortFlag $sortFlag = (...)`

#### Return type : `static`

<hr>

### `values()`
#### Return type : `static`

<hr>

### `diff()`
#### Parameters

* `self $arrays = ""`

#### Return type : `static`

<hr>

### `uDiff()`
#### Parameters

* `callable $compare`
* `self $arrays = ""`

#### Return type : `static`

<hr>

### `diffAssoc()`
#### Parameters

* `self $arrays = ""`

#### Return type : `static`

<hr>

### `diffUAssoc()`
#### Parameters

* `callable $compare`
* `self $arrays = ""`

#### Return type : `static`

<hr>

### `uDiffAssoc()`
#### Parameters

* `callable $compare`
* `self $arrays = ""`

#### Return type : `static`

<hr>

### `uDiffUAssoc()`
#### Parameters

* `callable $compareKey`
* `callable $compareValue`
* `self $arrays = ""`

#### Return type : `static`

<hr>

### `diffKey()`
#### Parameters

* `self $arrays = ""`

#### Return type : `static`

<hr>

### `diffUKey()`
#### Parameters

* `callable $compare`
* `self $arrays = ""`

#### Return type : `static`

<hr>

### `intersect()`
#### Parameters

* `self $arrays = ""`

#### Return type : `static`

<hr>

### `uIntersect()`
#### Parameters

* `callable $compare`
* `self $arrays = ""`

#### Return type : `static`

<hr>

### `intersectAssoc()`
#### Parameters

* `self $arrays = ""`

#### Return type : `static`

<hr>

### `uIntersectAssoc()`
#### Parameters

* `callable $compare`
* `self $arrays = ""`

#### Return type : `static`

<hr>

### `intersectKey()`
#### Parameters

* `self $arrays = ""`

#### Return type : `static`

<hr>

### `intersectUAssoc()`
#### Parameters

* `callable $compare`
* `self $arrays = ""`

#### Return type : `static`

<hr>

### `uIntersectUAssoc()`
#### Parameters

* `callable $compareKey`
* `callable $compareValue`
* `self $arrays = ""`

#### Return type : `static`

<hr>

### `intersectUKey()`
#### Parameters

* `callable $compare`
* `self $arrays = ""`

#### Return type : `static`

<hr>

### `rand()`
#### Parameters

* `int $num = 1`

#### Return type : `static|string|int`

<hr>

### `search()`
#### Parameters

* `mixed $needle`
* `bool $strict = false`

#### Return type : `string|int|false`

<hr>

### `isList()`
#### Return type : `bool`

<hr>

### `keyExists()`
#### Parameters

* `string|int $key`

#### Return type : `bool`

<hr>

### `keyFirst()`
#### Return type : `string|int|null`

<hr>

### `keyLast()`
#### Return type : `string|int|null`

<hr>

### `product()`
#### Return type : `int|float`

<hr>

### `sum()`
#### Return type : `int|float`

<hr>

### `reduce()`
#### Parameters

* `callable $callback`
* `mixed $initial = null`

#### Return type : `mixed`

<hr>

### `in()`
#### Parameters

* `mixed $needle`
* `bool $strict = false`

#### Return type : `bool`

<hr>

### `multiSort()`
#### Parameters

* `Thor\Structures\Collection\SortOrder $sortOrder = (...)`
* `Thor\Structures\Collection\SortFlag $sortFlag = (...)`

<hr>

### `pop()`
#### Return type : `mixed`

<hr>

### `push()`
#### Parameters

* `mixed $values = ""`

#### Return type : `int`

<hr>

### `shift()`
#### Return type : `mixed`

<hr>

### `unshift()`
#### Parameters

* `mixed $values = ""`

#### Return type : `int`

<hr>

### `walk()`
#### Parameters

* `callable $callback`
* `mixed $arg = null`

#### Return type : `bool`

<hr>

### `shuffle()`
#### Return type : `bool`

<hr>

### `sort()`
#### Parameters

* `Thor\Structures\Collection\SortOrder $order = (...)`
* `Thor\Structures\Collection\SortFlag $flag = (...)`
* `bool $preserveKeys = false`

#### Return type : `bool`

<hr>

### `kSort()`
#### Parameters

* `Thor\Structures\Collection\SortOrder $order = (...)`
* `Thor\Structures\Collection\SortFlag $flag = (...)`

#### Return type : `bool`

<hr>

### `natSort()`
#### Parameters

* `bool $caseInsensitive = false`

#### Return type : `bool`

<hr>

### `uSort()`
#### Parameters

* `callable $compare`
* `bool $sortKeys = false`
* `bool $preserveKeys = false`

#### Return type : `bool`

<hr>


