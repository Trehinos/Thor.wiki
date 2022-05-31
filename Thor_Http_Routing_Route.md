# Route `final class`

**Namesepace** : `Thor\Http\Routing\Route`

Describes a route.

This class is intended to recognize a request target and let the RequestHandler known it matches it.

## Public methods

### function __construct : 


#### Parameters

* ?string $routeName = null
* ?string $path = null
* Thor\Http\Request\HttpMethod|array $method = (not string)
* array $parameters = []
* ?string $controllerClass = null
* ?string $controllerMethod = null
* ?Thor\Security\Authorization\Authorization $authorization = null

### function getRouteName : ?string
The name of this route.

### function setControllerClass : void
Sets the class to instantiate when this route matches the request.

#### Parameters

* ?string $controllerClass

### function setControllerMethod : void
Sets the method to execute when this route matches the request.

#### Parameters

* ?string $controllerMethod

### function matches : bool
Returns true if this route matches the specified path.

#### Parameters

* string $pathInfo

### function url : string
Gets a URL corresponding this route with provided parameters.

#### Parameters

* array $parameters

### function getPath : ?string
Gets this route's path.

### function getMethod : Thor\Http\Request\HttpMethod|array
Gets the HttpMethod(s) which matches this route.

### function getAllowedMethods : array
Gets the allowed methods names.

### function getParameters : array
Gets the route parameters.

### function getFilledParams : array
Gets the route parameters with their values from the matched Request.

### function getControllerClass : ?string
Gets the class to instantiate when this route matches the request.

### function getControllerMethod : ?string
Gets the method to execute when this route matches the request.


## Public properties

### authorization:?Thor\Security\Authorization\Authorization

