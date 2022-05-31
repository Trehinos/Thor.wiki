# Headers `final class`

**Namespace** : `Thor\Web\Headers`

## Static methods

* [create](#create)()1

## Public methods

* [__construct](#__construct)()1
* [create](#create)()1
* [clear](#clear)()1
* [get](#get)()1
* [host](#host)()1
* [merge](#merge)()1
* [date](#date)()1
* [userAgent](#userAgent)()1
* [contentType](#contentType)()1
* [contentLength](#contentLength)()1
* [authorization](#authorization)()1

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


