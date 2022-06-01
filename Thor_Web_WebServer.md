# WebServer `class`

> **Extends** : [HttpServer](Thor_Http_Server_HttpServer)  
> **Implements** : [RequestHandlerInterface](Thor_Http_Server_RequestHandlerInterface)  
> **Namespace** : `Thor\Web\WebServer`

Handles a ServerRequestInterface and send a ResponseInterface.

In comparison with an HttpServer, this server handles a Twig Environment.

## Public properties

* $twig `:?Twig\Environment`

## Public methods

* [__construct](#__construct)()
* [getTwig](#getTwig)() : Gets the Twig Environment of the server...

## Protected methods

* [route](#route)() : Uses the router to return the Route corresponding the $request Request...

## Public methods

### `__construct()`
#### Parameters

* Thor\Http\Routing\Router `$router`
* ?Thor\Security\SecurityInterface `$security`
* Thor\Database\PdoExtension\PdoCollection `$pdoCollection`
* Thor\Configuration\Configuration `$language`
* ?Twig\Environment `$twig = null`

#### Attributes

* `#[Pure()]`
<hr>

### `getTwig()`
Gets the Twig Environment of the server.

#### Return type : `Twig\Environment`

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


