# RequestFactory `final class`

**Namespace** : `Thor\Http\Request\RequestFactory`

## Static methods

* [get](#get)()1
* [http11Request](#http11Request)() : Performs a Request::create() with some default headers  
  
Host: $uri->getHost()
Content-length: strlen($data)
* [head](#head)()1
* [post](#post)()1
* [formPost](#formPost)()1
* [multipart](#multipart)()1
* [jsonPost](#jsonPost)()1
* [put](#put)()1
* [jsonPut](#jsonPut)()1

## Public methods

* [get](#get)()1
* [http11Request](#http11Request)() : Performs a Request::create() with some default headers  
  
Host: $uri->getHost()
Content-length: strlen($data)
* [head](#head)()1
* [post](#post)()1
* [formPost](#formPost)()1
* [multipart](#multipart)()1
* [jsonPost](#jsonPost)()1
* [put](#put)()1
* [jsonPut](#jsonPut)()1

## Static methods

### `get()`
#### Parameters

* `Thor\Http\UriInterface $uri`
* `array $headers = []`

#### Return type : `Thor\Http\Request\Request`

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

### `head()`
#### Parameters

* `Thor\Http\UriInterface $uri`
* `array $headers = []`

#### Return type : `Thor\Http\Request\Request`

### `post()`
#### Parameters

* `Thor\Http\UriInterface $uri`
* `array $data`
* `array $headers = []`

#### Return type : `Thor\Http\Request\Request`

### `formPost()`
#### Parameters

* `Thor\Http\UriInterface $uri`
* `array $data`
* `array $headers = []`
* `?string $boundary = null`

#### Return type : `Thor\Http\Request\Request`

### `multipart()`
#### Parameters

* `array $data`
* `string $boundary`
* `string $contentDisposition = "form-data"`

#### Return type : `string`

### `jsonPost()`
#### Parameters

* `Thor\Http\UriInterface $uri`
* `array $data`
* `array $headers = []`

#### Return type : `Thor\Http\Request\Request`

### `put()`
#### Parameters

* `Thor\Http\UriInterface $uri`
* `array $data`
* `array $headers = []`

#### Return type : `Thor\Http\Request\Request`

### `jsonPut()`
#### Parameters

* `Thor\Http\UriInterface $uri`
* `array $data`
* `array $headers = []`

#### Return type : `Thor\Http\Request\Request`


## Public methods

### `get()`
#### Parameters

* `Thor\Http\UriInterface $uri`
* `array $headers = []`

#### Return type : `Thor\Http\Request\Request`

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

### `head()`
#### Parameters

* `Thor\Http\UriInterface $uri`
* `array $headers = []`

#### Return type : `Thor\Http\Request\Request`

### `post()`
#### Parameters

* `Thor\Http\UriInterface $uri`
* `array $data`
* `array $headers = []`

#### Return type : `Thor\Http\Request\Request`

### `formPost()`
#### Parameters

* `Thor\Http\UriInterface $uri`
* `array $data`
* `array $headers = []`
* `?string $boundary = null`

#### Return type : `Thor\Http\Request\Request`

### `multipart()`
#### Parameters

* `array $data`
* `string $boundary`
* `string $contentDisposition = "form-data"`

#### Return type : `string`

### `jsonPost()`
#### Parameters

* `Thor\Http\UriInterface $uri`
* `array $data`
* `array $headers = []`

#### Return type : `Thor\Http\Request\Request`

### `put()`
#### Parameters

* `Thor\Http\UriInterface $uri`
* `array $data`
* `array $headers = []`

#### Return type : `Thor\Http\Request\Request`

### `jsonPut()`
#### Parameters

* `Thor\Http\UriInterface $uri`
* `array $data`
* `array $headers = []`

#### Return type : `Thor\Http\Request\Request`


## Public properties

### `userAgent:string`

