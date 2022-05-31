# CacheItem `class`

**Namesepace** : `Thor\Cache\CacheItem`

This class represent an element of a Thor\Cache\Cache object.

## Public methods

### function __construct()
Constructs a new CacheItem.
.

#### Parameters

* string $key
* mixed $value
* DateInterval|int|null $ttl = null

#### Return type

### function expires()
Returns false if this item can't expire.

#### Return type

DateTimeImmutable|false### function hasExpired()
Returns true if the item has expired.

#### Return type

bool### function getKey()


#### Return type

string### function getValue()


#### Return type

mixed
