# HttpServerFactory `final class`

**Namespace** : `Thor\Framework\Factories\HttpServerFactory`

A factory to create HttpServers.

## Static methods

* [createHttpServerFromConfiguration](#createHttpServerFromConfiguration)()1
* [produceSecurity](#produceSecurity)()1
* [produce](#produce)()1

## Public methods

* [createHttpServerFromConfiguration](#createHttpServerFromConfiguration)()1
* [produceSecurity](#produceSecurity)()1
* [produce](#produce)()1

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


