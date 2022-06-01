# ControllerHandler `class`

> **Implements** : [RequestHandlerInterface](Thor_Http_Server_RequestHandlerInterface)  
> **Namespace** : `Thor\Http\Server\ControllerHandler`

Handles a request by instantiating a controller and sending its response.

## Public methods

* [__construct](#__construct)()
* [handle](#handle)() : Instantiate the controller class from the Route given in the constructor an...

## Public methods

### `__construct()`
#### Parameters

* `Thor\Http\Server\HttpServer $server`
* `Thor\Http\Routing\Route $route`

<hr>

### `handle()`
Instantiate the controller class from the Route given in the constructor and returns its response.

#### Parameters

* `Thor\Http\Request\ServerRequestInterface $request`

#### Return type : `Thor\Http\Response\ResponseInterface`

<hr>


