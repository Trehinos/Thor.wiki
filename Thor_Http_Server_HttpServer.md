# HttpServer `class`

> **Implements** : [RequestHandlerInterface](Thor_Http_Server_RequestHandlerInterface)  
> **Namespace** : `Thor\Http\Server\HttpServer`

Handles a ServerRequestInterface and send a ResponseInterface.

## Public methods

* [__construct](#__construct)()
* [getRequest](#getRequest)() : Gets the served request...
* [handle](#handle)() : Handles a request and produces a response...
* [getRouter](#getRouter)() : Gets the router of this server...
* [getRequester](#getRequester)() : Gets a new PdoRequester corresponding the handler $name in this server's Pd...
* [getHandler](#getHandler)() : Gets the handler from $name in this server's PdoCollection...
* [getPdos](#getPdos)() : Gets the PdoCollection...
* [setSecurity](#setSecurity)() : Sets the security context of the server...
* [getSecurity](#getSecurity)() : Returns the security context of the server...
* [getLanguage](#getLanguage)() : Gets the dictionary of the server...
* [redirect](#redirect)() : Returns a redirect Response depending on the routeName...
* [redirectTo](#redirectTo)() : Returns a redirect Response to the specified Uri...
* [generateUrl](#generateUrl)() : Generates an Uri from the routeName...

## Protected methods

* [route](#route)() : Uses the router to return the Route corresponding the $request Request...

## Public methods

### `__construct()`
#### Parameters

* Thor\Http\Routing\Router `$router`
* ?Thor\Security\SecurityInterface `$security`
* Thor\Database\PdoExtension\PdoCollection `$pdoCollection`
* Thor\Configuration\Configuration `$language`

<hr>

### `getRequest()`
Gets the served request.

#### Return type : `?Thor\Http\Request\ServerRequestInterface`

<hr>

### `handle()`
Handles a request and produces a response.

May call other collaborating code to generate the response.

#### Parameters

* Thor\Http\Request\ServerRequestInterface `$request`

#### Return type : `Thor\Http\Response\ResponseInterface`

<hr>

### `getRouter()`
Gets the router of this server.

#### Return type : `Thor\Http\Routing\Router`

<hr>

### `getRequester()`
Gets a new PdoRequester corresponding the handler $name in this server's PdoCollection.

If no PdoHandler is found, returns `null`.

#### Parameters

* string `$name = "default"`

#### Return type : `?Thor\Database\PdoExtension\PdoRequester`

<hr>

### `getHandler()`
Gets the handler from $name in this server's PdoCollection.

If no PdoHandler is found, returns `null`.

#### Parameters

* string `$name = "default"`

#### Return type : `?Thor\Database\PdoExtension\PdoHandler`

<hr>

### `getPdos()`
Gets the PdoCollection.

#### Return type : `Thor\Database\PdoExtension\PdoCollection`

<hr>

### `setSecurity()`
Sets the security context of the server.

#### Parameters

* ?Thor\Security\SecurityInterface `$security`

<hr>

### `getSecurity()`
Returns the security context of the server.

#### Return type : `?Thor\Security\SecurityInterface`

<hr>

### `getLanguage()`
Gets the dictionary of the server.

#### Return type : `array`

<hr>

### `redirect()`
Returns a redirect Response depending on the routeName.

#### Parameters

* string `$routeName`
* array `$params = []`
* array `$query = []`
* Thor\Http\Response\HttpStatus `$status = (...)`

#### Return type : `Thor\Http\Response\ResponseInterface`

<hr>

### `redirectTo()`
Returns a redirect Response to the specified Uri.

#### Parameters

* Thor\Http\UriInterface `$uri`
* Thor\Http\Response\HttpStatus `$status = (...)`

#### Return type : `Thor\Http\Response\ResponseInterface`

<hr>

### `generateUrl()`
Generates an Uri from the routeName.

#### Parameters

* string `$routeName`
* array `$params = []`
* array `$query = []`

#### Return type : `Thor\Http\UriInterface`

<hr>


## Protected methods

### `route()`
Uses the router to return the Route corresponding the $request Request.

Returns `false` if the HttpMethod is invalid.
The route will be retrievable from outside context with `$server->getRouter()->errorRoute`.

Returns `null` if no Route was found for this request.
In this case, `$server->getRouter()->errorRoute` stays null.

#### Parameters

* Thor\Http\Request\ServerRequestInterface `$request`

#### Return type : `Thor\Http\Routing\Route|false|null`

<hr>


