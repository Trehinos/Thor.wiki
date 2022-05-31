# RouterFactory `final class`

**Namespace** : `Thor\Framework\Factories\RouterFactory`

The router from configuration.

## Static methods

* [createRouterFromConfiguration](#createRouterFromConfiguration)()1
* [createRouterFromRoutes](#createRouterFromRoutes)()1
* [createRoutesFromConfiguration](#createRoutesFromConfiguration)()1
* [createRoute](#createRoute)()1
* [loadRouteAttr](#loadRouteAttr)()1

## Public methods

* [createRouterFromConfiguration](#createRouterFromConfiguration)()1
* [createRouterFromRoutes](#createRouterFromRoutes)()1
* [createRoutesFromConfiguration](#createRoutesFromConfiguration)()1
* [createRoute](#createRoute)()1

## Static methods

### `createRouterFromConfiguration()`
#### Parameters

* `Thor\Framework\Configurations\RoutesConfiguration $routes`

#### Return type : `Thor\Http\Routing\Router`

### `createRouterFromRoutes()`
#### Parameters

* `array $routes`

#### Return type : `Thor\Http\Routing\Router`

### `createRoutesFromConfiguration()`
#### Parameters

* `Thor\Framework\Configurations\RoutesConfiguration $routes`

#### Return type : `array`

### `createRoute()`
#### Parameters

* `string $routeName`
* `string $className`
* `?string $methodName = null`
* `?string $path = null`
* `?string $method = null`
* `?array $parameters = null`
* `?Thor\Security\Authorization\Authorization $authorization = null`

#### Return type : `array`

### `loadRouteAttr()`
#### Parameters

* `array $routesObj`
* `array $pathsList`

#### Return type : `array`


## Public methods

### `createRouterFromConfiguration()`
#### Parameters

* `Thor\Framework\Configurations\RoutesConfiguration $routes`

#### Return type : `Thor\Http\Routing\Router`

### `createRouterFromRoutes()`
#### Parameters

* `array $routes`

#### Return type : `Thor\Http\Routing\Router`

### `createRoutesFromConfiguration()`
#### Parameters

* `Thor\Framework\Configurations\RoutesConfiguration $routes`

#### Return type : `array`

### `createRoute()`
#### Parameters

* `string $routeName`
* `string $className`
* `?string $methodName = null`
* `?string $path = null`
* `?string $method = null`
* `?array $parameters = null`
* `?Thor\Security\Authorization\Authorization $authorization = null`

#### Return type : `array`


