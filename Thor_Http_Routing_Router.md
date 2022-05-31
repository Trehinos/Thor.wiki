# Router `final class`

**Namesepace** : `Thor\Http\Routing\Router`

Describes a router.

This class hold an array of routes which can match a Request.

## Public methods

### function __construct()


#### Parameters

* array $routes

#### Return type

### function getUrl()


#### Parameters

* string $routeName
* array $params = []
* array $queryArguments = []

#### Return type

Thor\Http\UriInterface### function getRoute()
Gets a route from its name.

#### Parameters

* string $name

#### Return type

?Thor\Http\Routing\Route### function match()
Returns the route corresponding the specified RequestInterface.

Returns `false` if the HttpMethod is invalid.
The route will be retrievable from outside context with `$router->errorRoute`.

Returns `null` if no Route was found for this request.
In this case, `$router->errorRoute` stays null.

#### Parameters

* Thor\Http\Request\RequestInterface $request
* string $prefix = ""

#### Return type

Thor\Http\Routing\Route|false|null### function getMatchedRouteName()
To be called after `$router->matches(...)`.

Returns the matched route name or null if none matched.

#### Return type

?string### function getErrorRoute()
Returns the route which matches the request if the HttpMethod is invalid. Null otherwise.

#### Return type

?Thor\Http\Routing\Route### function getRoutes()
Gets all the routes of this Router.

#### Return type

array
