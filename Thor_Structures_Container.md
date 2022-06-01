# Container `class`

> **Extends** : [Item](Thor\Structures\Item)  
> **Implements** : [ItemInterface](Thor_Structures_ItemInterface), [ContainerInterface](Thor_Structures_ContainerInterface)  
> **Namespace** : `Thor\Structures\Container`

This is NOT the PSR's interface of Container.

This file defines a container & composite implementation.

A composite can contains Items and other composites (as a composite IS an item).

## Public methods

* [__construct](#__construct)()
* [getValue](#getValue)() : Gets the container items...
* [setItem](#setItem)()
* [getItem](#getItem)()
* [hasItem](#hasItem)()
* [eachItem](#eachItem)()
* [copyInto](#copyInto)()
* [removeItem](#removeItem)()

## Public methods

### `__construct()`
#### Parameters

* `string $key`
* `Thor\Structures\Collection\Collection $data = (...)`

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


