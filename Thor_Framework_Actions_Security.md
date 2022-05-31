# Security `final class`

**Namesepace** : `Thor\Framework\Actions\Security`

WebController of security routes (login, check and logout).

## Public methods

### function login : Thor\Http\Response\ResponseInterface


### function check : Thor\Http\Response\ResponseInterface


### function logout : Thor\Http\Response\ResponseInterface


### function __construct : 


#### Parameters

* Thor\Web\WebServer $webServer

### function hasMessages : bool


### function error : void


#### Parameters

* string $languageKey
* string $hint = ""

### function getServer : Thor\Web\WebServer


### function addMessage : void


#### Parameters

* string $message
* string $title = ""
* string $type = "info"
* string $muted = ""

### function getMessages : array


### function twigResponse : Thor\Http\Response\Response
Returns a Response with twig rendering.

#### Parameters

* string $fileName
* array $params = []
* Thor\Http\Response\HttpStatus $status = (not string)
* array $headers = []
* bool $retrieveMessages = false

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


## Public properties

### method:Thor\Http\Request\HttpMethod
### uri:Thor\Http\UriInterface

