# ContainerInterface `interface`

**Namesepace** : `Thor\Structures\ContainerInterface`

This is NOT the PSR's interface of Container.

This file defines a container & composite interface.

A composite can contains Items and other composites (as a composite IS an item).

## Public methods

### function setItem : static
Sets one item in the container.

If another item with the same name is already in the container, it is replaced by the specified item.

#### Parameters

* Thor\Structures\ItemInterface $child

### function getItem : ?Thor\Structures\ItemInterface
Gets one item from the container.

If no item matches the specified key, this method returns null.

#### Parameters

* string $key

### function removeItem : bool
Removes one item in the container.

Returns true if the item was successfully removed, or false otherwise.

#### Parameters

* string $key

### function hasItem : bool
Returns true if an item matches the specified key.

#### Parameters

* string $key

### function eachItem : array
Performs an operation on each item in the container.

If $keys is specified, only performs the operation on the matched items.

$operation signature : function (string $key, ContainerInterface|ItemInterface|null $value): mixed

This function returns the list of $operation results.

#### Parameters

* callable $operation
* ?array $keys = null

### function copyInto : static
Copy the content of this Container into the specified Container.

#### Parameters

* Thor\Structures\ContainerInterface $container
* ?array $keys = null

### function getKey : string
Gets the key of the Item.

### function getValue : mixed
Gets the item's value.


