# Cache `class`

> **FQN** : `Thor\Cache\Cache`  
> **Extends** : [Container](Thor_Structures_Container)  
> **Implements** : [ItemInterface](Thor_Structures_ItemInterface), [ContainerInterface](Thor_Structures_ContainerInterface), [CacheInterface](Thor_Cache_CacheInterface)  

  This class represents a memory cache and a container.  
 As this class never effectively persists data in persistent memory, it should not be used as is.  It can be used as a temporary memory.

## Summary

### Public methods

* [__construct](#__construct)() :  Construct a memory cache...
* [get](#get)() :  Fetches a value from the cache...
* [has](#has)() :  Determines whether an item is present in the cache...
* [hasExpired](#hasExpired)() :  Returns true if the cache item has expired...
* [multiple](#multiple)() :  Executes the callable for each element in $items...
* [set](#set)() :  Persists data in the cache, uniquely referenced by a key with an optional ...
* [delete](#delete)() :  Delete an item from the cache by its unique key...
* [clear](#clear)() :  Wipes clean the entire cache's keys...
* [getMultiple](#getMultiple)() :  Obtains multiple cache items by their unique keys...
* [setMultiple](#setMultiple)() :  Persists a set of key => value pairs in the cache, with an optional TTL...
* [deleteMultiple](#deleteMultiple)() :  Deletes multiple cache items in a single operation...

## Details

### Public methods

#### `__construct()`
  Construct a memory cache.  
 The container will be named "Memory Cache".

##### Parameters

* `DateInterval`|`int`|`null` `$defaultTtl = null`

<hr>

#### `get()`
  Fetches a value from the cache.

##### Parameters

* `string` `$key`
* `mixed` `$default = null`

##### Return type : `mixed`

<hr>

#### `has()`
  Determines whether an item is present in the cache.  
 NOTE: It is recommended that has() is only to be used for cache warming type purposes  and not to be used within your live applications operations for get/set, as this method  is subject to a race condition where your has() will return true and immediately after,  another script can remove it, making the state of your app out of date.

##### Parameters

* `string` `$key`

##### Return type : `bool`

<hr>

#### `hasExpired()`
  Returns true if the cache item has expired.

##### Parameters

* `string` `$key`

##### Return type : `bool`

<hr>

#### `multiple()`
  Executes the callable for each element in $items.  
 $operation :  ```php  fn ($key, $item): bool  ```  
 Returns (true &&= $operation())

##### Parameters

* `iterable` `$items`
* `callable` `$operation`

##### Return type : `bool`

<hr>

#### `set()`
  Persists data in the cache, uniquely referenced by a key with an optional expiration TTL time.

##### Parameters

* `string` `$key`
* `mixed` `$value`
* `DateInterval`|`int`|`null` `$ttl = null`

##### Return type : `bool`

<hr>

#### `delete()`
  Delete an item from the cache by its unique key.

##### Parameters

* `string` `$key`

##### Return type : `bool`

<hr>

#### `clear()`
  Wipes clean the entire cache's keys.

##### Return type : `bool`

<hr>

#### `getMultiple()`
  Obtains multiple cache items by their unique keys.

##### Parameters

* `iterable` `$keys`
* `mixed` `$default = null`

##### Return type : `iterable`

<hr>

#### `setMultiple()`
  Persists a set of key => value pairs in the cache, with an optional TTL.

##### Parameters

* `iterable` `$values`
* `DateInterval`|`int`|`null` `$ttl = null`

##### Return type : `bool`

<hr>

#### `deleteMultiple()`
  Deletes multiple cache items in a single operation.

##### Parameters

* `iterable` `$keys`

##### Return type : `bool`

<hr>


