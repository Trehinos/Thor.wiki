# ControllerHandler `class`

**Namespace** : `Thor\Http\Server\ControllerHandler`

Handles a request by instantiating a controller an
## Public methods

* [__construct](#__construct)()
* [handle](#handle)() : Instantiate the controller class from the Route gi

## Public methods

### `__construct()`
#### Parameters

* `Thor\Http\Server\HttpServer $server`
* `Thor\Http\Routing\Route $route`

### `handle()`
Instantiate the controller class from the Route given in the constructor and returns its response.

#### Parameters

* `Thor\Http\Request\ServerRequestInterface $request`

#### Return type : `Thor\Http\Response\ResponseInterface`


