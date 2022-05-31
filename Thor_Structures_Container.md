# Container `class`

**Namesepace** : `Thor\Structures\Container`

This is NOT the PSR's interface of Container.

This file defines a container & composite implementation.

A composite can contains Items and other composites (as a composite IS an item).

## Public methods

### function __construct()


#### Parameters

* string $key
* Thor\Structures\Collection\Collection $data = (not string)

#### Return type

### function getValue()
Gets the container items.

#### Return type

Thor\Structures\Collection\Collection### function setItem()


#### Parameters

* Thor\Structures\ItemInterface $child

#### Return type

static### function getItem()


#### Parameters

* string $key

#### Return type

?Thor\Structures\ItemInterface### function hasItem()


#### Parameters

* string $key

#### Return type

bool### function eachItem()


#### Parameters

* callable $operation
* ?array $keys = null

#### Return type

array### function copyInto()


#### Parameters

* Thor\Structures\ContainerInterface $container
* ?array $keys = null

#### Return type

static### function removeItem()


#### Parameters

* string $key

#### Return type

bool### function getKey()


#### Return type

string
