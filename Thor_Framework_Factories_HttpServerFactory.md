# HttpServerFactory `final class`

**Namesepace** : `Thor\Framework\Factories\HttpServerFactory`

A factory to create HttpServers.

## Static methods

* [createHttpServerFromConfiguration](#createHttpServerFromConfiguration)() : 

* [produceSecurity](#produceSecurity)() : 

* [produce](#produce)() : 


## Public methods

* [createHttpServerFromConfiguration](#createHttpServerFromConfiguration)() : 

* [produceSecurity](#produceSecurity)() : 

* [produce](#produce)() : 


## Static methods

### `createHttpServerFromConfiguration()`


#### Parameters

* `Thor\Configuration\Configuration $config`

#### Return type : `Thor\Http\Server\HttpServer`

### `produceSecurity()`


#### Parameters

* `Thor\Http\Server\HttpServer $server`
* `Thor\Framework\Configurations\SecurityConfiguration $config`

#### Return type : `?Thor\Security\SecurityInterface`

### `produce()`


#### Parameters

* `Thor\Http\Routing\Router $router`
* `?Thor\Security\SecurityInterface $security`
* `Thor\Database\PdoExtension\PdoCollection $pdoCollection`
* `Thor\Configuration\Configuration $language`

#### Return type : `Thor\Http\Server\HttpServer`


## Public methods

### `createHttpServerFromConfiguration()`


#### Parameters

* `Thor\Configuration\Configuration $config`

#### Return type : `Thor\Http\Server\HttpServer`

### `produceSecurity()`


#### Parameters

* `Thor\Http\Server\HttpServer $server`
* `Thor\Framework\Configurations\SecurityConfiguration $config`

#### Return type : `?Thor\Security\SecurityInterface`

### `produce()`


#### Parameters

* `Thor\Http\Routing\Router $router`
* `?Thor\Security\SecurityInterface $security`
* `Thor\Database\PdoExtension\PdoCollection $pdoCollection`
* `Thor\Configuration\Configuration $language`

#### Return type : `Thor\Http\Server\HttpServer`


