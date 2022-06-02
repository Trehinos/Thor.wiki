# Route `final class`

> **FQN** : `Thor\Http\Routing\Route`  

  Describes a route.  
 This class is intended to recognize a request target and let the RequestHandler known it matches it.

## Attributes

* `#[Attribute(4)]`
## Summary

### Public properties

* $authorization `:?Thor\Security\Authorization\Authorization`

### Public methods

* [__construct](#__construct)()
* [getRouteName](#getRouteName)() :  The name of this route...
* [setControllerClass](#setControllerClass)() :  Sets the class to instantiate when this route matches the request...
* [setControllerMethod](#setControllerMethod)() :  Sets the method to execute when this route matches the request...
* [matches](#matches)() :  Returns true if this route matches the specified path...
* [url](#url)() :  Gets a URL corresponding this route with provided parameters...
* [getPath](#getPath)() :  Gets this route's path...
* [getMethod](#getMethod)() :  Gets the HttpMethod(s) which matches this route...
* [getAllowedMethods](#getAllowedMethods)() :  Gets the allowed methods names...
* [getParameters](#getParameters)() :  Gets the route parameters...
* [getFilledParams](#getFilledParams)() :  Gets the route parameters with their values from the matched Request...
* [getControllerClass](#getControllerClass)() :  Gets the class to instantiate when this route matches the request...
* [getControllerMethod](#getControllerMethod)() :  Gets the method to execute when this route matches the request...

## Details

### Public methods

#### `__construct()`
##### Parameters

* `?string` `$routeName = null`
* `?string` `$path = null`
* [HttpMethod](Thor_Http_Request_HttpMethod)|`array` `$method = (...)`
* `array` `$parameters = []`
* `?string` `$controllerClass = null`
* `?string` `$controllerMethod = null`
* [Authorization](Thor_Security_Authorization_Authorization) `$authorization = null`

<hr>

#### `getRouteName()`
  The name of this route.

##### Return type : `?string`

<hr>

#### `setControllerClass()`
  Sets the class to instantiate when this route matches the request.

##### Parameters

* `?string` `$controllerClass`

<hr>

#### `setControllerMethod()`
  Sets the method to execute when this route matches the request.

##### Parameters

* `?string` `$controllerMethod`

<hr>

#### `matches()`
  Returns true if this route matches the specified path.

##### Parameters

* `string` `$pathInfo`

##### Return type : `bool`

<hr>

#### `url()`
  Gets a URL corresponding this route with provided parameters.

##### Parameters

* `array` `$parameters`

##### Return type : `string`

<hr>

#### `getPath()`
  Gets this route's path.

##### Return type : `?string`

<hr>

#### `getMethod()`
  Gets the HttpMethod(s) which matches this route.

##### Return type : [HttpMethod](Thor_Http_Request_HttpMethod)|`array`

<hr>

#### `getAllowedMethods()`
  Gets the allowed methods names.

##### Return type : `array`

<hr>

#### `getParameters()`
  Gets the route parameters.

##### Return type : `array`

<hr>

#### `getFilledParams()`
  Gets the route parameters with their values from the matched Request.

##### Return type : `array`

<hr>

#### `getControllerClass()`
  Gets the class to instantiate when this route matches the request.

##### Return type : `?string`

<hr>

#### `getControllerMethod()`
  Gets the method to execute when this route matches the request.

##### Return type : `?string`

<hr>


