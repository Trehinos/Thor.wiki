# ContainerInterface `interface`

> **FQN** : `Thor\Structures\ContainerInterface`  
> **Implements** : [ItemInterface](Thor_Structures_ItemInterface)  

  This is NOT the PSR's interface of Container.  
 This file defines a container & composite interface.  
 A composite can contains Items and other composites (as a composite IS an item).

## Summary

### Public methods

* [setItem](#setItem)() :  Sets one item in the container...
* [getItem](#getItem)() :  Gets one item from the container...
* [removeItem](#removeItem)() :  Removes one item in the container...
* [hasItem](#hasItem)() :  Returns true if an item matches the specified key...
* [eachItem](#eachItem)() :  Performs an operation on each item in the container...
* [copyInto](#copyInto)() :  Copy the content of this Container into the specified Container...

## Details

### Public methods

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

#### `removeItem()`
  Removes one item in the container.  
 Returns true if the item was successfully removed, or false otherwise.

##### Parameters

* `string` `$key`

##### Return type : `bool`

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


