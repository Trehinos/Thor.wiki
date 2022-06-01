# Cache `class`

> **Extends** : [Container](Thor\Structures\Container)  
> **Implements** : [ItemInterface](Thor_Structures_ItemInterface), [ContainerInterface](Thor_Structures_ContainerInterface), [CacheInterface](Thor_Cache_CacheInterface)  
> **Namespace** : `Thor\Cache\Cache`

This class represents a memory cache and a container.

As this class never effectively persists data in persistent memory, it should not be used as is.
It can be used as a temporary memory.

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


