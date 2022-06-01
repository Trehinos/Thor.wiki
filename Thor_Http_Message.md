# Message `class`

> **Implements** : [MessageInterface](Thor_Http_MessageInterface)  
> **Namespace** : `Thor\Http\Message`

Default base implementation of MessageInterface.

## Public methods

* [__construct](#__construct)()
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

## Public methods

### `__construct()`
#### Parameters

* `Thor\Http\ProtocolVersion $version`
* `array $headers`
* `Thor\Stream\StreamInterface $body`

<hr>

### `getProtocolVersion()`
#### Return type : `Thor\Http\ProtocolVersion`

<hr>

### `withProtocolVersion()`
#### Parameters

* `Thor\Http\ProtocolVersion $version`

#### Attributes

* `#[Pure()]`
#### Return type : `static`

<hr>

### `getHeaders()`
#### Return type : `array`

<hr>

### `getHeaderLine()`
#### Parameters

* `string $name`

#### Attributes

* `#[Pure()]`
#### Return type : `string`

<hr>

### `getHeader()`
#### Parameters

* `string $name`

#### Attributes

* `#[Pure()]`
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

#### Attributes

* `#[Pure()]`
#### Return type : `static`

<hr>

### `withAddedHeader()`
#### Parameters

* `string $name`
* `array|string $value`

#### Attributes

* `#[Pure()]`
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

#### Attributes

* `#[Pure()]`
#### Return type : `static`

<hr>


