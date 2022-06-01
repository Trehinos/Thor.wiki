# RouterFactory `final class`

> **Namespace** : `Thor\Framework\Factories\RouterFactory`

The router from configuration.

## Static methods

* [createRouterFromConfiguration](#createRouterFromConfiguration)()
* [createRouterFromRoutes](#createRouterFromRoutes)()
* [createRoutesFromConfiguration](#createRoutesFromConfiguration)()
* [createRoute](#createRoute)()

## Static methods

### `createRouterFromConfiguration()`
#### Parameters

* [RoutesConfiguration](Thor_Framework_Configurations_RoutesConfiguration) `$routes`

#### Return type : `Thor\Http\Routing\Router`

<hr>

### `createRouterFromRoutes()`
#### Parameters

* array `$routes`

#### Return type : `Thor\Http\Routing\Router`

<hr>

### `createRoutesFromConfiguration()`
#### Parameters

* [RoutesConfiguration](Thor_Framework_Configurations_RoutesConfiguration) `$routes`

#### Return type : `array`

<hr>

### `createRoute()`
#### Parameters

* string `$routeName`
* string `$className`
* ?string `$methodName = null`
* ?string `$path = null`
* ?string `$method = null`
* ?array `$parameters = null`
* [Authorization](?Thor_Security_Authorization_Authorization) `$authorization = null`

#### Return type : `array`

<hr>


