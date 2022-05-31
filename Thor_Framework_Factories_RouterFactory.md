# RouterFactory `final class`

**Namespace** : `Thor\Framework\Factories\RouterFactory`

The router from configuration...
## Static methods

* [createRouterFromConfiguration](#createRouterFromConfiguration)()
* [createRouterFromRoutes](#createRouterFromRoutes)()
* [createRoutesFromConfiguration](#createRoutesFromConfiguration)()
* [createRoute](#createRoute)()
* [loadRouteAttr](#loadRouteAttr)()

## Public methods

* [createRouterFromConfiguration](#createRouterFromConfiguration)()
* [createRouterFromRoutes](#createRouterFromRoutes)()
* [createRoutesFromConfiguration](#createRoutesFromConfiguration)()
* [createRoute](#createRoute)()

## Static methods

### `createRouterFromConfiguration()`
#### Parameters

* `Thor\Framework\Configurations\RoutesConfiguration $routes`

#### Return type : `Thor\Http\Routing\Router`

<hr>

### `createRouterFromRoutes()`
#### Parameters

* `array $routes`

#### Return type : `Thor\Http\Routing\Router`

<hr>

### `createRoutesFromConfiguration()`
#### Parameters

* `Thor\Framework\Configurations\RoutesConfiguration $routes`

#### Return type : `array`

<hr>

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

<hr>

### `loadRouteAttr()`
#### Parameters

* `array $routesObj`
* `array $pathsList`

#### Return type : `array`

<hr>


## Public methods

### `createRouterFromConfiguration()`
#### Parameters

* `Thor\Framework\Configurations\RoutesConfiguration $routes`

#### Return type : `Thor\Http\Routing\Router`

<hr>

### `createRouterFromRoutes()`
#### Parameters

* `array $routes`

#### Return type : `Thor\Http\Routing\Router`

<hr>

### `createRoutesFromConfiguration()`
#### Parameters

* `Thor\Framework\Configurations\RoutesConfiguration $routes`

#### Return type : `array`

<hr>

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

<hr>


