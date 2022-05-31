# CacheInterface `interface`

**Namesepace** : `Thor\Cache\CacheInterface`

PSR-16 : SimpleCache interface

## Public methods

* [get](#get)() : Fetches a value from the cache.    
    
    
    
MUST be thrown if the $key string is not a legal value.

* [set](#set)() : Persists data in the cache, uniquely referenced by a key with an optional expiration TTL time.    
    
the driver supports TTL then the library may set a default value    
for it or let the driver take care of that.    
    
    
MUST be thrown if the $key string is not a legal value.

* [delete](#delete)() : Delete an item from the cache by its unique key.    
    
    
    
MUST be thrown if the $key string is not a legal value.

* [clear](#clear)() : Wipes clean the entire cache's keys.

* [getMultiple](#getMultiple)() : Obtains multiple cache items by their unique keys.    
    
    
    
MUST be thrown if $keys is neither an array nor a Traversable,    
or if any of the $keys are not a legal value.

* [setMultiple](#setMultiple)() : Persists a set of key => value pairs in the cache, with an optional TTL.    
    
the driver supports TTL then the library may set a default value    
for it or let the driver take care of that.    
    
    
MUST be thrown if $values is neither an array nor a Traversable,    
or if any of the $values are not a legal value.

* [deleteMultiple](#deleteMultiple)() : Deletes multiple cache items in a single operation.    
    
    
    
MUST be thrown if $keys is neither an array nor a Traversable,    
or if any of the $keys are not a legal value.

* [has](#has)() : Determines whether an item is present in the cache.    
    
NOTE: It is recommended that has() is only to be used for cache warming type purposes    
and not to be used within your live applications operations for get/set, as this method    
is subject to a race condition where your has() will return true and immediately after,    
another script can remove it, making the state of your app out of date.    
    
    
    
MUST be thrown if the $key string is not a legal value.


## Public methods

### get()
Fetches a value from the cache.    
    
    
    
MUST be thrown if the $key string is not a legal value.

#### Parameters

* string $key
* mixed $default = null

#### Return type

mixed

### set()
Persists data in the cache, uniquely referenced by a key with an optional expiration TTL time.    
    
the driver supports TTL then the library may set a default value    
for it or let the driver take care of that.    
    
    
MUST be thrown if the $key string is not a legal value.

#### Parameters

* string $key
* mixed $value
* DateInterval|int|null $ttl = null

#### Return type

bool

### delete()
Delete an item from the cache by its unique key.    
    
    
    
MUST be thrown if the $key string is not a legal value.

#### Parameters

* string $key

#### Return type

bool

### clear()
Wipes clean the entire cache's keys.

#### Return type

bool

### getMultiple()
Obtains multiple cache items by their unique keys.    
    
    
    
MUST be thrown if $keys is neither an array nor a Traversable,    
or if any of the $keys are not a legal value.

#### Parameters

* iterable $keys
* mixed $default = null

#### Return type

iterable

### setMultiple()
Persists a set of key => value pairs in the cache, with an optional TTL.    
    
the driver supports TTL then the library may set a default value    
for it or let the driver take care of that.    
    
    
MUST be thrown if $values is neither an array nor a Traversable,    
or if any of the $values are not a legal value.

#### Parameters

* iterable $values
* DateInterval|int|null $ttl = null

#### Return type

bool

### deleteMultiple()
Deletes multiple cache items in a single operation.    
    
    
    
MUST be thrown if $keys is neither an array nor a Traversable,    
or if any of the $keys are not a legal value.

#### Parameters

* iterable $keys

#### Return type

bool

### has()
Determines whether an item is present in the cache.    
    
NOTE: It is recommended that has() is only to be used for cache warming type purposes    
and not to be used within your live applications operations for get/set, as this method    
is subject to a race condition where your has() will return true and immediately after,    
another script can remove it, making the state of your app out of date.    
    
    
    
MUST be thrown if the $key string is not a legal value.

#### Parameters

* string $key

#### Return type

bool


