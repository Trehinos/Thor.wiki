# HttpServer `class`

**Namesepace** : `Thor\Http\Server\HttpServer`

Handles a ServerRequestInterface and send a ResponseInterface.

## Public methods

* [__construct](#__construct)() : 

* [getRequest](#getRequest)() : Gets the served request.

* [handle](#handle)() : 

* [getRouter](#getRouter)() : Gets the router of this server.

* [getRequester](#getRequester)() : Gets a new PdoRequester corresponding the handler $name in this server's PdoCollection.  
  If no PdoHandler is found, returns `null`.

* [getHandler](#getHandler)() : Gets the handler from $name in this server's PdoCollection.  
  If no PdoHandler is found, returns `null`.

* [getPdos](#getPdos)() : Gets the PdoCollection.

* [setSecurity](#setSecurity)() : Sets the security context of the server.

* [getSecurity](#getSecurity)() : Returns the security context of the server.

* [getLanguage](#getLanguage)() : Gets the dictionary of the server.

* [redirect](#redirect)() : Returns a redirect Response depending on the routeName.

* [redirectTo](#redirectTo)() : Returns a redirect Response to the specified Uri.

* [generateUrl](#generateUrl)() : Generates an Uri from the routeName.


## Protected methods

* [route](#route)() : Uses the router to return the Route corresponding the $request Request.  
  Returns `false` if the HttpMethod is invalid.
The route will be retrievable from outside context with `$server->getRouter()->errorRoute`.  
  Returns `null` if no Route was found for this request.
In this case, `$server->getRouter()->errorRoute` stays null.


## Public methods

### `__construct()`


#### Parameters

* `Thor\Http\Routing\Router $router`
* `?Thor\Security\SecurityInterface $security`
* `Thor\Database\PdoExtension\PdoCollection $pdoCollection`
* `Thor\Configuration\Configuration $language`

#### Return type : ``

### `getRequest()`
Gets the served request.

#### Return type : `?Thor\Http\Request\ServerRequestInterface`

### `handle()`


#### Parameters

* `Thor\Http\Request\ServerRequestInterface $request`

#### Return type : `Thor\Http\Response\ResponseInterface`

### `getRouter()`
Gets the router of this server.

#### Return type : `Thor\Http\Routing\Router`

### `getRequester()`
Gets a new PdoRequester corresponding the handler $name in this server's PdoCollection.  
  If no PdoHandler is found, returns `null`.

#### Parameters

* `string $name = "default"`

#### Return type : `?Thor\Database\PdoExtension\PdoRequester`

### `getHandler()`
Gets the handler from $name in this server's PdoCollection.  
  If no PdoHandler is found, returns `null`.

#### Parameters

* `string $name = "default"`

#### Return type : `?Thor\Database\PdoExtension\PdoHandler`

### `getPdos()`
Gets the PdoCollection.

#### Return type : `Thor\Database\PdoExtension\PdoCollection`

### `setSecurity()`
Sets the security context of the server.

#### Parameters

* `?Thor\Security\SecurityInterface $security`

#### Return type : `void`

### `getSecurity()`
Returns the security context of the server.

#### Return type : `?Thor\Security\SecurityInterface`

### `getLanguage()`
Gets the dictionary of the server.

#### Return type : `array`

### `redirect()`
Returns a redirect Response depending on the routeName.

#### Parameters

* `string $routeName`
* `array $params = []`
* `array $query = []`
* `Thor\Http\Response\HttpStatus $status = (...)`

#### Return type : `Thor\Http\Response\ResponseInterface`

### `redirectTo()`
Returns a redirect Response to the specified Uri.

#### Parameters

* `Thor\Http\UriInterface $uri`
* `Thor\Http\Response\HttpStatus $status = (...)`

#### Return type : `Thor\Http\Response\ResponseInterface`

### `generateUrl()`
Generates an Uri from the routeName.

#### Parameters

* `string $routeName`
* `array $params = []`
* `array $query = []`

#### Return type : `Thor\Http\UriInterface`


## Protected methods

### `route()`
Uses the router to return the Route corresponding the $request Request.  
  Returns `false` if the HttpMethod is invalid.
The route will be retrievable from outside context with `$server->getRouter()->errorRoute`.  
  Returns `null` if no Route was found for this request.
In this case, `$server->getRouter()->errorRoute` stays null.

#### Parameters

* `Thor\Http\Request\ServerRequestInterface $request`

#### Return type : `Thor\Http\Routing\Route|false|null`


