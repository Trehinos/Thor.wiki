# HttpServerFactory `final class`

**Namesepace** : `Thor\Framework\Factories\HttpServerFactory`

A factory to create HttpServers.

## Static methods

### function createHttpServerFromConfiguration()


#### Parameters

* Thor\Configuration\Configuration $config

#### Return type

Thor\Http\Server\HttpServer### function produceSecurity()


#### Parameters

* Thor\Http\Server\HttpServer $server
* Thor\Framework\Configurations\SecurityConfiguration $config

#### Return type

?Thor\Security\SecurityInterface### function produce()


#### Parameters

* Thor\Http\Routing\Router $router
* ?Thor\Security\SecurityInterface $security
* Thor\Database\PdoExtension\PdoCollection $pdoCollection
* Thor\Configuration\Configuration $language

#### Return type

Thor\Http\Server\HttpServer
## Public methods

### function createHttpServerFromConfiguration()


#### Parameters

* Thor\Configuration\Configuration $config

#### Return type

Thor\Http\Server\HttpServer### function produceSecurity()


#### Parameters

* Thor\Http\Server\HttpServer $server
* Thor\Framework\Configurations\SecurityConfiguration $config

#### Return type

?Thor\Security\SecurityInterface### function produce()


#### Parameters

* Thor\Http\Routing\Router $router
* ?Thor\Security\SecurityInterface $security
* Thor\Database\PdoExtension\PdoCollection $pdoCollection
* Thor\Configuration\Configuration $language

#### Return type

Thor\Http\Server\HttpServer
