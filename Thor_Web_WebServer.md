# WebServer `class`

> **Extends** : [HttpServer](Thor\Http\Server\HttpServer)  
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

* [route](#route)()

## Public methods

### `__construct()`
#### Parameters

* `Thor\Http\Routing\Router $router`
* `?Thor\Security\SecurityInterface $security`
* `Thor\Database\PdoExtension\PdoCollection $pdoCollection`
* `Thor\Configuration\Configuration $language`
* `?Twig\Environment $twig = null`

#### Attributes

* `#[Pure()]`
<hr>

### `getTwig()`
Gets the Twig Environment of the server.

#### Return type : `Twig\Environment`

<hr>


## Protected methods

### `route()`
#### Parameters

* `Thor\Http\Request\ServerRequestInterface $request`

#### Return type : `Thor\Http\Routing\Route|false|null`

<hr>


