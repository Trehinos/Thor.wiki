# Router `final class`

**Namesepace** : `Thor\Http\Routing\Router`

Describes a router.

This class hold an array of routes which can match a Request.

## Public methods

### function __construct : 


#### Parameters

* array $routes

### function getUrl : Thor\Http\UriInterface


#### Parameters

* string $routeName
* array $params = []
* array $queryArguments = []

### function getRoute : ?Thor\Http\Routing\Route
Gets a route from its name.

#### Parameters

* string $name

### function match : Thor\Http\Routing\Route|false|null
Returns the route corresponding the specified RequestInterface.

Returns `false` if the HttpMethod is invalid.
The route will be retrievable from outside context with `$router->errorRoute`.

Returns `null` if no Route was found for this request.
In this case, `$router->errorRoute` stays null.

#### Parameters

* Thor\Http\Request\RequestInterface $request
* string $prefix = ""

### function getMatchedRouteName : ?string
To be called after `$router->matches(...)`.

Returns the matched route name or null if none matched.

### function getErrorRoute : ?Thor\Http\Routing\Route
Returns the route which matches the request if the HttpMethod is invalid. Null otherwise.

### function getRoutes : array
Gets all the routes of this Router.


