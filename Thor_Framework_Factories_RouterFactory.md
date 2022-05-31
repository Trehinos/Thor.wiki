# RouterFactory `final class`

**Namesepace** : `Thor\Framework\Factories\RouterFactory`

The router from configuration.

## Static methods

### function createRouterFromConfiguration()


#### Parameters

* Thor\Framework\Configurations\RoutesConfiguration $routes

#### Return type

Thor\Http\Routing\Router### function createRouterFromRoutes()


#### Parameters

* array $routes

#### Return type

Thor\Http\Routing\Router### function createRoutesFromConfiguration()


#### Parameters

* Thor\Framework\Configurations\RoutesConfiguration $routes

#### Return type

array### function createRoute()


#### Parameters

* string $routeName
* string $className
* ?string $methodName = null
* ?string $path = null
* ?string $method = null
* ?array $parameters = null
* ?Thor\Security\Authorization\Authorization $authorization = null

#### Return type

array### function loadRouteAttr()


#### Parameters

* array $routesObj
* array $pathsList

#### Return type

array
## Public methods

### function createRouterFromConfiguration()


#### Parameters

* Thor\Framework\Configurations\RoutesConfiguration $routes

#### Return type

Thor\Http\Routing\Router### function createRouterFromRoutes()


#### Parameters

* array $routes

#### Return type

Thor\Http\Routing\Router### function createRoutesFromConfiguration()


#### Parameters

* Thor\Framework\Configurations\RoutesConfiguration $routes

#### Return type

array### function createRoute()


#### Parameters

* string $routeName
* string $className
* ?string $methodName = null
* ?string $path = null
* ?string $method = null
* ?array $parameters = null
* ?Thor\Security\Authorization\Authorization $authorization = null

#### Return type

array
