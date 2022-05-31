# Thor\Cache\CacheItem  

This class represent an element of a Thor\Cache\Cache object.

## Implements:
Thor\Structures\ItemInterface

## Extend:

Thor\Structures\Item

## Methods

| Name | Description |
|------|-------------|
|[expires](#cacheitemexpires)|Returns false if this item can't expire.|
|[hasExpired](#cacheitemhasexpired)|Returns true if the item has expired.|

## Inherited methods

| Name | Description |
|------|-------------|
| [__construct](https://secure.php.net/manual/en/thor\structures\item.__construct.php) | - |
| [getKey](https://secure.php.net/manual/en/thor\structures\item.getkey.php) | - |
| [getValue](https://secure.php.net/manual/en/thor\structures\item.getvalue.php) | - |



### CacheItem::expires  

**Description**

```php
public expires (void)
```

Returns false if this item can't expire. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`\DateTimeImmutable|false`




<hr />


### CacheItem::hasExpired  

**Description**

```php
public hasExpired (void)
```

Returns true if the item has expired. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`bool`




<hr />

