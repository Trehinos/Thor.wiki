# ContainerInterface `interface`

**Namesepace** : `Thor\Structures\ContainerInterface`

This is NOT the PSR's interface of Container.    
    
This file defines a container & composite interface.    
    
A composite can contains Items and other composites (as a composite IS an item).

## Public methods

* [setItem](#setItem)() : Sets one item in the container.    
    
If another item with the same name is already in the container, it is replaced by the specified item.

* [getItem](#getItem)() : Gets one item from the container.    
    
If no item matches the specified key, this method returns null.

* [removeItem](#removeItem)() : Removes one item in the container.    
    
Returns true if the item was successfully removed, or false otherwise.

* [hasItem](#hasItem)() : Returns true if an item matches the specified key.

* [eachItem](#eachItem)() : Performs an operation on each item in the container.    
    
If $keys is specified, only performs the operation on the matched items.    
    
$operation signature : function (string $key, ContainerInterface|ItemInterface|null $value): mixed    
    
This function returns the list of $operation results.

* [copyInto](#copyInto)() : Copy the content of this Container into the specified Container.

* [getKey](#getKey)() : Gets the key of the Item.

* [getValue](#getValue)() : Gets the item's value.


## Public methods

### setItem()
Sets one item in the container.    
    
If another item with the same name is already in the container, it is replaced by the specified item.

#### Parameters

* Thor\Structures\ItemInterface $child

#### Return type

static

### getItem()
Gets one item from the container.    
    
If no item matches the specified key, this method returns null.

#### Parameters

* string $key

#### Return type

?Thor\Structures\ItemInterface

### removeItem()
Removes one item in the container.    
    
Returns true if the item was successfully removed, or false otherwise.

#### Parameters

* string $key

#### Return type

bool

### hasItem()
Returns true if an item matches the specified key.

#### Parameters

* string $key

#### Return type

bool

### eachItem()
Performs an operation on each item in the container.    
    
If $keys is specified, only performs the operation on the matched items.    
    
$operation signature : function (string $key, ContainerInterface|ItemInterface|null $value): mixed    
    
This function returns the list of $operation results.

#### Parameters

* callable $operation
* ?array $keys = null

#### Return type

array

### copyInto()
Copy the content of this Container into the specified Container.

#### Parameters

* Thor\Structures\ContainerInterface $container
* ?array $keys = null

#### Return type

static

### getKey()
Gets the key of the Item.

#### Return type

string

### getValue()
Gets the item's value.

#### Return type

mixed


