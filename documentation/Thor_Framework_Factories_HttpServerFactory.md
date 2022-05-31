# HttpServerFactory `final class`

**Namesepace** : `Thor\Framework\Factories\HttpServerFactory`

A factory to create HttpServers.

## Static methods

### function createHttpServerFromConfiguration : Thor\Http\Server\HttpServer


#### Parameters

* Thor\Configuration\Configuration $config

### function produceSecurity : ?Thor\Security\SecurityInterface


#### Parameters

* Thor\Http\Server\HttpServer $server
* Thor\Framework\Configurations\SecurityConfiguration $config

### function produce : Thor\Http\Server\HttpServer


#### Parameters

* Thor\Http\Routing\Router $router
* ?Thor\Security\SecurityInterface $security
* Thor\Database\PdoExtension\PdoCollection $pdoCollection
* Thor\Configuration\Configuration $language


## Public methods

### function createHttpServerFromConfiguration : Thor\Http\Server\HttpServer


#### Parameters

* Thor\Configuration\Configuration $config

### function produceSecurity : ?Thor\Security\SecurityInterface


#### Parameters

* Thor\Http\Server\HttpServer $server
* Thor\Framework\Configurations\SecurityConfiguration $config

### function produce : Thor\Http\Server\HttpServer


#### Parameters

* Thor\Http\Routing\Router $router
* ?Thor\Security\SecurityInterface $security
* Thor\Database\PdoExtension\PdoCollection $pdoCollection
* Thor\Configuration\Configuration $language


