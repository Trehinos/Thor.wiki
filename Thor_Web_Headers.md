# Headers `final class`

**Namespace** : `Thor\Web\Headers`

## Static methods

* [create](#create)()

## Public methods

* [__construct](#__construct)()
* [create](#create)()
* [clear](#clear)()
* [get](#get)()
* [host](#host)()
* [merge](#merge)()
* [date](#date)()
* [userAgent](#userAgent)()
* [contentType](#contentType)()
* [contentLength](#contentLength)()
* [authorization](#authorization)()

## Static methods

### `create()`
#### Parameters

* `array $headers = []`

#### Return type : `self`

<hr>


## Public methods

### `__construct()`
<hr>

### `create()`
#### Parameters

* `array $headers = []`

#### Return type : `self`

<hr>

### `clear()`
#### Return type : `self`

<hr>

### `get()`
#### Return type : `array`

<hr>

### `host()`
#### Parameters

* `string $host`

#### Return type : `self`

<hr>

### `merge()`
#### Parameters

* `array $headersToAdd`

#### Return type : `self`

<hr>

### `date()`
#### Parameters

* `DateTimeInterface $dateTime = (...)`

#### Return type : `self`

<hr>

### `userAgent()`
#### Parameters

* `string $userAgent`

#### Return type : `self`

<hr>

### `contentType()`
#### Parameters

* `string $mimeType`

#### Return type : `self`

<hr>

### `contentLength()`
#### Parameters

* `int $length`

#### Return type : `self`

<hr>

### `authorization()`
#### Parameters

* `string $type`
* `array $data`

#### Return type : `self`

<hr>


