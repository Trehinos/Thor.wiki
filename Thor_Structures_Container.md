# Container `class`

**Namesepace** : `Thor\Structures\Container`

This is NOT the PSR's interface of Container.  
  This file defines a container & composite implementation.  
  A composite can contains Items and other composites (as a composite IS an item).

## Public methods

* [__construct](#__construct)() : 

* [getValue](#getValue)() : Gets the container items.

* [setItem](#setItem)() : 

* [getItem](#getItem)() : 

* [hasItem](#hasItem)() : 

* [eachItem](#eachItem)() : 

* [copyInto](#copyInto)() : 

* [removeItem](#removeItem)() : 

* [getKey](#getKey)() : 


## Public methods

### `__construct()`


#### Parameters

* `string $key`
* `Thor\Structures\Collection\Collection $data = (...)`

#### Return type : ``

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


