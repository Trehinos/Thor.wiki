# Response `class`

> **Extends** : [Message](Thor\Http\Message)  
> **Implements** : [MessageInterface](Thor_Http_MessageInterface), [ResponseInterface](Thor_Http_Response_ResponseInterface)  
> **Namespace** : `Thor\Http\Response\Response`

Describes a Response of an HTTP Request.

## Static methods

* [create](#create)() : Creates a new Response with default parameters...
* [createFromStatus](#createFromStatus)() : Creates a Response from its status...

## Public methods

* [__construct](#__construct)()
* [getRaw](#getRaw)() : Gets the string corresponding the current request...
* [getStatusCode](#getStatusCode)()
* [withStatus](#withStatus)()
* [getReasonPhrase](#getReasonPhrase)()
* [getStatus](#getStatus)()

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

#### Attributes

* `#[Pure()]`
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


