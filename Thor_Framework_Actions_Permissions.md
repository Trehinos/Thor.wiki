# Permissions `final class`

**Namesepace** : `Thor\Framework\Actions\Permissions`

User permissions view and action and list WebController.

## Public methods

### function __construct()


#### Parameters

* Thor\Web\WebServer $webServer

#### Return type

### function permissionsForm()


#### Return type

Thor\Http\Response\ResponseInterface### function permissionsAction()


#### Return type

Thor\Http\Response\ResponseInterface### function addPermissionLine()


#### Return type

Thor\Http\Response\ResponseInterface### function hasMessages()


#### Return type

bool### function error()


#### Parameters

* string $languageKey
* string $hint = ""

#### Return type

void### function getServer()


#### Return type

Thor\Web\WebServer### function addMessage()


#### Parameters

* string $message
* string $title = ""
* string $type = "info"
* string $muted = ""

#### Return type

void### function getMessages()


#### Return type

array### function twigResponse()
Returns a Response with twig rendering.

#### Parameters

* string $fileName
* array $params = []
* Thor\Http\Response\HttpStatus $status = (not string)
* array $headers = []
* bool $retrieveMessages = false

#### Return type

Thor\Http\Response\Response### function getRequest()
Gets the request send by the client.

#### Return type

Thor\Http\Request\ServerRequestInterface### function attribute()
Gets an attribute from the request.

#### Parameters

* string $name
* mixed $default = null

#### Return type

mixed### function get()
Gets a query parameter from the request.

#### Parameters

* string $name
* array|string|null $default = null

#### Return type

array|string|null### function post()
Gets a POST parameter from the request.

#### Parameters

* string $name
* array|string|null $default = null

#### Return type

array|string|null### function server()
Gets a SERVER attribute from the request.

#### Parameters

* string $name
* array|string|null $default = null

#### Return type

array|string|null### function cookie()
Gets a cookie value.

#### Parameters

* string $name
* array|string|null $default = null

#### Return type

array|string|null### function header()
Gets a header from the request.

#### Parameters

* string $name
* array|string|null $default = null

#### Return type

array|string|null### function file()
Gets an uploaded file from the request.

#### Parameters

* string $name

#### Return type

?Thor\Http\Request\UploadedFileInterface### function redirect()
Sends a redirect response with an Uri corresponding the route name.

#### Parameters

* string $routeName
* array $params = []
* array $query = []
* Thor\Http\Response\HttpStatus $status = (not string)

#### Return type

Thor\Http\Response\ResponseInterface
## Public properties

### method:Thor\Http\Request\HttpMethod
### uri:Thor\Http\UriInterface

