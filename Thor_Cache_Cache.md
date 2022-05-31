# Cache `class`

**Namespace** : `Thor\Cache\Cache`

This class represents a memory cache and a container.  
  As this class never effectively persists data in persistent memory, it should not be used as is.
It can be used as a temporary memory.

## Public methods

* [__construct](#__construct)() : Construct a memory cache.  
  The container will be named "Memory Cache".
* [get](#get)()1
* [has](#has)()1
* [hasExpired](#hasExpired)() : Returns true if the cache item has expired.
* [multiple](#multiple)() : Executes the callable for each element in $items.
* [set](#set)()1
* [delete](#delete)()1
* [clear](#clear)()1
* [getMultiple](#getMultiple)()1
* [setMultiple](#setMultiple)()1
* [deleteMultiple](#deleteMultiple)()1
* [getValue](#getValue)() : Gets the container items.
* [setItem](#setItem)()1
* [getItem](#getItem)()1
* [hasItem](#hasItem)()1
* [eachItem](#eachItem)()1
* [copyInto](#copyInto)()1
* [removeItem](#removeItem)()1
* [getKey](#getKey)()1

## Public methods

### `__construct()`
Construct a memory cache.  
  The container will be named "Memory Cache".

#### Parameters

* `DateInterval|int|null $defaultTtl = null`

#### Return type : ``

### `get()`
#### Parameters

* `string $key`
* `mixed $default = null`

#### Return type : `mixed`

### `has()`
#### Parameters

* `string $key`

#### Return type : `bool`

### `hasExpired()`
Returns true if the cache item has expired.

#### Parameters

* `string $key`

#### Return type : `bool`

### `multiple()`
Executes the callable for each element in $items.

#### Parameters

* `iterable $items`
* `callable $operation`

#### Return type : `bool`

### `set()`
#### Parameters

* `string $key`
* `mixed $value`
* `DateInterval|int|null $ttl = null`

#### Return type : `bool`

### `delete()`
#### Parameters

* `string $key`

#### Return type : `bool`

### `clear()`
#### Return type : `bool`

### `getMultiple()`
#### Parameters

* `iterable $keys`
* `mixed $default = null`

#### Return type : `iterable`

### `setMultiple()`
#### Parameters

* `iterable $values`
* `DateInterval|int|null $ttl = null`

#### Return type : `bool`

### `deleteMultiple()`
#### Parameters

* `iterable $keys`

#### Return type : `bool`

### `getValue()`
Gets the container items.

#### Return type : `Thor\Structures\Collection\Collection`

### `setItem()`
#### Parameters

* `Thor\Structures\ItemInterface $child`

#### Return type : `static`

### `getItem()`
#### Parameters

* `string $key`

#### Return type : `?Thor\Structures\ItemInterface`

### `hasItem()`
#### Parameters

* `string $key`

#### Return type : `bool`

### `eachItem()`
#### Parameters

* `callable $operation`
* `?array $keys = null`

#### Return type : `array`

### `copyInto()`
#### Parameters

* `Thor\Structures\ContainerInterface $container`
* `?array $keys = null`

#### Return type : `static`

### `removeItem()`
#### Parameters

* `string $key`

#### Return type : `bool`

### `getKey()`
#### Return type : `string`


