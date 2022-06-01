# RequestFactory `final class`

> **Namespace** : `Thor\Http\Request\RequestFactory`

## Public properties

* $userAgent `:string`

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

## Static methods

### `get()`
#### Parameters

* [UriInterface](Thor_Http_UriInterface) `$uri`
* array `$headers = []`

#### Return type : `Thor\Http\Request\Request`

<hr>

### `http11Request()`
Performs a Request::create() with some default headers

#### Parameters

* [HttpMethod](Thor_Http_Request_HttpMethod) `$method`
* [UriInterface](Thor_Http_UriInterface) `$uri`
* string `$data = ""`
* array `$headers = []`
* string `$contentType = "text/plain"`

#### Return type : `Thor\Http\Request\Request`

<hr>

### `head()`
#### Parameters

* [UriInterface](Thor_Http_UriInterface) `$uri`
* array `$headers = []`

#### Return type : `Thor\Http\Request\Request`

<hr>

### `post()`
#### Parameters

* [UriInterface](Thor_Http_UriInterface) `$uri`
* array `$data`
* array `$headers = []`

#### Return type : `Thor\Http\Request\Request`

<hr>

### `formPost()`
#### Parameters

* [UriInterface](Thor_Http_UriInterface) `$uri`
* array `$data`
* array `$headers = []`
* ?string `$boundary = null`

#### Return type : `Thor\Http\Request\Request`

<hr>

### `multipart()`
#### Parameters

* array `$data`
* string `$boundary`
* string `$contentDisposition = "form-data"`

#### Return type : `string`

<hr>

### `jsonPost()`
#### Parameters

* [UriInterface](Thor_Http_UriInterface) `$uri`
* array `$data`
* array `$headers = []`

#### Return type : `Thor\Http\Request\Request`

<hr>

### `put()`
#### Parameters

* [UriInterface](Thor_Http_UriInterface) `$uri`
* array `$data`
* array `$headers = []`

#### Return type : `Thor\Http\Request\Request`

<hr>

### `jsonPut()`
#### Parameters

* [UriInterface](Thor_Http_UriInterface) `$uri`
* array `$data`
* array `$headers = []`

#### Return type : `Thor\Http\Request\Request`

<hr>


