# ServerRequest `class`

**Namespace** : `Thor\Http\Request\ServerRequest`

Describes an HTTP Request send to a Server...
## Static methods

* [create](#create)() : Creates a new Request with some parameters as optionals...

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
* `array $attributes = []`
* `array $cookies = []`
* `object|array|null $parsedBody = null`
* `array $queryParams = []`
* `array $serverParams = []`
* `array $uploadedFiles = []`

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


