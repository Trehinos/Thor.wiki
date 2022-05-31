# Cache `class`

**Namespace** : `Thor\Cache\Cache`

This class represents a memory cache and a container...
## Public methods

* [__construct](#__construct)() : Construct a memory cache...
* [get](#get)()
* [has](#has)()
* [hasExpired](#hasExpired)() : Returns true if the cache item has expired...
* [multiple](#multiple)() : Executes the callable for each element in $items...
* [set](#set)()
* [delete](#delete)()
* [clear](#clear)()
* [getMultiple](#getMultiple)()
* [setMultiple](#setMultiple)()
* [deleteMultiple](#deleteMultiple)()
* [getValue](#getValue)() : Gets the container items...
* [setItem](#setItem)()
* [getItem](#getItem)()
* [hasItem](#hasItem)()
* [eachItem](#eachItem)()
* [copyInto](#copyInto)()
* [removeItem](#removeItem)()
* [getKey](#getKey)()

## Public methods

### `__construct()`
Construct a memory cache.

The container will be named "Memory Cache".

#### Parameters

* `DateInterval|int|null $defaultTtl = null`

<hr>

### `get()`
#### Parameters

* `string $key`
* `mixed $default = null`

#### Return type : `mixed`

<hr>

### `has()`
#### Parameters

* `string $key`

#### Return type : `bool`

<hr>

### `hasExpired()`
Returns true if the cache item has expired.

#### Parameters

* `string $key`

#### Return type : `bool`

<hr>

### `multiple()`
Executes the callable for each element in $items.

#### Parameters

* `iterable $items`
* `callable $operation`

#### Return type : `bool`

<hr>

### `set()`
#### Parameters

* `string $key`
* `mixed $value`
* `DateInterval|int|null $ttl = null`

#### Return type : `bool`

<hr>

### `delete()`
#### Parameters

* `string $key`

#### Return type : `bool`

<hr>

### `clear()`
#### Return type : `bool`

<hr>

### `getMultiple()`
#### Parameters

* `iterable $keys`
* `mixed $default = null`

#### Return type : `iterable`

<hr>

### `setMultiple()`
#### Parameters

* `iterable $values`
* `DateInterval|int|null $ttl = null`

#### Return type : `bool`

<hr>

### `deleteMultiple()`
#### Parameters

* `iterable $keys`

#### Return type : `bool`

<hr>

### `getValue()`
Gets the container items.

#### Return type : `Thor\Structures\Collection\Collection`

<hr>

### `setItem()`
#### Parameters

* `Thor\Structures\ItemInterface $child`

#### Return type : `static`

<hr>

### `getItem()`
#### Parameters

* `string $key`

#### Return type : `?Thor\Structures\ItemInterface`

<hr>

### `hasItem()`
#### Parameters

* `string $key`

#### Return type : `bool`

<hr>

### `eachItem()`
#### Parameters

* `callable $operation`
* `?array $keys = null`

#### Return type : `array`

<hr>

### `copyInto()`
#### Parameters

* `Thor\Structures\ContainerInterface $container`
* `?array $keys = null`

#### Return type : `static`

<hr>

### `removeItem()`
#### Parameters

* `string $key`

#### Return type : `bool`

<hr>

### `getKey()`
#### Return type : `string`

<hr>


