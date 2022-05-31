# Thor\Cache\Cache  

This class represents a memory cache and a container.

As this class never effectively persists data in persistent memory, it should not be used as is.
It can be used as a temporary memory.  

## Implements:
Thor\Structures\ItemInterface, Thor\Structures\ContainerInterface, Thor\Cache\CacheInterface

## Extend:

Thor\Structures\Container

## Methods

| Name | Description |
|------|-------------|
|[clear](#cacheclear)||
|[delete](#cachedelete)||
|[deleteMultiple](#cachedeletemultiple)||
|[get](#cacheget)||
|[getMultiple](#cachegetmultiple)||
|[has](#cachehas)||
|[hasExpired](#cachehasexpired)|Returns true if the cache item has expired.|
|[multiple](#cachemultiple)|Executes the callable for each element in $items.|
|[set](#cacheset)||
|[setMultiple](#cachesetmultiple)||

## Inherited methods

| Name | Description |
|------|-------------|
| [__construct](https://secure.php.net/manual/en/thor\structures\container.__construct.php) | - |
| [copyInto](https://secure.php.net/manual/en/thor\structures\container.copyinto.php) | - |
| [eachItem](https://secure.php.net/manual/en/thor\structures\container.eachitem.php) | - |
| [getItem](https://secure.php.net/manual/en/thor\structures\container.getitem.php) | - |
| [getKey](https://secure.php.net/manual/en/thor\structures\item.getkey.php) | - |
|getValue|Gets the container items.|
| [hasItem](https://secure.php.net/manual/en/thor\structures\container.hasitem.php) | - |
| [removeItem](https://secure.php.net/manual/en/thor\structures\container.removeitem.php) | - |
| [setItem](https://secure.php.net/manual/en/thor\structures\container.setitem.php) | - |



### Cache::clear  

**Description**

```php
 clear (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Cache::delete  

**Description**

```php
 delete (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Cache::deleteMultiple  

**Description**

```php
 deleteMultiple (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Cache::get  

**Description**

```php
 get (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Cache::getMultiple  

**Description**

```php
 getMultiple (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Cache::has  

**Description**

```php
 has (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Cache::hasExpired  

**Description**

```php
public hasExpired (string $key)
```

Returns true if the cache item has expired. 

 

**Parameters**

* `(string) $key`

**Return Values**

`bool`




<hr />


### Cache::multiple  

**Description**

```php
public multiple (iterable $items, callable $operation)
```

Executes the callable for each element in $items. 

 

**Parameters**

* `(iterable) $items`
* `(callable) $operation`
: ($key, $item): bool  

**Return Values**

`bool`

> (false &&= $operation())


<hr />


### Cache::set  

**Description**

```php
 set (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Cache::setMultiple  

**Description**

```php
 setMultiple (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />

