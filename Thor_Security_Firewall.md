# Firewall `class`

**Namesepace** : `Thor\Security\Firewall`

Thor firewall.

## Public methods

* [__construct](#__construct)() : 

* [redirect](#redirect)() : True if the Request will cause a redirection.

* [pathIsExcluded](#pathIsExcluded)() : True if the Request is excluded with its path.

* [routeIsExcluded](#routeIsExcluded)() : True if the matched route of the router is in this firewall's excluded routes.

* [handle](#handle)() : 


## Public methods

### `__construct()`


#### Parameters

* `Thor\Security\SecurityInterface $security`
* `Thor\Http\Routing\Router $router`
* `string $pattern = "/"`
* `?string $redirect = null`
* `?string $loginRoute = null`
* `?string $logoutRoute = null`
* `?string $checkRoute = null`
* `array $excludedRoutes = []`
* `array $excludedPaths = []`

#### Return type : ``

### `redirect()`
True if the Request will cause a redirection.

#### Parameters

* `Thor\Http\Request\ServerRequestInterface $request`

#### Return type : `bool`

### `pathIsExcluded()`
True if the Request is excluded with its path.

#### Parameters

* `Thor\Http\Request\ServerRequestInterface $request`

#### Return type : `bool`

### `routeIsExcluded()`
True if the matched route of the router is in this firewall's excluded routes.

#### Return type : `bool`

### `handle()`


#### Parameters

* `Thor\Http\Request\ServerRequestInterface $request`

#### Return type : `Thor\Http\Response\ResponseInterface`


## Public properties

### `isAuthenticated:bool`
### `pattern:string`
### `redirect:?string`
### `loginRoute:?string`
### `logoutRoute:?string`
### `checkRoute:?string`
### `excludedRoutes:array`
### `excludedPaths:array`

