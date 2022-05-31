# Headers `final class`

**Namesepace** : `Thor\Web\Headers`



## Static methods

* [create](#create)() : 


## Public methods

* [__construct](#__construct)() : 

* [create](#create)() : 

* [clear](#clear)() : 

* [get](#get)() : 

* [host](#host)() : 

* [merge](#merge)() : 

* [date](#date)() : 

* [userAgent](#userAgent)() : 

* [contentType](#contentType)() : 

* [contentLength](#contentLength)() : 

* [authorization](#authorization)() : 


## Static methods

### `create()`


#### Parameters

* `array $headers = []`

#### Return type : `self`


## Public methods

### `__construct()`


#### Return type : ``

### `create()`


#### Parameters

* `array $headers = []`

#### Return type : `self`

### `clear()`


#### Return type : `self`

### `get()`


#### Return type : `array`

### `host()`


#### Parameters

* `string $host`

#### Return type : `self`

### `merge()`


#### Parameters

* `array $headersToAdd`

#### Return type : `self`

### `date()`


#### Parameters

* `DateTimeInterface $dateTime = (...)`

#### Return type : `self`

### `userAgent()`


#### Parameters

* `string $userAgent`

#### Return type : `self`

### `contentType()`


#### Parameters

* `string $mimeType`

#### Return type : `self`

### `contentLength()`


#### Parameters

* `int $length`

#### Return type : `self`

### `authorization()`


#### Parameters

* `string $type`
* `array $data`

#### Return type : `self`


