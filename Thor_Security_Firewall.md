# Firewall `class`

**Namesepace** : `Thor\Security\Firewall`

Thor firewall.

## Public methods

### function __construct : 


#### Parameters

* Thor\Security\SecurityInterface $security
* Thor\Http\Routing\Router $router
* string $pattern = "/"
* ?string $redirect = null
* ?string $loginRoute = null
* ?string $logoutRoute = null
* ?string $checkRoute = null
* array $excludedRoutes = []
* array $excludedPaths = []

### function redirect : bool
True if the Request will cause a redirection.

#### Parameters

* Thor\Http\Request\ServerRequestInterface $request

### function pathIsExcluded : bool
True if the Request is excluded with its path.

#### Parameters

* Thor\Http\Request\ServerRequestInterface $request

### function routeIsExcluded : bool
True if the matched route of the router is in this firewall's excluded routes.

### function handle : Thor\Http\Response\ResponseInterface


#### Parameters

* Thor\Http\Request\ServerRequestInterface $request


## Public properties

### isAuthenticated:bool
### pattern:string
### redirect:?string
### loginRoute:?string
### logoutRoute:?string
### checkRoute:?string
### excludedRoutes:array
### excludedPaths:array

