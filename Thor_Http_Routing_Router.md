# Router `final class`

> **FQN** : `Thor\Http\Routing\Router`  

  Describes a router.  
 This class hold an array of routes which can match a Request.

## Summary

### Public methods

* [__construct](#__construct)()
* [getUrl](#getUrl)()
* [getRoute](#getRoute)() :  Gets a route from its name...
* [match](#match)() :  Returns the route corresponding the specified RequestInterface...
* [getMatchedRouteName](#getMatchedRouteName)() :  To be called after `$router->matches(...
* [getErrorRoute](#getErrorRoute)() :  Returns the route which matches the request if the HttpMethod is invalid...
* [getRoutes](#getRoutes)() :  Gets all the routes of this Router...

## Details

### Public methods

#### `__construct()`
##### Parameters

* `array` `$routes`

<hr>

#### `getUrl()`
##### Parameters

* `string` `$routeName`
* `array` `$params = []`
* `array` `$queryArguments = []`

##### Return type : [UriInterface](Thor_Http_UriInterface)

<hr>

#### `getRoute()`
  Gets a route from its name.

##### Parameters

* `string` `$name`

##### Return type : [Route](Thor_Http_Routing_Route)

<hr>

#### `match()`
  Returns the route corresponding the specified RequestInterface.  
 Returns `false` if the HttpMethod is invalid.  The route will be retrievable from outside context with `$router->errorRoute`.  
 Returns `null` if no Route was found for this request.  In this case, `$router->errorRoute` stays null.

##### Parameters

* [RequestInterface](Thor_Http_Request_RequestInterface) `$request`
* `string` `$prefix = ""`

##### Return type : [Route](Thor_Http_Routing_Route)|`false`|`null`

<hr>

#### `getMatchedRouteName()`
  To be called after `$router->matches(...)`.  
 Returns the matched route name or null if none matched.

##### Return type : `?string`

<hr>

#### `getErrorRoute()`
  Returns the route which matches the request if the HttpMethod is invalid. Null otherwise.

##### Return type : [Route](Thor_Http_Routing_Route)

<hr>

#### `getRoutes()`
  Gets all the routes of this Router.

##### Return type : `array`

<hr>


