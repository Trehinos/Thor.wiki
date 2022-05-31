# Response `class`

**Namesepace** : `Thor\Http\Response\Response`

Describes a Response of an HTTP Request.

## Static methods

* [create](#create)() : Creates a new Response with default parameters.

* [createFromStatus](#createFromStatus)() : Creates a Response from its status.  
  The body will be filled with the reason phrase corresponding the status.


## Public methods

* [__construct](#__construct)() : 

* [create](#create)() : Creates a new Response with default parameters.

* [createFromStatus](#createFromStatus)() : Creates a Response from its status.  
  The body will be filled with the reason phrase corresponding the status.

* [getRaw](#getRaw)() : Gets the string corresponding the current request.

* [getStatusCode](#getStatusCode)() : 

* [withStatus](#withStatus)() : 

* [getReasonPhrase](#getReasonPhrase)() : 

* [getStatus](#getStatus)() : 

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


## Static methods

### `create()`
Creates a new Response with default parameters.

#### Parameters

* `string $body`
* `Thor\Http\Response\HttpStatus $status = (...)`
* `array $headers = []`
* `Thor\Http\ProtocolVersion $version = (...)`

#### Return type : `self`

### `createFromStatus()`
Creates a Response from its status.  
  The body will be filled with the reason phrase corresponding the status.

#### Parameters

* `Thor\Http\Response\HttpStatus $status`
* `array $headers = []`
* `Thor\Http\ProtocolVersion $version = (...)`

#### Return type : `self`


## Public methods

### `__construct()`


#### Parameters

* `Thor\Http\ProtocolVersion $version`
* `array $headers`
* `Thor\Stream\StreamInterface $body`
* `Thor\Http\Response\HttpStatus $status`

#### Return type : ``

### `create()`
Creates a new Response with default parameters.

#### Parameters

* `string $body`
* `Thor\Http\Response\HttpStatus $status = (...)`
* `array $headers = []`
* `Thor\Http\ProtocolVersion $version = (...)`

#### Return type : `self`

### `createFromStatus()`
Creates a Response from its status.  
  The body will be filled with the reason phrase corresponding the status.

#### Parameters

* `Thor\Http\Response\HttpStatus $status`
* `array $headers = []`
* `Thor\Http\ProtocolVersion $version = (...)`

#### Return type : `self`

### `getRaw()`
Gets the string corresponding the current request.

#### Return type : `string`

### `getStatusCode()`


#### Return type : `int`

### `withStatus()`


#### Parameters

* `Thor\Http\Response\HttpStatus $status`

#### Return type : `static`

### `getReasonPhrase()`


#### Return type : `string`

### `getStatus()`


#### Return type : `Thor\Http\Response\HttpStatus`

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


