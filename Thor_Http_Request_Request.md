# Request `class`

> **Extends** : [Message](Thor\Http\Message)  
> **Implements** : [MessageInterface](Thor_Http_MessageInterface), [RequestInterface](Thor_Http_Request_RequestInterface)  
> **Namespace** : `Thor\Http\Request\Request`

Describes a base HTTP Request.

This class is not attended to be instantiated directly in any project.

## Static methods

* [create](#create)() : Creates a new Request with some parameters as optionals...

## Public methods

* [__construct](#__construct)()
* [getRaw](#getRaw)() : Gets the string corresponding the current request...
* [getRequestTarget](#getRequestTarget)()
* [withRequestTarget](#withRequestTarget)()
* [getMethod](#getMethod)()
* [withMethod](#withMethod)()
* [getUri](#getUri)()
* [withUri](#withUri)()

## Static methods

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

* `Thor\Http\ProtocolVersion $version`
* `array $headers`
* `Thor\Stream\StreamInterface $body`
* `Thor\Http\Request\HttpMethod $method`
* `thor\Http\UriInterface $target`

#### Attributes

* `#[Pure()]`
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


