# Thor\Structures\ContainerInterface  

This is NOT the PSR's interface of Container.

This file defines a container & composite interface.

A composite can contains Items and other composites (as a composite IS an item).  

## Implements:
Thor\Structures\ItemInterface



## Methods

| Name | Description |
|------|-------------|
|[copyInto](#containerinterfacecopyinto)|Copy the content of this Container into the specified Container.|
|[eachItem](#containerinterfaceeachitem)|Performs an operation on each item in the container.|
|[getItem](#containerinterfacegetitem)|Gets one item from the container.|
|[getKey](#containerinterfacegetkey)|Gets the key of the Item.|
|[getValue](#containerinterfacegetvalue)|Gets the item's value.|
|[hasItem](#containerinterfacehasitem)|Returns true if an item matches the specified key.|
|[removeItem](#containerinterfaceremoveitem)|Removes one item in the container.|
|[setItem](#containerinterfacesetitem)|Sets one item in the container.|




### ContainerInterface::copyInto  

**Description**

```php
public copyInto (\ContainerInterface $container, array|null $keys)
```

Copy the content of this Container into the specified Container. 

 

**Parameters**

* `(\ContainerInterface) $container`
* `(array|null) $keys`

**Return Values**

`$this`




<hr />


### ContainerInterface::eachItem  

**Description**

```php
public eachItem (callable $operation, array|null $keys)
```

Performs an operation on each item in the container. 

If $keys is specified, only performs the operation on the matched items.  
  
$operation signature : function (string $key, ContainerInterface|ItemInterface|null $value): mixed  
  
This function returns the list of $operation results. 

**Parameters**

* `(callable) $operation`
* `(array|null) $keys`

**Return Values**

`array`




<hr />


### ContainerInterface::getItem  

**Description**

```php
public getItem (string $key)
```

Gets one item from the container. 

If no item matches the specified key, this method returns null. 

**Parameters**

* `(string) $key`

**Return Values**

`\ItemInterface|null`




<hr />


### ContainerInterface::getKey  

**Description**

```php
public getKey (void)
```

Gets the key of the Item. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`string`




<hr />


### ContainerInterface::getValue  

**Description**

```php
public getValue (void)
```

Gets the item's value. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`mixed`




<hr />


### ContainerInterface::hasItem  

**Description**

```php
public hasItem (string $key)
```

Returns true if an item matches the specified key. 

 

**Parameters**

* `(string) $key`

**Return Values**

`bool`




<hr />


### ContainerInterface::removeItem  

**Description**

```php
public removeItem (string $key)
```

Removes one item in the container. 

Returns true if the item was successfully removed, or false otherwise. 

**Parameters**

* `(string) $key`

**Return Values**

`bool`




<hr />


### ContainerInterface::setItem  

**Description**

```php
public setItem (\ItemInterface $child)
```

Sets one item in the container. 

If another item with the same name is already in the container, it is replaced by the specified item. 

**Parameters**

* `(\ItemInterface) $child`

**Return Values**

`$this`




<hr />

