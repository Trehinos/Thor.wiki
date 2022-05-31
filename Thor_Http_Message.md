# Message `class`

**Namesepace** : `Thor\Http\Message`

Default base implementation of MessageInterface.

## Public methods

* [__construct](#__construct)() : 

* [getProtocolVersion](#getProtocolVersion)() : 

* [withProtocolVersion](#withProtocolVersion)() : 

* [getHeaders](#getHeaders)() : 

* [getHeaderLine](#getHeaderLine)() : 

* [getHeader](#getHeader)() : 

* [hasHeader](#hasHeader)() : 

* [withHeader](#withHeader)() : 

* [withAddedHeader](#withAddedHeader)() : 

* [withoutHeader](#withoutHeader)() : 

* [getBody](#getBody)() : 

* [withBody](#withBody)() : 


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


