# Thor\Cache\CacheInterface  

PSR-16 : SimpleCache interface





## Methods

| Name | Description |
|------|-------------|
|[clear](#cacheinterfaceclear)|Wipes clean the entire cache's keys.|
|[delete](#cacheinterfacedelete)|Delete an item from the cache by its unique key.|
|[deleteMultiple](#cacheinterfacedeletemultiple)|Deletes multiple cache items in a single operation.|
|[get](#cacheinterfaceget)|Fetches a value from the cache.|
|[getMultiple](#cacheinterfacegetmultiple)|Obtains multiple cache items by their unique keys.|
|[has](#cacheinterfacehas)|Determines whether an item is present in the cache.|
|[set](#cacheinterfaceset)|Persists data in the cache, uniquely referenced by a key with an optional expiration TTL time.|
|[setMultiple](#cacheinterfacesetmultiple)|Persists a set of key => value pairs in the cache, with an optional TTL.|




### CacheInterface::clear  

**Description**

```php
public clear (void)
```

Wipes clean the entire cache's keys. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`bool`

> True on success and false on failure.


<hr />


### CacheInterface::delete  

**Description**

```php
public delete (string $key)
```

Delete an item from the cache by its unique key. 

 

**Parameters**

* `(string) $key`
: The unique cache key of the item to delete.  

**Return Values**

`bool`

> True if the item was successfully removed. False if there was an error.


**Throws Exceptions**


`\InvalidArgumentException`
> MUST be thrown if the $key string is not a legal value.

<hr />


### CacheInterface::deleteMultiple  

**Description**

```php
public deleteMultiple (iterable $keys)
```

Deletes multiple cache items in a single operation. 

 

**Parameters**

* `(iterable) $keys`
: A list of string-based keys to be deleted.  

**Return Values**

`bool`

> True if the items were successfully removed. False if there was an error.


**Throws Exceptions**


`\InvalidArgumentException`
> MUST be thrown if $keys is neither an array nor a Traversable,  
or if any of the $keys are not a legal value.

<hr />


### CacheInterface::get  

**Description**

```php
public get (string $key, mixed $default)
```

Fetches a value from the cache. 

 

**Parameters**

* `(string) $key`
: The unique key of this item in the cache.  
* `(mixed) $default`
: Default value to return if the key does not exist.  

**Return Values**

`mixed`

> The value of the item from the cache, or $default in case of cache miss.


**Throws Exceptions**


`\InvalidArgumentException`
> MUST be thrown if the $key string is not a legal value.

<hr />


### CacheInterface::getMultiple  

**Description**

```php
public getMultiple (iterable $keys, mixed $default)
```

Obtains multiple cache items by their unique keys. 

 

**Parameters**

* `(iterable) $keys`
: A list of keys that can obtained in a single operation.  
* `(mixed) $default`
: Default value to return for keys that do not exist.  

**Return Values**

`iterable`

> A list of key => value pairs. Cache keys that do not exist or are stale will have $default as value.


**Throws Exceptions**


`\InvalidArgumentException`
> MUST be thrown if $keys is neither an array nor a Traversable,  
or if any of the $keys are not a legal value.

<hr />


### CacheInterface::has  

**Description**

```php
public has (string $key)
```

Determines whether an item is present in the cache. 

NOTE: It is recommended that has() is only to be used for cache warming type purposes  
and not to be used within your live applications operations for get/set, as this method  
is subject to a race condition where your has() will return true and immediately after,  
another script can remove it, making the state of your app out of date. 

**Parameters**

* `(string) $key`
: The cache item key.  

**Return Values**

`bool`




**Throws Exceptions**


`\InvalidArgumentException`
> MUST be thrown if the $key string is not a legal value.

<hr />


### CacheInterface::set  

**Description**

```php
public set (string $key, mixed $value, null|int|\DateInterval $ttl)
```

Persists data in the cache, uniquely referenced by a key with an optional expiration TTL time. 

 

**Parameters**

* `(string) $key`
: The key of the item to store.  
* `(mixed) $value`
: The value of the item to store. Must be serializable.  
* `(null|int|\DateInterval) $ttl`
: Optional. The TTL value of this item. If no value is sent and  
the driver supports TTL then the library may set a default value  
for it or let the driver take care of that.  

**Return Values**

`bool`

> True on success and false on failure.


**Throws Exceptions**


`\InvalidArgumentException`
> MUST be thrown if the $key string is not a legal value.

<hr />


### CacheInterface::setMultiple  

**Description**

```php
public setMultiple (iterable $values, null|int|\DateInterval $ttl)
```

Persists a set of key => value pairs in the cache, with an optional TTL. 

 

**Parameters**

* `(iterable) $values`
: A list of key => value pairs for a multiple-set operation.  
* `(null|int|\DateInterval) $ttl`
: Optional. The TTL value of this item. If no value is sent and  
the driver supports TTL then the library may set a default value  
for it or let the driver take care of that.  

**Return Values**

`bool`

> True on success and false on failure.


**Throws Exceptions**


`\InvalidArgumentException`
> MUST be thrown if $values is neither an array nor a Traversable,  
or if any of the $values are not a legal value.

<hr />

