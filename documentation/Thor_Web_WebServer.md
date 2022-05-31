# WebServer `class`

**Namesepace** : `Thor\Web\WebServer`

Handles a ServerRequestInterface and send a ResponseInterface.

In comparison with an HttpServer, this server handles a Twig Environment.

## Public methods

### function __construct : 


#### Parameters

* Thor\Http\Routing\Router $router
* ?Thor\Security\SecurityInterface $security
* Thor\Database\PdoExtension\PdoCollection $pdoCollection
* Thor\Configuration\Configuration $language
* ?Twig\Environment $twig = null

### function getTwig : Twig\Environment
Gets the Twig Environment of the server.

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


#### Parameters

* Thor\Http\Request\ServerRequestInterface $request


## Public properties

### twig:?Twig\Environment

