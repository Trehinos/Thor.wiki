# Container `class`

> **FQN** : `Thor\Structures\Container`  
> **Extends** : [Item](Thor_Structures_Item)  
> **Implements** : [ItemInterface](Thor_Structures_ItemInterface), [ContainerInterface](Thor_Structures_ContainerInterface)  

  This is NOT the PSR's interface of Container.  
 This file defines a container & composite implementation.  
 A composite can contains Items and other composites (as a composite IS an item).

## Summary

### Public methods

* [__construct](#__construct)()
* [getValue](#getValue)() :  Gets the container items...
* [setItem](#setItem)() :  Sets one item in the container...
* [getItem](#getItem)() :  Gets one item from the container...
* [hasItem](#hasItem)() :  Returns true if an item matches the specified key...
* [eachItem](#eachItem)() :  Performs an operation on each item in the container...
* [copyInto](#copyInto)() :  Copy the content of this Container into the specified Container...
* [removeItem](#removeItem)() :  Removes one item in the container...

## Details

### Public methods

#### `__construct()`
##### Parameters

* `string` `$key`
* [Collection](Thor_Structures_Collection_Collection) `$data = (...)`

<hr>

#### `getValue()`
  Gets the container items.

##### Return type : [Collection](Thor_Structures_Collection_Collection)

<hr>

#### `setItem()`
  Sets one item in the container.  
 If another item with the same name is already in the container, it is replaced by the specified item.

##### Parameters

* [ItemInterface](Thor_Structures_ItemInterface) `$child`

##### Return type : `static`

<hr>

#### `getItem()`
  Gets one item from the container.  
 If no item matches the specified key, this method returns null.

##### Parameters

* `string` `$key`

##### Return type : [ItemInterface](Thor_Structures_ItemInterface)

<hr>

#### `hasItem()`
  Returns true if an item matches the specified key.

##### Parameters

* `string` `$key`

##### Return type : `bool`

<hr>

#### `eachItem()`
  Performs an operation on each item in the container.  
 If $keys is specified, only performs the operation on the matched items.  
 $operation signature : function (string $key, ContainerInterface|ItemInterface|null $value): mixed  
 This function returns the list of $operation results.

##### Parameters

* `callable` `$operation`
* `?array` `$keys = null`

##### Return type : `array`

<hr>

#### `copyInto()`
  Copy the content of this Container into the specified Container.

##### Parameters

* [ContainerInterface](Thor_Structures_ContainerInterface) `$container`
* `?array` `$keys = null`

##### Return type : `static`

<hr>

#### `removeItem()`
  Removes one item in the container.  
 Returns true if the item was successfully removed, or false otherwise.

##### Parameters

* `string` `$key`

##### Return type : `bool`

<hr>


