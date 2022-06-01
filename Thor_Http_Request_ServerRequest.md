# ServerRequest `class`

> **Extends** : [Request](Thor\Http\Request\Request)  
> **Implements** : [MessageInterface](Thor_Http_MessageInterface), [RequestInterface](Thor_Http_Request_RequestInterface), [ServerRequestInterface](Thor_Http_Request_ServerRequestInterface)  
> **Namespace** : `Thor\Http\Request\ServerRequest`

Describes an HTTP Request send to a Server.

## Public methods

* [__construct](#__construct)()
* [getServerParams](#getServerParams)()
* [getCookieParams](#getCookieParams)()
* [withCookieParams](#withCookieParams)()
* [getQueryParams](#getQueryParams)()
* [withQueryParams](#withQueryParams)()
* [getUploadedFiles](#getUploadedFiles)()
* [withUploadedFiles](#withUploadedFiles)()
* [getParsedBody](#getParsedBody)()
* [withParsedBody](#withParsedBody)()
* [getAttributes](#getAttributes)()
* [getAttribute](#getAttribute)()
* [withAttribute](#withAttribute)()
* [withoutAttribute](#withoutAttribute)()

## Public methods

### `__construct()`
#### Parameters

* `Thor\Http\ProtocolVersion $version`
* `array $headers`
* `Thor\Stream\StreamInterface $body`
* `Thor\Http\Request\HttpMethod $method`
* `thor\Http\UriInterface $target`
* `array $attributes = []`
* `array $cookies = []`
* `object|array|null $parsedBody = null`
* `array $queryParams = []`
* `array $serverParams = []`
* `array $uploadedFiles = []`

#### Attributes

* `#[Pure()]`
<hr>

### `getServerParams()`
#### Return type : `array`

<hr>

### `getCookieParams()`
#### Return type : `array`

<hr>

### `withCookieParams()`
#### Parameters

* `array $cookies`

#### Return type : `static`

<hr>

### `getQueryParams()`
#### Return type : `array`

<hr>

### `withQueryParams()`
#### Parameters

* `array $query`

#### Return type : `static`

<hr>

### `getUploadedFiles()`
#### Return type : `array`

<hr>

### `withUploadedFiles()`
#### Parameters

* `array $uploadedFiles`

#### Return type : `static`

<hr>

### `getParsedBody()`
#### Return type : `object|array|null`

<hr>

### `withParsedBody()`
#### Parameters

* `object|array|null $data`

#### Return type : `static`

<hr>

### `getAttributes()`
#### Return type : `array`

<hr>

### `getAttribute()`
#### Parameters

* `string $name`
* `mixed $default = null`

#### Return type : `mixed`

<hr>

### `withAttribute()`
#### Parameters

* `string $name`
* `mixed $value`

#### Return type : `static`

<hr>

### `withoutAttribute()`
#### Parameters

* `string $name`

#### Return type : `static`

<hr>


