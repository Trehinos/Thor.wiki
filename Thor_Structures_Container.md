# Container `class`

**Namesepace** : `Thor\Structures\Container`

This is NOT the PSR's interface of Container.

This file defines a container & composite implementation.

A composite can contains Items and other composites (as a composite IS an item).

## Public methods

### function __construct : 


#### Parameters

* string $key
* Thor\Structures\Collection\Collection $data = (not string)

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



