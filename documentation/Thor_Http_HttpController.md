# HttpController `abstract class`

**Namesepace** : `Thor\Http\HttpController`

This abstract class is a base class for every controller of an HttpServer.

It defines shortcuts to access Server and Request objects.

## Public methods

### function __construct : 


#### Parameters

* Thor\Http\Server\HttpServer $httpServer

### function getRequest : Thor\Http\Request\ServerRequestInterface
Gets the request send by the client.

### function attribute : mixed
Gets an attribute from the request.

#### Parameters

* string $name
* mixed $default = null

### function get : array|string|null
Gets a query parameter from the request.

#### Parameters

* string $name
* array|string|null $default = null

### function post : array|string|null
Gets a POST parameter from the request.

#### Parameters

* string $name
* array|string|null $default = null

### function server : array|string|null
Gets a SERVER attribute from the request.

#### Parameters

* string $name
* array|string|null $default = null

### function cookie : array|string|null
Gets a cookie value.

#### Parameters

* string $name
* array|string|null $default = null

### function header : array|string|null
Gets a header from the request.

#### Parameters

* string $name
* array|string|null $default = null

### function file : ?Thor\Http\Request\UploadedFileInterface
Gets an uploaded file from the request.

#### Parameters

* string $name

### function redirect : Thor\Http\Response\ResponseInterface
Sends a redirect response with an Uri corresponding the route name.

#### Parameters

* string $routeName
* array $params = []
* array $query = []
* Thor\Http\Response\HttpStatus $status = (not string)

### function getServer : Thor\Http\Server\HttpServer
Gets the server which has executed this Controller.


## Public properties

### method:Thor\Http\Request\HttpMethod
### uri:Thor\Http\UriInterface

