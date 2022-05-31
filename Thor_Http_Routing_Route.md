# Route `final class`

**Namesepace** : `Thor\Http\Routing\Route`

Describes a route.

This class is intended to recognize a request target and let the RequestHandler known it matches it.

## Public methods

### function __construct()


#### Parameters

* ?string $routeName = null
* ?string $path = null
* Thor\Http\Request\HttpMethod|array $method = (not string)
* array $parameters = []
* ?string $controllerClass = null
* ?string $controllerMethod = null
* ?Thor\Security\Authorization\Authorization $authorization = null

#### Return type

### function getRouteName()
The name of this route.

#### Return type

?string### function setControllerClass()
Sets the class to instantiate when this route matches the request.

#### Parameters

* ?string $controllerClass

#### Return type

void### function setControllerMethod()
Sets the method to execute when this route matches the request.

#### Parameters

* ?string $controllerMethod

#### Return type

void### function matches()
Returns true if this route matches the specified path.

#### Parameters

* string $pathInfo

#### Return type

bool### function url()
Gets a URL corresponding this route with provided parameters.

#### Parameters

* array $parameters

#### Return type

string### function getPath()
Gets this route's path.

#### Return type

?string### function getMethod()
Gets the HttpMethod(s) which matches this route.

#### Return type

Thor\Http\Request\HttpMethod|array### function getAllowedMethods()
Gets the allowed methods names.

#### Return type

array### function getParameters()
Gets the route parameters.

#### Return type

array### function getFilledParams()
Gets the route parameters with their values from the matched Request.

#### Return type

array### function getControllerClass()
Gets the class to instantiate when this route matches the request.

#### Return type

?string### function getControllerMethod()
Gets the method to execute when this route matches the request.

#### Return type

?string
## Public properties

### authorization:?Thor\Security\Authorization\Authorization

