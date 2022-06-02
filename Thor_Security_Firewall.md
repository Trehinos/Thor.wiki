# Firewall `class`

> **FQN** : `Thor\Security\Firewall`  
> **Implements** : [RequestHandlerInterface](Thor_Http_Server_RequestHandlerInterface)  

  Thor firewall.

## Summary

### Public properties

* $isAuthenticated `:bool`
* $pattern `:string`
* $redirect `:?string`
* $loginRoute `:?string`
* $logoutRoute `:?string`
* $checkRoute `:?string`
* $excludedRoutes `:array`
* $excludedPaths `:array`

### Public methods

* [__construct](#__construct)()
* [redirect](#redirect)() :  True if the Request will cause a redirection...
* [pathIsExcluded](#pathIsExcluded)() :  True if the Request is excluded with its path...
* [routeIsExcluded](#routeIsExcluded)() :  True if the matched route of the router is in this firewall's excluded rou...
* [handle](#handle)() :  Handles a request and produces a response...

## Details

### Public methods

#### `__construct()`
##### Parameters

* [SecurityInterface](Thor_Security_SecurityInterface) `$security`
* [Router](Thor_Http_Routing_Router) `$router`
* `string` `$pattern = "/"`
* `?string` `$redirect = null`
* `?string` `$loginRoute = null`
* `?string` `$logoutRoute = null`
* `?string` `$checkRoute = null`
* `array` `$excludedRoutes = []`
* `array` `$excludedPaths = []`

<hr>

#### `redirect()`
  True if the Request will cause a redirection.

##### Parameters

* [ServerRequestInterface](Thor_Http_Request_ServerRequestInterface) `$request`

##### Return type : `bool`

<hr>

#### `pathIsExcluded()`
  True if the Request is excluded with its path.

##### Parameters

* [ServerRequestInterface](Thor_Http_Request_ServerRequestInterface) `$request`

##### Return type : `bool`

<hr>

#### `routeIsExcluded()`
  True if the matched route of the router is in this firewall's excluded routes.

##### Return type : `bool`

<hr>

#### `handle()`
  Handles a request and produces a response.  
 May call other collaborating code to generate the response.

##### Parameters

* [ServerRequestInterface](Thor_Http_Request_ServerRequestInterface) `$request`

##### Return type : [ResponseInterface](Thor_Http_Response_ResponseInterface)

<hr>


