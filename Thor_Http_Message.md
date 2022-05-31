# Message `class`

**Namespace** : `Thor\Http\Message`

Default base implementation of MessageInterface.

## Public methods

* [__construct](#__construct)()1
* [getProtocolVersion](#getProtocolVersion)()1
* [withProtocolVersion](#withProtocolVersion)()1
* [getHeaders](#getHeaders)()1
* [getHeaderLine](#getHeaderLine)()1
* [getHeader](#getHeader)()1
* [hasHeader](#hasHeader)()1
* [withHeader](#withHeader)()1
* [withAddedHeader](#withAddedHeader)()1
* [withoutHeader](#withoutHeader)()1
* [getBody](#getBody)()1
* [withBody](#withBody)()1

## Public methods

### `__construct()`
#### Parameters

* `Thor\Http\ProtocolVersion $version`
* `array $headers`
* `Thor\Stream\StreamInterface $body`

#### Return type : ``

### `getProtocolVersion()`
#### Return type : `Thor\Http\ProtocolVersion`

### `withProtocolVersion()`
#### Parameters

* `Thor\Http\ProtocolVersion $version`

#### Return type : `static`

### `getHeaders()`
#### Return type : `array`

### `getHeaderLine()`
#### Parameters

* `string $name`

#### Return type : `string`

### `getHeader()`
#### Parameters

* `string $name`

#### Return type : `array`

### `hasHeader()`
#### Parameters

* `string $name`

#### Return type : `bool`

### `withHeader()`
#### Parameters

* `string $name`
* `array|string $value`

#### Return type : `static`

### `withAddedHeader()`
#### Parameters

* `string $name`
* `array|string $value`

#### Return type : `static`

### `withoutHeader()`
#### Parameters

* `string $name`

#### Return type : `static`

### `getBody()`
#### Return type : `Thor\Stream\StreamInterface`

### `withBody()`
#### Parameters

* `Thor\Stream\StreamInterface $body`

#### Return type : `static`


