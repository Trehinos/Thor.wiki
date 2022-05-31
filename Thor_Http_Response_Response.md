# Response `class`

**Namespace** : `Thor\Http\Response\Response`

Describes a Response of an HTTP Request...
## Static methods

* [create](#create)() : Creates a new Response with default parameters...
* [createFromStatus](#createFromStatus)() : Creates a Response from its status...

## Public methods

* [__construct](#__construct)()
* [create](#create)() : Creates a new Response with default parameters...
* [createFromStatus](#createFromStatus)() : Creates a Response from its status...
* [getRaw](#getRaw)() : Gets the string corresponding the current request...
* [getStatusCode](#getStatusCode)()
* [withStatus](#withStatus)()
* [getReasonPhrase](#getReasonPhrase)()
* [getStatus](#getStatus)()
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

### `create()`
Creates a new Response with default parameters.

#### Parameters

* `string $body`
* `Thor\Http\Response\HttpStatus $status = (...)`
* `array $headers = []`
* `Thor\Http\ProtocolVersion $version = (...)`

#### Return type : `self`

<hr>

### `createFromStatus()`
Creates a Response from its status.

The body will be filled with the reason phrase corresponding the status.

#### Parameters

* `Thor\Http\Response\HttpStatus $status`
* `array $headers = []`
* `Thor\Http\ProtocolVersion $version = (...)`

#### Return type : `self`

<hr>


## Public methods

### `__construct()`
#### Parameters

* `Thor\Http\ProtocolVersion $version`
* `array $headers`
* `Thor\Stream\StreamInterface $body`
* `Thor\Http\Response\HttpStatus $status`

<hr>

### `create()`
Creates a new Response with default parameters.

#### Parameters

* `string $body`
* `Thor\Http\Response\HttpStatus $status = (...)`
* `array $headers = []`
* `Thor\Http\ProtocolVersion $version = (...)`

#### Return type : `self`

<hr>

### `createFromStatus()`
Creates a Response from its status.

The body will be filled with the reason phrase corresponding the status.

#### Parameters

* `Thor\Http\Response\HttpStatus $status`
* `array $headers = []`
* `Thor\Http\ProtocolVersion $version = (...)`

#### Return type : `self`

<hr>

### `getRaw()`
Gets the string corresponding the current request.

#### Return type : `string`

<hr>

### `getStatusCode()`
#### Return type : `int`

<hr>

### `withStatus()`
#### Parameters

* `Thor\Http\Response\HttpStatus $status`

#### Return type : `static`

<hr>

### `getReasonPhrase()`
#### Return type : `string`

<hr>

### `getStatus()`
#### Return type : `Thor\Http\Response\HttpStatus`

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


