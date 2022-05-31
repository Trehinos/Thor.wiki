# WebServer `class`

**Namesepace** : `Thor\Web\WebServer`

Handles a ServerRequestInterface and send a ResponseInterface.

In comparison with an HttpServer, this server handles a Twig Environment.

## Public methods

### function __construct()


#### Parameters

* Thor\Http\Routing\Router $router
* ?Thor\Security\SecurityInterface $security
* Thor\Database\PdoExtension\PdoCollection $pdoCollection
* Thor\Configuration\Configuration $language
* ?Twig\Environment $twig = null

#### Return type

### function getTwig()
Gets the Twig Environment of the server.

#### Return type

Twig\Environment### function getRequest()
Gets the served request.

#### Return type

?Thor\Http\Request\ServerRequestInterface### function handle()


#### Parameters

* Thor\Http\Request\ServerRequestInterface $request

#### Return type

Thor\Http\Response\ResponseInterface### function getRouter()
Gets the router of this server.

#### Return type

Thor\Http\Routing\Router### function getRequester()
Gets a new PdoRequester corresponding the handler $name in this server's PdoCollection.

If no PdoHandler is found, returns `null`.

#### Parameters

* string $name = "default"

#### Return type

?Thor\Database\PdoExtension\PdoRequester### function getHandler()
Gets the handler from $name in this server's PdoCollection.

If no PdoHandler is found, returns `null`.

#### Parameters

* string $name = "default"

#### Return type

?Thor\Database\PdoExtension\PdoHandler### function getPdos()
Gets the PdoCollection.

#### Return type

Thor\Database\PdoExtension\PdoCollection### function setSecurity()
Sets the security context of the server.

#### Parameters

* ?Thor\Security\SecurityInterface $security

#### Return type

void### function getSecurity()
Returns the security context of the server.

#### Return type

?Thor\Security\SecurityInterface### function getLanguage()
Gets the dictionary of the server.

#### Return type

array### function redirect()
Returns a redirect Response depending on the routeName.

#### Parameters

* string $routeName
* array $params = []
* array $query = []
* Thor\Http\Response\HttpStatus $status = (not string)

#### Return type

Thor\Http\Response\ResponseInterface### function redirectTo()
Returns a redirect Response to the specified Uri.

#### Parameters

* Thor\Http\UriInterface $uri
* Thor\Http\Response\HttpStatus $status = (not string)

#### Return type

Thor\Http\Response\ResponseInterface### function generateUrl()
Generates an Uri from the routeName.

#### Parameters

* string $routeName
* array $params = []
* array $query = []

#### Return type

Thor\Http\UriInterface
## Protected methods

### function route()


#### Parameters

* Thor\Http\Request\ServerRequestInterface $request

#### Return type

Thor\Http\Routing\Route|false|null
## Public properties

### twig:?Twig\Environment

