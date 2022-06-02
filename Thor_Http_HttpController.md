# HttpController `abstract class`

> **FQN** : `Thor\Http\HttpController`  

  This abstract class is a base class for every controller of an HttpServer.  
 It defines shortcuts to access Server and Request objects.

## Summary

### Public properties

* $method `:Thor\Http\Request\HttpMethod`
* $uri `:Thor\Http\UriInterface`

### Public methods

* [__construct](#__construct)()
* [getRequest](#getRequest)() :  Gets the request send by the client...
* [attribute](#attribute)() :  Gets an attribute from the request...
* [get](#get)() :  Gets a query parameter from the request...
* [post](#post)() :  Gets a POST parameter from the request...
* [server](#server)() :  Gets a SERVER attribute from the request...
* [cookie](#cookie)() :  Gets a cookie value...
* [header](#header)() :  Gets a header from the request...
* [file](#file)() :  Gets an uploaded file from the request...
* [redirect](#redirect)() :  Sends a redirect response with an Uri corresponding the route name...
* [getServer](#getServer)() :  Gets the server which has executed this Controller...

## Details

### Public methods

#### `__construct()`
##### Parameters

* [HttpServer](Thor_Http_Server_HttpServer) `$httpServer`

<hr>

#### `getRequest()`
  Gets the request send by the client.

##### Attributes

* `#[Pure()]`
##### Return type : [ServerRequestInterface](Thor_Http_Request_ServerRequestInterface)

<hr>

#### `attribute()`
  Gets an attribute from the request.

##### Parameters

* `string` `$name`
* `mixed` `$default = null`

##### Return type : `mixed`

<hr>

#### `get()`
  Gets a query parameter from the request.

##### Parameters

* `string` `$name`
* `array`|`string`|`null` `$default = null`

##### Return type : `array`|`string`|`null`

<hr>

#### `post()`
  Gets a POST parameter from the request.

##### Parameters

* `string` `$name`
* `array`|`string`|`null` `$default = null`

##### Return type : `array`|`string`|`null`

<hr>

#### `server()`
  Gets a SERVER attribute from the request.

##### Parameters

* `string` `$name`
* `array`|`string`|`null` `$default = null`

##### Return type : `array`|`string`|`null`

<hr>

#### `cookie()`
  Gets a cookie value.

##### Parameters

* `string` `$name`
* `array`|`string`|`null` `$default = null`

##### Return type : `array`|`string`|`null`

<hr>

#### `header()`
  Gets a header from the request.

##### Parameters

* `string` `$name`
* `array`|`string`|`null` `$default = null`

##### Return type : `array`|`string`|`null`

<hr>

#### `file()`
  Gets an uploaded file from the request.

##### Parameters

* `string` `$name`

##### Return type : [UploadedFileInterface](Thor_Http_Request_UploadedFileInterface)

<hr>

#### `redirect()`
  Sends a redirect response with an Uri corresponding the route name.

##### Parameters

* `string` `$routeName`
* `array` `$params = []`
* `array` `$query = []`
* [HttpStatus](Thor_Http_Response_HttpStatus) `$status = (...)`

##### Return type : [ResponseInterface](Thor_Http_Response_ResponseInterface)

<hr>

#### `getServer()`
  Gets the server which has executed this Controller.

##### Return type : [HttpServer](Thor_Http_Server_HttpServer)

<hr>


