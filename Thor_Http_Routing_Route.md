# Route `final class`

**Namesepace** : `Thor\Http\Routing\Route`

Describes a route.  
  This class is intended to recognize a request target and let the RequestHandler known it matches it.

## Public methods

* [__construct](#__construct)() : 

* [getRouteName](#getRouteName)() : The name of this route.

* [setControllerClass](#setControllerClass)() : Sets the class to instantiate when this route matches the request.

* [setControllerMethod](#setControllerMethod)() : Sets the method to execute when this route matches the request.

* [matches](#matches)() : Returns true if this route matches the specified path.

* [url](#url)() : Gets a URL corresponding this route with provided parameters.

* [getPath](#getPath)() : Gets this route's path.

* [getMethod](#getMethod)() : Gets the HttpMethod(s) which matches this route.

* [getAllowedMethods](#getAllowedMethods)() : Gets the allowed methods names.

* [getParameters](#getParameters)() : Gets the route parameters.

* [getFilledParams](#getFilledParams)() : Gets the route parameters with their values from the matched Request.

* [getControllerClass](#getControllerClass)() : Gets the class to instantiate when this route matches the request.

* [getControllerMethod](#getControllerMethod)() : Gets the method to execute when this route matches the request.


## Public methods

### `__construct()`


#### Parameters

* `?string $routeName = null`
* `?string $path = null`
* `Thor\Http\Request\HttpMethod|array $method = (...)`
* `array $parameters = []`
* `?string $controllerClass = null`
* `?string $controllerMethod = null`
* `?Thor\Security\Authorization\Authorization $authorization = null`

#### Return type : ``

### `getRouteName()`
The name of this route.

#### Return type : `?string`

### `setControllerClass()`
Sets the class to instantiate when this route matches the request.

#### Parameters

* `?string $controllerClass`

#### Return type : `void`

### `setControllerMethod()`
Sets the method to execute when this route matches the request.

#### Parameters

* `?string $controllerMethod`

#### Return type : `void`

### `matches()`
Returns true if this route matches the specified path.

#### Parameters

* `string $pathInfo`

#### Return type : `bool`

### `url()`
Gets a URL corresponding this route with provided parameters.

#### Parameters

* `array $parameters`

#### Return type : `string`

### `getPath()`
Gets this route's path.

#### Return type : `?string`

### `getMethod()`
Gets the HttpMethod(s) which matches this route.

#### Return type : `Thor\Http\Request\HttpMethod|array`

### `getAllowedMethods()`
Gets the allowed methods names.

#### Return type : `array`

### `getParameters()`
Gets the route parameters.

#### Return type : `array`

### `getFilledParams()`
Gets the route parameters with their values from the matched Request.

#### Return type : `array`

### `getControllerClass()`
Gets the class to instantiate when this route matches the request.

#### Return type : `?string`

### `getControllerMethod()`
Gets the method to execute when this route matches the request.

#### Return type : `?string`


## Public properties

### `authorization:?Thor\Security\Authorization\Authorization`

