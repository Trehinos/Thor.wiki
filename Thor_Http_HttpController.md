# HttpController `abstract class`

**Namesepace** : `Thor\Http\HttpController`

This abstract class is a base class for every controller of an HttpServer.  
  It defines shortcuts to access Server and Request objects.

## Public methods

* [__construct](#__construct)() : 

* [getRequest](#getRequest)() : Gets the request send by the client.

* [attribute](#attribute)() : Gets an attribute from the request.

* [get](#get)() : Gets a query parameter from the request.

* [post](#post)() : Gets a POST parameter from the request.

* [server](#server)() : Gets a SERVER attribute from the request.

* [cookie](#cookie)() : Gets a cookie value.

* [header](#header)() : Gets a header from the request.

* [file](#file)() : Gets an uploaded file from the request.

* [redirect](#redirect)() : Sends a redirect response with an Uri corresponding the route name.

* [getServer](#getServer)() : Gets the server which has executed this Controller.


## Public methods

### `__construct()`


#### Parameters

* `Thor\Http\Server\HttpServer $httpServer`

#### Return type : ``

### `getRequest()`
Gets the request send by the client.

#### Return type : `Thor\Http\Request\ServerRequestInterface`

### `attribute()`
Gets an attribute from the request.

#### Parameters

* `string $name`
* `mixed $default = null`

#### Return type : `mixed`

### `get()`
Gets a query parameter from the request.

#### Parameters

* `string $name`
* `array|string|null $default = null`

#### Return type : `array|string|null`

### `post()`
Gets a POST parameter from the request.

#### Parameters

* `string $name`
* `array|string|null $default = null`

#### Return type : `array|string|null`

### `server()`
Gets a SERVER attribute from the request.

#### Parameters

* `string $name`
* `array|string|null $default = null`

#### Return type : `array|string|null`

### `cookie()`
Gets a cookie value.

#### Parameters

* `string $name`
* `array|string|null $default = null`

#### Return type : `array|string|null`

### `header()`
Gets a header from the request.

#### Parameters

* `string $name`
* `array|string|null $default = null`

#### Return type : `array|string|null`

### `file()`
Gets an uploaded file from the request.

#### Parameters

* `string $name`

#### Return type : `?Thor\Http\Request\UploadedFileInterface`

### `redirect()`
Sends a redirect response with an Uri corresponding the route name.

#### Parameters

* `string $routeName`
* `array $params = []`
* `array $query = []`
* `Thor\Http\Response\HttpStatus $status = (...)`

#### Return type : `Thor\Http\Response\ResponseInterface`

### `getServer()`
Gets the server which has executed this Controller.

#### Return type : `Thor\Http\Server\HttpServer`


## Public properties

### `method:Thor\Http\Request\HttpMethod`
### `uri:Thor\Http\UriInterface`

