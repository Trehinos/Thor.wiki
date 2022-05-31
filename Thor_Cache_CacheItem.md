# CacheItem `class`

**Namesepace** : `Thor\Cache\CacheItem`

This class represent an element of a Thor\Cache\Cache object.

## Public methods

* [__construct](#__construct)() : Constructs a new CacheItem.
.

* [expires](#expires)() : Returns false if this item can't expire.

* [hasExpired](#hasExpired)() : Returns true if the item has expired.

* [getKey](#getKey)() : 

* [getValue](#getValue)() : 


## Public methods

### `__construct()`
Constructs a new CacheItem.
.

#### Parameters

* `string $key`
* `mixed $value`
* `DateInterval|int|null $ttl = null`

#### Return type : ``

### `expires()`
Returns false if this item can't expire.

#### Return type : `DateTimeImmutable|false`

### `hasExpired()`
Returns true if the item has expired.

#### Return type : `bool`

### `getKey()`


#### Return type : `string`

### `getValue()`


#### Return type : `mixed`


