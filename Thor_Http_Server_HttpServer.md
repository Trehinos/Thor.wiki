# HttpServer `class`

> **FQN** : `Thor\Http\Server\HttpServer`  
> **Implements** : [RequestHandlerInterface](Thor_Http_Server_RequestHandlerInterface)  

  Handles a ServerRequestInterface and send a ResponseInterface.

## Summary

### Public methods

* [__construct](#__construct)()
* [getRequest](#getRequest)() :  Gets the served request...
* [handle](#handle)() :  Handles a request and produces a response...
* [getRouter](#getRouter)() :  Gets the router of this server...
* [getRequester](#getRequester)() :  Gets a new PdoRequester corresponding the handler $name in this server's P...
* [getHandler](#getHandler)() :  Gets the handler from $name in this server's PdoCollection...
* [getPdos](#getPdos)() :  Gets the PdoCollection...
* [setSecurity](#setSecurity)() :  Sets the security context of the server...
* [getSecurity](#getSecurity)() :  Returns the security context of the server...
* [getLanguage](#getLanguage)() :  Gets the dictionary of the server...
* [redirect](#redirect)() :  Returns a redirect Response depending on the routeName...
* [redirectTo](#redirectTo)() :  Returns a redirect Response to the specified Uri...
* [generateUrl](#generateUrl)() :  Generates an Uri from the routeName...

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

<hr>

#### `getRequest()`
  Gets the served request.

##### Return type : [ServerRequestInterface](Thor_Http_Request_ServerRequestInterface)

<hr>

#### `handle()`
  Handles a request and produces a response.  
 May call other collaborating code to generate the response.

##### Parameters

* [ServerRequestInterface](Thor_Http_Request_ServerRequestInterface) `$request`

##### Return type : [ResponseInterface](Thor_Http_Response_ResponseInterface)

<hr>

#### `getRouter()`
  Gets the router of this server.

##### Return type : [Router](Thor_Http_Routing_Router)

<hr>

#### `getRequester()`
  Gets a new PdoRequester corresponding the handler $name in this server's PdoCollection.  
 If no PdoHandler is found, returns `null`.

##### Parameters

* `string` `$name = "default"`

##### Return type : [PdoRequester](Thor_Database_PdoExtension_PdoRequester)

<hr>

#### `getHandler()`
  Gets the handler from $name in this server's PdoCollection.  
 If no PdoHandler is found, returns `null`.

##### Parameters

* `string` `$name = "default"`

##### Return type : [PdoHandler](Thor_Database_PdoExtension_PdoHandler)

<hr>

#### `getPdos()`
  Gets the PdoCollection.

##### Return type : [PdoCollection](Thor_Database_PdoExtension_PdoCollection)

<hr>

#### `setSecurity()`
  Sets the security context of the server.

##### Parameters

* [SecurityInterface](Thor_Security_SecurityInterface) `$security`

<hr>

#### `getSecurity()`
  Returns the security context of the server.

##### Return type : [SecurityInterface](Thor_Security_SecurityInterface)

<hr>

#### `getLanguage()`
  Gets the dictionary of the server.

##### Return type : `array`

<hr>

#### `redirect()`
  Returns a redirect Response depending on the routeName.

##### Parameters

* `string` `$routeName`
* `array` `$params = []`
* `array` `$query = []`
* [HttpStatus](Thor_Http_Response_HttpStatus) `$status = (...)`

##### Return type : [ResponseInterface](Thor_Http_Response_ResponseInterface)

<hr>

#### `redirectTo()`
  Returns a redirect Response to the specified Uri.

##### Parameters

* [UriInterface](Thor_Http_UriInterface) `$uri`
* [HttpStatus](Thor_Http_Response_HttpStatus) `$status = (...)`

##### Return type : [ResponseInterface](Thor_Http_Response_ResponseInterface)

<hr>

#### `generateUrl()`
  Generates an Uri from the routeName.

##### Parameters

* `string` `$routeName`
* `array` `$params = []`
* `array` `$query = []`

##### Return type : [UriInterface](Thor_Http_UriInterface)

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


