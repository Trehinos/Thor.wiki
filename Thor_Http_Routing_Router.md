# Router `final class`

**Namesepace** : `Thor\Http\Routing\Router`

Describes a router.    
    
This class hold an array of routes which can match a Request.

## Public methods

* [__construct](#__construct)() : 

* [getUrl](#getUrl)() : 

* [getRoute](#getRoute)() : Gets a route from its name.

* [match](#match)() : Returns the route corresponding the specified RequestInterface.    
    
Returns `false` if the HttpMethod is invalid.    
The route will be retrievable from outside context with `$router->errorRoute`.    
    
Returns `null` if no Route was found for this request.    
In this case, `$router->errorRoute` stays null.

* [getMatchedRouteName](#getMatchedRouteName)() : To be called after `$router->matches(...)`.    
    
Returns the matched route name or null if none matched.

* [getErrorRoute](#getErrorRoute)() : Returns the route which matches the request if the HttpMethod is invalid. Null otherwise.

* [getRoutes](#getRoutes)() : Gets all the routes of this Router.


## Public methods

### __construct()


#### Parameters

* array $routes

#### Return type



### getUrl()


#### Parameters

* string $routeName
* array $params = []
* array $queryArguments = []

#### Return type

Thor\Http\UriInterface

### getRoute()
Gets a route from its name.

#### Parameters

* string $name

#### Return type

?Thor\Http\Routing\Route

### match()
Returns the route corresponding the specified RequestInterface.    
    
Returns `false` if the HttpMethod is invalid.    
The route will be retrievable from outside context with `$router->errorRoute`.    
    
Returns `null` if no Route was found for this request.    
In this case, `$router->errorRoute` stays null.

#### Parameters

* Thor\Http\Request\RequestInterface $request
* string $prefix = ""

#### Return type

Thor\Http\Routing\Route|false|null

### getMatchedRouteName()
To be called after `$router->matches(...)`.    
    
Returns the matched route name or null if none matched.

#### Return type

?string

### getErrorRoute()
Returns the route which matches the request if the HttpMethod is invalid. Null otherwise.

#### Return type

?Thor\Http\Routing\Route

### getRoutes()
Gets all the routes of this Router.

#### Return type

array


