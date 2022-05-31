# RequestFactory `final class`

**Namespace** : `Thor\Http\Request\RequestFactory`

## Static methods

* [get](#get)()
* [http11Request](#http11Request)() : ...
* [head](#head)()
* [post](#post)()
* [formPost](#formPost)()
* [multipart](#multipart)()
* [jsonPost](#jsonPost)()
* [put](#put)()
* [jsonPut](#jsonPut)()

## Public methods

* [get](#get)()
* [http11Request](#http11Request)() : ...
* [head](#head)()
* [post](#post)()
* [formPost](#formPost)()
* [multipart](#multipart)()
* [jsonPost](#jsonPost)()
* [put](#put)()
* [jsonPut](#jsonPut)()

## Static methods

### `get()`
#### Parameters

* `Thor\Http\UriInterface $uri`
* `array $headers = []`

#### Return type : `Thor\Http\Request\Request`

<hr>

### `http11Request()`
Performs a Request::create() with some default headers

Host: $uri->getHost()
Content-length: strlen($data)

#### Parameters

* `Thor\Http\Request\HttpMethod $method`
* `Thor\Http\UriInterface $uri`
* `string $data = ""`
* `array $headers = []`
* `string $contentType = "text/plain"`

#### Return type : `Thor\Http\Request\Request`

<hr>

### `head()`
#### Parameters

* `Thor\Http\UriInterface $uri`
* `array $headers = []`

#### Return type : `Thor\Http\Request\Request`

<hr>

### `post()`
#### Parameters

* `Thor\Http\UriInterface $uri`
* `array $data`
* `array $headers = []`

#### Return type : `Thor\Http\Request\Request`

<hr>

### `formPost()`
#### Parameters

* `Thor\Http\UriInterface $uri`
* `array $data`
* `array $headers = []`
* `?string $boundary = null`

#### Return type : `Thor\Http\Request\Request`

<hr>

### `multipart()`
#### Parameters

* `array $data`
* `string $boundary`
* `string $contentDisposition = "form-data"`

#### Return type : `string`

<hr>

### `jsonPost()`
#### Parameters

* `Thor\Http\UriInterface $uri`
* `array $data`
* `array $headers = []`

#### Return type : `Thor\Http\Request\Request`

<hr>

### `put()`
#### Parameters

* `Thor\Http\UriInterface $uri`
* `array $data`
* `array $headers = []`

#### Return type : `Thor\Http\Request\Request`

<hr>

### `jsonPut()`
#### Parameters

* `Thor\Http\UriInterface $uri`
* `array $data`
* `array $headers = []`

#### Return type : `Thor\Http\Request\Request`

<hr>


## Public methods

### `get()`
#### Parameters

* `Thor\Http\UriInterface $uri`
* `array $headers = []`

#### Return type : `Thor\Http\Request\Request`

<hr>

### `http11Request()`
Performs a Request::create() with some default headers

Host: $uri->getHost()
Content-length: strlen($data)

#### Parameters

* `Thor\Http\Request\HttpMethod $method`
* `Thor\Http\UriInterface $uri`
* `string $data = ""`
* `array $headers = []`
* `string $contentType = "text/plain"`

#### Return type : `Thor\Http\Request\Request`

<hr>

### `head()`
#### Parameters

* `Thor\Http\UriInterface $uri`
* `array $headers = []`

#### Return type : `Thor\Http\Request\Request`

<hr>

### `post()`
#### Parameters

* `Thor\Http\UriInterface $uri`
* `array $data`
* `array $headers = []`

#### Return type : `Thor\Http\Request\Request`

<hr>

### `formPost()`
#### Parameters

* `Thor\Http\UriInterface $uri`
* `array $data`
* `array $headers = []`
* `?string $boundary = null`

#### Return type : `Thor\Http\Request\Request`

<hr>

### `multipart()`
#### Parameters

* `array $data`
* `string $boundary`
* `string $contentDisposition = "form-data"`

#### Return type : `string`

<hr>

### `jsonPost()`
#### Parameters

* `Thor\Http\UriInterface $uri`
* `array $data`
* `array $headers = []`

#### Return type : `Thor\Http\Request\Request`

<hr>

### `put()`
#### Parameters

* `Thor\Http\UriInterface $uri`
* `array $data`
* `array $headers = []`

#### Return type : `Thor\Http\Request\Request`

<hr>

### `jsonPut()`
#### Parameters

* `Thor\Http\UriInterface $uri`
* `array $data`
* `array $headers = []`

#### Return type : `Thor\Http\Request\Request`

<hr>


## Public properties

### `userAgent:string`

