# CacheItem `class`

> **FQN** : `Thor\Cache\CacheItem`  
> **Extends** : [Item](Thor_Structures_Item)  
> **Implements** : [ItemInterface](Thor_Structures_ItemInterface)  

  This class represent an element of a Thor\Cache\Cache object.

## Summary

### Public methods

* [__construct](#__construct)() :  Constructs a new CacheItem...
* [expires](#expires)() :  Returns false if this item can't expire...
* [hasExpired](#hasExpired)() :  Returns true if the item has expired...

## Details

### Public methods

#### `__construct()`
  Constructs a new CacheItem.  .

##### Parameters

* `string` `$key`
* `mixed` `$value`
* `DateInterval`|`int`|`null` `$ttl = null`

<hr>

#### `expires()`
  Returns false if this item can't expire.

##### Return type : `DateTimeImmutable`|`false`

<hr>

#### `hasExpired()`
  Returns true if the item has expired.

##### Return type : `bool`

<hr>


