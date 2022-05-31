# RouterFactory `final class`

**Namesepace** : `Thor\Framework\Factories\RouterFactory`

The router from configuration.

## Static methods

### function createRouterFromConfiguration : Thor\Http\Routing\Router


#### Parameters

* Thor\Framework\Configurations\RoutesConfiguration $routes

### function createRouterFromRoutes : Thor\Http\Routing\Router


#### Parameters

* array $routes

### function createRoutesFromConfiguration : array


#### Parameters

* Thor\Framework\Configurations\RoutesConfiguration $routes

### function createRoute : array


#### Parameters

* string $routeName
* string $className
* ?string $methodName = null
* ?string $path = null
* ?string $method = null
* ?array $parameters = null
* ?Thor\Security\Authorization\Authorization $authorization = null

### function loadRouteAttr : array


#### Parameters

* array $routesObj
* array $pathsList


## Public methods

### function createRouterFromConfiguration : Thor\Http\Routing\Router


#### Parameters

* Thor\Framework\Configurations\RoutesConfiguration $routes

### function createRouterFromRoutes : Thor\Http\Routing\Router


#### Parameters

* array $routes

### function createRoutesFromConfiguration : array


#### Parameters

* Thor\Framework\Configurations\RoutesConfiguration $routes

### function createRoute : array


#### Parameters

* string $routeName
* string $className
* ?string $methodName = null
* ?string $path = null
* ?string $method = null
* ?array $parameters = null
* ?Thor\Security\Authorization\Authorization $authorization = null


