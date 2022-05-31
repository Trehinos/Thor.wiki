# JsonRequest `class`

**Namespace** : `Thor\Http\Request\JsonRequest`

A class too create Json APIs...
## Static methods

* [encode](#encode)() : Encodes specified data to JSON...
* [decode](#decode)() : Decodes the specified JSON string to a scalar or an array...
* [create](#create)() : Creates a new Request with some parameters as optionals...

## Public methods

* [__construct](#__construct)()
* [encode](#encode)() : Encodes specified data to JSON...
* [getData](#getData)() : Get data as a decoded JSON (it can be any scalar or array)...
* [decode](#decode)() : Decodes the specified JSON string to a scalar or an array...
* [create](#create)() : Creates a new Request with some parameters as optionals...
* [getRaw](#getRaw)() : Gets the string corresponding the current request...
* [getRequestTarget](#getRequestTarget)()
* [withRequestTarget](#withRequestTarget)()
* [getMethod](#getMethod)()
* [withMethod](#withMethod)()
* [getUri](#getUri)()
* [withUri](#withUri)()
* [getProtocolVersion](#getProtocolVersion)()
* [withProtocolVersion](#withProtocolVersion)()
* [getHeaders](#getHeaders)()
* [getHeaderLine](#getHeaderLine)()
* [getHeader](#getHeader)()
* [hasHeader](#hasHeader)()
* [withHeader](#withHeader)()
* [withAddedHeader](#withAddedHeader)()
* [withoutHeader](#withoutHeader)()
* [getBody](#getBody)()
* [withBody](#withBody)()

## Static methods

### `encode()`
Encodes specified data to JSON.

#### Parameters

* `mixed $data`

#### Return type : `string`

<hr>

### `decode()`
Decodes the specified JSON string to a scalar or an array.

#### Parameters

* `string $json`

#### Return type : `array|string|int|float|bool|null`

<hr>

### `create()`
Creates a new Request with some parameters as optionals.

#### Parameters

* `Thor\Http\Request\HttpMethod $method`
* `thor\Http\UriInterface $target`
* `string $data = ""`
* `array $headers = []`
* `Thor\Http\ProtocolVersion $version = (...)`

#### Return type : `self`

<hr>


## Public methods

### `__construct()`
#### Parameters

* `Thor\Http\Request\HttpMethod $method`
* `string $target`
* `mixed $data = null`
* `array $headers = []`
* `Thor\Http\ProtocolVersion $version = (...)`

<hr>

### `encode()`
Encodes specified data to JSON.

#### Parameters

* `mixed $data`

#### Return type : `string`

<hr>

### `getData()`
Get data as a decoded JSON (it can be any scalar or array).

#### Return type : `array|string|int|float|bool|null`

<hr>

### `decode()`
Decodes the specified JSON string to a scalar or an array.

#### Parameters

* `string $json`

#### Return type : `array|string|int|float|bool|null`

<hr>

### `create()`
Creates a new Request with some parameters as optionals.

#### Parameters

* `Thor\Http\Request\HttpMethod $method`
* `thor\Http\UriInterface $target`
* `string $data = ""`
* `array $headers = []`
* `Thor\Http\ProtocolVersion $version = (...)`

#### Return type : `self`

<hr>

### `getRaw()`
Gets the string corresponding the current request.

#### Return type : `string`

<hr>

### `getRequestTarget()`
#### Return type : `string`

<hr>

### `withRequestTarget()`
#### Parameters

* `string $requestTarget`

#### Return type : `static`

<hr>

### `getMethod()`
#### Return type : `Thor\Http\Request\HttpMethod`

<hr>

### `withMethod()`
#### Parameters

* `Thor\Http\Request\HttpMethod $method`

#### Return type : `static`

<hr>

### `getUri()`
#### Return type : `thor\Http\UriInterface`

<hr>

### `withUri()`
#### Parameters

* `thor\Http\UriInterface $uri`
* `bool $preserveHost = false`

#### Return type : `static`

<hr>

### `getProtocolVersion()`
#### Return type : `Thor\Http\ProtocolVersion`

<hr>

### `withProtocolVersion()`
#### Parameters

* `Thor\Http\ProtocolVersion $version`

#### Return type : `static`

<hr>

### `getHeaders()`
#### Return type : `array`

<hr>

### `getHeaderLine()`
#### Parameters

* `string $name`

#### Return type : `string`

<hr>

### `getHeader()`
#### Parameters

* `string $name`

#### Return type : `array`

<hr>

### `hasHeader()`
#### Parameters

* `string $name`

#### Return type : `bool`

<hr>

### `withHeader()`
#### Parameters

* `string $name`
* `array|string $value`

#### Return type : `static`

<hr>

### `withAddedHeader()`
#### Parameters

* `string $name`
* `array|string $value`

#### Return type : `static`

<hr>

### `withoutHeader()`
#### Parameters

* `string $name`

#### Return type : `static`

<hr>

### `getBody()`
#### Return type : `Thor\Stream\StreamInterface`

<hr>

### `withBody()`
#### Parameters

* `Thor\Stream\StreamInterface $body`

#### Return type : `static`

<hr>


