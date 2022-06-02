# ControllerHandler `class`

> **FQN** : `Thor\Http\Server\ControllerHandler`  
> **Implements** : [RequestHandlerInterface](Thor_Http_Server_RequestHandlerInterface)  

  Handles a request by instantiating a controller and sending its response.

## Summary

### Public methods

* [__construct](#__construct)()
* [handle](#handle)() :  Instantiate the controller class from the Route given in the constructor a...

## Details

### Public methods

#### `__construct()`
##### Parameters

* [HttpServer](Thor_Http_Server_HttpServer) `$server`
* [Route](Thor_Http_Routing_Route) `$route`

<hr>

#### `handle()`
  Instantiate the controller class from the Route given in the constructor and returns its response.

##### Parameters

* [ServerRequestInterface](Thor_Http_Request_ServerRequestInterface) `$request`

##### Return type : [ResponseInterface](Thor_Http_Response_ResponseInterface)

<hr>


