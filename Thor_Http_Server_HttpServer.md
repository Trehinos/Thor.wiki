# HttpServer `class`

**Namesepace** : `Thor\Http\Server\HttpServer`

Handles a ServerRequestInterface and send a ResponseInterface.

## Public methods

### function __construct : 


#### Parameters

* Thor\Http\Routing\Router $router
* ?Thor\Security\SecurityInterface $security
* Thor\Database\PdoExtension\PdoCollection $pdoCollection
* Thor\Configuration\Configuration $language

### function getRequest : ?Thor\Http\Request\ServerRequestInterface
Gets the served request.

### function handle : Thor\Http\Response\ResponseInterface


#### Parameters

* Thor\Http\Request\ServerRequestInterface $request

### function getRouter : Thor\Http\Routing\Router
Gets the router of this server.

### function getRequester : ?Thor\Database\PdoExtension\PdoRequester
Gets a new PdoRequester corresponding the handler $name in this server's PdoCollection.

If no PdoHandler is found, returns `null`.

#### Parameters

* string $name = "default"

### function getHandler : ?Thor\Database\PdoExtension\PdoHandler
Gets the handler from $name in this server's PdoCollection.

If no PdoHandler is found, returns `null`.

#### Parameters

* string $name = "default"

### function getPdos : Thor\Database\PdoExtension\PdoCollection
Gets the PdoCollection.

### function setSecurity : void
Sets the security context of the server.

#### Parameters

* ?Thor\Security\SecurityInterface $security

### function getSecurity : ?Thor\Security\SecurityInterface
Returns the security context of the server.

### function getLanguage : array
Gets the dictionary of the server.

### function redirect : Thor\Http\Response\ResponseInterface
Returns a redirect Response depending on the routeName.

#### Parameters

* string $routeName
* array $params = []
* array $query = []
* Thor\Http\Response\HttpStatus $status = (not string)

### function redirectTo : Thor\Http\Response\ResponseInterface
Returns a redirect Response to the specified Uri.

#### Parameters

* Thor\Http\UriInterface $uri
* Thor\Http\Response\HttpStatus $status = (not string)

### function generateUrl : Thor\Http\UriInterface
Generates an Uri from the routeName.

#### Parameters

* string $routeName
* array $params = []
* array $query = []


## Protected methods

### function route : Thor\Http\Routing\Route|false|null
Uses the router to return the Route corresponding the $request Request.

Returns `false` if the HttpMethod is invalid.
The route will be retrievable from outside context with `$server->getRouter()->errorRoute`.

Returns `null` if no Route was found for this request.
In this case, `$server->getRouter()->errorRoute` stays null.

#### Parameters

* Thor\Http\Request\ServerRequestInterface $request


