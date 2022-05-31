# ControllerHandler `class`

**Namesepace** : `Thor\Http\Server\ControllerHandler`

Handles a request by instantiating a controller and sending its response.

## Public methods

### function __construct()


#### Parameters

* Thor\Http\Server\HttpServer $server
* Thor\Http\Routing\Route $route

#### Return type

### function handle()
Instantiate the controller class from the Route given in the constructor and returns its response.

#### Parameters

* Thor\Http\Request\ServerRequestInterface $request

#### Return type

Thor\Http\Response\ResponseInterface
