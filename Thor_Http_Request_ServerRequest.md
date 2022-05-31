# ServerRequest `class`

**Namespace** : `Thor\Http\Request\ServerRequest`

Describes an HTTP Request send to a Server.

## Static methods

* [create](#create)() : Creates a new Request with some parameters as optionals.

## Public methods

* [__construct](#__construct)()1
* [getServerParams](#getServerParams)()1
* [getCookieParams](#getCookieParams)()1
* [withCookieParams](#withCookieParams)()1
* [getQueryParams](#getQueryParams)()1
* [withQueryParams](#withQueryParams)()1
* [getUploadedFiles](#getUploadedFiles)()1
* [withUploadedFiles](#withUploadedFiles)()1
* [getParsedBody](#getParsedBody)()1
* [withParsedBody](#withParsedBody)()1
* [getAttributes](#getAttributes)()1
* [getAttribute](#getAttribute)()1
* [withAttribute](#withAttribute)()1
* [withoutAttribute](#withoutAttribute)()1
* [create](#create)() : Creates a new Request with some parameters as optionals.
* [getRaw](#getRaw)() : Gets the string corresponding the current request.
* [getRequestTarget](#getRequestTarget)()1
* [withRequestTarget](#withRequestTarget)()1
* [getMethod](#getMethod)()1
* [withMethod](#withMethod)()1
* [getUri](#getUri)()1
* [withUri](#withUri)()1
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

#### Return type : ``

### `getServerParams()`
#### Return type : `array`

### `getCookieParams()`
#### Return type : `array`

### `withCookieParams()`
#### Parameters

* `array $cookies`

#### Return type : `static`

### `getQueryParams()`
#### Return type : `array`

### `withQueryParams()`
#### Parameters

* `array $query`

#### Return type : `static`

### `getUploadedFiles()`
#### Return type : `array`

### `withUploadedFiles()`
#### Parameters

* `array $uploadedFiles`

#### Return type : `static`

### `getParsedBody()`
#### Return type : `object|array|null`

### `withParsedBody()`
#### Parameters

* `object|array|null $data`

#### Return type : `static`

### `getAttributes()`
#### Return type : `array`

### `getAttribute()`
#### Parameters

* `string $name`
* `mixed $default = null`

#### Return type : `mixed`

### `withAttribute()`
#### Parameters

* `string $name`
* `mixed $value`

#### Return type : `static`

### `withoutAttribute()`
#### Parameters

* `string $name`

#### Return type : `static`

### `create()`
Creates a new Request with some parameters as optionals.

#### Parameters

* `Thor\Http\Request\HttpMethod $method`
* `thor\Http\UriInterface $target`
* `string $data = ""`
* `array $headers = []`
* `Thor\Http\ProtocolVersion $version = (...)`

#### Return type : `self`

### `getRaw()`
Gets the string corresponding the current request.

#### Return type : `string`

### `getRequestTarget()`
#### Return type : `string`

### `withRequestTarget()`
#### Parameters

* `string $requestTarget`

#### Return type : `static`

### `getMethod()`
#### Return type : `Thor\Http\Request\HttpMethod`

### `withMethod()`
#### Parameters

* `Thor\Http\Request\HttpMethod $method`

#### Return type : `static`

### `getUri()`
#### Return type : `thor\Http\UriInterface`

### `withUri()`
#### Parameters

* `thor\Http\UriInterface $uri`
* `bool $preserveHost = false`

#### Return type : `static`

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


