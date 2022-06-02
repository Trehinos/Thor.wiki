# WebServer `class`

> **FQN** : `Thor\Web\WebServer`  
> **Extends** : [HttpServer](Thor_Http_Server_HttpServer)  
> **Implements** : [RequestHandlerInterface](Thor_Http_Server_RequestHandlerInterface)  

  Handles a ServerRequestInterface and send a ResponseInterface.  
 In comparison with an HttpServer, this server handles a Twig Environment.

## Summary

### Public properties

* $twig `:?Twig\Environment`

### Public methods

* [__construct](#__construct)()
* [getTwig](#getTwig)() :  Gets the Twig Environment of the server...

### Protected methods

* [route](#route)() :  Uses the router to return the Route corresponding the $request Request...

## Details

### Public methods

#### `__construct()`
##### Parameters

* [Router](Thor_Http_Routing_Router) `$router`
* [SecurityInterface](Thor_Security_SecurityInterface) `$security`
* [PdoCollection](Thor_Database_PdoExtension_PdoCollection) `$pdoCollection`
* [Configuration](Thor_Configuration_Configuration) `$language`
* [Environment](Twig_Environment) `$twig = null`

##### Attributes

* `#[Pure()]`
<hr>

#### `getTwig()`
  Gets the Twig Environment of the server.

##### Return type : [Environment](Twig_Environment)

<hr>


### Protected methods

#### `route()`
  Uses the router to return the Route corresponding the $request Request.  
 Returns `false` if the HttpMethod is invalid.  The route will be retrievable from outside context with `$server->getRouter()->errorRoute`.  
 Returns `null` if no Route was found for this request.  In this case, `$server->getRouter()->errorRoute` stays null.

##### Parameters

* [ServerRequestInterface](Thor_Http_Request_ServerRequestInterface) `$request`

##### Return type : [Route](Thor_Http_Routing_Route)|`false`|`null`

<hr>


