# Cache `class`

**Namesepace** : `Thor\Cache\Cache`

This class represents a memory cache and a container.

As this class never effectively persists data in persistent memory, it should not be used as is.
It can be used as a temporary memory.

## Public methods

### function __construct : 
Construct a memory cache.

The container will be named "Memory Cache".

#### Parameters

* DateInterval|int|null $defaultTtl = null

### function get : mixed


#### Parameters

* string $key
* mixed $default = null

### function has : bool


#### Parameters

* string $key

### function hasExpired : bool
Returns true if the cache item has expired.

#### Parameters

* string $key

### function multiple : bool
Executes the callable for each element in $items.

#### Parameters

* iterable $items
* callable $operation

### function set : bool


#### Parameters

* string $key
* mixed $value
* DateInterval|int|null $ttl = null

### function delete : bool


#### Parameters

* string $key

### function clear : bool


### function getMultiple : iterable


#### Parameters

* iterable $keys
* mixed $default = null

### function setMultiple : bool


#### Parameters

* iterable $values
* DateInterval|int|null $ttl = null

### function deleteMultiple : bool


#### Parameters

* iterable $keys

### function getValue : Thor\Structures\Collection\Collection
Gets the container items.

### function setItem : static


#### Parameters

* Thor\Structures\ItemInterface $child

### function getItem : ?Thor\Structures\ItemInterface


#### Parameters

* string $key

### function hasItem : bool


#### Parameters

* string $key

### function eachItem : array


#### Parameters

* callable $operation
* ?array $keys = null

### function copyInto : static


#### Parameters

* Thor\Structures\ContainerInterface $container
* ?array $keys = null

### function removeItem : bool


#### Parameters

* string $key

### function getKey : string



