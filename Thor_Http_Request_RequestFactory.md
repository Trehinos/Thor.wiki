# RequestFactory `final class`

> **FQN** : `Thor\Http\Request\RequestFactory`  

## Summary

### Public properties

* $userAgent `:string`

### Static methods

* [get](#get)()
* [http11Request](#http11Request)() :  Performs a Request::create() with some default headers ...
* [head](#head)()
* [post](#post)()
* [formPost](#formPost)()
* [multipart](#multipart)()
* [jsonPost](#jsonPost)()
* [put](#put)()
* [jsonPut](#jsonPut)()

## Details

### Static methods

#### `get()`
##### Parameters

* [UriInterface](Thor_Http_UriInterface) `$uri`
* `array` `$headers = []`

##### Return type : [Request](Thor_Http_Request_Request)

<hr>

#### `http11Request()`
  Performs a Request::create() with some default headers

##### Parameters

* [HttpMethod](Thor_Http_Request_HttpMethod) `$method`
* [UriInterface](Thor_Http_UriInterface) `$uri`
* `string` `$data = ""`
* `array` `$headers = []`
* `string` `$contentType = "text/plain"`

##### Return type : [Request](Thor_Http_Request_Request)

<hr>

#### `head()`
##### Parameters

* [UriInterface](Thor_Http_UriInterface) `$uri`
* `array` `$headers = []`

##### Return type : [Request](Thor_Http_Request_Request)

<hr>

#### `post()`
##### Parameters

* [UriInterface](Thor_Http_UriInterface) `$uri`
* `array` `$data`
* `array` `$headers = []`

##### Return type : [Request](Thor_Http_Request_Request)

<hr>

#### `formPost()`
##### Parameters

* [UriInterface](Thor_Http_UriInterface) `$uri`
* `array` `$data`
* `array` `$headers = []`
* `?string` `$boundary = null`

##### Return type : [Request](Thor_Http_Request_Request)

<hr>

#### `multipart()`
##### Parameters

* `array` `$data`
* `string` `$boundary`
* `string` `$contentDisposition = "form-data"`

##### Return type : `string`

<hr>

#### `jsonPost()`
##### Parameters

* [UriInterface](Thor_Http_UriInterface) `$uri`
* `array` `$data`
* `array` `$headers = []`

##### Return type : [Request](Thor_Http_Request_Request)

<hr>

#### `put()`
##### Parameters

* [UriInterface](Thor_Http_UriInterface) `$uri`
* `array` `$data`
* `array` `$headers = []`

##### Return type : [Request](Thor_Http_Request_Request)

<hr>

#### `jsonPut()`
##### Parameters

* [UriInterface](Thor_Http_UriInterface) `$uri`
* `array` `$data`
* `array` `$headers = []`

##### Return type : [Request](Thor_Http_Request_Request)

<hr>


